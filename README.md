<div align="center">

# C-WAVE Kubernetes GitOps

AWS EKS 위에서 예매·티켓 서비스를 운영하기 위한 Kubernetes 배포 구성 저장소입니다.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.31-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/eks/)
[![Argo CD](https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Helm](https://img.shields.io/badge/Package-Helm-0F1689?logo=helm&logoColor=white)](https://helm.sh/)
[![Karpenter](https://img.shields.io/badge/Autoscaling-Karpenter-FF9900)](https://karpenter.sh/)
[![GitHub last commit](https://img.shields.io/github/last-commit/xogh3198/cwave_k8s)](https://github.com/xogh3198/cwave_k8s/commits/main)

서비스별 Helm Chart와 환경별 values를 분리하고, Argo CD가 Git의 선언 상태를 EKS 클러스터에 반영하도록 구성했습니다.

</div>

---

## Architecture

```mermaid
flowchart LR
    DEV[Developer] -->|Commit / Pull Request| GIT[GitHub Repository]
    GIT --> APP[Argo CD Application]
    APP --> CHART[Helm Charts]
    APP --> VALUES[Environment Values]
    CHART --> EKS[AWS EKS]
    VALUES --> EKS

    EKS --> NGINX[NGINX Ingress]
    NGINX --> TICKET[ticket-svc]
    NGINX --> RESERVE[reserve-svc]
    NGINX --> LIVE[live-svc]

    TICKET --> AWS[Aurora / RDS · MSK · ElastiCache]
    RESERVE --> AWS
    LIVE --> DDB[DynamoDB]

    EKS --> SCALE[HPA · Karpenter]
    EKS --> OBS[Prometheus · Grafana · Datadog]
```

## What is included

| 영역 | 구성 |
| --- | --- |
| Cluster | eksctl 기반 EKS 1.31 클러스터 구성 |
| GitOps | Argo CD Application 및 AppProject |
| Packaging | ticket-svc, reserve-svc Helm Chart |
| Traffic | NGINX Ingress 및 AWS Load Balancer |
| Scaling | HPA, Managed Node Group, Karpenter NodePool |
| Observability | Prometheus, Grafana, Datadog, Kafka/PostgreSQL Exporter |
| AWS integration | RDS/Aurora PostgreSQL, MSK, ElastiCache, DynamoDB, Cognito |
| Environments | dev, prod, dr 환경별 values 분리 |

## Repository structure

```text
.
├── applications/           # 서비스와 환경별 Argo CD Application
│   ├── reserve-svc/
│   └── ticket-svc/
├── argocd/
│   ├── projects/           # dev, prod, dr AppProject
│   └── secrets/            # Argo CD 인증 관련 매니페스트
├── charts/                 # 서비스별 Helm Chart
│   ├── reserve-svc/
│   └── ticket-svc/
├── envs/                   # 환경별 이미지·리소스·외부 서비스 설정
│   ├── dev/
│   ├── prod/
│   └── dr/
├── karpenter/              # NodePool, EC2NodeClass, IAM 정책
├── monitering/datadog/     # Datadog Agent 설정
├── backend-svc/            # 초기 수동 배포 및 보조 매니페스트
├── cluster-dev.yml         # 개발 EKS 클러스터
├── cluster.yml             # 운영 EKS 클러스터
└── *.yaml                  # Ingress·Prometheus·Grafana 보조 구성
```

새로운 배포 변경은 applications, charts, envs 경로를 기준으로 관리합니다. backend-svc와 루트의 개별 매니페스트는 초기 구성 및 운영 참고용입니다.

## Environments

| 환경 | Values 경로 | 동기화 정책 | 용도 |
| --- | --- | --- | --- |
| dev | envs/dev | 자동 동기화, prune, self-heal | 기능 검증 및 통합 테스트 |
| prod | envs/prod | 수동 동기화 | 운영 배포 |
| dr | envs/dr | 수동 동기화 | 재해 복구 환경 |

dev는 Git 변경이 병합되면 Argo CD가 자동으로 반영합니다. prod와 dr은 변경 검토 후 관리자가 직접 동기화합니다.

## Services

### ticket-svc

- 티켓 및 사용자 API 제공
- PostgreSQL, MSK, Redis 연동
- 환경별 replica와 HPA 설정
- /api/tickets, /api/users 경로 제공

### reserve-svc

- 예매, 공연, 결제, 대기열 API 제공
- PostgreSQL, MSK, Cognito 연동
- Prometheus metrics 수집 설정
- 운영 환경 startup probe와 HPA 설정

### live-svc

- 라이브 채널 관련 API 제공
- DynamoDB 연동
- 현재 backend-svc의 수동 매니페스트로 관리

## Deployment flow

```mermaid
sequenceDiagram
    participant D as Developer
    participant G as GitHub
    participant A as Argo CD
    participant K as EKS

    D->>G: 환경 values의 이미지 태그 변경
    D->>G: Pull Request 생성 및 검토
    G-->>A: main 변경 감지
    A->>A: Helm Chart와 환경 values 렌더링
    alt dev
        A->>K: 자동 동기화
    else prod / dr
        A-->>D: OutOfSync 상태 표시
        D->>A: 승인 후 수동 동기화
        A->>K: 배포 반영
    end
    K-->>A: 리소스 상태 및 Health 보고
```

일반적인 서비스 배포는 다음 순서로 진행합니다.

1. 애플리케이션 이미지를 ECR에 배포합니다.
2. envs/환경/서비스-values.yaml의 image.tag를 변경합니다.
3. Helm 렌더링과 Kubernetes 스키마를 검증합니다.
4. Pull Request를 검토하고 main에 병합합니다.
5. dev는 자동 반영을 확인하고, prod와 dr은 승인 후 동기화합니다.

## Prerequisites

- AWS CLI 2
- kubectl
- eksctl
- Helm 3
- Argo CD CLI 선택 사항
- EKS, ECR, IAM, VPC 리소스에 접근 가능한 AWS 자격 증명

## Getting started

### 1. 클러스터 연결

```bash
aws eks update-kubeconfig \
  --region ap-northeast-2 \
  --name cgv-dev

kubectl cluster-info
kubectl get nodes
```

클러스터를 새로 만들 때는 cluster-dev.yml 또는 cluster.yml의 VPC, Subnet, SSH Key, Cluster Name을 현재 AWS 환경에 맞게 먼저 확인해야 합니다.

### 2. Helm Chart 검증

```bash
helm lint ./charts/ticket-svc \
  -f ./envs/dev/ticket-svc-values.yaml

helm template ticket-svc-dev ./charts/ticket-svc \
  -f ./envs/dev/ticket-svc-values.yaml \
  --namespace ticket
```

reserve-svc도 동일한 방식으로 charts/reserve-svc와 해당 환경 values를 지정해 검증합니다.

### 3. Argo CD Application 등록

```bash
kubectl apply -f applications/ticket-svc/dev.yaml
kubectl apply -f applications/reserve-svc/dev.yaml

kubectl -n argocd get applications
```

### 4. 배포 상태 확인

```bash
kubectl -n ticket get deployment,pod,service,ingress
kubectl -n reserve get deployment,pod,service,ingress

kubectl -n ticket rollout status deployment/ticket-svc-dev
kubectl -n reserve rollout status deployment/reserve-svc-dev
```

## Operations

```bash
# Argo CD 애플리케이션 상태
argocd app list
argocd app get ticket-svc-dev

# 최근 배포 이력
kubectl -n ticket rollout history deployment/ticket-svc-dev

# 애플리케이션 로그
kubectl -n ticket logs deployment/ticket-svc-dev --tail=200

# HPA 확인
kubectl -n ticket get hpa
kubectl -n reserve get hpa

# Karpenter가 생성한 노드 확인
kubectl get nodes -L karpenter.sh/capacity-type,node.kubernetes.io/instance-type
```

## Rollback

GitOps 환경에서는 클러스터 리소스를 직접 수정하기보다 정상 동작했던 image.tag로 values를 되돌리는 방식을 사용합니다.

1. 정상 동작했던 이미지 태그를 확인합니다.
2. 해당 환경 values의 image.tag를 이전 값으로 변경합니다.
3. 변경사항을 검토하고 main에 병합합니다.
4. dev는 자동 복구를 확인하고 prod와 dr은 수동 동기화합니다.
5. Argo CD와 kubectl에서 Health 및 rollout 상태를 확인합니다.

## Before deployment

- Argo CD Application과 AppProject의 repoURL은 현재 cloudwave-CGV/k8s를 가리킵니다. 이 저장소를 독립적으로 사용할 경우 실제 운영 저장소 URL로 변경해야 합니다.
- Kubernetes Secret의 base64 값은 암호화가 아닙니다. 실제 비밀번호나 AWS Access Key를 Git에 저장하지 말고 External Secrets, Sealed Secrets 또는 AWS Secrets Manager를 사용하세요.
- ticket-svc-secret, reserve-svc-secret, aws-credentials-secret은 워크로드 동기화 전에 대상 namespace에 준비되어 있어야 합니다.
- 장기 AWS Access Key 대신 IRSA를 사용해 Pod 단위 최소 권한을 부여하는 방식을 권장합니다.
- latest 이미지 태그와 버전이 고정되지 않은 모니터링 이미지는 운영 반영 전에 불변 버전으로 고정해야 합니다.
- v2_2_1_full.yaml은 기존 Argo CD 설치 매니페스트입니다. 새 클러스터에는 현재 지원되는 Argo CD 버전을 확인한 후 적용하세요.
- prod와 dr 변경은 렌더링 결과, Secret 존재 여부, 외부 엔드포인트, 리소스 요청량을 확인한 뒤 동기화하세요.

## Monitoring

저장소에는 두 가지 관측 경로가 포함되어 있습니다.

- Prometheus와 Grafana: Kubernetes 및 애플리케이션 metrics 수집·시각화
- Datadog: 로그, 컨테이너, 오케스트레이션 상태 통합 관측

Datadog은 datadog-secret을 별도로 생성한 뒤 monitering/datadog/values.yaml을 사용해 설치합니다.

```bash
helm upgrade --install datadog-agent datadog/datadog \
  --namespace datadog \
  --create-namespace \
  -f monitering/datadog/values.yaml
```

## Contribution guide

1. 변경 목적에 맞는 환경 values 또는 Helm template만 수정합니다.
2. Secret과 개인 자격 증명이 포함되지 않았는지 확인합니다.
3. helm lint와 helm template로 모든 대상 환경을 검증합니다.
4. 변경 범위, 배포 환경, 롤백 방법을 Pull Request에 작성합니다.
5. dev 검증이 끝난 뒤 같은 변경을 prod 또는 dr에 승격합니다.

---

<div align="center">

Git을 배포 상태의 기준으로 유지하고, 모든 환경 변경을 검토 가능한 형태로 관리합니다.

</div>
