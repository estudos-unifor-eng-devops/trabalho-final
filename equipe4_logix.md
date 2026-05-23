# Caso 04 --- LogiX Transport

## O Sistema que Cresceu Demais


## Perfil da Empresa

### Receita e Budget

- Receita anual estimada: R$ 300 milhões
- Budget anual de tecnologia: R$ 35 milhões
- Expansão nacional acelerada

### Time de Tecnologia

Total: 60 pessoas

- 30 Desenvolvedores
- 5 QA
- 4 DevOps
- 3 Security
- 8 Produto e Operação
- 10 Lideranças e arquitetura

### Processo Atual

- múltiplos squads
- deploy contínuo
- autonomia elevada
- pouca governança central

### Papéis Internos

- Push direto ainda ocorre
- revisões inconsistentes
- pressão operacional alta
- foco excessivo em velocidade


## Contexto

A LogiX gerencia entregas e logística nacional.

Possui:

-   rastreamento em tempo real
-   APIs de parceiros
-   mobile para entregadores
-   deploys frequentes

O crescimento gerou caos operacional.

------------------------------------------------------------------------

## Incidente 1 --- API Quebrada

Hotfix feito direto na main.

Depois:

-   parceiros receberam erro 500
-   integrações falharam
-   contratos quebraram

Problemas:

-   sem review
-   sem branch protection
-   sem testes de contrato

------------------------------------------------------------------------

## Incidente 2 --- Coverage Fake

O time comemorava:

> "95% coverage"

Mas produção continuava quebrando.

Exemplo encontrado:

``` javascript
it('deve funcionar', () => {
  expect(true).toBe(true)
})
```

Discussão:

Coverage mede qualidade?

------------------------------------------------------------------------

## Incidente 3 --- Pipeline Lento

Pipeline:

-   1 hora de duração
-   baixa confiança
-   merges acumulados

Resultado:

-   desenvolvedores evitam usar CI

------------------------------------------------------------------------

## Situação Atual

  Métrica                         Atual
  ---------------- --------------------
  Tempo pipeline                 61 min
  Push direto                       Sim
  Contract tests                    Não
  Coverage           95% (questionável)

------------------------------------------------------------------------

# Missão da Equipe

A diretoria quer escalar sem perder estabilidade.

------------------------------------------------------------------------

# Papéis

## 1. Incident Analyst

Investigar impactos.

## 2. QA Engineer

Definir qualidade real.

## 3. DevOps Engineer

Redesenhar CI.

## 4. Security Engineer

Governança e proteção.

## 5. Tech Lead

Defender solução final.

------------------------------------------------------------------------

# Entregável

Pitch contendo:

-   problemas
-   decisões
-   arquitetura futura
-   justificativas
-   prioridades
