# Caso 01 --- ShopWave Marketplace

## Crise no Checkout


## Perfil da Empresa

### Receita e Budget

- Receita anual estimada: R$ 120 milhões
- Budget anual de tecnologia: R$ 14 milhões
- Pressão por crescimento e redução de custos

### Time de Tecnologia

Total: 38 pessoas

- 18 Desenvolvedores
- 4 QA Engineers
- 3 DevOps/SRE
- 2 Security Analysts
- 5 Product Managers
- 2 Designers
- 4 Tech Leads/Managers

### Processo Atual

- Scrum adaptado
- deploy diário
- backlog priorizado por produto
- pouca padronização entre squads
- incidentes tratados de forma reativa

### Papéis Internos

- Devs fazem testes quando possível
- QA concentrado no final da sprint
- DevOps atua mais apagando incêndio do que automatizando


## Contexto

A ShopWave é um marketplace em crescimento com:

-   2 milhões de usuários
-   deploys diários
-   app mobile e plataforma web
-   múltiplos times atuando simultaneamente

O CTO convocou uma força-tarefa.

Nos últimos 30 dias a empresa acumulou incidentes sérios.

------------------------------------------------------------------------

## Incidente 1 --- Checkout Instável

Após um deploy:

-   pagamentos começaram a falhar
-   usuários recebiam erro 500
-   carrinhos eram abandonados

Impacto:

-   queda de 18% nas vendas
-   reclamaações de clientes
-   pressão da diretoria

Descobertas:

-   push direto na main
-   ausência de testes cobrindo o fluxo
-   rollback confuso

------------------------------------------------------------------------

## Incidente 2 --- Pipeline Ignorado

O CI falhava havia dias.

Frases comuns:

> "Depois ajeita"

> "Só warning"

> "Na minha máquina funciona"

Resultado:

-   testes perderam credibilidade
-   merges continuaram acontecendo

------------------------------------------------------------------------

## Situação Atual

  | Métrica             |   Atual |
  | ------------------- | -------- |
  | Coverage            |     28% |
  | Tempo de pipeline  |   42 min |
  |  Deploys/dia       |        10 |
  | Bugs pós-release   |     Alto |

------------------------------------------------------------------------

# Missão da Equipe

A equipe foi contratada como consultoria.

Construam um plano para recuperar a confiança do sistema.

------------------------------------------------------------------------

# Papéis

## 1. Incident Analyst

Diagnosticar causas e impactos.

## 2. QA Engineer

Definir estratégia de testes.

## 3. DevOps Engineer

Propor novo pipeline.

## 4. Security Engineer

Avaliar riscos e proteções.

## 5. Tech Lead

Consolidar e defender a proposta.

------------------------------------------------------------------------

# Entregável

Apresentação de até 15 minutos contendo:

1.  Diagnóstico
2.  Solução proposta
3.  Fluxo futuro
4.  Prioridades
5.  Defesa técnica
