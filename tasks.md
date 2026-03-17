# TPReminder — Tasks

> plan.md 기반 세부 작업 체크리스트.

---

## Phase 1 — 백엔드 기반 구축

### 1-1. 도메인 모델 & DB 설계
- [ ] `ReminderList` 엔티티 작성 (id, name, color, icon, createdAt)
- [ ] `Reminder` 엔티티 작성 (id, title, notes, dueDate, dueTime, priority, flagged, completed, completedAt, createdAt)
- [ ] `SubTask` 엔티티 작성 (id, title, completed)
- [ ] `Priority` Enum 작성 (NONE, LOW, MEDIUM, HIGH)
- [ ] JPA 연관관계 설정 (`ReminderList` 1:N `Reminder` 1:N `SubTask`)
- [ ] `application.properties` — H2 파일 모드 설정 (`./data/tpreminder`)

### 1-2. Repository & Service
- [ ] `ReminderListRepository` 작성
- [ ] `ReminderRepository` 작성
- [ ] `SubTaskRepository` 작성
- [ ] `ReminderListService` 작성 (CRUD)
- [ ] `ReminderService` 작성 (CRUD + 완료/깃발 토글)
- [ ] `SubTaskService` 작성 (CRUD)
- [ ] 스마트 목록 JPQL 쿼리 작성
  - [ ] 오늘 (`dueDate = today`)
  - [ ] 예정 (`dueDate > today`)
  - [ ] 깃발 (`flagged = true`)
  - [ ] 완료 (`completed = true`)

### 1-3. DTO
- [ ] `ReminderListRequest` / `ReminderListResponse` DTO 작성
- [ ] `ReminderRequest` / `ReminderResponse` DTO 작성
- [ ] `SubTaskRequest` / `SubTaskResponse` DTO 작성

### 1-4. REST API Controller
- [ ] `ReminderListController` 작성
  - [ ] `GET /api/lists`
  - [ ] `POST /api/lists`
  - [ ] `PUT /api/lists/{id}`
  - [ ] `DELETE /api/lists/{id}`
- [ ] `ReminderController` 작성
  - [ ] `GET /api/reminders` (listId / smart 파라미터)
  - [ ] `POST /api/reminders`
  - [ ] `PUT /api/reminders/{id}`
  - [ ] `PATCH /api/reminders/{id}/complete`
  - [ ] `PATCH /api/reminders/{id}/flag`
  - [ ] `DELETE /api/reminders/{id}`
  - [ ] `GET /api/reminders/search?q=`
- [ ] `SubTaskController` 작성
  - [ ] `POST /api/reminders/{id}/subtasks`
  - [ ] `PUT /api/reminders/{id}/subtasks/{subId}`
  - [ ] `DELETE /api/reminders/{id}/subtasks/{subId}`
- [ ] CORS 설정 (`localhost:3000` 허용)
- [ ] `GlobalExceptionHandler` 작성 (404, 400)

### 1-5. 검증
- [ ] `application-test.properties` (H2 인메모리) 작성
- [ ] `ReminderListService` 단위 테스트
- [ ] `ReminderService` 단위 테스트
- [ ] `.http` 파일로 전체 API 동작 수동 확인

---

## Phase 2 — 프론트엔드 기반 구축

### 2-1. 프로젝트 초기화
- [ ] `tpreminder-web` Next.js 프로젝트 생성 (TypeScript, Tailwind, App Router, src-dir)
- [ ] Tailwind CSS 다크모드 `class` 전략 설정
- [ ] Axios 인스턴스 생성 (`baseURL: http://localhost:8080`)
- [ ] TanStack Query `QueryClientProvider` 설정
- [ ] Zustand store 파일 구조 생성 (`uiStore`, `themeStore`)

