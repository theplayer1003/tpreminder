# TPReminder — 개발 계획 (plan.md)

> spec.md 기반. 단순한 것부터 점진적으로 기능을 쌓는 방식으로 Phase를 구성.

---

## 기술 스택

### Backend
| 항목 | 기술 | 비고 |
|------|------|------|
| Framework | Spring Boot 4.0.3 | |
| Language | Java 25 | |
| Build | Gradle Kotlin DSL | |
| ORM | Spring Data JPA + Hibernate | |
| DB | H2 (파일 모드) | `./data/tpreminder` |
| Boilerplate | Lombok | |
| API | Spring Web (REST / JSON) | |
| 포트 | `8080` | |

### Frontend
| 항목 | 기술 | 비고 |
|------|------|------|
| Framework | Next.js (latest, App Router) | |
| Language | TypeScript | strict mode |
| Styling | Tailwind CSS v4 | dark mode 지원 |
| 서버 상태 | TanStack Query v5 | API 캐싱/동기화 |
| 클라이언트 상태 | Zustand | UI 상태 (선택, 패널 등) |
| HTTP Client | Axios | |
| 포트 | `3000` | |

### 프로젝트 구조
```
withTobi/
├── tpreminder/          ← Spring Boot Backend
│   └── src/
└── tpreminder-web/      ← Next.js Frontend
```

---

## Phase 1 — 백엔드 기반 구축

> 목표: DB 모델 + REST API 뼈대 완성. 프론트 없이 API만으로 동작 검증.

### 1-1. 도메인 모델 & DB 설계
- `ReminderList` 엔티티 (id, name, color, icon, createdAt)
- `Reminder` 엔티티 (id, title, notes, dueDate, dueTime, priority, flagged, completed, completedAt, createdAt, list)
- `SubTask` 엔티티 (id, title, completed, reminder)
- JPA 연관관계: `ReminderList` 1:N `Reminder` 1:N `SubTask`
- H2 파일 모드 설정 (`application.properties`)

### 1-2. Repository & Service
- `ReminderListRepository`, `ReminderRepository`, `SubTaskRepository` (Spring Data JPA)
- `ReminderListService`, `ReminderService`, `SubTaskService`
- 스마트 목록 쿼리: `@Query` JPQL로 오늘/예정/깃발/완료 필터

### 1-3. REST API
- `ReminderListController` — CRUD
- `ReminderController` — CRUD + complete/flag 토글 + 스마트 목록 필터 + 검색
- `SubTaskController` — CRUD
- DTO 분리 (Request / Response)
- CORS 설정 (`localhost:3000`)
- `GlobalExceptionHandler` (404, 400)

### 1-4. 검증
- 단위 테스트: Service 레이어
- `application-test.properties` (H2 인메모리)
- `curl` 또는 HTTP 파일로 전체 API 동작 확인

**완료 기준:** 모든 API 엔드포인트가 정상 응답, 테스트 통과

---

## Phase 2 — 프론트엔드 기반 구축

> 목표: Next.js 프로젝트 세팅 + 레이아웃 껍데기 완성. 실제 데이터 없이 정적 UI 구성.

### 2-1. 프로젝트 초기화
```bash
npx create-next-app@latest tpreminder-web \
  --typescript --tailwind --app --src-dir
```
- Tailwind CSS 다크모드 설정 (`class` 전략)
- Axios 인스턴스 설정 (`baseURL: http://localhost:8080`)
- TanStack Query Provider 설정
- Zustand store 초기 구조 설계

### 2-2. 글로벌 스타일
- Apple 색상 변수 CSS 커스텀 프로퍼티 (`--color-red`, `--color-blue` …)
- 폰트: `-apple-system, BlinkMacSystemFont, system-ui`
- 라이트/다크 토큰 정의

### 2-3. 레이아웃 구현
- `AppLayout`: 사이드바 + 메인 뷰 + 상세 패널 3단 구성
- `Sidebar` 컴포넌트: 스마트 목록 카드 그리드(2열) + 나의 목록 섹션
- `MainView` 컴포넌트: 목록 헤더 + Reminder 리스트 영역
- `DetailPanel` 컴포넌트: 우측 슬라이드인 껍데기
- 반응형: 사이드바 토글 (768px 이하)

**완료 기준:** 정적 목업 화면이 라이트/다크 모드에서 Apple Reminder와 유사하게 렌더링

---

## Phase 3 — 목록(List) 연동

> 목표: 사이드바의 "나의 목록" 섹션을 실제 API와 연결.

### 3-1. API 연동
- `useListsQuery` — GET `/api/lists`
- `useCreateListMutation` — POST `/api/lists`
- `useUpdateListMutation` — PUT `/api/lists/{id}`
- `useDeleteListMutation` — DELETE `/api/lists/{id}`

