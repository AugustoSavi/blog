---
title: "Kubernetes num Galaxy A50: CI/CD, HPA e observabilidade num smartphone"
date: 2026-12-13 20:30:00 -0300
categories: [DevOps, Kubernetes]
tags: [kubernetes, k3s, devops, ci-cd, spring-boot, prometheus, grafana, hpa]
description: "Como um Galaxy A50 de 2019 virou um nó k3s com CI/CD reutilizável, deploy blue/green, HPA validado sob carga, SLO monitorado e backup com drill de restore — e todas as paredes que o Android colocou no caminho."
mermaid: true
render_with_liquid: false
---

```mermaid
flowchart TB
    subgraph GH["GitHub"]
        APP["Apps Spring<br/>ping-lab · payment-api"]
        REUSE["Pipeline reutilizável<br/>test → build → scan → publish"]
        CHART["Charts Helm<br/>spring-app · spring-router"]
        APP --> REUSE
        CHART --> REUSE
    end

    subgraph A50["Galaxy A50"]
        REG["Zot<br/>registry local"]
        K3S["k3s<br/>blue/green + HPA"]
        ROUTER["spring-router<br/>NodePort"]
        SOCAT["socat<br/>socket real na tailnet"]
        DB[("MariaDB + Redis<br/>ledger de pagamentos")]
        OBS["Prometheus · Grafana<br/>Alertmanager → Discord"]
        REUSE -->|"SSH + túneis<br/>Tailscale (tag:ci)"| K3S
        REUSE --> REG
        K3S --> ROUTER --> SOCAT
        K3S --> DB
        K3S --> OBS
    end

    USER["Dispositivos<br/>da tailnet / LAN"] --> SOCAT
    OBS --> DISC["Alertas no Discord"]

    classDef ci fill:#2563eb,fill-opacity:0.15,stroke:#2563eb
    classDef phone fill:#16a34a,fill-opacity:0.12,stroke:#16a34a
    classDef obs fill:#d97706,fill-opacity:0.14,stroke:#d97706
    class APP,REUSE,CHART ci
    class REG,K3S,ROUTER,SOCAT,DB phone
    class OBS obs
```

Dá para rodar Kubernetes **de verdade** — com HPA escalando sob carga, deploy blue/green e alerta de SLO no celular — num Galaxy A50? Foi exatamente essa pergunta que virou um homelab: um SM-A505GT (Android 11, kernel 4.14, ~3,5 GB de RAM) rodando k3s nativo, um registry privado, duas aplicações Spring Boot e uma stack mínima de observabilidade, tudo atrás da Tailscale e sem uma única porta aberta para a internet.

O hardware é a parte fácil de explicar. O interessante é **onde o Android disse “não”** — e quanta decisão de arquitetura nasceu de cada “não”. Este post conta a arquitetura, os mecanismos internos e as paredes reais: UID de app sem socket, kernel sem SysV IPC, NodePort inalcançável pela tailnet e um webhook que o Discord se recusou a aceitar.

## Um nó k3s dentro de um smartphone

O kernel de fábrica do A50 não tinha o mínimo para containers modernos: faltavam `overlay2`, cgroups completos, bridge/virtual ethernet e um pedaço do netfilter. O primeiro passo foi compilar um kernel para o aparelho habilitando só o necessário — filesystem overlay, cgroups de dispositivos, VETH/BRIDGE, NAT — e empacotá-lo numa recovery Magisk que preserva o ramdisk original.

Com o kernel pronto, o Docker do Termux até sobe, mas rodar o k3s “dentro” dele seria versão de brinquedo. A decisão foi rodar o **k3s como binário nativo, como root**, com o containerd próprio do k3s, SQLite como datastore e boot manual via script + hook do Termux:Boot — sem systemd, porque no Android não há systemd.

Isso traz consequências permanentes que vale registrar, porque elas moldam tudo o resto:

- O usuário do Termux não lê `/data/k3s`: operação de cluster é sempre via `su`.
- A sintaxe do CLI é `k3s kubectl <verbo> -n <namespace>` — e inverter isso quebra.
- O containerd do Docker do aparelho **não pode** ser encerrado: o k3s enxerga o containerd dele como um “segundo” containerd, e sintomas de dois runtimes são esperados, não um bug.
- Kernel sem a extensão `multiport` do DNAT: `hostPort` simplesmente não funciona — o que depois ditou como instalar o node-exporter (DaemonSet com coletores mínimos, sem `hostPort`).

