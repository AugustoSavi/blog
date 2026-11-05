---
title: "yield"
date: 2026-11-05 19:30:00 -0300
categories: [Java, Linguagem]
tags: [java, switch, yield, certificacao]
mermaid: true
render_with_liquid: false
---

```mermaid
flowchart LR
    S["switch expression"] --> C{"case encontrado"}
    C -->|"expressão após ->"| V["valor do switch"]
    C -->|"bloco após ->"| W["executa instruções"]
    W --> Y["yield valor"]
    Y --> V

    classDef switch fill:#4f46e5,fill-opacity:0.18,stroke:#4f46e5
    classDef result fill:#16a34a,fill-opacity:0.14,stroke:#16a34a
    class S,C,W switch
    class V,Y result
```

Por muitos anos, `switch` em Java significava desviar o fluxo e executar instruções. Era comum declarar uma variável, entrar em um `case`, atribuir um valor e lembrar do `break` para não cair no próximo caso.

Com as *switch expressions*, finalizadas no Java 14, `switch` também pode ser uma expressão: ele calcula e devolve um valor. É nesse contexto que `yield` aparece.

`yield` não “retorna da função”. Ele entrega um valor para a expressão `switch` mais interna que o contém.

## A questão: qual valor será impresso?

Considere a questão:

> **Which value does this switch expression evaluate to?**
>
> ```java
> String role = switch ("Grandma") {
>     case "Dad", "Father" -> "Parent";
>     case "Mom", "Mother" -> "Parent";
>     case "Son", "Daughter" -> "Child";
>     case "Grandpa", "Grandma" -> {
>         yield "Grandparent".toUpperCase();
>     }
>     default -> "Unknown";
> };
> System.out.println(role);
> ```
>
> **A.** `Parent`
>
> **B.** `Unknown`
>
> **C.** `Grandparent`
>
> **D.** `GRANDPARENT`

A resposta é **D. `GRANDPARENT`**.

A avaliação segue esta sequência:

1. O seletor da expressão `switch` vale `"Grandma"`.
2. Ele corresponde ao rótulo `case "Grandpa", "Grandma"`.
3. Como o lado direito é um bloco, suas instruções são executadas.
4. `"Grandparent".toUpperCase()` produz `"GRANDPARENT"`.
5. `yield` entrega esse valor para a expressão `switch`, que o atribui a `role`.

Não existe *fall-through* entre regras com `->`. Após o `yield`, aquele ramo termina e os outros `case` não são avaliados.

## `switch` statement não é `switch` expression

Essa é a distinção que explica quase todas as dúvidas sobre `yield`.

Um `switch statement` existe pelo seu efeito: ele executa ações. Não possui um valor próprio.

```java
public final class SwitchStatementExample {

    public static void main(String[] args) {
        String role = "Admin";

        switch (role) {
            case "Admin" -> System.out.println("Acesso total");
            case "Reader" -> System.out.println("Acesso de leitura");
            default -> System.out.println("Papel desconhecido");
        }
    }
}
```

Já uma `switch expression` é usada onde o Java espera um valor: em uma atribuição, em um `return`, como argumento de método ou dentro de outra expressão.

```java
public final class SwitchExpressionExample {

    public static void main(String[] args) {
        String access = accessFor("Reader");
        System.out.println(access);
    }

    static String accessFor(String role) {
        return switch (role) {
            case "Admin" -> "Acesso total";
            case "Reader" -> "Acesso de leitura";
            default -> "Sem acesso";
        };
    }
}
```

Neste segundo exemplo, cada ramo já contém uma expressão simples à direita de `->`. Ela se torna, diretamente, o valor do `switch`. Não há razão para escrever `yield`.

> Use `yield` quando um ramo de uma **switch expression** usa um bloco e precisa fornecer o valor final depois de executar mais de uma instrução.
{: .prompt-tip }

## Um exemplo completo com validação e cálculo intermediário

