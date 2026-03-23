# 한국 계좌 신고 관리자 - MVP PRD

**Project Name**: Korea Account Reporter
**Version**: 1.0 MVP
**Last Updated**: 2026-03-23
**Target User**: 프랑스 거주 한국인 (매년 한국 계좌 신고 필수)

---

## 1. 프로젝트 개요

### 1.1 목적 (Purpose)

프랑스 거주 한국인이 매년 한국에 신고해야 하는 계좌 정보를 웹 기반의 한 곳에서 통합 관리하고, 묶음으로 PDF 다운로드하여 신고 서류 작업을 간소화하는 서비스입니다.

### 1.2 핵심 가치

- **중앙화된 관리**: 모든 계좌 정보를 한 곳에서 관리
- **문서 통합**: 각 계좌별 PDF 저장 및 함께 묶음으로 다운로드
- **시간 절약**: 매년 반복되는 신고 작업 자동화

### 1.3 대상 사용자

- **Primary**: 프랑스 거주 한국인 개인 (매년 계좌 신고자)
- **User Type**: 단일 사용자 (본인만 사용)
- **Expected Users**: MVP 단계 - 1명 (개발자 본인)
- **Frequency**: 연 1회 신고 시즌에 집중 사용

### 1.4 MVP 범위

프로젝트 성공에 필수적인 최소 기능만 포함:

1. 계좌 정보 입력/수정/삭제
2. 계좌별 PDF 파일 관리 (업로드/다운로드)
3. 계좌 목록 조회
4. 선택 계좌들의 통합 PDF 다운로드
5. 기본 인증 (로그인/로그아웃)

---

## 2. 기능 명세 (Features)

### F001: 사용자 인증

**설명**: 단일 사용자를 위한 기본 로그인/로그아웃 기능

**세부 요구사항**:
- 이메일과 비밀번호 기반 로그인
- 로그인 상태 유지 (세션 관리)
- 로그아웃 기능
- 비인증 사용자는 계좌 관리 페이지 접근 불가

**관련 페이지**: 로그인, 메인 대시보드

---

### F002: 계좌 정보 입력 (Create)

**설명**: 신규 계좌 정보를 등록

**세부 요구사항**:
- 필수 입력 필드:
  - 계좌명 (Account Name) - 문자열, 최대 100자
  - 현재 잔액 (Current Balance) - 숫자
  - 개설일 (Opening Date) - 날짜
  - 종료일 (Closing Date) - 날짜 (선택사항)
  - 비고 (Notes) - 문자열, 최대 500자 (선택사항)
- 입력 폼 검증 (Zod 스키마)
- 성공/실패 메시지 표시
- 입력 후 계좌 목록으로 자동 이동

**관련 페이지**: 계좌 등록

---

### F003: 계좌 정보 수정 (Update)

**설명**: 기존 계좌 정보를 수정

**세부 요구사항**:
- 계좌 선택 후 수정 가능
- F002의 모든 필드 수정 가능
- 기존 값 프리필 표시
- 수정 전후 변경사항 확인
- 성공/실패 메시지 표시

**관련 페이지**: 계좌 상세 및 수정

---

### F004: 계좌 정보 삭제 (Delete)

**설명**: 계좌 정보 삭제

**세부 요구사항**:
- 삭제 전 확인 다이얼로그 표시
- 계좌 삭제 시 관련 PDF 파일도 함께 삭제
- 삭제 완료 후 목록 페이지로 이동
- 실수로 삭제한 경우 복구 불가 안내

**관련 페이지**: 계좌 목록, 계좌 상세

---

### F005: 계좌 목록 조회 (List)

**설명**: 등록된 모든 계좌를 테이블 형식으로 조회

**세부 요구사항**:
- 계좌명, 잔액, 개설일, 종료일 표시
- 테이블 컬럼: 계좌명, 잔액, 개설일, 종료일, 작업 (보기/수정/삭제)
- 계좌가 없을 때 빈 상태 UI 표시
- 각 행에 "보기", "수정", "삭제" 버튼
- 반응형 디자인 (모바일 접근 고려)

**관련 페이지**: 메인 대시보드

---

### F006: 계좌별 PDF 파일 업로드