> Pod em `Running` ≠ saudável. Neste laboratório, “funcionou” significa readiness verde **e** o endpoint respondendo — o cold start da JVM no A50 leva de 7 a 15 segundos só de processo, e o rollout completo passa de 60 segundos. Por isso startup probe de 60 tentativas e timeout de Helm de 420 segundos.

## A primeira parede: UID de app não abre socket

Os primeiros deploys do Spring caíam em `CrashLoopBackOff` com uma exceção que não fazia sentido à primeira vista:

```text
java.net.SocketException: Operation not permitted
```

O Tomcat morria ao tentar abrir o socket do servidor HTTP. Nem um `nc -l` manual subia. A causa raiz é uma regra do Android: **UIDs da faixa de apps (10000–19999) não podem abrir sockets de rede**, e nem conceder o grupo `3003` (AID_INET) resolve. O espaço de UIDs que um container comum usa simplesmente não existe aqui.

A correção é usar **UID/GID 65532** — o `nobody` do Alpine — tanto na imagem quanto no chart (`runAsUser`, `runAsGroup`, `fsGroup`). O Dockerfile completo da app de referência mostra o padrão que virou contrato para qualquer serviço novo neste homelab:

```dockerfile
# syntax=docker/dockerfile:1.7

FROM --platform=$BUILDPLATFORM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /src
COPY pom.xml ./
COPY src ./src
RUN mvn -B -ntp package -DskipTests

FROM eclipse-temurin:21-jre-alpine
RUN apk upgrade --no-cache \
  && addgroup -S -g 65532 spring \
  && adduser -S -D -H -u 65532 -G spring spring
WORKDIR /app
COPY --from=builder --chown=65532:65532 /src/target/*.jar /app/app.jar
USER 65532:65532
ENV JAVA_OPTS="-XX:MaxRAMPercentage=45 -XX:MetaspaceSize=96m -XX:+UseSerialGC -Xss512k -XX:+ExitOnOutOfMemoryError"
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
```

Alguns pontos desse arquivo merecem atenção:

- O stage de build roda na plataforma do host (`$BUILDPLATFORM`) e produz um JAR independente de arquitetura; só o runtime é `linux/arm64`, montado pelo buildx/QEMU no CI. Isso evita compilar o Maven emulado, que é a parte lenta.
- O `apk upgrade` no runtime não é cosmético: a base Alpine, como publicada, carrega CVEs HIGH de busybox/openssl. Sem ele, o gate de segurança reprova a imagem na primeira varredura.
- As `JAVA_OPTS` são enxutas de propósito: GC serial, metaspace limitado, thread stack pequena. Num nó com ~850 MB livres, o default generoso da JVM é um convite ao OOMKill — e o `Xss512k` importa porque cada thread Spring economizada é memória para a segunda réplica do HPA.

{: .prompt-tip }

## O contrato mínimo de uma app: `/ping` e `/whoami`

Toda aplicação Spring deste homelab segue o mesmo contrato de probes: `GET /ping` responde `pong`, e `GET /whoami` responde qual pod atendeu — é isso que prova, sem abrir log nenhum, se o balanceamento está distribuindo entre réplicas. O controlador completo é pequeno:

```java
package com.example.demo;

import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PingController {

    @GetMapping(value = "/ping", produces = MediaType.TEXT_PLAIN_VALUE)
    public String ping() {
        return "pong";
    }

    @GetMapping(value = "/whoami", produces = MediaType.TEXT_PLAIN_VALUE)
    public String whoami() {
        String pod = System.getenv("POD_NAME");
        if (pod == null || pod.isBlank()) {
            pod = System.getenv("HOSTNAME");
        }
        if (pod == null || pod.isBlank()) {
            pod = "unknown";
        }
        return "pong from " + pod;
    }
}
```

O `POD_NAME` vem da Downward API do Kubernetes (campo `metadata.name` do pod injetado como variável de ambiente no Deployment), com fallback para `HOSTNAME`. Além do controlador, a app carrega Actuator + Micrometer (métricas em `/actuator/prometheus`) e um `openapi.yaml` versionado que é a fonte da verdade do contrato: um teste de contrato no CI compara paths, `operationId`s e exemplos do YAML com o que o springdoc gera — drift entre spec e código reprova o build.

