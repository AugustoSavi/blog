---
title: "Sealed Classes no Java: Fechando uma Hierarquia com Segurança"
date: 2026-10-29 21:52:00 -0300
categories: [Java, Linguagem]
tags: [java, sealed, oop, switch, certificacao]
description: "Entenda sealed classes, permits, final e non-sealed com exemplos práticos e uma questão de certificação comentada."
mermaid: true
render_with_liquid: false
image:
  path: /assets/img/sealedClasses.png
  alt: "Mostrando os filhos conhecidos"
---

Quando uma hierarquia de classes começa a representar os **únicos estados possíveis** de um domínio, deixá-la aberta para qualquer extensão pode ser uma escolha ruim.

Pense no resultado de um pagamento: ele pode ser aprovado, recusado ou falhar temporariamente. Se qualquer módulo puder criar um quarto tipo, como `PagamentoEmAnaliseManual`, todos os lugares que tratam esse resultado talvez precisem mudar — e o compilador não necessariamente avisará.

As *sealed classes* resolvem exatamente essa parte da modelagem: elas permitem declarar quais tipos podem participar diretamente de uma hierarquia.

## Uma família de tipos, mas com fronteiras

Desde o Java 17, `sealed` é um recurso permanente da linguagem; nas versões 15 e 16 ele existia apenas como *preview*. Uma classe ou interface `sealed` restringe quais classes podem estendê-la ou implementá-la. [A documentação da Oracle](https://docs.oracle.com/en/java/javase/21/language/java-se-language-updates.pdf) e a [JLS, seção 8.1.1.2](https://docs.oracle.com/javase/specs/jls/se26/html/jls-8.html#jls-8.1.1.2) formalizam essas regras.

A ideia não é substituir toda herança. Ela é especialmente útil quando a herança descreve uma lista fechada de variantes de negócio, e não apenas reutilização de código.

```java
public sealed interface PaymentResult
        permits Approved, Declined, RetryableFailure {
}
```

O contrato diz duas coisas ao mesmo tempo:

- `PaymentResult` é o tipo que consumidores recebem.
- Somente `Approved`, `Declined` e `RetryableFailure` podem ser seus subtipos diretos.

O compilador exige que cada filho direto escolha explicitamente o que acontecerá com a hierarquia a partir dele:

- `final`: encerra aquele ramo; ninguém pode estendê-lo.
- `sealed`: restringe novamente os filhos daquele ramo com outro `permits`.
- `non-sealed`: reabre aquele ramo; qualquer classe compatível pode estendê-lo.

Uma `record` já é implicitamente `final`; por isso ela pode implementar uma interface selada sem repetir o modificador.

> `sealed` não significa imutável, abstrata ou impossível de instanciar. Ele controla apenas quem pode ser um subtipo **direto**. Uma classe `sealed` pode ter estado, construtores e métodos como qualquer outra classe.
{: .prompt-info }

## A questão: qual declaração é válida?

Considere esta questão de certificação:

> **Which sealed class declaration is valid?**
>
> **A.** `public sealed class Family permit Unknown { }`
>
> **B.** `public sealed class Family permits Child { }`
>
> **C.** `public sealed class Family extends Object { }`
>
> **D.** `public sealed class Family { } // subclasses are in a different package`

A resposta esperada é **B**.

O nome da cláusula é `permits`, com **s**. Portanto, `A` falha por sintaxe. `B` usa a forma correta para listar um subtipo permitido. Para ser um programa compilável, `Child` ainda precisa existir, estender diretamente `Family` e declarar `final`, `sealed` ou `non-sealed`.

```java
public sealed class Family permits Child {
}

final class Child extends Family {
}
```

`C` não fica válida apenas por escrever `extends Object`: toda classe já estende `Object` implicitamente. Como não há cláusula `permits` nem um filho direto que possa ser inferido no mesmo arquivo fonte, a declaração apresentada não tem subtipos permitidos.

`D` também não funciona como está. Em código no *unnamed module* — o caso comum ao compilar classes no classpath — os subtipos diretos de uma classe selada precisam estar no mesmo pacote. Em um projeto modular, eles podem estar em pacotes diferentes, desde que pertençam ao mesmo módulo nomeado. As regras de co-localização existem porque classe-base e filhos formam um único domínio de manutenção. [A JLS detalha a restrição para módulos e pacotes](https://docs.oracle.com/javase/specs/jls/se26/html/jls-8.html#jls-8.1.6).

Há uma nuance importante na explicação curta da questão: uma classe selada **não precisa obrigatoriamente escrever** `permits`. O compilador pode inferir os filhos diretos quando eles estão na mesma unidade de compilação — em termos práticos, no mesmo arquivo `.java`.

```java
sealed interface ConnectionState {
}

final class Connected implements ConnectionState {
}

final class Disconnected implements ConnectionState {
}
```

Esse arquivo é válido porque `Connected` e `Disconnected` são subtipos diretos de `ConnectionState` declarados nele. Porém, se não houver nenhum filho direto no arquivo, como na alternativa C, há erro de compilação.

## Um fluxo completo com `switch` exaustivo

O ganho mais visível aparece ao consumir uma hierarquia fechada. Como o compilador conhece todas as variantes de `PaymentResult`, um `switch` com *pattern matching* pode tratar cada uma sem `default`.

O programa abaixo requer Java 21 ou superior: `sealed` já funciona desde o Java 17, enquanto o *pattern matching for switch* tornou-se permanente no Java 21. A validação pertence ao `PaymentProcessor`: ele rejeita identificadores vazios e valores nulos antes de produzir qualquer resultado. A função `describe` recebe um resultado não nulo e o transforma em mensagem; ela não persiste nem altera estado, portanto não há transação a coordenar nesse exemplo.

```java
import java.math.BigDecimal;
import java.util.Objects;

public final class SealedPaymentDemo {

    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor();

        PaymentResult approved = processor.process(
                "tx-100", new BigDecimal("49.90"), true
        );
        PaymentResult declined = processor.process(
                "tx-101", new BigDecimal("0.00"), true
        );
        PaymentResult retryableFailure = processor.process(
                "tx-102", new BigDecimal("20.00"), false
        );

        System.out.println(describe(approved));
        System.out.println(describe(declined));
        System.out.println(describe(retryableFailure));
    }

    static String describe(PaymentResult result) {
        Objects.requireNonNull(result, "result não pode ser nulo");

        return switch (result) {
            case Approved approved ->
                    "Pagamento aprovado. Autorização: " + approved.authorizationCode();
            case Declined declined ->
                    "Pagamento recusado. Motivo: " + declined.reason();
            case RetryableFailure failure ->
                    "Tente novamente em " + failure.retryAfterSeconds() + " segundos.";
        };
    }

    sealed interface PaymentResult
            permits Approved, Declined, RetryableFailure {
    }

    record Approved(String authorizationCode) implements PaymentResult {
    }

    record Declined(String reason) implements PaymentResult {
    }

    record RetryableFailure(int retryAfterSeconds) implements PaymentResult {
    }

    static final class PaymentProcessor {

        PaymentResult process(
                String transactionId,
                BigDecimal amount,
                boolean connectionAvailable
        ) {
            validate(transactionId, amount);

            if (!connectionAvailable) {
                return new RetryableFailure(30);
            }

            if (amount.signum() <= 0) {
                return new Declined("o valor deve ser maior que zero");
            }

            return new Approved("AUTH-" + transactionId.toUpperCase());
        }

        private void validate(String transactionId, BigDecimal amount) {
            Objects.requireNonNull(transactionId, "transactionId não pode ser nulo");
            Objects.requireNonNull(amount, "amount não pode ser nulo");

            if (transactionId.isBlank()) {
                throw new IllegalArgumentException(
                        "transactionId não pode ser vazio"
                );
            }
        }
    }
}
```

Ao executar, a segunda chamada não lança exceção: `0.00` é uma entrada estruturalmente válida, mas é uma regra de negócio que produz `Declined`. Já `null` e uma identificação em branco quebram o contrato de entrada e são rejeitados na validação. Essa separação evita confundir dado malformado com uma decisão legítima do domínio.

Repare no `switch`: não existe `default`. Se amanhã alguém adicionar `ManualReview` à cláusula `permits`, o compilador indicará os `switches` que deixaram de tratar todos os casos. Isso transforma uma mudança de modelo em uma tarefa explícita de manutenção, em vez de escondê-la em um caminho genérico.

> Um `switch` sem `default` só é uma boa ideia quando os ramos realmente descrevem todos os estados possíveis. Se a evolução do domínio precisa aceitar extensões externas, uma hierarquia selada talvez seja restritiva demais.
{: .prompt-tip }

## Quando cada modificador muda o desenho

Imagine que um sistema suporte meios de pagamento conhecidos, mas queira permitir que parceiros criem novas modalidades dentro de uma categoria específica:

```java
public sealed interface PaymentMethod
        permits Card, Transfer, PartnerMethod {
}

public final class Card implements PaymentMethod {
}

public sealed class Transfer implements PaymentMethod
        permits InstantTransfer, ScheduledTransfer {
}

public final class InstantTransfer extends Transfer {
}

public final class ScheduledTransfer extends Transfer {
}

public non-sealed class PartnerMethod implements PaymentMethod {
}

class LoyaltyPoints extends PartnerMethod {
}
```

Nesse desenho, `PaymentMethod` continua fechado: apenas três tipos podem implementá-lo diretamente. `Card` é uma folha definitiva; `Transfer` cria outro conjunto fechado; `PartnerMethod` é o ponto de extensão deliberadamente aberto.

O detalhe mais importante é que `non-sealed` não é um sinônimo de “não escrevi nada”. Ele comunica uma decisão arquitetural: daqui em diante, o compilador não consegue mais conhecer todas as possibilidades. Por isso, um `switch` sobre `PaymentMethod` não pode ser exaustivo apenas com as variantes visíveis acima; o ramo aberto pode ter subclasses desconhecidas.

## O que o compilador e a JVM guardam

`sealed` não é apenas uma convenção aceita pelo compilador. Ao gerar o arquivo `.class`, o compilador registra os tipos autorizados no atributo `PermittedSubclasses`. Não há uma flag `ACC_SEALED` equivalente à flag de `final`; a lista no atributo é que representa a restrição.

Na carga de uma classe, a JVM verifica essa relação. Se um bytecode tentar estender ou implementar um tipo selado sem estar na lista permitida, a derivação falha com `IncompatibleClassChangeError`. A [especificação da JVM descreve a verificação](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html#jvms-5.3) e a [definição de `PermittedSubclasses`](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.31).

Isso importa porque as garantias continuam valendo mesmo além do compilador Java usual: uma ferramenta que gere bytecode não pode simplesmente ignorar a fronteira declarada.

## Onde `sealed` faz sentido — e onde não faz

Use uma hierarquia selada quando o domínio possui variantes finitas e controladas, por exemplo:

- resultados de uma operação: sucesso, rejeição e falha transitória;
- estados de uma máquina de estados: pendente, ativa, suspensa e encerrada;
- comandos internos que um *dispatcher* deve tratar de forma completa;
- formas geométricas ou expressões de uma linguagem, quando o conjunto é conhecido pelo mesmo time.

Evite-a quando extensibilidade por terceiros é parte do contrato. Frameworks, SPI públicas, sistemas de plugins e modelos que receberão novos tipos sem publicar uma nova versão da hierarquia normalmente pedem uma interface aberta.

Também não use `sealed` apenas para “proibir herança”. Se não deve existir subtipo algum, `final` expressa a intenção de modo mais simples. `sealed` comunica algo diferente: **existem filhos, e eu conheço cada filho direto**.

## Referências oficiais

- [Java Language Specification — classes seladas e `permits`](https://docs.oracle.com/javase/specs/jls/se26/html/jls-8.html#jls-8.1.1.2)
- [Java Language Specification — subtipos diretos permitidos](https://docs.oracle.com/javase/specs/jls/se26/html/jls-8.html#jls-8.1.6)
- [Java Virtual Machine Specification — carregamento e validação](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-5.html#jvms-5.3)
- [Java Virtual Machine Specification — atributo `PermittedSubclasses`](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.31)
- [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409)

Se você guardar uma regra prática, guarde esta: use `sealed` quando o conjunto de variações é parte do contrato do domínio. Assim, a linguagem deixa de apenas permitir herança e passa a ajudar você a manter o modelo completo quando ele mudar.