**설명**: 각 계좌에 관련 PDF 문서 업로드

**세부 요구사항**:
- 파일 타입 검증 (.pdf만 허용)
- 파일 크기 제한 (최대 10MB)
- Supabase Storage에 저장
- 파일명 자동 생성 (계좌ID_파일명)
- 한 계좌에 여러 파일 업로드 가능
- 업로드 진행 상황 표시

**관련 페이지**: 계좌 상세

---

### F007: 계좌별 PDF 파일 관리

**설명**: 업로드된 PDF 파일 조회 및 삭제

**세부 요구사항**:
- 계좌별 업로드된 파일 목록 표시
- 파일 다운로드 가능
- 파일 삭제 버튼
- 파일 크기, 업로드 일시 표시
- 파일이 없을 때 안내 메시지 표시

**관련 페이지**: 계좌 상세

---

### F008: 개별 PDF 다운로드

**설명**: 업로드된 개별 PDF 파일 다운로드

**세부 요구사항**:
- 계좌 상세 페이지에서 파일 다운로드 버튼
- Supabase Storage에서 파일 직접 다운로드
- 파일명 유지 (원본 파일명)
- 다운로드 실패 시 에러 메시지 표시

**관련 페이지**: 계좌 상세

---

### F009: 선택 계좌 통합 PDF 생성 및 다운로드

**설명**: 선택한 여러 계좌의 정보와 PDF를 하나의 PDF로 묶어서 다운로드

**세부 요구사항**:
- 계좌 목록에서 체크박스로 다중 선택 가능
- "선택 항목 PDF 다운로드" 버튼
- 생성 PDF 구성:
  - 커버 페이지 (생성 날짜, 계좌 개수)
  - 각 계좌별 요약 (계좌명, 잔액, 개설일, 종료일, 비고)
  - 각 계좌별 첨부 PDF 포함
  - 목차 자동 생성
- PDF 라이브러리: pdfkit 또는 jsPDF
- 생성 완료 후 자동 다운로드
- 생성 중 로딩 표시

**관련 페이지**: 메인 대시보드

---

### F010: 사용자 프로필 (Basic)

**설명**: 기본적인 사용자 정보 조회

**세부 요구사항**:
- 로그인한 사용자의 이메일 표시
- 로그아웃 버튼
- 향후 확장 가능한 구조

**관련 페이지**: 헤더/네비게이션

---

---

## 3. 메뉴 구조 (Navigation)

### 3.1 상단 네비게이션 (Header)

```
┌─────────────────────────────────────────────────────────┐
│ 한국 계좌 신고 관리자    [Dashboard] [Profile] [Logout] │
└─────────────────────────────────────────────────────────┘
```

**메뉴 항목**:
- **Logo/Title**: 한국 계좌 신고 관리자 (홈으로 이동)
- **Dashboard** → 메인 대시보드 (계좌 목록)
- **Profile** → 프로필 페이지 (F010 관련)
- **Logout** → 로그아웃 (F001)

### 3.2 비인증 사용자 네비게이션

```
┌─────────────────────────────────────────────────────────┐
│ 한국 계좌 신고 관리자                   [Login] [About]  │
└─────────────────────────────────────────────────────────┘
```

**메뉴 항목**:
- **Logo/Title**: 한국 계좌 신고 관리자
- **Login** → 로그인 페이지 (F001)
- **About** → 소개 페이지 (정적)

---

## 4. 페이지 구조 (Pages)

### 4.1 홈페이지 (/)

**설명**: 서비스 소개 및 진입점

**기능**:
- 서비스 소개 텍스트
- 주요 기능 소개 (마크다운/카드)
- 로그인 버튼 (비인증 사용자) 또는 대시보드로 리다이렉트 (인증 사용자)

**관련 기능**: -

---

### 4.2 로그인 페이지 (/login)

**설명**: 사용자 인증

**기능**:
- 이메일 입력 필드
- 비밀번호 입력 필드
- "로그인" 버튼
- 폼 검증 (Zod)
- 로그인 실패 시 에러 메시지
- 비인증 사용자만 접근 가능

**관련 기능**: F001 (사용자 인증)

---

### 4.3 메인 대시보드 (/dashboard)