## NodePort não atravessa a tailnet — entra o socat

Com o pod pronto e o `spring-router` expondo a app em NodePort 30080, o `curl` a partir da minha estação de trabalho simplesmente expirava. SSH funcionava. A diferença: o modo userspace/netstack do Tailscale neste aparelho só entrega tráfego para **sockets reais escutando no host**. NodePort é DNAT via iptables no caminho do kube-proxy — não existe socket, então o peer da tailnet nunca alcança.

A solução que funciona é um forwarder `socat` rodando como root, com respawn em loop, convertendo a porta em socket real:

```bash
#!/usr/bin/env bash
# Forwarder: 30081 (socket real) -> 127.0.0.1:30080 (NodePort do router)
while true; do
  socat TCP-LISTEN:30081,fork,reuseaddr TCP:127.0.0.1:30080
  sleep 1
done
```

A partir daí, qualquer dispositivo da tailnet acessa `http://galaxy-a50:30081/ping` — e a API responde `pong`. A mesma técnica serve para os túneis de trabalho: o CI abre túnel SSH para o registry e para a API do k3s, e o Prometheus (que roda no aparelho com rede host) alcança addons pela combinação NodePort-localhost + forwarder.

{: .prompt-warning }
A porta do forwarder escuta também na LAN. Em casa é aceitável; expor registry ou API do k3s para a internet, nunca.

## CI/CD sem servidor: caller fino, pipeline reutilizável

O GitHub Actions roda em runners hospedados — juntando Tailscale (tag:ci) + chave SSH dedicada, o pipeline alcança o telefone como qualquer outro destino. A organização segue um princípio simples: **o repo da app tem só um caller fino** (gatilhos e inputs); toda a lógica mora em workflows reutilizáveis (`workflow_call`) e scripts versionados no repo de pipeline `spring-pipeline-lab`. Qualquer app nova herda o pipeline inteiro trocando dois valores.

As responsabilidades estão delimitadas assim:

- **Repo da app**: gatilhos (`push`/`pull_request`/`workflow_dispatch`), inputs e secrets. PR testa, constrói e escaneia — não publica. Push na `main` publica — não faz deploy. Deploy e promoção são dispatches explícitos.
- **Pipeline reutilizável**: sequência fixa de jobs com `needs` entre eles — qualquer falha interrompe. Imagem reprovada no scan **não é publicada nem implantada**.
- **Charts** (repo `spring-charts-lab`): chart genérico `spring-app` (com bloco de HPA, PDB e NetworkPolicy) e `spring-router` (o Service estável do blue/green), publicados como **OCI** no Zot com versão — o deploy consome chart por referência versionada, não por checkout solto.
- **Zot**: registry privado em `localhost:5000`, HTTP puro, acessível só via túnel/LAN/tailnet.
- **Tags imutáveis**: a tag da imagem é o SHA completo do commit. Nada de `latest` em produção, nem que seja a de um homelab.

E há um job zero que roda antes de tudo, em todos os repos: a varredura de segredos com **gitleaks**, sobre o histórico completo:

```yaml
name: Security (gitleaks)

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
  schedule:
    - cron: "0 6 * * 1"

permissions:
  contents: read

jobs:
  gitleaks:
    name: gitleaks (secret scan)
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Check out with full history
        uses: actions/checkout@v4
        with:
          fetch-depth: 0
          persist-credentials: false

      - name: Run gitleaks (redacted report)
        run: |
          mkdir -p reports
          docker run --rm -v "$PWD:/work" -w /work \
            ghcr.io/gitleaks/gitleaks:latest \
            detect --source . --redact --verbose \
              --report-format json --report-path reports/gitleaks.json

      - name: Upload gitleaks report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: gitleaks-report-${{ github.run_attempt }}
          path: reports/gitleaks.json
          if-no-files-found: ignore
          retention-days: 7
```

