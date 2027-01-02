<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:7ec961&height=220&section=header&text=Lim%20Soo%20Young&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=Backend%20Developer%20%C2%B7%20Java%20%C2%B7%20Spring%20Boot&descSize=18&descAlignY=65" width="100%" />
<br>
<br>

### `$ whoami → Backend Developer`

![Eulji](https://img.shields.io/badge/Eulji_Univ.-Medical_IT-7ec961?style=flat-square)
![TOEIC](https://img.shields.io/badge/TOEIC-895-7ec961?style=flat-square)
![SQLD](https://img.shields.io/badge/SQLD-Certified-7ec961?style=flat-square)

[![Blog](https://img.shields.io/badge/TECH_BLOG-Just_keep_coding-161b22?style=for-the-badge&logo=tistory&logoColor=white&labelColor=FF5A4A)](https://super-developer-sy.tistory.com)
[![Email](https://img.shields.io/badge/EMAIL-sooyoung040927@gmail.com-161b22?style=for-the-badge&logo=gmail&logoColor=white&labelColor=7ec961)](mailto:sooyoung040927@gmail.com)

</div>
<br>
<br>

## `$ cat about.md`

안녕하세요, 백엔드 개발자 **임수영**입니다.

기능을 만드는 데서 끝내지 않고, **로그와 지표로 확인하면서 개선하는 것**을 중요하게 생각합니다.  
돌아가는 코드에 만족하기보다 요청이 몰리거나 외부 API가 실패하는 상황에서도 제대로 동작하는지 살핍니다.  
문제를 고친 뒤에는 전후를 수치로 비교해 정말 나아졌는지 확인합니다.  
배포와 모니터링, 보안까지 서비스를 운영하는 데 필요한 일을 함께 고민합니다.

```yaml
name   : 임수영 (Lim Soo Young)
role   : Backend Developer 
focus  : API·DB 설계 · 안정성과 동시성 · 인증·인가 · 보안 · 배포와 운영
stack  : Java · Spring Boot · JPA · MySQL · MongoDB · Redis · Docker · AWS · GitHub Actions · Prometheus · Grafana
```
<br>
<br>

## `$ ls skills/`

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,mongodb" /><br/><br/>
<img src="https://skillicons.dev/icons?i=aws,docker,githubactions,prometheus,grafana" /><br/><br/>
<img src="https://skillicons.dev/icons?i=git,github,idea,notion" />

</div>
<br>
<br>

## `$ git log --projects`

<br>

### 🏙️ [MomoCity](https://github.com/MoMoFighters/BACK-Fighters)

`Java` · `Spring Boot` · `JPA` · `MySQL` · `Redis` · `AWS` · `Docker` · `GitHub Actions`

> 게임 요소를 더해 학습을 이어가게 하는 학습 플랫폼(LXP)  
> 2026.05 ~ 2026.07 · FE 2명, BE 5명

- 강의 수강, 포인트, 상점, 구독 결제, 관리자 기능 제공
- **담당** : BE PM / 인증·인가, 유저, 상점, 주문, 결제

#### 📝 기술 블로그

| 주제 | 글 |
| :--- | :--- |
| **인증·인가 / user** | [이벤트 스토밍과 클린 아키텍처 기반으로 구현한 LMS](https://super-developer-sy.tistory.com/17) |
| **성능 개선·모니터링** | [성능 개선&모니터링 구조 설계](https://super-developer-sy.tistory.com/25) |
| **배포·운영** | [배포 및 운영](https://super-developer-sy.tistory.com/28) |

#### 🗺️ Architecture

```mermaid
flowchart LR
    Client["Web Client"]
    GHA["GitHub Actions"] --> ECR["AWS ECR"]

    subgraph Backend["Backend 서버"]
        App["Spring Boot"]
        Redis[("Redis")]
    end

    subgraph Monitor["Monitoring 서버"]
        Prometheus --> Grafana
        Loki --> Grafana
    end

    Client -->|"REST / STOMP / SSE"| App
    Client -->|"Signed URL"| CF["CloudFront"] --> S3[("S3")]
    ECR -->|"이미지 pull"| Backend
    App --> Redis
    App --> RDS[("RDS MySQL")]
    App --> S3
    App --> Ext["PortOne · Gemini<br/>OAuth · Google Drive"]
    App --> AI["momo-ai (FastAPI)"]
    Prometheus -->|"메트릭"| App
    App -->|"로그"| Loki
```

#### 📈 성과

| 개선 항목 | 결과 |
| :--- | :---: |
| 강사 일괄 승인 쿼리 수 | **70~98% 감소** |
| 강사 일괄 승인 p95 | **55% 감소** |
| 관리자 회원 목록 p95 | **약 70ms → 54ms** |

#### 🔧 주요 작업

| 영역 | 내용 |
| :--- | :--- |
| **인증·인가** | JWT + Redis 기반 토큰 관리, 카카오·구글·네이버 소셜 로그인 |
| **결제 안정성** | PortOne 웹훅과 Redis 분산 락으로 중복 확정 방지 |
| **강사 일괄 승인 개선** | 벌크 UPDATE로 재설계해 쿼리 수 70~98% 감소, p95 55% 감소 |
| **관리자 회원 목록 개선** | Redis 캐싱으로 p95 약 70ms → 54ms |
| **배포 구조 개선** | 서버 직접 빌드를 ECR 이미지 pull 방식으로 전환해 롤백 가능하게 변경 |
| **관측 기준 수립** | 팀 로깅·메트릭 기준 정의 |

<br>

---

<br>

### 🦒 [Campflow](https://github.com/Ohgiraffer/Ohgiraffer_BE)

`Java 17` · `Spring Boot` · `JPA` · `MySQL` · `Redis` · `AWS` · `Docker` · `GitHub Actions`

> 여러 도구에 흩어진 부트캠프 운영 업무를 한곳에서 처리하는 그룹웨어  
> 2026.07 ~ 2026.08 · FE 2명, BE 5명

- 출결, 결재, 상담, 평가, 알림, 챗봇 등 운영 기능 통합
- **담당** : 인증·인가, 사용자, 부트캠프 설정, 출결, 상담, 공통 인프라, 배포

#### 📝 기술 블로그

| 주제 | 글 |
| :--- | :--- |
| **프로젝트 개요** | [부트캠프 운영을 위한 그룹웨어 : Campflow](https://super-developer-sy.tistory.com/34) |
| **담당 기능** | [담당 기능과 기술적 선택](https://super-developer-sy.tistory.com/35) |
| **관측** | [관측 인프라 구축](https://super-developer-sy.tistory.com/36) |
| **보안** | [보안 인프라 설계와 구현](https://super-developer-sy.tistory.com/37) |

#### 🗺️ Architecture

```mermaid
flowchart LR
    Client["Web Client"]
    GHA["GitHub Actions"] --> ECR["AWS ECR"]

    subgraph Backend["Backend 서버"]
        App["Spring Boot"]
        Redis[("Redis")]
        Promtail["Promtail"]
    end

    subgraph Monitor["Monitoring 서버"]
        Prometheus --> Grafana
        Loki --> Grafana
    end

    Client -->|"REST / SSE"| App
    ECR -->|"이미지 pull"| App
    App --> Redis
    App --> DB[("MySQL")]
    App --> S3[("S3")]
    App --> Ext["Gemini · Sendbird<br/>Notion · Google API"]
    Prometheus -->|"메트릭"| App
    Promtail -->|"로그"| Loki
    Grafana -->|"알럿"| AIOps["AIOps 중계서버"] --> Slack["Slack"]
```

#### 🛡️ 보안 설계 흐름

```mermaid
flowchart LR
    A["STRIDE<br/>위협 식별"] --> B["DREAD<br/>우선순위"] --> C["설계·적용<br/>AAA · bcrypt · AES-128"] --> D["CIA Triad<br/>결과 점검"]
```

#### 🔧 주요 작업

| 영역 | 내용 |
| :--- | :--- |
| **보안 아키텍처 설계** | STRIDE로 위협을 식별하고 DREAD로 우선순위를 정해 설계, CIA Triad로 결과 점검 |
| **보안 적용** | AAA(인증·인가·감사) 기반 접근 통제, 비밀번호 bcrypt 해시, 민감정보 AES-128 암호화 |
| **인증 정책** | 1일 1로그인, 로그인 5회 실패 시 15분 계정 잠금 |
| **사용자 일괄 등록** | 구글 시트 URL로 행별 검증과 미리보기 후 등록 |
| **출결·상담** | 캐싱 기반 출결 대시보드, AI 상담 요약, 미처리 상담 자동 취소 |
| **배포·관측** | 개발 전에 자동 배포 구조를 먼저 구축, Prometheus·Loki·Grafana 모니터링 |

<br>

---

<br>

### 🔨 [Tukk-Tak](https://github.com/Tukk-Tak/Tukk-Tak_BE)

`Java 17` · `Spring Boot` · `MySQL` · `MongoDB` · `Redis`

> 코드를 몰라도 AI 초안과 블록 편집으로 가게 소개 페이지를 만들고 배포하는 서비스  
> 2026.09 ~ 2026.12 · FE 2명, BE 2명

- AI 초안 생성, 사이트 편집·배포, 구독/결제, 커뮤니티, 실시간 알림 제공
- **담당** : 팀장 · DBA / AI 초안 생성, 사이트 저장, 커뮤니티, 알림, FAQ

#### 📝 기술 블로그

| 주제 | 글 |
| :--- | :--- |
| **프로젝트 개요** | [코드 없이 만드는 소상공인 홈페이지 제작 플랫폼 : 뚝딱](https://super-developer-sy.tistory.com/45) |
| **담당 기능** | [담당 기능과 기술적 선택](https://super-developer-sy.tistory.com/46) |

#### 🗺️ Architecture

```mermaid
flowchart TB
    Client["Web Client"]
    GHA["GitHub Actions"]

    subgraph EC2["AWS EC2"]
        App["Spring Boot"]
    end

    subgraph Data["Data"]
        MySQL[("MySQL<br/>회원·결제·커뮤니티")]
        Mongo[("MongoDB<br/>사이트·AI 초안")]
        Redis[("Redis<br/>토큰·락")]
    end

    Client -->|"REST / SSE"| App
    Client -->|"이미지"| CF["CloudFront"] --> S3[("S3")]
    GHA -->|"JAR 배포 · 실패 시 롤백"| App
    Prometheus -->|"메트릭"| App
    Prometheus --> Grafana
    App --> MySQL
    App --> Mongo
    App --> Redis
    App --> S3
    App --> Ext["Gemini · 토스페이먼츠<br/>카카오페이 · 국세청 API"]
```

#### ⚡ AI 초안 비동기 생성

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant S as 서버
    participant G as Gemini

    C->>S: 초안 생성 요청
    S-->>C: 202 Accepted
    S->>G: 커밋 후 비동기 호출 (최대 3회 시도)
    G-->>S: 테마 + 블록 JSON
    S-->>C: 완료 / 실패 알림 (SSE)
```

#### 📈 성과

| 개선 항목 | Before | After |
| :--- | :---: | :---: |
| 입력에 없는 가격 생성 | 10/10 | **0/11** |
| 남은 1자리에 동시 요청 50개 시 생성 | 10건 | **1건** |

#### 🔧 주요 작업

| 영역 | 내용 |
| :--- | :--- |
| **AI 초안 품질 개선** | 프롬프트 규칙과 서버 후처리를 적용해 입력에 없는 가격 생성 10/10 → 0/11 |
| **AI 초안 비동기 생성** | 429·503 오류 재시도, 생성 성공 시에만 횟수 차감 |
| **저장 한도 동시성 해결** | 비관적 락 적용, 남은 1자리에 동시 요청 50개 시 생성 10건 → 1건 |
| **실시간 알림** | SSE와 이벤트 기반으로 커밋 이후 발송, 댓글·좋아요 알림 묶음 처리 |
| **DB 마이그레이션** | Flyway 파일명을 날짜·시간 기준으로 정해 DDL 충돌 0건 |
| **저장 비용 절감** | S3 Intelligent-Tiering 수명 주기 규칙 적용 |

<br>
<br>

## `$ cat history.md`
<table>
  <tbody>
    <tr>
      <th width="220">구분</th>
      <th width="680">내용</th>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td>🎓 Education</td>
      <td>을지대학교 의료IT학과 (2027.02 졸업예정)</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td>🦁 Activity</td>
      <td>• 멋쟁이사자처럼 13기 · 14기 프론트엔드 트랙/운영진<br>• 생성형 AI 기반 FE·BE 협업 과정 백엔드 트랙 수료<br>• SFC YOUTH CREW 8기 서포터즈</td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td>📜 Certificate</td>
      <td>SQLD · 정보처리기사 · 컴퓨터활용능력 2급 · ITQ · 토익895</td>
    </tr>
  </tbody>
</table>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:7ec961&height=100&section=footer" width="100%" />
</div>
