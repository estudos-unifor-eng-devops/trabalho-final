# Caso 03 --- MedSync Health

## Software de Saúde em Crise


## Perfil da Empresa

### Receita e Budget

- Receita anual estimada: R$ 85 milhões
- Budget anual de tecnologia: R$ 9 milhões
- Crescimento acelerado por contratos hospitalares

### Time de Tecnologia

Total: 30 pessoas

- 14 Desenvolvedores
- 4 QA
- 2 DevOps
- 2 Segurança
- 3 Produto
- 5 Gestão e liderança

### Processo Atual

- Scrum tradicional
- sprints quinzenais
- homologação manual
- deploy semanal

### Papéis Internos

- QA centraliza qualidade
- Devs dependem muito do ambiente de homologação
- pouca observabilidade
- testes E2E instáveis


## Contexto

A MedSync desenvolve software para clínicas e hospitais.

Características:

-   dados críticos
-   deploy frequente
-   APIs integrando laboratórios

A confiança da plataforma caiu.

------------------------------------------------------------------------

## Incidente 1 --- Resultado Duplicado

Um deploy duplicou resultados laboratoriais.

Impactos:

-   atendimento atrasado
-   chamados críticos
-   perda de confiança

Causa provável:

-   alteração sem testes de regressão

------------------------------------------------------------------------

## Incidente 2 --- Dependência Vulnerável

Scanner externo encontrou:

-   pacote com CVE crítica

O time desconhecia.

Problemas:

-   sem audit
-   dependências desatualizadas
-   ausência de segurança automatizada

------------------------------------------------------------------------

## Incidente 3 --- E2E Instável

Testes E2E falham aleatoriamente.

Consequência:

-   pipeline ignorado
-   merges com receio

------------------------------------------------------------------------

## Situação Atual

  Métrica                   Atual
  ------------------ ------------
  Coverage                    41%
  Flaky tests                Alto
  Bugs pós-release     Médio/Alto
  Audit                   Ausente

------------------------------------------------------------------------

# Missão da Equipe

Criar uma estratégia para restaurar confiança e previsibilidade.

------------------------------------------------------------------------

# Papéis

## 1. Incident Analyst

Mapear problemas.

## 2. QA Engineer

Resolver flaky tests e estratégia.

## 3. DevOps Engineer

Melhorar fluxo de entrega.

## 4. Security Engineer

Propor segurança contínua.

## 5. Tech Lead

Defender decisões.

------------------------------------------------------------------------

# Entregável

Apresentação com:

1.  Diagnóstico
2.  Plano de ação
3.  Prioridades
4.  Roadmap
5.  Defesa técnica
