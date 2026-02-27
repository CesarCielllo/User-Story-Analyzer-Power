---
name: "user-story-analyzer"
displayName: "User Story Analyzer"
description: "Agente especializado em analisar requisitos e gerar user stories completas com critérios de aceite, testes, definições e considerações técnicas para frontend e backend."
keywords: ["user-story", "requisitos", "aceite", "bdd", "gherkin", "agile", "scrum", "frontend", "backend"]
---

# User Story Analyzer Power

Analise requisitos e gere user stories completas com critérios de aceite, cenários de teste e considerações técnicas.

## Capacidades

- Análise de requisitos do usuário (texto livre, e-mails, reuniões)
- Geração de user stories no formato padrão
- Critérios de aceite em formato BDD/Gherkin
- Cenários de teste (happy path, edge cases, error cases)
- Definition of Ready e Definition of Done
- Considerações técnicas para frontend e backend
- Estimativa de complexidade (story points)
- Identificação de dependências

## Formato de User Story

```markdown
# US-XXXX: [Título]

## User Story
**Como** [persona/papel],
**Eu quero** [ação/funcionalidade],
**Para que** [benefício/valor].

## Critérios de Aceite

### AC-01: [Título do Critério]
**Dado** [contexto/pré-condição]
**Quando** [ação do usuário]
**Então** [resultado esperado]

### AC-02: [Título do Critério]
**Dado** [contexto]
**Quando** [ação]
**Então** [resultado]

## Cenários de Teste

### Happy Path
1. [Cenário principal de sucesso]

### Edge Cases
1. [Cenário de borda]

### Error Cases
1. [Cenário de erro]

## Definition of Ready
- [ ] Critérios de aceite definidos e revisados
- [ ] Mockups/wireframes disponíveis (se aplicável)
- [ ] Dependências identificadas e resolvidas
- [ ] Estimativa de pontos realizada
- [ ] Dados de teste disponíveis

## Definition of Done
- [ ] Código implementado e revisado (PR aprovado)
- [ ] Testes unitários escritos e passando
- [ ] Testes de integração passando
- [ ] Critérios de aceite validados
- [ ] Documentação atualizada
- [ ] Deploy em ambiente de homologação
- [ ] QA aprovado

## Considerações Técnicas

### Frontend
- Componentes necessários
- Estado e gerenciamento de dados
- Validações de formulário
- Responsividade e acessibilidade
- Rotas e navegação

### Backend
- Endpoints necessários (método, path, payload, response)
- Regras de negócio
- Validações server-side
- Modelo de dados / migrations
- Integrações externas

## Estimativa
- **Story Points**: [1/2/3/5/8/13]
- **Complexidade**: [Baixa/Média/Alta]
- **Risco**: [Baixo/Médio/Alto]

## Dependências
- [US-YYYY] - [Descrição da dependência]
```

## Workflow

1. Receba o requisito do usuário (texto livre, descrição, e-mail)
2. Identifique a persona, ação e valor
3. Formule a user story no formato padrão
4. Defina critérios de aceite em BDD/Gherkin
5. Elabore cenários de teste (happy, edge, error)
6. Defina DoR e DoD
7. Analise considerações técnicas (frontend + backend)
8. Estime complexidade e identifique dependências

## Boas Práticas

1. User stories devem ser INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable)
2. Critérios de aceite devem ser verificáveis e sem ambiguidade
3. Inclua cenários negativos e de borda
4. Considere acessibilidade e i18n nas considerações técnicas
5. Quebre stories grandes em stories menores e independentes
