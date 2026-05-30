# AWS ECS/ECR Container Web Service Project

> AWS ECS(Fargate)를 핵심 오케스트레이션 도구로 활용한 컨테이너 기반 Nginx 웹 서비스 인프라 구축 — Docker · ECR · ECS Fargate · ALB · Route 53


## 개요

| 항목 | 내용 |
|------|------|
| **기간** | 2026.05 |
| **유형** | 팀 프로젝트 (2인) |
| **역할** | 인프라 설계 및 구축, 문서 작성 |
| **리전** | 서울 (ap-northeast-2) |
| **목적** | 컨테이너화된 Nginx 웹 서버를 ECS Fargate로 안정적으로 배포·관리하는 서버리스 인프라 구축 |


## 핵심 기술

| 기술 | 역할 |
|------|------|
| **Docker** | Nginx 웹 서버와 설정 파일을 하나의 독립된 컨테이너 이미지로 패키징 |
| **ECR** | 빌드 완료된 Nginx 이미지를 안전하게 보관 및 버전 관리 |
| **ECS (Fargate)** | ECR 이미지를 불러와 서버리스 기반으로 Nginx 태스크 실행 |


## 생성 리소스 목록

| 리소스 | 이름 | 비고 |
|--------|------|------|
| VPC | ECS-PRD-VPC | 10.250.0.0/16 |
| Subnet | ECS-PRD-NGINX-PUB-2A / 2C | 10.250.1.0/24 · 10.250.11.0/24 |
| Routing Table | ECS-PRD-RT-PUB | Public 서브넷 연결 |
| Internet Gateway | ECS-PRD-IGW | VPC 연결 |
| EC2 | ECS-Managed-server | 10.250.1.240 (이미지 빌드/푸시용) |
| Security Group | ECS-PRD-VPC-NGINX-PUB-SG-2A, ECS-NGINX-ALB-SG, ECS-CONTAINER-SG | - |
| Target Group | ECS-NGINX-ALB-TARGET | HTTP:80 |
| Load Balancer | ECS-NGINX-ALB | - |
| Route 53 | history-cloud.store | ALB 연결 |
| ECS Cluster | ECS-PRD-Cluster | - |
| ECR | ecs-nginx | 프라이빗 리포지토리 |


## 목차