Um bloco é útil quando o resultado depende de variáveis locais, validações ou cálculos auxiliares. O `ShippingLabel` abaixo concentra duas responsabilidades claras: validar a entrada antes do cálculo e classificar o peso já validado. Não há persistência ou efeitos externos; todo o fluxo é determinístico e atômico dentro da chamada do método.

```java
import java.util.Objects;

public final class YieldSwitchDemo {

    public static void main(String[] args) {
        System.out.println(classifyRole("Grandma"));
        System.out.println(shippingLabel("BR", 750));
        System.out.println(shippingLabel("BR", 2_400));
        System.out.println(shippingLabel("PT", 2_400));
    }

    static String classifyRole(String role) {
        Objects.requireNonNull(role, "role não pode ser nulo");

        return switch (role) {
            case "Dad", "Father" -> "Parent";
            case "Mom", "Mother" -> "Parent";
            case "Son", "Daughter" -> "Child";
            case "Grandpa", "Grandma" -> {
                String category = "Grandparent";
                yield category.toUpperCase();
            }
            default -> "Unknown";
        };
    }

    static String shippingLabel(String destination, int weightInGrams) {
        validate(destination, weightInGrams);

        int weightBand = weightInGrams <= 1_000 ? 0 : 1;

        return switch (weightBand) {
            case 0 -> "Entrega leve para " + destination;
            case 1 -> {
                int extraKilograms = (weightInGrams - 1) / 1_000;
                String fee = extraKilograms == 1
                        ? "1 quilograma adicional"
                        : extraKilograms + " quilogramas adicionais";

                yield "Entrega pesada para " + destination + ": " + fee;
            }
            default -> throw new IllegalStateException(
                    "Faixa de peso inesperada: " + weightBand
            );
        };
    }

    private static void validate(String destination, int weightInGrams) {
        Objects.requireNonNull(destination, "destination não pode ser nulo");

        if (destination.isBlank()) {
            throw new IllegalArgumentException(
                    "destination não pode ser vazio"
            );
        }

        if (weightInGrams <= 0) {
            throw new IllegalArgumentException(
                    "weightInGrams deve ser maior que zero"
            );
        }
    }
}
```

O primeiro `case` de `shippingLabel` entrega uma expressão simples. O segundo precisa calcular `extraKilograms`, decidir o singular ou plural e montar a mensagem. Por isso ele usa `{ ... yield ...; }`.

Se esse bloco terminasse sem `yield`, `throw` ou outro desvio de fluxo que impedisse sua conclusão normal, o código não compilaria: uma expressão `switch` precisa produzir um valor em todos os caminhos possíveis.

## `yield` não é `return`

Os dois comandos carregam valores, mas têm destinos diferentes:

- `return valor;` encerra o método atual e entrega `valor` ao chamador do método.
- `yield valor;` encerra apenas o ramo atual e entrega `valor` à expressão `switch` envolvente.

Observe os dois níveis no exemplo abaixo:

```java
public final class YieldAndReturnExample {

    public static void main(String[] args) {
        System.out.println(describeScore(95));
        System.out.println(describeScore(72));
    }

    static String describeScore(int score) {
        if (score < 0 || score > 100) {
            return "Pontuação inválida";
        }

        return switch (score / 10) {
            case 10, 9 -> "Excelente";
            case 8, 7 -> {
                String range = score >= 80 ? "alto" : "médio";
                yield "Bom desempenho: nível " + range;
            }
            default -> "Precisa de reforço";
        };
    }
}
```

Para `95`, o método chega ao `switch`, recebe `"Excelente"` como valor e então o `return` externo devolve esse valor ao chamador. Para `72`, o `yield` primeiro produz `"Bom desempenho: nível médio"` para o `switch`; só depois o `return` externo devolve o resultado do `switch`.

Já uma pontuação como `-1` executa o primeiro `return` e sai do método antes de avaliar o `switch`. Portanto, `return` pode aparecer dentro de uma expressão `switch` se ele sair do método envolvente, mas ele não substitui `yield` quando a intenção é continuar a expressão e usá-la como valor.

## A sintaxe com `:` também usa `yield`