### 2-2. 글로벌 스타일
- [ ] CSS 커스텀 프로퍼티 정의 (Apple 7색 팔레트)
- [ ] 라이트/다크 색상 토큰 정의 (`globals.css`)
- [ ] 폰트 패밀리 설정 (`-apple-system, BlinkMacSystemFont, system-ui`)

### 2-3. 레이아웃 컴포넌트
- [ ] `AppLayout` — 3단 구성 (사이드바 + 메인 뷰 + 상세 패널)
- [ ] `Sidebar` — 스마트 목록 카드 2열 그리드 + 나의 목록 섹션 (정적)
- [ ] `SmartListCard` — 아이콘 + 이름 + 뱃지 카드 컴포넌트
- [ ] `MainView` — 목록 헤더 + Reminder 리스트 영역 (정적)
- [ ] `DetailPanel` — 우측 슬라이드인 껍데기 (빈 패널)
- [ ] 반응형: 768px 이하 사이드바 토글 버튼

---

## Phase 3 — 목록(List) 연동

### 3-1. API 훅
- [ ] `useListsQuery` — `GET /api/lists`
- [ ] `useCreateListMutation` — `POST /api/lists`
- [ ] `useUpdateListMutation` — `PUT /api/lists/{id}`
- [ ] `useDeleteListMutation` — `DELETE /api/lists/{id}`

