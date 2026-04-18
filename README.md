# AutoGuard-Intelligent-Fault-Analysis-and-Traffic-Isolation-via-LLM

> **캡스톤 디자인 2025** · 1인 개발 · 인프라 장애 대응 자동화

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)](https://grafana.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![AWS](https://img.shields.io/badge/AWS%20EKS-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/eks/)

---

## 📌 프로젝트 개요

기존 모니터링 도구(Prometheus, Grafana, CloudWatch)는 **"뭔가 이상하다"는 알람**만 보냅니다.

이 시스템은 거기서 한 발 더 나아가, **"왜 이상한지, 어떻게 대응해야 하는지"** 를 LLM이 자동으로 분석하고 자연어 리포트로 설명합니다. 분석 결과는 Slack으로 전송되고, 동시에 자동 격리 조치(Rate Limit, Circuit Breaker)까지 실행됩니다.

### 기존 도구와의 차이

| 구분 | 기존 모니터링 도구 | 이 시스템 |
|------|------------------|-----------|
| 알람 방식 | 수치 임계치 초과 시 알람 발송 | 지표를 해석해 원인과 조치를 언어로 설명 |
| 장애 해석 | 운영자가 대시보드 열고 직접 판단 | LLM이 자동 분류 및 자연어 리포트 생성 |
| 대응 방식 | 운영자가 수동으로 조치 | 분석 결과를 자동 격리 조치로 연결 |
| 알람 맥락 | "CPU 90%" 수치만 전달 | "왜 높은지 + 어떻게 대응할지"까지 전달 |

> Datadog, New Relic 같은 상용 도구도 아직 이 수준의 자연어 장애 원인 분석은 제공하지 않습니다.

---

## 🏗 시스템 구조

```
외부 트래픽
    │
    ▼
┌─────────────────────┐
│  Spring Cloud Gateway│  ← 모든 요청 인터셉트
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Sample API Server  │  ← Spring Boot + Micrometer
│  (장애 재현 대상)    │    지표 노출
└──────────┬──────────┘
           │ 지표 수집 (1초 단위)
           ▼
┌─────────────────────┐
│      Prometheus      │  ← 시계열 저장 및 쿼리
└──────────┬──────────┘
           │ 이상 감지 시 스냅샷 추출
           ▼
┌─────────────────────┐
│    Rule Engine       │  ← 임계치 초과 탐지
│  (이상 감지 트리거)  │
└──────────┬──────────┘
           │ 지표 데이터 전달
           ▼
┌─────────────────────┐
│     LLM API          │  ← Claude API / OpenAI API
│  (원인 분석 엔진)    │    장애 유형 분류 + 자연어 리포트 생성
└────────┬────────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐  ┌──────────────────┐
│ Slack │  │  자동 격리 실행   │
│ 리포트│  │  Redis Rate Limit │
│ 전송  │  │  Circuit Breaker  │
└───────┘  └──────────────────┘
```

---

## ⚙️ 기술 스택

| 역할 | 기술 | 선택 이유 |
|------|------|-----------|
| 실험 대상 서비스 | Spring Boot 3.3 + Micrometer | 장애 재현 가능한 샘플 API 서버, 내부 지표 노출 |
| 지표 수집·저장 | Prometheus | 1초 단위 시계열 수집, LLM 입력 데이터 추출 |
| 시각화 | Grafana | 대응 전·후 수치 비교 대시보드 |
| 부하·장애 재현 | Locust | 시나리오별 장애 반복 실험, 수치 측정 기반 |
| **핵심 차별점** | **Claude API / OpenAI API** | **지표 → 자연어 원인 분석 + 대응 제안 생성** |
| 요청 제어 | Spring Cloud Gateway + Redis | LLM 판단을 실제 트래픽 차단·제한으로 실행 |
| 복원력 패턴 | Resilience4j | Circuit Breaker, Fallback 자동 적용 |
| 알림 | Slack Webhook | 장애 리포트 자동 전송 |
| 로컬 실행 환경 | Docker Compose + Minikube | 재현 가능한 실험 환경, 반복 테스트 |
| 운영 배포 환경 | AWS EKS + ECR + ALB | 실제 클라우드 환경 검증 (4~5개월차) |

---

## 🔬 실험 시나리오

동일한 장애 상황을 **수동 대응 조건**과 **자동 대응 조건**으로 각각 10회 반복 실험하여 수치를 측정합니다.

### 재현하는 장애 유형 3가지

**시나리오 A. 특정 IP 어뷰징**
Locust로 특정 IP에서 /order API를 1초에 300회 반복 요청. 시스템이 감지 후 Redis 블랙리스트 등록 및 Rate Limit 자동 적용.

**시나리오 B. 특정 API 병목 (DB 커넥션 포화)**
/payment API에 집중 부하를 줘서 DB 커넥션 풀을 고갈시킴. 시스템이 감지 후 해당 API Circuit Breaker 자동 적용 및 Fallback 응답 반환.

**시나리오 C. 정상 트래픽 급증**
전체 API에 고르게 트래픽을 3배 증가. 어뷰징과 구분하여 Scale-out 권장 판단이 나오는지 검증.

### LLM이 생성하는 리포트 예시

```
🚨 [장애 감지 - 2025-03-15 14:32:11]

📊 현재 상태
- /order API p95 응답시간: 2,847ms (정상 기준 350ms 대비 8.1배)
- DB 커넥션 풀 사용률: 97% (포화 상태)
- 이상 감지 후 경과 시간: 12초

🔍 원인 분석
특정 IP 3개(203.x.x.1, 203.x.x.2, 203.x.x.3)에서
전체 요청의 68%가 발생하고 있습니다.
요청 간격이 0.003초로 일반 사용자 패턴과 다릅니다.
→ 어뷰징 트래픽으로 판단합니다.

✅ 자동 조치 완료
- 해당 IP 3개 Redis 블랙리스트 등록
- /order API Rate Limit 적용 (IP당 10req/min)
- 정상 사용자 요청 성공률 회복 중

💡 추가 권장 조치
DB 커넥션 풀 크기를 현재 20에서 30으로
임시 증가시키는 것을 권장합니다.
```

---

## 📊 측정 결과

> 실험 완료 후 실제 측정값으로 업데이트 예정

| 지표 | 수동 대응 (Before) | 자동 대응 (After) | 개선율 |
|------|:-----------------:|:-----------------:|:------:|
| 장애 인지까지 걸린 시간 | 4분 30초 | 12초 | **↓ 95%** |
| MTTR (조치 완료까지) | 8분 | 45초 | **↓ 90%** |
| 장애 중 정상 요청 성공률 | 61% | 94% | **↑ 33%p** |
| 불필요 Scale-out 횟수 | 4회 | 1회 | **↓ 75%** |
| LLM 장애 유형 분류 정확도 | — | 측정 예정 | F1 Score |

---

## 🗓 개발 로드맵

```
1개월  ████████░░░░░░░░░░░░  관측 환경 구축
2개월  ░░░░████████░░░░░░░░  장애 시나리오 재현
3개월  ░░░░░░░░████████░░░░  LLM 분석 엔진 구현  ← 핵심
4개월  ░░░░░░░░░░░░████████  AWS 배포 + 실험
5개월  ░░░░░░░░░░░░░░░░████  수치 정리 + 마무리
```

| 기간 | 목표 | 주요 작업 | 산출물 |
|------|------|-----------|--------|
| 1개월 | 관측 환경 구축 | Spring Boot 샘플 서비스, Prometheus 수집, Grafana 대시보드 | 메트릭 대시보드 |
| 2개월 | 장애 시나리오 재현 | Locust 시나리오 3종 작성, 지표 패턴 수집, 라벨링 | 장애 데이터셋 |
| 3개월 | LLM 분석 엔진 구현 | Prometheus → LLM 연동, 자연어 리포트, Slack 전송, 자동 격리 | **핵심 기능 완성** |
| 4개월 | AWS 배포 + 실험 | EKS 배포, 실제 환경 시나리오 실험, 수치 측정 | 실험 결과 데이터 |
| 5개월 | 수치 정리 + 마무리 | 결과표 작성, F1 Score 측정, 보고서 완성 | 최종 보고서 |

---

## ☁️ AWS 배포 구성 (4개월차)

로컬(Minikube)에서 검증된 구성을 그대로 EKS에 올리는 구조로 설계하여 배포 리스크를 최소화합니다.

| 구성 요소 | AWS 서비스 | 역할 |
|-----------|-----------|------|
| 컨테이너 실행 | EKS | 샘플 서비스 + 컨트롤러 운영 |
| 이미지 저장 | ECR | Docker 이미지 관리 |
| 지표 수집 | EC2 위 Prometheus | 실제 네트워크 환경 지표 수집 |
| 트래픽 입구 | ALB + Ingress | 외부 요청 수신 및 라우팅 |
| 비용 관리 | 실험 후 즉시 삭제 | 과금 최소화 |

---

## 📁 디렉토리 구조

```
.
├── sample-service/          # 실험 대상 Spring Boot API 서버
│   ├── src/
│   └── Dockerfile
├── controller/              # 이상 감지 + LLM 연동 + 자동 격리 컨트롤러
│   ├── src/
│   └── Dockerfile
├── monitoring/              # Prometheus + Grafana 설정
│   ├── prometheus.yml
│   └── grafana/
│       └── dashboards/
├── load-test/               # Locust 부하 시나리오
│   ├── scenario_a_abuse.py
│   ├── scenario_b_bottleneck.py
│   └── scenario_c_surge.py
├── k8s/                     # Kubernetes 매니페스트
│   ├── local/               # Minikube용
│   └── aws/                 # EKS용
├── docker-compose.yml       # 로컬 전체 실행
└── README.md
```

---

## 🚀 로컬 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/{username}/{repo-name}.git
cd {repo-name}

# 2. 환경변수 설정
cp .env.example .env
# .env 파일에 LLM API Key, Slack Webhook URL 입력

# 3. 전체 실행
docker compose up -d

# 4. 접속
# Grafana:    http://localhost:3000
# Prometheus: http://localhost:9090
# Sample API: http://localhost:8080

# 5. 장애 시나리오 실행
cd load-test
locust -f scenario_a_abuse.py --host=http://localhost:8080
```

---

## 🎯 이 프로젝트로 쌓이는 역량

이 프로젝트는 단순 개발 프로젝트가 아니라 **SRE / 인프라 엔지니어링** 실무와 직결된 경험을 목표로 합니다.

- **Observability 설계** — 어떤 지표를 어떤 주기로 수집해야 장애를 감지할 수 있는지 직접 설계
- **장애 원인 분석 자동화** — Post-mortem 작성, MTTR 단축, 알람 품질 개선이 SRE 핵심 업무
- **LLM을 운영 도구로 연동** — 챗봇이 아닌 운영 의사결정 보조 도구로 LLM을 활용하는 경험
- **K8s 실무 운영** — Pod 재시작, 스케일링, 헬스체크를 실제 장애 대응 맥락에서 사용
- **수치 기반 검증** — 주장이 아닌 실험 데이터로 시스템 효과를 증명하는 엔지니어링 습관

---

## 📜 License

MIT License