As regras com seta são as mais legíveis para novo código, mas a sintaxe tradicional com `:` ainda existe. Dentro de uma *switch expression*, ela não usa `break valor`; essa forma apareceu em versões de *preview*, mas a forma permanente usa `yield`.

```java
public final class ColonStyleSwitchExpression {

    public static void main(String[] args) {
        System.out.println(dayType("SATURDAY"));
        System.out.println(dayType("WEDNESDAY"));
    }

    static String dayType(String day) {
        return switch (day) {
            case "SATURDAY":
            case "SUNDAY":
                yield "Fim de semana";
            case "MONDAY":
            case "TUESDAY":
            case "WEDNESDAY":
            case "THURSDAY":
            case "FRIDAY":
                yield "Dia útil";
            default:
                throw new IllegalArgumentException("Dia inválido: " + day);
        };
    }
}
```

Esse estilo ainda permite *fall-through* entre rótulos: `SATURDAY` cai em `SUNDAY` porque não há instrução entre eles. Mas, depois de `yield`, a expressão recebe seu valor e termina. Para código novo, prefira `->` quando não houver motivo para a sintaxe com `:`; a intenção fica mais explícita e elimina quedas acidentais entre casos.

## Onde `yield` não pode aparecer

`yield` precisa ter uma *switch expression* envolvente como alvo. Ele não funciona em um `switch statement`, fora de `switch`, nem dentro de uma lambda que esteja aninhada no bloco — a lambda cria uma fronteira de controle.

O programa abaixo é propositalmente inválido. Ele mostra por que mover um `yield` para dentro de uma lambda não funciona:

```java
public final class InvalidYieldInsideLambda {

    static String describe(String role) {
        return switch (role) {
            default -> {
                Runnable action = () -> {
                    yield "Nunca chega ao switch externo";
                };

                action.run();
                yield "Descrição concluída";
            }
        };
    }
}
```

O `yield` dentro da lambda não alcança o `switch` externo; para a linguagem, não há um alvo válido naquele escopo. A JLS proíbe esses “saltos não locais”. O segundo `yield`, fora da lambda, seria válido.

## O que acontece por baixo do capô

`yield` é uma instrução de controle de fluxo da linguagem, não um método e não uma exceção. Primeiro, a expressão após `yield` é avaliada. Se ela terminar normalmente, seu valor é transferido para a expressão `switch` mais interna; se ela lançar uma exceção, a própria exceção interrompe o fluxo.

Por isso a especificação descreve `yield` como conclusão abrupta do bloco atual: nenhuma instrução após ele, naquele mesmo caminho, será executada. Essa é a mesma ideia operacional de `return`, `break` e `throw`, porém com um alvo específico: o valor do `switch`.

## Regras práticas para não errar em prova ou no código

- Atribuição como `String result = switch (...) { ... };` indica uma *switch expression*; cada caminho precisa produzir um valor ou lançar uma exceção.
- `case X -> "valor";` já produz o valor. Não acrescente `yield`.
- `case X -> { ... yield "valor"; }` usa `yield` porque há um bloco com mais de uma instrução.
- `yield` produz o valor do `switch`, não o retorno do método.
- `default -> throw new IllegalArgumentException(...)` é válido: lançar uma exceção também impede que o ramo termine sem valor.
- Não use `yield` como se fosse um `break`; em código moderno com regras `->`, não há *fall-through* a interromper.

## Referências oficiais

- [Java Language Specification — `yield`](https://docs.oracle.com/javase/specs/jls/se25/html/jls-14.html#jls-14.21)
- [Java Language Specification — switch expressions](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.28)
- [Oracle Java Language Updates — switch expressions e statements](https://docs.oracle.com/en/java/javase/25/language/java-se-language-updates.pdf)
- [JEP 361 — Switch Expressions](https://openjdk.org/jeps/361)

Uma forma curta de lembrar: `return` sai do método; `yield` sai do ramo e alimenta o `switch`. Quando você enxerga `switch` como uma expressão que precisa terminar com um valor, a palavra-chave deixa de parecer especial e passa a ser apenas a ponte entre um bloco de lógica e o resultado que ele calculou.