Sobre isso, ainda na linha de segurança da cadeia de suprimento: **Trivy** varrendo a imagem (gate bloqueante para HIGH/CRITICAL) e gerando SBOM CycloneDX, **cosign keyless** assinando a imagem publicada, e **Dependabot** semanal abrindo PRs de Maven/Docker/Actions nos nove repositórios. Segredos nunca são versionados nem aparecem em log: checkouts com `persist-credentials: false`, `known_hosts` fixado por secret e kubeconfig de trabalho em diretório temporário, apagado ao fim do deploy.

## Blue/green e HPA, validados com carga real

Blue/green aqui são **duas releases Helm** do mesmo chart (mesmo nome, `track` diferente, Service próprio desligado) mais uma release do `spring-router`, um Service estável cujo seletor troca de trilha. Promover é um `helm upgrade` do router com outro `activeTrack` — reversível em segundos, sem reinstalar nada. Detalhe de design: o `helm test` por trilha é pulado de propósito em blue/green (`TEST SUITE: None`); quem valida é o teste do router.

O HPA escala por CPU com `minReplicas=1`, `maxReplicas=2` e alvo de 70% — **relativo ao request** de 100m. Como a JVM em idle já consome ~15m, o gatilho efetivo fica em torno de 70m sustentados. Só a trilha ativa escala de verdade; a outra fica com réplica única de reserva. Um experimento k6 real e versionado mediu o comportamento:

- **2.054 requisições** em ~75 segundos, **0 falhas**, 4.108 checks aprovados (100%).
- Latência p95 de 141 ms e p99 de 219,5 ms, com o sustain a 30 req/s.
- Primeiro scale-out aos **50 segundos**; pico de CPU de 934m no pod que nasceu sob demanda — o burst de cold start infla o `TARGETS` do HPA por um tempo, comportamento normal.
- Amostras de `/whoami` depois do teste dividiram **7 × 5** entre as duas réplicas: o balanceamento estava realmente distribuindo.

> Scale-in só acontece depois da estabilização (~5 min). E o teto prático do A50 é 2 réplicas **só na ativa** — acima disso, o gargalo deixa de ser CPU e vira RAM.

## Quando o banco “não pode” rodar: Postgres × MariaDB

A segunda aplicação do lab é uma payment API com ledger append-only: valor sempre positivo, direção `in|out`, saldo que pode ficar negativo, `userHash` em SHA-256 e `idempotency_key` com `UNIQUE` — replay de requisição não duplica lançamento, a unicidade no banco é a última linha de defesa.

O desenho original era Postgres. O pod morreu na inicialização com `could not create shared memory segment`. Causa raiz: o kernel do A50 tem `CONFIG_SYSVIPC` desligado, e o Postgres precisa de SysV IPC para o seu segmento de memória compartilhada principal. Não existe flag de runtime que contorne ausência de recurso do kernel.

A troca foi para **MariaDB 11**: o InnoDB usa `mmap` anônimo em vez de SysV IPC, então o mesmo contrato transacional (AUTO_INCREMENT, CHECKs de direção/valor, UNIQUE de idempotência) funciona intacto. O ajuste de perfil foi enxuto — performance schema desligado, buffer pool de 64 MB, probes com timeouts folgados porque o init frio no A50 é lento e o timeout default de 1s matava o container no meio do boot.

A separação de responsabilidades segue o mesmo espírito do pipeline: o DDL/DML e os manifestos de MariaDB/Redis vivem num repo próprio (`ddl-dml-payment-api-lab`); a aplicação **não** tem Flyway — o schema é aplicado externamente antes do deploy, e os testes sobem um MariaDB real via Testcontainers aplicando um DDL espelhado. Karate (E2E contra o pod vivo) e k6 (carga) também moram em repos de QA separados, rodando contra a URL do serviço em execução.

### Backup que foi exercitado, não só documentado

Restore de banco só é backup quando já foi executado. O drill real faz dump com checksum, restaura num banco descartável cronometrado, confere a contagem de linhas origem × destino e derruba o banco de teste:

- Resultado: contagens iguais, **restore em 4 segundos** (volume de teste pequeno — duas linhas; o número que vale é o procedimento de ponta a ponta já provado).
- A primeira corrida falhou por um bug instrutivo: `kubectl exec` **sem `-i`** não encaminha stdin, o import lia EOF, criava um banco vazio — e a conferência de contagem acusou. O drill pegou o bug exatamente como deveria.
- Hoje o backup virou rotina: um daemon no aparelho roda o dump às 03:00, com retenção de 7 dias, `gzip -t` e sha256; qualquer falha posta alerta no Discord. O limite honesto continua registrado: backup no mesmo disco não protege contra perder o telefone — protege contra corrupção lógica e `DROP` acidental.

