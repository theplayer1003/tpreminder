# PRD: TPReminder — Apple Reminder Web Clone

## 1. 개요

Apple Reminder App의 핵심 기능을 웹에서 동일하게 경험할 수 있는 풀스택 웹 애플리케이션.

| 항목 | 내용 |
|------|------|
| 프로젝트명 | TPReminder |
| 백엔드 | Spring Boot 4.0.3 / JPA / H2 |
| 프론트엔드 | Next.js (latest) |
| 목표 | Apple Reminder의 UX를 웹에서 재현 |

---

## 2. 핵심 개념 모델

```
User (미구현, 단일 사용자 가정)
 └── List (목록)
      └── Reminder (알림/할일)
           └── SubTask (하위 항목)
```

---

## 3. 기능 요구사항

### 3.1 스마트 목록 (Smart Lists) — 사이드바 상단 고정

| 스마트 목록 | 조건 |
|------------|------|
| **오늘** | 오늘 마감이거나 기한 없이 완료 안 된 항목 |
| **예정** | 미래 마감일이 있는 미완료 항목 |
| **전체** | 완료되지 않은 모든 항목 |
| **깃발** | `flagged = true`인 항목 |
| **완료됨** | `completed = true`인 항목 |

### 3.2 목록 (List) 관리

- 목록 생성 / 이름 변경 / 삭제
- 목록별 색상 지정 (Apple 기본 팔레트 — 7색)
- 목록별 아이콘 선택 (SF Symbols 대응 이모지 세트)
- 목록 내 Reminder 개수 표시 (사이드바 뱃지)

### 3.3 Reminder 관리

| 필드 | 타입 | 설명 |
|------|------|------|
| `id` | Long | PK |
| `title` | String | 제목 (필수) |
| `notes` | String | 메모 |
| `dueDate` | LocalDate | 마감일 |
| `dueTime` | LocalTime | 마감 시간 |
| `priority` | Enum (NONE/LOW/MEDIUM/HIGH) | 우선순위 |
| `flagged` | Boolean | 깃발 여부 |
| `completed` | Boolean | 완료 여부 |
| `completedAt` | LocalDateTime | 완료 일시 |
| `list` | List FK | 소속 목록 |
| `subTasks` | List\<SubTask\> | 하위 항목 |
| `createdAt` | LocalDateTime | 생성 일시 |

**기능:**
- Reminder 생성 / 수정 / 삭제
- 완료 토글 (체크박스 클릭)
- 깃발 토글
- 목록 간 이동
- 상세 편집 패널 (우측 슬라이드인)

### 3.4 SubTask (하위 항목)

- Reminder에 종속된 하위 할일
- 제목 / 완료 여부만 관리
- 최대 뎁스: 1 (Apple과 동일)

### 3.5 검색

- 전체 Reminder 대상 제목/메모 키워드 검색
- 결과를 목록 구분 없이 플랫하게 표시

---

## 4. 비기능 요구사항

- **단일 사용자**: 인증/인가 없음 (로컬 개발 환경 전제)
- **데이터 영속성**: H2 파일 모드 (`./data/tpreminder`)
- **API 방식**: REST JSON
- **CORS**: Next.js dev server (`localhost:3000`) 허용

---

## 5. 화면 구성 (UI Layout)

```
┌────────────────────────────────────────────────────────┐
│  사이드바 (240px)  │  목록 뷰 (flex-1)  │  상세 패널   │
│                   │                    │  (320px, 토글) │
│  [스마트 목록]     │  Reminder 목록     │              │
│  • 오늘       N   │  ─────────────     │  제목         │
│  • 예정       N   │  □ 항목 제목       │  메모         │
│  • 전체       N   │  □ 항목 제목  🚩   │  마감일/시간  │
│  • 깃발       N   │  ☑ 완료된 항목     │  우선순위     │
│                   │                    │  목록 변경    │
│  [나의 목록]       │  + 새로운 알림 추가 │  하위 항목    │
│  • 목록1      N   │                    │              │
│  • 목록2      N   │                    │              │
│  + 목록 추가  │                    │              │
└────────────────────────────────────────────────────────┘
```

