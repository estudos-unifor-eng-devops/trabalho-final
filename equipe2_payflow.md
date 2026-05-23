# Caso 02 --- PayFlow Digital

## O Vazamento e a Madrugada


## Perfil da Empresa

### Receita e Budget

- Receita anual estimada: R$ 240 milhões
- Budget anual de tecnologia: R$ 28 milhões
- Forte pressão regulatória e disponibilidade elevada

### Time de Tecnologia

Total: 52 pessoas

- 25 Desenvolvedores
- 6 QA Engineers
- 5 DevOps/SRE
- 4 Security Engineers
- 6 Produto/Negócio
- 6 Lideranças técnicas

### Processo Atual

- Kanban com releases frequentes
- incidentes tratados via war room
- deploy parcialmente automatizado
- governança inconsistente

### Papéis Internos

- Hotfixes comuns
- pouco code review
- forte dependência de pessoas-chave
- cultura de urgência constante


## Contexto

A PayFlow fornece pagamentos para e-commerces.

O negócio cresceu rápido.

Hoje possui:

-   5 squads
-   deploy contínuo
-   APIs públicas
-   integrações bancárias

A empresa enfrenta crise operacional.

------------------------------------------------------------------------

## Incidente 1 --- Secret Exposure

Um desenvolvedor executou:

``` bash
git add .
```

Foram commitados:

``` env
AWS_SECRET_ACCESS_KEY
DATABASE_PASSWORD
PAYMENT_TOKEN
```

Consequências:

-   auditoria interna
-   rotação emergencial de credenciais
-   deploy congelado

------------------------------------------------------------------------

## Incidente 2 --- Sexta-feira 18h

Deploy manual.

Resultado:

-   indisponibilidade do gateway
-   rollback lento
-   time virou madrugada

Problemas observados:

-   sem automação
-   sem gates
-   sem política de release

------------------------------------------------------------------------

## Situação Atual

  Métrica                 Atual
  ---------------- ------------
  Coverage                  34%
  Tempo pipeline         55 min
  Push direto         Permitido
  Security scan      Não existe

------------------------------------------------------------------------

# Missão da Equipe

A diretoria quer evitar novo vazamento e novos incidentes.

------------------------------------------------------------------------

# Papéis

## 1. Incident Analyst

Explicar causas e riscos.

## 2. QA Engineer

Propor testes críticos.

## 3. DevOps Engineer

Desenhar CI/CD confiável.

## 4. Security Engineer

Definir controles e proteção.

## 5. Tech Lead

Apresentar roadmap e viabilidade.

------------------------------------------------------------------------

# Entregável

Pitch executivo e técnico:

-   diagnóstico
-   medidas
-   pipeline futuro
-   políticas
-   justificativas