## Observabilidade mínima que cabe em 3,5 GB

A stack de monitoramento roda **em Docker no próprio celular**, com rede host: Prometheus, Grafana, Alertmanager e um exporter em Python/Termux que expõe sensores do Android (bateria, processos) e já coleta métricas de Docker e do host. Para o cluster entram dois addons enxutos no k3s — `kube-state-metrics` e `node-exporter` com coletores mínimos, sem `hostPort` e sem cAdvisor (pesado demais para este nó).

Três armadilhas apareceram no caminho:

- **Coletores default do node-exporter travavam o scrape** varrendo filesystems do Android; a correção foi desligar os coletores caros e aceitar que uso por pod viria do `kube-state-metrics` (estado/requests) e da própria app via Actuator.
- **A regra de disco disparou em 20 mounts “APEX”** a ~97% — partição de sistema, não acionável. A regra foi refinada para mounts de dados (`/data`, `/storage`), hoje em 17%.
- **O Discord rejeitou o payload genérico do Alertmanager** com `400 Cannot send an empty message`: webhook genérico não tem os campos `content`/`embeds` que o Discord exige. Um relay local mínimo traduz alerta → embed — e precisou ainda trocar o User-Agent padrão do `urllib`, bloqueado na borda do Discord com `403`. O webhook em si é segredo: arquivo só no aparelho, montado read-only no relay, nunca no Git.

Com isso, o celular avisa sozinho quando o exporter morre (Termux caído derruba sshd + sensores juntos — a própria alerta documenta os dois comandos de recuperação), quando um pod reinicia em loop, quando o HPA bate no teto, quando a bateria passa de 30,0 °C e quando o budget de SLO acaba.

### SLO medido por fora da app

Disponibilidade de verdade se mede de fora: um **blackbox exporter** sonda `GET /ping` das duas apps a cada 15 segundos exigindo HTTP 200 **e** corpo `pong`. Sobre essas sondas, as recording rules calculam disponibilidade por janela e o error budget para um alvo de **99,5% em 30 dias** (216 minutos de downtime tolerados no mês):

```yaml
groups:
  - name: slo
    interval: 1m
    rules:
      - record: slo:probe_success:avg_5m
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[5m])
      - record: slo:probe_success:avg_1h
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[1h])
      - record: slo:probe_success:avg_6h
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[6h])
      - record: slo:probe_success:avg_24h
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[24h])
      - record: slo:probe_success:avg_7d
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[7d])
      - record: slo:probe_success:avg_30d
        expr: avg_over_time(probe_success{job=~"blackbox-.*"}[30d])
      - record: slo:error_budget_remaining_percent:30d
        expr: ((slo:probe_success:avg_30d - 0.995) / 0.005) * 100
      - record: slo:error_budget_consumed_percent:30d
        expr: ((1 - slo:probe_success:avg_30d) / 0.005) * 100
      - record: slo:downtime_minutes:30d
        expr: (1 - slo:probe_success:avg_30d) * 43200
```

A leitura é direta: 100% de budget restante significa “nunca falhou na janela”; abaixo de 25%, a alerta `SLOErrorBudgetLow` avisa no Discord antes do mês acabar. No bootstrap, a janela de 30 dias cobre apenas o período já coletado — limitação explícita, não número maquiado.

## Nove repositórios, cada um com uma responsabilidade

O lab começou como um monorepo e foi extraído em repos autocontidos — a integração entre eles acontece só pelo workflow, via variáveis e secrets:

- **`home-server`**: a infra do aparelho — kernel/recovery, k3s, Zot, boot do Termux, monitoramento, ADRs e drills.
- **`spring-app-ping-lab`**: a app de referência (`/ping`, `/whoami`, OpenAPI versionado).
- **`spring-payment-api-lab`**: Payment API e o ledger append-only.
- **`spring-charts-lab`**: charts genéricos `spring-app`/`spring-router`, publicados como OCI.
- **`spring-pipeline-lab`**: scripts do pipeline e workflows reutilizáveis (genéricos o bastante para o mesmo workflow de carga rodar ping e payment só trocando repo/cenário).
- **`karate-payment-api-lab`**: E2E contra o pod vivo.
- **`ddl-dml-payment-api-lab`**: DDL/DML e manifestos de dados.
- **`k6-app-ping-lab` / `k6-payment-api-lab`**: cenários de carga por app.