---

## 5-1. UI/UX 디자인 가이드 (Apple Reminder 스타일)

### 색상 시스템

| 용도 | Light Mode | Dark Mode |
|------|-----------|-----------|
| 앱 배경 | `#F2F2F7` (systemGroupedBackground) | `#000000` |
| 사이드바/패널 배경 | `#FFFFFF` | `#1C1C1E` |
| 카드/셀 배경 | `#FFFFFF` | `#2C2C2E` |
| 구분선 | `#C6C6C8` | `#38383A` |
| 기본 텍스트 | `#000000` | `#FFFFFF` |
| 보조 텍스트 | `#3C3C43` @ 60% | `#EBEBF5` @ 60% |
| 완료된 항목 텍스트 | `#3C3C43` @ 30% (취소선) | `#EBEBF5` @ 30% |

**Apple 기본 색상 팔레트 (목록 색상 선택용):**
Red `#FF3B30`, Orange `#FF9500`, Yellow `#FFCC00`, Green `#34C759`, Blue `#007AFF`, Purple `#AF52DE`, Brown `#A2845E`

### 타이포그래피

| 용도 | Font | Size | Weight |
|------|------|------|--------|
| 앱 타이틀 (목록명) | SF Pro Display / system-ui | 28px | 700 (Bold) |
| 스마트 목록 뱃지 숫자 | SF Pro Display | 28px | 700 |
| 사이드바 목록명 | SF Pro Text / system-ui | 15px | 400 |
| Reminder 제목 | SF Pro Text | 15px | 400 |
| 보조 텍스트 (메모, 날짜) | SF Pro Text | 13px | 400 |
| 섹션 헤더 | SF Pro Text | 13px | 600 (Semibold) |

- 웹 font-family: `-apple-system, BlinkMacSystemFont, "SF Pro Text", "SF Pro Display", system-ui, sans-serif`

### 컴포넌트 스펙

#### 사이드바
- 너비: 260px (고정)
- 배경: `#F2F2F7` (light) / `#1C1C1E` (dark)
- 스마트 목록 카드: 2열 그리드, 각 카드 `border-radius: 12px`, 배경 색상은 목록 색상
- 카드 내 숫자(뱃지): 우상단, 28px bold
- 카드 내 아이콘: 좌하단, 22px
- 나의 목록 섹션: 행 높이 44px, 좌측 아이콘(24px 원형 색상 배지) + 목록명 + 우측 카운트

#### Reminder 행 (List Row)
- 높이: min 44px (내용에 따라 확장)
- 좌측: 원형 체크박스 (22px), 테두리는 목록 색상, 완료 시 색상 채움 + 체크 아이콘
- 완료 애니메이션: 체크박스 fill → 0.3s 후 행 fade-out + height collapse
- 깃발 아이콘: 우측, `#FF9500` 색상
- 우선순위 `!` 표시: 제목 좌측 (High: `!!!`, Medium: `!!`, Low: `!`)
- 메모/날짜: 제목 아래 13px 보조 텍스트
- 호버: 배경 `rgba(0,0,0,0.04)`
- 행 선택: 배경 `rgba(목록색상, 0.15)`

#### 상세 편집 패널
- 우측 슬라이드인 (transform translateX 애니메이션, 250ms ease)
- 너비: 320px
- 내부 섹션은 `border-radius: 10px` 카드로 구분 (Apple 설정 앱 스타일)

#### 입력 필드 ("새로운 알림 추가")
- 목록 하단 고정
- 좌측 회색 원형 체크박스 + placeholder "새로운 알림"
- Return 키로 즉시 저장 후 다음 입력 준비

#### 검색바
- 사이드바 상단, `border-radius: 10px`, 배경 `rgba(0,0,0,0.06)`
- 돋보기 아이콘 + placeholder "검색"

