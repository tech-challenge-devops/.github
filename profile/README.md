# ToggleMaster · Tech Challenge DevOps

Plataforma de **feature flags** reescrita como ecossistema de microsserviços e
implantada no **Amazon EKS**. Projeto da Fase 2 do Tech Challenge (POSTECH DevOps):
conteinerizar os 5 serviços, provisionar a nuvem com Terraform e orquestrar tudo
no Kubernetes com escalabilidade automática.

## Arquitetura

```mermaid
flowchart LR
    client([Cliente]) --> lb[NLB + Nginx Ingress]

    subgraph eks[Amazon EKS]
        lb --> auth[auth-service<br/>Go]
        lb --> flag[flag-service<br/>Python]
        lb --> targeting[targeting-service<br/>Python]
        lb --> evaluation[evaluation-service<br/>Go]
        analytics[analytics-service<br/>Python]
    end

    flag -- valida chave --> auth
    targeting -- valida chave --> auth
    evaluation -- busca flag --> flag
    evaluation -- busca regra --> targeting

    auth --> rdsA[(RDS<br/>auth_db)]
    flag --> rdsF[(RDS<br/>flags_db)]
    targeting --> rdsT[(RDS<br/>targeting_db)]
    evaluation --> redis[(ElastiCache<br/>Redis)]
    evaluation -- evento --> sqs[[SQS]]
    sqs --> analytics
    analytics --> ddb[(DynamoDB)]
```

| Serviço | Linguagem | Papel | Dados |
| --- | --- | --- | --- |
| [auth-service](https://github.com/tech-challenge-devops/auth-service) | Go | Chaves de API e autenticação | PostgreSQL (RDS) |
| [flag-service](https://github.com/tech-challenge-devops/flag-service) | Python | CRUD das feature flags | PostgreSQL (RDS) |
| [targeting-service](https://github.com/tech-challenge-devops/targeting-service) | Python | Regras de segmentação | PostgreSQL (RDS) |
| [evaluation-service](https://github.com/tech-challenge-devops/evaluation-service) | Go | *Hot path*: decide `true`/`false` e publica o evento | Redis (ElastiCache) + SQS |
| [analytics-service](https://github.com/tech-challenge-devops/analytics-service) | Python | Consome os eventos da fila e grava as análises | SQS + DynamoDB |

Cada serviço tem `Dockerfile` multi-stage, manifestos Kubernetes em `k8s/`
(Kustomize) e um workflow que compila a imagem e publica no ECR.

## Infraestrutura (Terraform)

O [terraform-eks-infra](https://github.com/tech-challenge-devops/terraform-eks-infra)
é a configuração raiz, com os ambientes `dev`, `hml` e `prd`. Ele consome módulos
versionados, um por repositório:

| Módulo | O que cria |
| --- | --- |
| [terraform-eks-bootstrap](https://github.com/tech-challenge-devops/terraform-eks-bootstrap) | Backend remoto do Terraform (S3 + DynamoDB de lock) |
| [terraform-eks-vpc](https://github.com/tech-challenge-devops/terraform-eks-vpc) | VPC, subnets públicas e privadas, NAT |
| [terraform-eks-cluster](https://github.com/tech-challenge-devops/terraform-eks-cluster) | Cluster EKS, Managed Node Group, OIDC (IRSA) |
| [terraform-eks-karpenter](https://github.com/tech-challenge-devops/terraform-eks-karpenter) | Autoscaling de nós (opcional) |
| [terraform-eks-argocd](https://github.com/tech-challenge-devops/terraform-eks-argocd) | GitOps com Argo CD (opcional) |
| [terraform-eks-ecr](https://github.com/tech-challenge-devops/terraform-eks-ecr) | 5 repositórios de imagens |
| [terraform-eks-rds](https://github.com/tech-challenge-devops/terraform-eks-rds) | 3 instâncias PostgreSQL privadas |
| [terraform-eks-dynamodb](https://github.com/tech-challenge-devops/terraform-eks-dynamodb) | Tabela de eventos do analytics |
| [terraform-eks-sqs](https://github.com/tech-challenge-devops/terraform-eks-sqs) | Fila de eventos com dead-letter queue |
| [terraform-eks-iam](https://github.com/tech-challenge-devops/terraform-eks-iam) | Roles IRSA dos pods e do KEDA |

No cluster, o `terraform-eks-infra` instala também o **Metrics Server**, o
**Nginx Ingress Controller** e o **KEDA**.

## Escalabilidade

- **evaluation-service:** HPA por CPU (alvo de 70%), de 2 a 10 pods.
- **analytics-service:** HPA por CPU (funciona no AWS Academy) ou **KEDA** pela
  profundidade da fila SQS, de 0 a 10 pods (conta própria, com IRSA).

## Rodando localmente

Todo o ecossistema sobe com um único `docker compose up --build`: os 5 serviços,
2 PostgreSQL, Redis, DynamoDB Local e uma fila SQS local.

## Stack

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