O custo dessa separação é disciplina de contrato: uma variável nova no pipeline precisa nascer nos dois lados (script e exemplo de ambiente), um env novo no chart precisa existir nos values da app. O ganho é que QA mexe em teste sem tocar no repo da aplicação, e o pipeline é reutilizável por qualquer serviço novo.

## Curiosidades de bancada (as paredes que viraram ADR)

Cada problema real virou um registro curto de decisão — contexto, decisão, consequências — em vez de sumir na memória:

- **DNAT `multiport` ausente** no kernel: `hostPort` não funciona; addons foram para NodePort local + scrapes pelo próprio aparelho.
- **Rede do Android brigando com o flannel**: `FORWARD DROP` do sistema antes das regras do CNI e o `netd` reaplicando política — correções vivem em scripts de correção de rede já existentes, não duplicadas.
- **Trivy em fontes resolvendo dependências remotas** batia em rate limit (HTTP 429) do Maven Central: em código-fonte escaneia-se só segredos; a imagem já cobre o JAR.
- **Registry HTTP puro**: o `registries.yaml` do k3s precisa declarar o mirror `localhost:5000` para o node puxar as imagens publicadas via túnel.
- **Helm 4**: `--atomic` virou `--rollback-on-failure`; quem fixa flag antiga quebra o deploy silenciosamente.
- **Alertas no Discord**: doze regras, incluindo bateria abaixo de 20%, temperatura acima de 30 °C e filesystem de dados acima de 90%.

## Limites honestos e próximos passos

É um homelab de **um nó só**, com ~850 MB de RAM livre em operação. Isso exclui cAdvisor, Loki pesado, tracing completo e réplicas extras fora da trilha ativa — escolhas registradas como trade-off, não como vergonha. Nada aqui está exposto à internet; todo acesso é tailnet/LAN ou túnel SSH.

O que está desenhado como próximo passo:

- **GitOps com Flux** reconciliando apps a partir dos charts/imagens pinados por digest, com promoção por PR — começando por um spike de consumo de RAM dos controllers no A50.
- **Rate limit em camadas**: cota por IP **e** global num proxy de borda na frente do forwarder (o socat cru não tem como limitar), depois limite por endpoint na app. Por-IP sozinho não segura ataque distribuído; volumétrico de verdade só se mitiga a montante.
- **Cópia do backup do MariaDB para fora do aparelho** e um drill com volume real gerado por carga, para trocar o “restore em 4s com 2 linhas” por um RTO digno do nome.

A lição que fica não é “Kubernetes cabe num celular” — é que **restrição explicita produz arquitetura melhor do que hardware abundante**. Sem SysV IPC veio o MariaDB; sem socket para UID de app veio o 65532; sem NodePort atravessando a tailnet vieram forwarder e túneis; com 850 MB livres veio observabilidade enxuta, SLO medido por fora e backup exercitado em vez de imaginado. Cada parede, devidamente registrada, virou uma decisão defensável — e é isso que separa um homelab de uma coleção de comandos que “funcionou na minha máquina”.

## Referências

- [Horizontal Pod Autoscaler — documentação do Kubernetes](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [k3s — documentação oficial](https://docs.k3s.io/)
- [Prometheus: recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)
- [Blackbox exporter](https://github.com/prometheus/blackbox_exporter)
- [Trivy — Aquasecurity](https://aquasecurity.github.io/trivy/)
- [Cosign / Sigstore](https://docs.sigstore.dev/cosign/overview/)
- [Spring Boot: Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Grafana: dashboards](https://grafana.com/docs/grafana/latest/dashboards/)

Código-fonte do projeto: os repositórios `AugustoSavi/spring-app-ping-lab`, `AugustoSavi/spring-payment-api-lab`, `AugustoSavi/spring-pipeline-lab`, `AugustoSavi/spring-charts-lab` e o repositório de infra do aparelho no GitHub.
