<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" width="88" alt="AI Resource Pooling 로고: 칩 모양 그릇에 가속기·메모리 자원 조각이 모여 있고, 한 조각이 빈자리를 남기고 빠져나가 작업에 할당되는 모습">
</picture>

# AI반도체 컴퓨팅 자원분해 및 자원풀링 기술 개발

**AI Semiconductor Computing Resource Disaggregation and Pooling Technologies**

과학기술정보통신부 · 정보통신기획평가원(IITP) 「AI반도체를 활용한 K-클라우드 기술개발」 사업 · RS-2025-02220502 · 2025.04 – 2029.12

---

거대언어모델(LLM)의 학습과 추론에 AI 반도체를 서버 단위로 고정 할당하면, 어떤 작업에는 자원이 남아 낭비되고 어떤 작업에는 메모리·가속기·네트워크가 모자라 병목이 생깁니다.
이 과제는 저지연·고대역폭 패브릭(RDMA, CXL, PCIe)으로 연결된 대규모 서버 클러스터에서 **AI 연산 가속 자원과 서버의 연산 자원을 분해해 가상 자원 풀로 관리**하고,
작업 요청이 올 때 자원을 **시간·공간 단위로 나누어 할당하고 해지**하며 성능 가속까지 지원하는 AI 반도체 컴퓨팅 자원 제어·관리 SW 인프라를 개발합니다.
국산 AI 반도체(NPU, PIM)를 대상으로 하며, 연구 결과는 이 조직의 저장소로 공개합니다.

<p align="center"><img src="assets/concept.png" width="860" alt="기존 방식과 제안 방식 비교: 왼쪽은 LLM·딥러닝 작업마다 서버 자원을 고정 할당해 자원이 남거나 모자라고, 오른쪽은 vCompute·vMemory·vAccelerator 가상 자원 풀에서 세밀한 할당, 자원 선점·프로비저닝, 작업 특성에 따른 공유 비율 조정, 시간적·공간적 공유로 원격 유휴 자원까지 활용"></p>

왼쪽은 기존 방식, 오른쪽은 제안 방식입니다. 기존에는 작업마다 서버 자원을 고정으로 묶어 자원이 남거나 모자랐다면, 제안 방식은 vCompute·vMemory·vAccelerator 가상 자원 풀에서 작업 특성에 맞춰 자원을 나눠 주고 다른 서버의 유휴 자원까지 끌어다 씁니다.

## 전체 구성

<p align="center"><img src="assets/overview.jpg" width="860" alt="전체 구성도: Control Plane에는 모니터링 대시보드, LLM 작업용 탄력적 자원관리 프레임워크, Temporal·Spatial Sharing Module, Real-Time Analyzer, Dynamic Autoscaler, Resource Sharing Buffer Manager, 클라우드 네이티브 인터페이스와 vCompute·vMemory·vAccelerator 가상 자원. Data Plane에는 Host Agent·FPGA Resource Bridge·CXL/PCIe 스위치·RDMA로 연결된 자원 풀과 NPU·PIM 서버 클러스터, 프레임워크 호환성·가속 라이브러리 연계·클라우드 효율성 검증"></p>

| 영역 | 구성 요소 |
|---|---|
| **Control Plane** | 시간 분할(Temporal Sharing) · 공간 분할(Spatial Sharing) 모듈, 실시간 자원 분석기, 동적 오토스케일러, 자원 공유 버퍼 관리자(단계 전환·롤백), LLM 작업용 탄력적 자원관리 프레임워크(지능형 오토스케일러·SLO 지향 로드 밸런서), 모니터링 대시보드, 클라우드 네이티브 인터페이스 |
| **가상 자원** | vCompute · vMemory · vAccelerator 풀 |
| **Data Plane** | Host 에이전트, FPGA 기반 자원 브릿지, CXL·PCIe 스위치와 RDMA로 연결된 AI 연산 가속 자원 풀, NPU·PIM 서버 클러스터 |
| **검증** | 이종 AI 반도체 프레임워크 호환성, 가속 라이브러리 연계(데이터센터 컴포저블 클러스터), 클라우드 환경 효율성 |

## 핵심 기술