### 3-2. 목록 UI 연동
- [ ] `Sidebar` — 실제 API 데이터로 목록 렌더링 (색상 배지 + 이름 + 카운트)
- [ ] 인라인 목록 생성 ("+` 버튼 → 텍스트 입력 → Enter 저장)
- [ ] 목록 컨텍스트 메뉴 (더보기 `…`) — 이름 변경 / 삭제
- [ ] 색상 선택 팝오버 (Apple 7색 팔레트)
- [ ] 아이콘 선택 팝오버 (이모지 세트)
- [ ] `uiStore` — 선택된 목록 ID 상태 관리

---

## Phase 4 — Reminder 기본 기능

### 4-1. API 훅
- [ ] `useRemindersQuery(listId)` — `GET /api/reminders?listId={id}`
- [ ] `useCreateReminderMutation`
- [ ] `useUpdateReminderMutation`
- [ ] `useDeleteReminderMutation`
- [ ] `useToggleCompleteMutation` — `PATCH /api/reminders/{id}/complete`
- [ ] `useToggleFlagMutation` — `PATCH /api/reminders/{id}/flag`

### 4-2. Reminder 목록 UI
- [ ] `ReminderRow` 컴포넌트
  - [ ] 원형 체크박스 (목록 색상 테두리)
  - [ ] 완료 시 체크박스 fill 애니메이션 (300ms)
  - [ ] 완료 후 행 fade-out + height collapse 애니메이션
  - [ ] 제목 텍스트 (완료 시 취소선 + 흐리게)
  - [ ] 메모 미리보기 (1줄, 보조 텍스트)
  - [ ] 마감일 표시 (보조 텍스트)
  - [ ] 우선순위 `!` / `!!` / `!!!` 표시
  - [ ] 호버 시 깃발 버튼 fade-in
  - [ ] 깃발 클릭 시 토글 (`🚩` 활성/비활성)
- [ ] 하단 "새로운 알림" 인라인 입력 컴포넌트 (Enter 저장)
- [ ] 완료된 항목 섹션 접기/펼치기 토글
- [ ] `MainView` — 선택된 목록명 헤더 + 목록 색상 적용

---

## Phase 5 — 스마트 목록 + 검색

### 5-1. 스마트 목록 연동
- [ ] `useRemindersQuery(smart)` — `GET /api/reminders?smart=today|scheduled|all|flagged|completed`
- [ ] `SmartListCard` 클릭 시 해당 스마트 쿼리로 `MainView` 전환
- [ ] 스마트 목록별 뱃지 카운트 실시간 반영
- [ ] `uiStore` — 선택 모드 (목록 ID vs 스마트 타입) 통합 관리

### 5-2. 검색
- [ ] `Sidebar` 상단 검색바 컴포넌트 (돋보기 아이콘 + placeholder "검색")
- [ ] 입력 debounce 300ms 처리
- [ ] `useSearchRemindersQuery(q)` — `GET /api/reminders/search?q=`
- [ ] 검색 결과 뷰 — 목록 구분 없이 플랫 렌더링
- [ ] 키워드 하이라이트 (`<mark>` 또는 span 스타일)
- [ ] 검색어 클리어 버튼 (×)

---

## Phase 6 — 상세 편집 패널 + SubTask

### 6-1. 상세 패널
- [ ] `ReminderRow` 클릭 → `uiStore`에 선택된 Reminder ID 저장
- [ ] `DetailPanel` 슬라이드인 애니메이션 (`translateX`, 250ms ease)
- [ ] 제목 입력 필드 (onBlur 자동 저장)
- [ ] 메모 텍스트에어리어 (onBlur 자동 저장)
- [ ] 마감일 날짜 피커 (native `<input type="date">` 또는 커스텀)
- [ ] 마감 시간 피커 (native `<input type="time">`)
- [ ] 우선순위 세그먼트 버튼 (없음 / ! / !! / !!!)
- [ ] 목록 변경 셀렉트 (소속 목록 이동)
- [ ] 깃발 토글 스위치
- [ ] 패널 닫기 버튼 (×)

### 6-2. SubTask
- [ ] `useSubTaskMutations(reminderId)` 훅 작성
  - [ ] `useCreateSubTaskMutation`
  - [ ] `useUpdateSubTaskMutation`
  - [ ] `useDeleteSubTaskMutation`
- [ ] `SubTaskList` 컴포넌트 (상세 패널 하단)
- [ ] SubTask 행 — 체크박스 + 인라인 제목 편집 + 삭제 버튼
- [ ] "하위 항목 추가" 인라인 입력 (Enter 저장)

---

## Phase 7 — UI 완성도 & 다크모드

### 7-1. 다크모드
- [ ] `prefers-color-scheme` 초기값 자동 감지
- [ ] `themeStore` — `light` / `dark` / `system` 모드 관리 (`localStorage` 저장)
- [ ] 사이드바 하단 다크모드 수동 토글 버튼
- [ ] 전체 컴포넌트 `dark:` Tailwind 클래스 적용 완료

### 7-2. 마이크로 인터랙션
- [ ] 체크박스 fill + collapse 애니메이션 최종 정교화
- [ ] 스마트 목록 카드 hover scale 효과 (`scale-[1.02]`)
- [ ] 사이드바 목록 행 hover 배경 전환
- [ ] 상세 패널 슬라이드인/아웃 (open/close 모두)
- [ ] 인라인 입력 포커스 링 스타일 (Apple 스타일 outline)

### 7-3. 빈 상태 (Empty State)
- [ ] 목록이 없을 때 사이드바 Empty State 메시지
- [ ] Reminder가 없을 때 메인 뷰 Empty State 메시지 + 안내 텍스트
- [ ] 검색 결과 없을 때 Empty State

### 7-4. 오류 처리 & 로딩
- [ ] API 오류 시 toast 알림 컴포넌트
- [ ] 목록 로딩 스켈레톤 (Sidebar)
- [ ] Reminder 목록 로딩 스켈레톤 (MainView)

### 7-5. 전체 QA
- [ ] 라이트 모드 전체 화면 시각 검수
- [ ] 다크 모드 전체 화면 시각 검수
- [ ] 목록 CRUD 흐름 E2E 확인
- [ ] Reminder CRUD + 완료/깃발 토글 E2E 확인
- [ ] 스마트 목록 5종 동작 확인
- [ ] 검색 동작 확인
- [ ] 상세 패널 + SubTask E2E 확인
- [ ] 반응형 (768px 이하) 확인