### 3-2. 목록 UI
- 사이드바 목록 목록 렌더링 (색상 배지 + 이름 + 카운트)
- 인라인 생성: "+" 버튼 클릭 → 인라인 텍스트 입력 → Enter 저장
- 우클릭 또는 더보기(`…`) 메뉴: 이름 변경 / 삭제
- 색상/아이콘 선택 팝오버 (Apple 7색 팔레트)

**완료 기준:** 목록 CRUD가 UI에서 실시간 반영

---

## Phase 4 — Reminder 기본 기능

> 목표: 특정 목록 선택 시 Reminder 목록 표시 + 기본 CRUD.

### 4-1. API 연동
- `useRemindersQuery(listId)` — GET `/api/reminders?listId={id}`
- `useCreateReminderMutation`
- `useUpdateReminderMutation`
- `useDeleteReminderMutation`
- `useToggleCompleteMutation` — PATCH `/api/reminders/{id}/complete`
- `useToggleFlagMutation` — PATCH `/api/reminders/{id}/flag`

### 4-2. Reminder 목록 UI
- `ReminderRow` 컴포넌트
  - 원형 체크박스 (목록 색상 테두리 → 완료 시 fill)
  - 완료 애니메이션: fill 300ms → fade-out + height collapse
  - 제목 / 메모 미리보기 / 날짜 / 우선순위 `!` 표시
  - 호버 시 깃발 버튼 fade-in
- 하단 "새로운 알림" 인라인 입력 (Enter로 즉시 저장)
- 완료된 항목 토글 섹션 (접기/펼치기)

**완료 기준:** 목록 선택 → Reminder CRUD + 완료/깃발 토글 동작

---

## Phase 5 — 스마트 목록 + 검색

> 목표: 오늘/예정/전체/깃발/완료됨 스마트 목록 동작 + 검색.

### 5-1. 스마트 목록 연동
- `useRemindersQuery(smart)` — GET `/api/reminders?smart=today|scheduled|all|flagged|completed`
- 스마트 목록 카드 클릭 시 해당 쿼리로 메인 뷰 전환
- 카드 뱃지 숫자 실시간 반영

### 5-2. 검색
- 사이드바 상단 검색바 (`debounce 300ms`)
- GET `/api/reminders/search?q={keyword}`
- 검색 결과: 목록 구분 없이 플랫 표시, 키워드 하이라이트

**완료 기준:** 스마트 목록 5종 + 검색 동작

---

## Phase 6 — 상세 편집 패널 + SubTask

> 목표: Reminder 클릭 시 우측 상세 패널 열림 + 전체 필드 편집 + SubTask.

### 6-1. 상세 패널 UI
- `DetailPanel` 슬라이드인 애니메이션 (`translateX 0 ← 320px`, 250ms ease)
- 섹션 카드 구성 (Apple 설정 앱 스타일):
  - 제목 / 메모 텍스트에어리어
  - 마감일 + 마감 시간 날짜 피커
  - 우선순위 세그먼트 (없음 / ! / !! / !!!)
  - 목록 변경 셀렉트
  - 깃발 토글 스위치
- 입력 변경 시 자동 저장 (`onBlur` 또는 `debounce 500ms`)

### 6-2. SubTask
- 상세 패널 하단 "하위 항목" 섹션
- SubTask 추가 / 제목 편집 / 완료 토글 / 삭제
- `useSubTaskMutations(reminderId)`

**완료 기준:** 상세 패널에서 모든 필드 편집 + SubTask CRUD 동작

---

## Phase 7 — UI 완성도 & 다크모드

> 목표: Apple Reminder와 시각적으로 최대한 유사하게 마무리.

### 7-1. 다크모드
- `prefers-color-scheme` 자동 감지 + 수동 토글
- Tailwind `dark:` 클래스 전면 적용
- Zustand `themeStore`로 상태 관리 (`localStorage` 저장)

### 7-2. 마이크로 인터랙션
- 체크박스 fill + collapse 애니메이션 정교화
- 목록 카드 hover scale 효과
- 상세 패널 슬라이드인/아웃
- 인라인 입력 포커스 링 스타일

### 7-3. 빈 상태 (Empty State)
- 목록이 없을 때 안내 메시지
- Reminder가 없을 때 안내 메시지

### 7-4. 전체 QA
- 라이트/다크 모드 크로스 체크
- API 오류 상태 처리 (toast 또는 인라인 메시지)
- 로딩 스켈레톤

**완료 기준:** spec.md의 UI/UX 가이드(섹션 5-1) 기준 충족

---

## 체크리스트 요약

| Phase | 내용 | 상태 |
|-------|------|------|
| Phase 1 | 백엔드 도메인 + REST API | ⬜ |
| Phase 2 | Next.js 세팅 + 레이아웃 | ⬜ |
| Phase 3 | 목록 CRUD 연동 | ⬜ |
| Phase 4 | Reminder 기본 CRUD | ⬜ |
| Phase 5 | 스마트 목록 + 검색 | ⬜ |
| Phase 6 | 상세 패널 + SubTask | ⬜ |
| Phase 7 | 다크모드 + UI 완성도 | ⬜ |
