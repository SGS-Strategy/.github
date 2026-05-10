# 🛡️ SGS

Private Cloud 검증 기반 AWS EKS/KServe 하이브리드 AI 서빙 플랫폼

<p align="center">
  <img src="./banner.png" alt="SGS" width="100%" />
</p>

---

## 프로젝트 소개

**SGS**는 하이브리드 클라우드 기반 AI 서빙 인프라 프로젝트입니다.

이 프로젝트는 AI 모델 학습 과정을 포함하되, 핵심 목표는 **학습된 모델을 실제 서비스 환경에 안정적으로 배포하고 운영하는 서빙 인프라**에 둡니다. Private Cloud에서 모델을 준비하고 이미지로 패키징한 뒤, 보안 스캔과 GPU 실행 검증을 통과한 이미지만 Public Cloud의 AWS EKS/KServe 환경으로 전달하는 구조를 설계합니다.

---

## 프로젝트 목표

AI 모델을 서비스에 배포할 때는 단순히 컨테이너 이미지를 만드는 것만으로는 충분하지 않습니다. 이미지 빌드, 보안 스캔, GPU 실행 검증, 배포 자동화, 장애 대응, 확장성 검증까지 이어지는 운영 흐름이 필요합니다.

SGS는 아래 흐름을 하나의 인프라 시나리오로 구성합니다.

```text
Private Cloud 검증
→ Container Image Build
→ Security Scan
→ GPU Runtime Validation
→ AWS ECR Push
→ GitOps Update
→ AWS EKS / KServe Serving
→ Observability & Reliability Validation
```

---

## 주요 구성

| 영역 | 설명 |
| --- | --- |
| Private Cloud | OpenStack 기반 VM, Network, Storage, GPU Worker 구성 |
| Private Kubernetes | GitLab Runner, Build Job, GPU 검증 Job 실행 환경 |
| Model Packaging | FastAPI 기반 모델 서빙 코드와 Dockerfile 패키징 |
| Hybrid Delivery | GitLab CI/CD로 이미지 빌드, Trivy Scan, ECR Push, GitOps Update 수행 |
| Public Serving | AWS EKS와 KServe 기반 모델 서빙 환경 구성 |
| Async Scaling | Kafka와 KEDA 기반 비동기 요청 처리 및 오토스케일링 |
| Reliability | Prometheus, Loki, Grafana, Alert, Chaos Test 기반 운영 검증 |

---

## 동작 시나리오

```text
1. 모델 서빙 코드가 GitLab에 Push됩니다.
2. Private Kubernetes 내부 GitLab Runner가 Pipeline을 실행합니다.
3. 모델 코드를 컨테이너 이미지로 빌드합니다.
4. Trivy로 이미지 취약점을 스캔합니다.
5. GPU Worker에서 모델 실행 가능 여부를 검증합니다.
6. 검증된 이미지를 AWS ECR에 Push합니다.
7. GitHub GitOps Repository의 image tag를 갱신합니다.
8. ArgoCD가 변경을 감지해 AWS EKS/KServe에 배포합니다.
9. 운영 단계에서 관측성, 장애 대응, 확장성을 검증합니다.
```

---

## 기술 스택

<h3 align="center">🛠️  Tech Stack 🛠️ </h3>

<p align="center"><strong>✨ Infrastructure & Platform ✨</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack" />
  <img src="https://img.shields.io/badge/KVM%20%2F%20Libvirt-Virtualization-555555?style=flat-square&logo=linux&logoColor=white" alt="KVM / Libvirt" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/NVIDIA-GPU-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA GPU" />
  <img src="https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white" alt="MinIO" />
</p>

<p align="center"><strong>✨ Delivery & GitOps ✨</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Kaniko-Build-0F9D58?style=flat-square&logo=kaniko&logoColor=white" alt="Kaniko" />
  <img src="https://img.shields.io/badge/Trivy-Scan-1904DA?style=flat-square&logo=trivy&logoColor=white" alt="Trivy" />
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="ArgoCD" />
</p>

<p align="center"><strong>✨ Public Cloud & Serving ✨</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Public%20Cloud-232F3E?style=flat-square&logo=icloud&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/Amazon%20EKS-Kubernetes%20Service-FF9900?style=flat-square&logo=kubernetes&logoColor=white" alt="Amazon EKS" />
  <img src="https://img.shields.io/badge/Amazon%20ECR-Image%20Registry-FF9900?style=flat-square&logo=docker&logoColor=white" alt="Amazon ECR" />
  <img src="https://img.shields.io/badge/KServe-AI_Serving-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="KServe" />
</p>

<p align="center"><strong>✨ Observability & Scaling ✨</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/Loki-Logs-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Loki" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/KEDA-Event--Driven%20Autoscaling-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="KEDA" />
</p>

---

## 팀 역할

| 역할 | 담당 영역 |
| --- | --- |
| Private Cloud Infrastructure | OpenStack, Private Kubernetes, GPU Worker, Storage, Runner 실행 기반 |
| Model Packaging | FastAPI 추론 코드, Dockerfile, 모델 이미지 패키징 |
| Hybrid Delivery | GitLab CI/CD, Image Build, Trivy Scan, ECR Push, GitOps Update |
| Public Cloud Serving | AWS VPC, EKS, KServe, ALB, ArgoCD |
| Event-Driven Async Scaling | Kafka, Worker, KEDA, Retry, DLQ |
| Reliability Engineering | Prometheus, Loki, Grafana, Alert, SLO, Chaos Test |

---

## 팀원 구성

## 팀원 구성

## 팀원 구성

<table width="100%">
  <tr>
    <td align="center" width="33.33%">
      <a href="https://github.com/Ba-koD">
        <img src="https://github.com/Ba-koD.png" width="100px;" alt="문경호" />
        <br />
        <sub><b>문경호</b></sub>
      </a>
      <br />
      <sub>Private Cloud Infrastructure</sub>
    </td>
    <td align="center" width="33.33%">
      <a href="https://github.com/ahnyewon">
        <img src="https://github.com/ahnyewon.png" width="100px;" alt="안예원" />
        <br />
        <sub><b>안예원</b></sub>
      </a>
      <br />
      <sub>Model Packaging</sub>
    </td>
    <td align="center" width="33.33%">
      <a href="https://github.com/Seungmin-Jeong2001">
        <img src="https://github.com/Seungmin-Jeong2001.png" width="100px;" alt="정승민" />
        <br />
        <sub><b>정승민</b></sub>
      </a>
      <br />
      <sub>Hybrid Delivery</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.33%">
      <a href="https://github.com/to6044">
        <img src="https://github.com/to6044.png" width="100px;" alt="최호성" />
        <br />
        <sub><b>최호성</b></sub>
      </a>
      <br />
      <sub>Public Cloud Serving</sub>
    </td>
    <td align="center" width="33.33%">
      <a href="https://github.com/kimbirdwon">
        <img src="https://github.com/kimbirdwon.png" width="100px;" alt="김세원" />
        <br />
        <sub><b>김세원</b></sub>
      </a>
      <br />
      <sub>Event-Driven Async Scaling</sub>
    </td>
    <td align="center" width="33.33%">
      <a href="https://github.com/SooNa6214">
        <img src="https://github.com/SooNa6214.png" width="100px;" alt="신민석" />
        <br />
        <sub><b>신민석</b></sub>
      </a>
      <br />
      <sub>Reliability Engineering</sub>
    </td>
  </tr>
</table>

---

## 문서

자세한 Repository 구성, Git 운영 기준, 공개 범위는 [`docs`](https://github.com/SGS-Strategy/docs)에서 관리합니다.