| 기술 | 내용 |
|---|---|
| 이종 컴퓨팅 SW 인프라 구조 | 가상화 환경에서 고성능 AI 반도체 자원 활용·제어, 한정된 AI 반도체의 효율적 활용, 네트워크·스토리지 I/O 통합 관리와 프로비저닝 자동화 |
| 시간·공간 자원 분할 | 다중 AI 워크로드를 위한 시간 슬라이스 결정·스케줄링, 단일 AI 반도체의 코어·메모리·대역폭 논리 유닛 파티셔닝, 워크로드 프로파일링에 따른 공유 비율 변경 통합 엔진 |
| LLM 학습·추론 자원 제어 | 이기종 AI 가속기용 컨테이너 실행 환경, 탄력적 자원 관리 프레임워크, 학습 작업 동적 프로비저닝, 우선순위 기반 선점형 추론 스케줄링, 멀티테넌시 SLO 로드 밸런싱 |
| 저지연·고대역폭 상호연결 | 자원 풀 Host 에이전트, RDMA 기반 자원 풀 장비와 연동 API, PCIe AI 가속기 탑재 자원 풀 프로토타입, CXL 기반 AI 연산 가속 자원 풀 하드웨어 |
| 자원관리 플랫폼·검증 | 대규모 클러스터 실시간 자원 상태 시각화, 시간·공간 자원 관리 GUI, 클라우드 네이티브 플랫폼 연동 인터페이스, 대규모 클러스터 성능·확장성 검증 |

## 컨소시엄

| 기관 | 역할 |
|---|---|
| **오케스트로 AGI** (주관) | 과제 총괄, 자원분해·자원풀링 인프라 아키텍처 설계·개발, 자원 제어·관리와 기능 분리, 인프라 실시간 자원 상태 시각화 |
| **한국전자기술연구원** (KETI) | AI 반도체 논리 분할 기반 시간적 공유(Temporal Sharing)·공간적 공유(Spatial Sharing), 작업 특성 분석 기반 동적 자원 공유 비율 변경 |
| **고려대학교** | 이기종 AI 가속기를 활용하는 LLM 작업 실행 환경과 자원 관리 프레임워크, LLM 학습 프로비저닝·추론 스케줄링, 동적 자원 관리자 |
| **하스퍼** | Host 에이전트, AI 연산 가속 자원 풀(RDMA·CXL), 자원 풀 제어와 외부 인터페이스를 위한 AI 반도체 개발 |
| **SK텔레콤** | AI 반도체 자원 풀링 인프라 테스트베드 구축, 테스트베드 자원 모니터링·시각화와 LLM 학습·추론 성능 검증 |
| **한국클라우드컴퓨팅연구조합** | 연구개발 협의체·외부 자문위원회 운영, 개발 기술의 공개SW 확산과 기술 사업화 지원 |

## 단계별 추진 내용

| 단계 | 기간 | 목표와 주요 내용 |
|---|---|---|
| 1단계 | 2025.04 – 2027.12 | **최신 국산 AI 반도체(NPU, PIM 등)를 활용한 컴퓨팅 자원 관리 기술** — 자원 제공 인프라 아키텍처, 시간 분할(시간 슬라이스·우선순위 스케줄링)과 공간 분할(논리 유닛 파티셔닝·격리·자원 매핑), 워크로드 패턴 기반 공유 비율 변경 엔진, LLM 학습·추론 자원 제어, RDMA 기반 자원 풀 장비 프로토타입, 실시간 자원 상태 시각화 |
| 2단계 | 2028.01 – 2029.12 | **차세대 AI 반도체를 활용한 데이터센터 스케일 컴퓨팅 인프라 자원 관리 기술** — 시간·공간 자원 통합 관리 엔진 API 연동, 근접 서버 자원 우선 할당과 장애 시 롤백, 자원 활용률 최대화 통합 검증, 글로벌·로컬 마스터 구조 작업 배치, CXL 기반 자원 풀 하드웨어, 지능형 통합 대시보드 |

## 성능 목표