**설명**: 계좌 목록 및 관리 중심 페이지

**기능**:
- 등록된 계좌 목록 표시 (테이블) - **F005**
- 계좌별 행: 계좌명, 잔액, 개설일, 종료일, 작업(보기/수정/삭제)
- 각 행에 체크박스 (다중 선택) - **F009 관련**
- "새 계좌 추가" 버튼 → 계좌 등록 페이지로 이동
- "선택 항목 PDF 다운로드" 버튼 (선택된 항목이 있을 때만 활성) - **F009**
- 계좌가 없을 때: "등록된 계좌가 없습니다" 메시지 + "새 계좌 추가" 버튼
- 반응형 테이블 (모바일 스크롤 지원)
- 인증된 사용자만 접근 가능

**관련 기능**: F001, F005, F009

---

### 4.4 계좌 등록 페이지 (/accounts/new)

**설명**: 신규 계좌 정보 입력

**기능**:
- 계좌 정보 입력 폼 - **F002**
  - 계좌명 (필수)
  - 현재 잔액 (필수)
  - 개설일 (필수)
  - 종료일 (선택)
  - 비고 (선택)
- Zod 검증
- "저장" 버튼
- "취소" 버튼 (대시보드로 이동)
- 성공 메시지 후 대시보드로 리다이렉트
- 인증된 사용자만 접근 가능

**관련 기능**: F001, F002

---

### 4.5 계좌 상세 및 수정 페이지 (/accounts/[id])

**설명**: 계좌 정보 조회, 수정, PDF 관리

**기능**:

**영역 1: 계좌 정보 (수정 가능)**
- 계좌명, 잔액, 개설일, 종료일, 비고 표시 - **F003, F005**
- "수정" 버튼 → 폼으로 전환
- 수정 폼에서 "저장" 또는 "취소" 버튼
- 변경사항 저장 후 성공 메시지 표시

**영역 2: PDF 파일 관리**
- 업로드된 파일 목록 표시 - **F007**
  - 파일명, 파일 크기, 업로드 날짜
  - 다운로드 버튼 - **F008**
  - 삭제 버튼 (삭제 확인 다이얼로그)
- PDF 파일 업로드 구역 - **F006**
  - 드래그 앤 드롭 또는 파일 선택 버튼
  - 업로드 진행 바
  - 파일 타입 검증 (.pdf만)
  - 파일 크기 제한 (10MB)

**영역 3: 작업**
- "삭제" 버튼 - **F004**
  - 삭제 확인 다이얼로그 표시
  - 삭제 시 모든 PDF 파일도 함께 삭제
  - 삭제 완료 후 대시보드로 리다이렉트

**기타**
- 뒤로 가기 버튼 (대시보드로 이동)
- 인증된 사용자만 접근 가능

**관련 기능**: F001, F003, F004, F005, F006, F007, F008

---

### 4.6 프로필 페이지 (/profile)

**설명**: 사용자 정보 및 계정 관리

**기능**:
- 사용자 이메일 표시 - **F010**
- 로그아웃 버튼 - **F001**
- 인증된 사용자만 접근 가능

**관련 기능**: F001, F010

---

---

## 5. 기술 스택 (Tech Stack)

### 5.1 필수 기술

| 분류 | 기술 | 버전 | 용도 |
|------|------|------|------|
| **Framework** | Next.js | 15.5.3 | App Router + Server Actions |
| **Runtime** | React | 19.1.0 | UI 렌더링 |
| **Language** | TypeScript | 5.x | 타입 안정성 |
| **Styling** | TailwindCSS | v4 | 스타일링 |
| **UI Components** | shadcn/ui | latest | 기본 컴포넌트 |
| **Forms** | React Hook Form | latest | 폼 관리 |
| **Validation** | Zod | latest | 스키마 검증 |
| **Database** | Supabase | latest | PostgreSQL + Auth |
| **Storage** | Supabase Storage | latest | PDF 파일 저장 |
| **PDF Generation** | pdfkit 또는 jsPDF | latest | PDF 생성 및 합치기 |
| **Icons** | Lucide Icons | latest | 아이콘 |

### 5.2 선택 기술 (MVP 이후)

