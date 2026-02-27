# Referência Gherkin / BDD

## Sintaxe Básica

```gherkin
Feature: [Nome da funcionalidade]
  Como [persona]
  Eu quero [ação]
  Para que [benefício]

  Scenario: [Nome do cenário]
    Given [pré-condição]
    When [ação]
    Then [resultado esperado]

  Scenario: [Outro cenário]
    Given [pré-condição]
    And [outra pré-condição]
    When [ação]
    Then [resultado]
    And [outro resultado]
    But [exceção]
```

## Palavras-chave

| Inglês | Português | Uso |
|--------|-----------|-----|
| Given | Dado | Pré-condição, contexto |
| When | Quando | Ação do usuário |
| Then | Então | Resultado esperado |
| And | E | Adicionar condição/resultado |
| But | Mas | Exceção ao resultado |

## Scenario Outline (Dados Parametrizados)

```gherkin
Scenario Outline: Validação de login
  Given o usuário está na página de login
  When insere "<email>" e "<senha>"
  Then deve ver "<resultado>"

  Examples:
    | email           | senha   | resultado        |
    | user@test.com   | 123456  | Dashboard        |
    | invalid         | 123456  | Erro de email    |
    | user@test.com   |         | Senha obrigatória|
```

## Boas Práticas

1. Um cenário = um comportamento
2. Cenários independentes entre si
3. Use linguagem do domínio do negócio
4. Evite detalhes de implementação
5. Cubra happy path, edge cases e error cases
6. Mantenha cenários curtos (max 5-7 steps)