| 지표 | 단위 | 1단계 | 2단계 |
|---|---|---|---|
| Pool 전체 자원 활용률 | % | 70 이상 | 90 이상 |
| 단일 AI 반도체 자원 활용률 | % | 80 이상 | 99 초과 |
| 명령어 전달 지연시간 | μs | 50 이하 | 20 미만 |
| 자원할당 알고리즘 종류 | 개 | 1 이상 | 3 이상 |
| 실시간 자원 상태 시각화 | s | 5 이하 | 1 미만 |
| 작업 처리량 개선율 | % | 20 이상 | 40 초과 |
| AI 반도체 자원 해지 시간 감소율 | % | 15 이상 | 25 이상 |
| 명령 처리 및 응답 시간 | ms | 6 이하 | 3 미만 |
| 데이터 전송 대역폭 활용률 | % | – | 90 초과 |

## 저장소

연차별 개발 결과물은 매년 이 조직의 저장소로 공개하며, 공개되는 대로 여기에 목록을 정리합니다.

### 2차년도 (2026)

과제 컨소시엄의 공동 연구개발 성과물입니다.

| 저장소 | 내용 | 관련 성능지표 |
|---|---|---|
| [accelerator-partitioning](https://github.com/OKESTRO-AIResourcePooling/accelerator-partitioning) | AI반도체 시간·공간 분할: 논리 자원 단위(LSU) 환산과 오버커밋 할당, 우선순위 어드미션과 적응형 타임 슬라이스, NPU PE 블록 할당, SM 분할 Knee 추정과 공유 전략 선택 | 단일 AI 반도체 자원 활용률 |
| [resource-reclaim](https://github.com/OKESTRO-AIResourcePooling/resource-reclaim) | 자원 해지 구간(T0~T4) 기록·분석과 빠른 해지 안전 점검, 원격 자원 풀 임대 회수 절차와 할당 상태 체크포인트 복원 | AI 반도체 자원 해지 시간 감소율 |
| [resource-pool-manager](https://github.com/OKESTRO-AIResourcePooling/resource-pool-manager) | 노드 등록·하트비트 인벤토리, CPU·메모리·가속기·RDMA·NUMA·PCIe 근접성 가중 스케줄러, 다중 유닛 원자적 예약, 처리량 비례 디스패처와 Pool 활용률 시험 도구 | Pool 전체 자원 활용률 |
| [placement-optimizer](https://github.com/OKESTRO-AIResourcePooling/placement-optimizer) | Kubernetes 다중 스케줄러의 자원할당 알고리즘(활용률 최대화, MILP 배치 최적화, 우선순위 선점), LLM 작업 배치 최적화, 이기종 마이그레이션·대피 계획과 알고리즘 시험 도구 | 자원할당 알고리즘 종류 |
| [pool-telemetry-dashboard](https://github.com/OKESTRO-AIResourcePooling/pool-telemetry-dashboard) | 텔레메트리 시간 창 집계·상태 판정·알림, 노드 에이전트·수집기·실시간 대시보드와 반영 시간 시험 도구 | 실시간 자원 상태 시각화 |

결과물은 **LGPL-3.0**을 바탕으로 공개하고, 네트워크 서비스로 활용하는 경우의 조건은 **AGPL-3.0**으로 보완하는 이중 라이선스 정책을 따릅니다. 유료 서비스로 활용하려면 별도로 협의해 주세요.

## 관련 조직

- [OKESTRO-AICloudRecovery](https://github.com/OKESTRO-AICloudRecovery) — 클라우드 장애극복을 위한 AI 어시스턴트 기반 운영·관리 자동화 기술개발 (오케스트로 주관)
- [OKESTRO-AICloudNative](https://github.com/OKESTRO-AICloudNative) — AI반도체 특화 클라우드 네이티브 SW 스택 및 모델 허브 기술 개발 (오케스트로 주관)

## 사사

이 연구는 2025년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행되었습니다.
(RS-2025-02220502, AI반도체 컴퓨팅 자원분해 및 자원풀링 기술 개발)

---

**English.** This organization hosts the open-source results of a Korean national R&D project (IITP, 2025.04–2029.12) led by OKESTRO AGI with KETI, Korea University, HARSPER, SK Telecom and the Korea Cloud Computing Research Association. The project disaggregates AI accelerator and server resources connected over low-latency, high-bandwidth fabrics (RDMA, CXL, PCIe) into virtual resource pools, and allocates them in time and space slices for LLM training and inference — targeting domestic AI semiconductors such as NPUs and PIM. Results are released under LGPL-3.0, complemented by AGPL-3.0 terms for network use.