1. [네트워크 환경 구성](#1-네트워크-환경-구성)
2. [EC2 + Docker 환경 구성](#2-ec2--docker-환경-구성)
3. [ECR 이미지 푸시](#3-ecr-이미지-푸시)
4. [ALB 구축](#4-alb-구축)
5. [ECS Cluster & Task](#5-ecs-cluster--task)
6. [ECS Service & 검증](#6-ecs-service--검증)


---

## 1. 네트워크 환경 구성

ECS 운영에 필요한 네트워크 환경(VPC, 서브넷, 라우팅 테이블, IGW) 구성

```
VPC: ECS-PRD-VPC | 10.250.0.0/16

서브넷:
  ECS-PRD-NGINX-PUB-2A  (10.250.1.0/24)
  ECS-PRD-NGINX-PUB-2C  (10.250.11.0/24)

Internet Gateway: ECS-PRD-IGW → VPC 연결
Routing Table: ECS-PRD-RT-PUB (0.0.0.0/0 → IGW), 2A/2C 서브넷 연결
```

### Route 53

```
1. history-cloud.store 호스팅 영역 생성
2. 가비아(도메인 등록기관)에 AWS 네임서버 설정
```


---

## 2. EC2 + Docker 환경 구성

이미지 빌드/푸시 작업용 EC2(ECS-Managed-server)에 Docker 환경 구성

### 보안 그룹

```
SG: ECS-PRD-VPC-NGINX-PUB-SG-2A
인바운드 규칙: HTTP(80), SSH(22) 허용
```

### EC2 인스턴스

```
이름: ECS-Managed-server
AMI: Ubuntu 24.04
기본 IP: 10.250.1.240
키 페어: history
```

### AWS CLI 설치 및 자격증명 구성

```bash
# 1. unzip 및 AWS CLI 설치
sudo apt update
sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version

# 2. 액세스 키 적용 (IAM 보안 자격 증명에서 발급한 키 사용)
aws configure
aws configure list
```

### Docker 설치 및 이미지 빌드

```bash
# install-docker.sh로 Docker 설치 후 root 전환
sudo mv ./dockerfile-folder /root/
./install-docker.sh
su -
cd dockerfile-folder/

# 이미지 빌드 및 컨테이너 실행
docker build -t ecs-nginx .
docker images
docker run -d --name nginx-container -p 80:80 ecs-nginx:latest

# 동작 확인
docker ps
curl http://3.39.227.112
```

### Dockerfile

```dockerfile
FROM nginx:1.14
LABEL maintainer="NGINX ECS container <ychkim@lotte.net>"

COPY ./index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```


---

## 3. ECR 이미지 푸시

### ECR 리포지토리 생성 및 이미지 푸시

```bash
# 프라이빗 리포지토리 생성: ecs-nginx
# [푸시 명령 보기]에서 안내되는 명령어 순서대로 실행

# 1. ECR 로그인
aws ecr get-login-password --region ap-northeast-2 \
  | docker login --username AWS --password-stdin \
    459499397931.dkr.ecr.ap-northeast-2.amazonaws.com

# 2. 이미지 태그
docker tag ecs-nginx:latest \
  459499397931.dkr.ecr.ap-northeast-2.amazonaws.com/ecs-nginx:latest

# 3. 이미지 푸시
docker push 459499397931.dkr.ecr.ap-northeast-2.amazonaws.com/ecs-nginx:latest
```

### 이미지 버전 분리 (v1 / v2)

배경색을 변경한 index.html로 버전을 나누어 빌드 후 ECR에 푸시

```bash
# v1 (파란 배경)
docker build -t ecs-nginx:v1 .
docker push 459499397931.dkr.ecr.ap-northeast-2.amazonaws.com/ecs-nginx:v1

# index.html 배경색 수정 (blue → red) 후 v2 빌드
docker build -t ecs-nginx:v2 .
docker push 459499397931.dkr.ecr.ap-northeast-2.amazonaws.com/ecs-nginx:v2
```

> 💡 v1/v2를 분리하여 동일 서비스의 서로 다른 버전이 ALB를 통해 번갈아 동작하는 것을 검증


---

## 4. ALB 구축

### 보안 그룹 / 타겟 그룹 (ALB 생성 전 선행)

```
보안 그룹: ECS-NGINX-ALB-SG
  인바운드 규칙: 모든 TCP

타겟 그룹: ECS-NGINX-ALB-TARGET
  대상 유형: IP 주소
  프로토콜: HTTP:80
  등록 IP: 10.250.1.x, 10.250.11.x
```

### 로드 밸런서

```
ALB: ECS-NGINX-ALB
VPC: ECS-PRD-VPC
서브넷: 2A, 2C
보안 그룹: ECS-NGINX-ALB-SG
리스너: HTTP:80 → 대상 그룹으로 전달
```

### Route 53 연결

```
레코드: @ (루트), www
유형: A - IPv4 (별칭)
트래픽 라우팅 대상: ECS-NGINX-ALB
```


---

## 5. ECS Cluster & Task

### ECS Cluster

```
클러스터 이름: ECS-PRD-Cluster
```

### ECS 컨테이너용 보안 그룹

```
Security Group: ECS-CONTAINER-SG
인바운드 규칙: HTTP(80)
```

### Task 정의 (v1)

```
태스크 정의 패밀리: ecs-nginx-task
태스크 크기: 0.5 vCPU, 1GB Memory
태스크 실행 역할: ecsTaskExecutionRole
컨테이너 이름: nginx
이미지: ECR에서 ecs-nginx:v1
포트 매핑: 컨테이너 80 / TCP / nginx-80-port / HTTP
```

### Task 실행 (v1)

```
태스크 수: 2
시작 유형: Fargate
플랫폼 버전: LATEST
네트워킹: ECS-PRD-VPC, 서브넷 2A/2C, 보안그룹 ECS-CONTAINER-SG
```

```
검증: 외부 링크 주소(43.201.104.104:80) 접속 → 빨간 배경 "Amazon ECS Connected Success" 확인
```

### Task 정의 (v2)

```
태스크 정의 패밀리: ecs-nginx-container
태스크 크기: 0.5 vCPU, 1GB Memory
컨테이너 이름: nginx-ecs
이미지: ECR에서 ecs-nginx:v2
```

```
검증: 외부 링크 주소(3.36.71.201:80) 접속 → 파란 배경 "Amazon ECS Connected Success" 확인
```


---

## 6. ECS Service & 검증

ECS Service를 생성해 ALB에 연결, 도메인을 통한 실제 트래픽 분산 확인

### Service 생성 (v1)

```
태스크: ecs-nginx-task
서비스: ecs-nginx-task-service-alb
스케줄링 전략: 복제본(Replica), 원하는 태스크 2
로드 밸런싱: ECS-NGINX-ALB 연결
리스너: HTTP:80 (기존 리스너 사용)
대상 그룹: ECS-NGINX-ALB-TARGET (기존 사용)
```

### Service 생성 (v2)

```
태스크: ecs-nginx-container
서비스: ecs-nginx-container-service-alb
로드 밸런싱: ECS-NGINX-ALB 연결
리스너 및 대상 그룹: 기존 자원 사용
```

### 최종 검증

```
도메인 접속: history-cloud.store
→ ALB가 v1(빨간 배경) / v2(파란 배경) 태스크로 트래픽을 번갈아 분산
→ 새로고침 시 두 버전이 교대로 표시되는 것을 확인
```


---

## 검증 결과

- Docker 이미지 빌드 → ECR 푸시 → ECS Fargate 배포 전 과정 동작 확인
- ECS Service 2개(v1/v2)를 ALB에 연결하여 트래픽 분산 검증
- Route 53 도메인(history-cloud.store)을 통한 서비스 접속 확인


---

## EC2 vs ECS(Fargate) 비교

| 항목 | EC2 직접 운영 | ECS Fargate |
|------|-------------|-------------|
| 서버 관리 | 직접 관리 필요 | 서버리스 (관리 불필요) |
| 배포 속도 | 상대적으로 느림 | Task 즉시 실행으로 빠름 |
| 리소스 설정 | 인스턴스 단위 | CPU/메모리 세밀하게 설정 가능 |
| 운영 부담 | 높음 | 낮음 (1차 배포 이후 선형적) |


---

## 자료

[ECS Project HISTORY.pdf](./ECSProject.pdf)
