<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Luiz Henrique. DevOps, SRE e Cloud. Desenvolvedor Python que entrega, monitora e opera o que constrói." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/luizhenriquepy">LinkedIn</a>
  &nbsp;|&nbsp;
  <a href="mailto:luizhenrique.py@gmail.com">luizhenrique.py@gmail.com</a>
  &nbsp;|&nbsp;
  São José dos Campos, SP
</p>

<p align="center">
  <a href="https://github.com/luizaopy/sentinela-api/actions/workflows/deploy.yml"><img src="https://github.com/luizaopy/sentinela-api/actions/workflows/deploy.yml/badge.svg?branch=main" alt="Status do deploy da sentinela-api" /></a>
  <a href="https://github.com/luizaopy/infra-aws/actions/workflows/terraform.yml"><img src="https://github.com/luizaopy/infra-aws/actions/workflows/terraform.yml/badge.svg?branch=main" alt="Status do Terraform do infra-aws" /></a>
</p>

## Sobre

Desenvolvedor Python com experiência em APIs e integrações entre ERP e e-commerce, em transição para **DevOps, SRE e Cloud**. Já fiz deploy de aplicações em produção com Docker e GitHub Actions em servidor Linux.

Hoje aplico essas práticas no **Sentinela**, projeto próprio que vai do código à operação: infraestrutura como código, deploy com rollback, SLO, alertas e postmortem.

## Projeto principal: Sentinela

Backend de inteligência de mercado, em desenvolvimento. A API roda em uma VPS na Oracle Cloud e o processamento de dados é serverless na AWS.

```mermaid
flowchart LR
    subgraph entrega [Entrega]
        PR[Pull request] --> CI[Lint, testes e build]
        CI --> GHCR[Imagem no GHCR]
    end
    subgraph oci [Oracle Cloud]
        NGINX[nginx] --> API[FastAPI em Docker]
    end
    subgraph aws [AWS via Terraform]
        SQS[SQS] --> LAMBDA[Lambda]
        LAMBDA --> S3[S3]
        LAMBDA --> DDB[DynamoDB]
    end
    GHCR -->|deploy por SSH| API
    API -->|consulta| DDB
    API -->|OTLP| GRAFANA[Grafana Cloud]
    GRAFANA -->|alertas| AVISOS[Discord e e-mail]
```

| Prática | Como está implementada | Onde ver |
| :-- | :-- | :-- |
| Deploy com rollback | A versão nova sobe ao lado da atual e só recebe tráfego depois de responder ao health check | [remote-deploy.sh](https://github.com/luizaopy/sentinela-api/blob/main/deploy/remote-deploy.sh) |
| Infraestrutura como código | Módulos Terraform, estado remoto com lock, `plan` no pull request e `apply` na `main` | [infra-aws](https://github.com/luizaopy/infra-aws) |
| Pipeline sem chave fixa da AWS | O GitHub Actions assume uma role por OIDC | [github_oidc.tf](https://github.com/luizaopy/infra-aws/blob/main/envs/dev/github_oidc.tf) |
| SLO e orçamento de erro | Meta de 99,5% em 14 dias, medida por sonda externa em três regiões | [slo.tf](https://github.com/luizaopy/infra-aws/blob/main/envs/dev/slo.tf) |
| Observabilidade | Traces e métricas com OpenTelemetry; painel e alertas versionados em Terraform | [telemetry.py](https://github.com/luizaopy/sentinela-api/blob/main/app/telemetry.py) |
| Resposta a incidentes | Teste de queda planejado, com linha do tempo, análise e ações | [Postmortem](https://github.com/luizaopy/sentinela-api/blob/main/docs/postmortems/2026-12-23-teste-de-queda-da-api.md) |

**O que o teste de queda mostrou:** o alerta chegou em 5 min 38 s. A investigação revelou que a API não voltaria sozinha se o servidor reiniciasse. Depois da correção, ela voltou 26 segundos após a máquina ligar.

## Tecnologias

| Área | Ferramentas |
| :-- | :-- |
| Cloud | AWS (Lambda, SQS, S3, DynamoDB, IAM, CloudWatch, SNS), Oracle Cloud |
| Infraestrutura | Terraform, Docker, Linux, nginx, systemd |
| CI/CD | GitHub Actions, GHCR, OIDC |
| Observabilidade | OpenTelemetry, Grafana Cloud, PromQL, monitoramento sintético |
| Backend | Python, FastAPI, Flask, SQLAlchemy, PostgreSQL, pytest |

## Outro projeto

**[abandono-de-carrinho](https://github.com/luizaopy/abandono-de-carrinho)**: API REST em Flask que detecta carrinhos abandonados e envia e-mails de recuperação, com regra de negócio separada por camadas, tarefas agendadas e testes.

## Em andamento

- Certificação AWS Certified Cloud Practitioner
- Análise e Desenvolvimento de Sistemas na FIAP, com conclusão prevista para 2028
- Próximos passos do Sentinela: HTTPS com domínio próprio, runbook e fundamentos de Kubernetes