### 인터랙션 & 애니메이션

| 동작 | 효과 |
|------|------|
| 목록 선택 | 사이드바 항목 하이라이트 + 메인 뷰 슬라이드 전환 |
| Reminder 완료 체크 | 체크박스 fill 애니메이션 → 300ms 후 행 collapse |
| 상세 패널 열기 | 우측에서 슬라이드인 (translateX 0 ← 100%) |
| 목록 추가 | 인라인 텍스트 입력 활성화 (모달 없음) |
| 호버 시 깃발 버튼 | 행 우측에 fade-in |
| 스크롤 | 목록 뷰만 스크롤, 사이드바/상단 헤더 고정 |

### 라이트/다크 모드
- `prefers-color-scheme` 미디어쿼리 + Tailwind `dark:` 클래스 병행 사용
- 수동 토글 버튼 제공 (사이드바 하단)

---

## 6. API 설계 (REST)

### List

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/lists` | 전체 목록 조회 |
| POST | `/api/lists` | 목록 생성 |
| PUT | `/api/lists/{id}` | 목록 수정 |
| DELETE | `/api/lists/{id}` | 목록 삭제 |

### Reminder

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/reminders` | 전체 조회 (쿼리 파라미터: `listId`, `smart=[today\|scheduled\|all\|flagged\|completed]`) |
| POST | `/api/reminders` | 생성 |
| PUT | `/api/reminders/{id}` | 수정 |
| PATCH | `/api/reminders/{id}/complete` | 완료 토글 |
| PATCH | `/api/reminders/{id}/flag` | 깃발 토글 |
| DELETE | `/api/reminders/{id}` | 삭제 |

### SubTask

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/api/reminders/{id}/subtasks` | 하위 항목 생성 |
| PUT | `/api/reminders/{id}/subtasks/{subId}` | 하위 항목 수정 |
| DELETE | `/api/reminders/{id}/subtasks/{subId}` | 하위 항목 삭제 |

### Search

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/reminders/search?q={keyword}` | 키워드 검색 |

---

## 7. 데이터 모델 (ERD)

```
reminder_list
  id          BIGINT PK
  name        VARCHAR
  color       VARCHAR(20)   -- hex code
  icon        VARCHAR(10)   -- emoji
  created_at  TIMESTAMP

reminder
  id            BIGINT PK
  list_id       BIGINT FK → reminder_list.id
  title         VARCHAR
  notes         TEXT
  due_date      DATE
  due_time      TIME
  priority      VARCHAR(10)  -- NONE/LOW/MEDIUM/HIGH
  flagged       BOOLEAN
  completed     BOOLEAN
  completed_at  TIMESTAMP
  created_at    TIMESTAMP

sub_task
  id           BIGINT PK
  reminder_id  BIGINT FK → reminder.id
  title        VARCHAR
  completed    BOOLEAN
```

---

## 8. 기술 스택 상세

### Backend
- Spring Boot 4.0.3
- Spring Data JPA + H2 (파일 모드)
- Lombok
- Spring Web (REST)

### Frontend
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- Zustand (클라이언트 상태 관리)
- TanStack Query (서버 상태 / API 캐싱)

---

## 9. 개발 단계

| Phase | 내용 |
|-------|------|
| Phase 1 | 백엔드 도메인 모델 + REST API 구현 |
| Phase 2 | Next.js 프로젝트 세팅 + 레이아웃 |
| Phase 3 | 목록 CRUD + Reminder CRUD |
| Phase 4 | 스마트 목록 + 검색 |
| Phase 5 | 상세 패널 + SubTask |
| Phase 6 | UI 완성도 (Apple 스타일 디자인 — 섹션 5-1 기준) |

---

## 10. 미구현 범위 (Out of Scope)

- 사용자 인증/멀티유저
- 푸시/이메일 알림
- 반복 알림 (Recurrence)
- iCloud 동기화
- 모바일 앱