- 상태 관리: TanStack Query (필요시)
- 분석: Vercel Analytics (배포 후)
- 모니터링: Sentry (에러 추적)

---

## 6. 데이터 모델 (Database Schema)

### 6.1 Users 테이블

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**설명**: 사용자 계정 정보

---

### 6.2 Accounts 테이블

```sql
CREATE TABLE accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  account_name VARCHAR(100) NOT NULL,
  current_balance DECIMAL(15, 2) NOT NULL,
  opening_date DATE NOT NULL,
  closing_date DATE,
  notes TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**설명**: 계좌 정보
**제약**: user_id로 각 사용자의 계좌 격리

---

### 6.3 Files 테이블

```sql
CREATE TABLE files (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  account_id UUID NOT NULL REFERENCES accounts(id) ON DELETE CASCADE,
  file_name VARCHAR(255) NOT NULL,
  file_size INT NOT NULL,
  file_path VARCHAR(255) NOT NULL,
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**설명**: 계좌별 업로드된 파일 메타데이터
**제약**: account_id로 계좌와 연결

---

## 7. API 명세 (Server Actions)

### 7.1 인증 관련

**Login**
- 엔드포인트: `loginUser(email, password)`
- 반환: { success: boolean, user?: User, error?: string }

**Logout**
- 엔드포인트: `logoutUser()`
- 반환: { success: boolean }

---

### 7.2 계좌 관련

**Create Account**
- 엔드포인트: `createAccount(accountData)`
- 입력: { accountName, currentBalance, openingDate, closingDate?, notes? }
- 반환: { success: boolean, account?: Account, error?: string }

**Get Accounts**
- 엔드포인트: `getAccounts()`
- 반환: { accounts: Account[], error?: string }

**Get Account (단일)**
- 엔드포인트: `getAccount(accountId)`
- 반환: { account?: Account, error?: string }

**Update Account**
- 엔드포인트: `updateAccount(accountId, accountData)`
- 입력: { accountName?, currentBalance?, openingDate?, closingDate?, notes? }
- 반환: { success: boolean, account?: Account, error?: string }

**Delete Account**
- 엔드포인트: `deleteAccount(accountId)`
- 반환: { success: boolean, error?: string }

---

### 7.3 파일 관련

**Upload File**
- 엔드포인트: `uploadFile(accountId, file)`
- 입력: FormData with file
- 반환: { success: boolean, file?: File, error?: string }

**Get Files (계좌별)**
- 엔드포인트: `getFiles(accountId)`
- 반환: { files: File[], error?: string }

**Delete File**
- 엔드포인트: `deleteFile(fileId)`
- 반환: { success: boolean, error?: string }

---

### 7.4 PDF 생성 관련

**Generate Combined PDF**
- 엔드포인트: `generateCombinedPDF(accountIds: string[])`
- 입력: 선택된 계좌 ID 배열
- 반환: PDF Blob (자동 다운로드)
- 처리: 계좌 정보 + 각 계좌의 PDF 파일 포함

---

## 8. 보안 고려사항

### 8.1 인증 및 인가

- **Supabase Auth**: 기본 로그인/로그아웃
- **RLS (Row-Level Security)**: 사용자별 데이터 격리
- **Server Actions**: 서버에서 인증 검증

### 8.2 파일 보안

- **파일 타입 검증**: .pdf만 허용
- **파일 크기 제한**: 최대 10MB
- **스토리지 보안**: Supabase Storage의 RLS 적용
- **파일명 처리**: 자동 생성으로 경로 조작 방지

### 8.3 데이터 보호

- **HTTPS**: 배포 환경에서 강제
- **CORS**: Supabase 도메인만 허용
- **환경변수**: 민감 정보 (.env.local)로 관리

---

## 9. 프로젝트 구조 (Directory Structure)

```
src/
├── app/
│   ├── (auth)/                 # 인증 관련 라우트 그룹
│   │   ├── login/
│   │   │   └── page.tsx       # 로그인 페이지 (F001)
│   │   └── signup/
│   │       └── page.tsx       # 회원가입 페이지 (추가)
│   ├── (dashboard)/            # 대시보드 관련 라우트 그룹
│   │   ├── dashboard/
│   │   │   └── page.tsx       # 메인 대시보드 (F005, F009)
│   │   ├── accounts/
│   │   │   ├── new/
│   │   │   │   └── page.tsx   # 계좌 등록 (F002)
│   │   │   └── [id]/
│   │   │       └── page.tsx   # 계좌 상세 및 수정 (F003-F008)
│   │   └── profile/
│   │       └── page.tsx       # 프로필 페이지 (F010)
│   ├── page.tsx               # 홈페이지 (/)
│   ├── layout.tsx             # 루트 레이아웃
│   └── globals.css            # 전역 스타일
├── components/
│   ├── ui/                    # shadcn/ui 컴포넌트
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── form.tsx
│   │   ├── input.tsx
│   │   ├── dialog.tsx
│   │   ├── table.tsx
│   │   └── ...
│   ├── layout/
│   │   ├── header.tsx         # 상단 네비게이션 (F001, F010)
│   │   ├── footer.tsx
│   │   └── container.tsx
│   ├── forms/
│   │   ├── login-form.tsx     # 로그인 폼 (F001)
│   │   ├── account-form.tsx   # 계좌 폼 (F002, F003)
│   │   └── file-upload.tsx    # 파일 업로드 (F006)
│   └── account/
│       ├── account-list.tsx   # 계좌 목록 (F005, F009)
│       ├── account-card.tsx   # 계좌 카드
│       ├── file-list.tsx      # 파일 목록 (F007)
│       └── combined-pdf-btn.tsx # 통합 PDF 버튼 (F009)
├── lib/
│   ├── utils.ts               # 공통 유틸리티
│   ├── env.ts                 # 환경변수 검증
│   ├── supabase.ts            # Supabase 클라이언트
│   ├── pdf-generator.ts       # PDF 생성 유틸리티 (F009)
│   ├── types/
│   │   ├── auth.ts            # 인증 타입
│   │   ├── account.ts         # 계좌 타입
│   │   └── file.ts            # 파일 타입
│   ├── schemas/
│   │   ├── auth.ts            # 로그인 스키마 (F001)
│   │   └── account.ts         # 계좌 스키마 (F002, F003)
│   ├── actions/
│   │   ├── auth-actions.ts    # 인증 Server Actions (F001)
│   │   ├── account-actions.ts # 계좌 Server Actions (F002-F005)
│   │   ├── file-actions.ts    # 파일 Server Actions (F006-F008)
│   │   └── pdf-actions.ts     # PDF Server Actions (F009)
│   └── hooks/
│       ├── use-auth.ts
│       └── use-accounts.ts
└── constants/
    └── config.ts              # 상수 설정
```

---

## 10. 개발 로드맵 (Implementation Order)

### Phase 1: 기초 구축 (Week 1)

- [ ] Supabase 프로젝트 설정
- [ ] DB 스키마 생성 (Users, Accounts, Files)
- [ ] 프로젝트 구조 생성
- [ ] UI 컴포넌트 기본 설정

### Phase 2: 인증 구현 (Week 1-2)

- [ ] F001: 로그인/로그아웃 (Supabase Auth)
- [ ] 로그인 페이지 구현
- [ ] 인증 미들웨어 설정

### Phase 3: 계좌 관리 기본 (Week 2-3)

- [ ] F002: 계좌 등록
- [ ] F005: 계좌 목록 조회
- [ ] 메인 대시보드 구현
- [ ] F003: 계좌 수정
- [ ] F004: 계좌 삭제

### Phase 4: 파일 관리 (Week 3-4)

- [ ] F006: PDF 파일 업로드 (Supabase Storage)
- [ ] F007: 파일 목록 관리
- [ ] F008: 개별 파일 다운로드
- [ ] 계좌 상세 페이지 완성

### Phase 5: 통합 PDF 생성 (Week 4-5)

- [ ] F009: 통합 PDF 생성 및 다운로드
- [ ] 다중 선택 UI 구현
- [ ] PDF 라이브러리 통합 (pdfkit)

### Phase 6: 최적화 및 배포 (Week 5)

- [ ] UI/UX 개선
- [ ] 에러 처리 및 유효성 검증 강화
- [ ] 반응형 디자인 테스트
- [ ] Vercel 배포

---

## 11. 성공 기준 (Success Criteria)

### 기능적 요구사항

- [x] 모든 CRUD 기능 동작 (F002-F005)
- [x] 파일 업로드/다운로드 정상 작동 (F006-F008)
- [x] 통합 PDF 생성 및 다운로드 성공 (F009)
- [x] 로그인/로그아웃 기능 정상 작동 (F001)

### 품질 기준

- [x] TypeScript 타입 안정성 100%
- [x] Zod 검증으로 입력값 검증
- [x] 모바일 반응형 디자인
- [x] 에러 처리 및 사용자 피드백

### 배포 기준

- [x] Vercel 배포 성공
- [x] Supabase 연결 확인
- [x] 환경변수 설정 완료
- [x] HTTPS 적용

---

## 12. 향후 확장 기능 (Post-MVP)

### Phase 2: 기능 확장

1. **데이터 내보내기**: Excel, CSV 형식 지원
2. **계좌 검색/필터링**: 날짜 범위, 잔액 범위
3. **타임라인 뷰**: 계좌 개설/종료 타임라인 시각화
4. **계좌 통계**: 총 잔액, 활성 계좌 수 등
5. **다국어 지원**: 프랑스어 UI

### Phase 3: 고급 기능

1. **자동 PDF 생성**: 매년 자동으로 신고용 PDF 생성
2. **클라우드 백업**: 자동 백업 기능
3. **공유 기능**: 회계사와 문서 공유 (제한된 접근)
4. **알림**: 신고 기간 도래 시 알림

---

## 13. 검증 체크리스트

### ✅ 기능 정합성 검증

| 기능 ID | 기능명 | 페이지 | 메뉴 | 상태 |
|---------|--------|--------|------|------|
| F001 | 사용자 인증 | 로그인, 프로필 | Header (Logout) | ✅ |
| F002 | 계좌 등록 | 계좌 등록 | Dashboard | ✅ |
| F003 | 계좌 수정 | 계좌 상세 | - | ✅ |
| F004 | 계좌 삭제 | 계좌 상세, 대시보드 | - | ✅ |
| F005 | 계좌 목록 | 메인 대시보드 | Dashboard | ✅ |
| F006 | PDF 업로드 | 계좌 상세 | - | ✅ |
| F007 | 파일 관리 | 계좌 상세 | - | ✅ |
| F008 | PDF 다운로드 | 계좌 상세 | - | ✅ |
| F009 | 통합 PDF | 메인 대시보드 | Dashboard | ✅ |
| F010 | 사용자 프로필 | 프로필 | Header (Profile) | ✅ |

### ✅ 페이지 완성도

| 페이지 | URL | 기능 | 상태 |
|--------|-----|------|------|
| 홈페이지 | / | 서비스 소개 | ✅ |
| 로그인 | /login | F001 | ✅ |
| 메인 대시보드 | /dashboard | F001, F005, F009 | ✅ |
| 계좌 등록 | /accounts/new | F001, F002 | ✅ |
| 계좌 상세 | /accounts/[id] | F001, F003-F008 | ✅ |
| 프로필 | /profile | F001, F010 | ✅ |

### ✅ 메뉴 구조 검증

- [x] 모든 메뉴 항목이 실제 페이지로 연결
- [x] 인증 상태별 네비게이션 분리
- [x] 모든 페이지가 메뉴에서 접근 가능

### ✅ 누락 및 고아 항목 검증

- [x] 기능 명세의 모든 F-ID가 페이지에 구현
- [x] 모든 페이지가 기능 명세와 연결
- [x] 고아 메뉴 항목 없음
- [x] 고아 페이지 없음

---

## 14. 참고 문서

- **프로젝트 구조**: docs/guides/project-structure.md
- **React Hook Form 가이드**: docs/guides/forms-react-hook-form.md
- **Next.js 15 가이드**: docs/guides/nextjs-15.md
- **스타일링 가이드**: docs/guides/styling-guide.md
- **컴포넌트 패턴**: docs/guides/component-patterns.md

---

**문서 작성 완료**: 2026-03-23
**MVP 버전**: 1.0
**개발 예상 기간**: 4-5주 (1인 개발)
