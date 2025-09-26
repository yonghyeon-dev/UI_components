# 🚀 h2 브랜치 통합 실행 계획

## 📌 실행 원칙

1. **작은 단위 병합**: 한 번에 하나의 기능만 병합
2. **즉시 리팩토링**: 병합 즉시 UI 중앙화 적용
3. **기능 보존**: 비즈니스 로직은 그대로 유지
4. **지속적 검증**: 각 단계마다 동작 확인

## 🔄 단계별 실행 계획

### 📅 Day 1: 기초 인프라 구축

#### Step 1.1: Dashboard 병합 (2시간)
```bash
# Dashboard 관련 파일만 선택적 체크아웃
git checkout new-weave/h2 -- src/app/dashboard/page.tsx

# 의존성 파일 확인
git checkout new-weave/h2 -- src/components/dashboard/
git checkout new-weave/h2 -- src/stores/dashboard/
git checkout new-weave/h2 -- src/types/dashboard/

# UI 마이그레이션 분석
npm run migrate:analyze src/app/dashboard

# 컴포넌트 설치
npm run check:components
```

**체크리스트**:
- [ ] Dashboard 페이지 병합
- [ ] Dashboard 컴포넌트 병합
- [ ] 하드코딩된 텍스트 → brand.ts
- [ ] 네이티브 HTML → shadcn/ui
- [ ] TypeScript 컴파일 확인

#### Step 1.2: Authentication 시스템 (1시간)
```bash
# 인증 페이지 병합
git checkout new-weave/h2 -- src/app/login/page.tsx
git checkout new-weave/h2 -- src/app/signup/page.tsx

# 인증 관련 컴포넌트
git checkout new-weave/h2 -- src/components/auth/

# UI 중앙화
npm run migrate:analyze src/app/login src/app/signup
```

**체크리스트**:
- [ ] Login 페이지 병합
- [ ] Signup 페이지 병합
- [ ] 폼 컴포넌트 중앙화
- [ ] 에러 메시지 brand.ts 추가
- [ ] 빌드 테스트

### 📅 Day 2: 핵심 비즈니스 기능

#### Step 2.1: Projects 모듈 - 기본 구조 (2시간)
```bash
# Projects 메인 페이지
git checkout new-weave/h2 -- src/app/projects/page.tsx

# Projects 컴포넌트
git checkout new-weave/h2 -- src/components/projects/

# 타입 정의
git checkout new-weave/h2 -- src/types/project.ts
```

**리팩토링 작업**:
```typescript
// brand.ts에 추가
export const projectText = {
  title: { ko: "프로젝트", en: "Projects" },
  newProject: { ko: "새 프로젝트", en: "New Project" },
  projectList: { ko: "프로젝트 목록", en: "Project List" },
  // ... 모든 프로젝트 관련 텍스트
}
```

#### Step 2.2: Projects 모듈 - 상세 기능 (2시간)
```bash
# 프로젝트 상세 페이지
git checkout new-weave/h2 -- src/app/projects/[projectId]/page.tsx
git checkout new-weave/h2 -- src/app/projects/new-projects-page.tsx

# API 라우트
git checkout new-weave/h2 -- src/app/api/projects/
```

**체크리스트**:
- [ ] 동적 라우팅 설정
- [ ] API 엔드포인트 통합
- [ ] 상태 관리 연결
- [ ] UI 컴포넌트 변환

#### Step 2.3: Invoices 모듈 (3시간)
```bash
# Invoices 전체 구조
git checkout new-weave/h2 -- src/app/invoices/
git checkout new-weave/h2 -- src/components/invoices/
git checkout new-weave/h2 -- src/types/invoice.ts
```

**중앙화 작업**:
1. 송장 관련 텍스트 → brand.ts
2. 테이블 컴포넌트 → shadcn/ui Table
3. 폼 컴포넌트 → shadcn/ui Form
4. 버튼 스타일 → Button 컴포넌트

### 📅 Day 3: 고급 기능 및 마무리

#### Step 3.1: AI Assistant (선택적, 4시간)
```bash
# AI Assistant 기본 구조만
git checkout new-weave/h2 -- src/app/ai-assistant/page.tsx
git checkout new-weave/h2 -- src/app/ai-assistant/chat/page.tsx

# API 통합
git checkout new-weave/h2 -- src/app/api/ai-assistant/
```

**주의사항**:
- OpenAI API 키 필요
- 환경변수 설정 확인
- 비용 발생 가능성 고려

#### Step 3.2: 최종 통합 및 정리 (2시간)
```bash
# 전체 프로젝트 UI 분석
npm run migrate:analyze

# 모든 컴포넌트 확인
npm run check:components

# TypeScript 검증
npm run type-check

# 빌드 테스트
npm run build
```

## 🛠️ 각 단계별 UI 중앙화 체크리스트

### 모든 병합 후 필수 작업

1. **텍스트 중앙화**
   ```typescript
   // ❌ Before
   <h1>프로젝트 관리</h1>

   // ✅ After
   import { getProjectText } from '@/config/brand'
   <h1>{getProjectText.title('ko')}</h1>
   ```

2. **컴포넌트 교체**
   ```typescript
   // ❌ Before
   <button className="px-4 py-2">저장</button>

   // ✅ After
   import { Button } from '@/components/ui/button'
   <Button>저장</Button>
   ```

3. **스타일 중앙화**
   ```typescript
   // ❌ Before
   <div className="max-w-7xl mx-auto px-4">

   // ✅ After
   import { layout } from '@/config/constants'
   <div className={layout.container}>
   ```

## 📊 진행 상황 추적

### 병합 상태 대시보드

| 모듈 | 병합 | UI 중앙화 | 테스트 | 완료 |
|-----|------|-----------|--------|------|
| Dashboard | ⏳ | ⏳ | ⏳ | ❌ |
| Auth | ⏳ | ⏳ | ⏳ | ❌ |
| Projects | ⏳ | ⏳ | ⏳ | ❌ |
| Invoices | ⏳ | ⏳ | ⏳ | ❌ |
| AI Assistant | ⏳ | ⏳ | ⏳ | ❌ |

## 🚨 위험 요소 및 대응

### 1. 의존성 충돌
- **문제**: package.json 충돌
- **해결**: 수동으로 의존성 병합, 버전 호환성 확인

### 2. 라우팅 충돌
- **문제**: 동일한 경로 중복
- **해결**: 라우트 우선순위 조정

### 3. 상태 관리 충돌
- **문제**: Store 구조 차이
- **해결**: 점진적 마이그레이션

### 4. API 엔드포인트
- **문제**: 백엔드 연동 필요
- **해결**: Mock API 또는 실제 백엔드 준비

## ✅ 성공 기준

1. **기능 완전성**: h2 브랜치의 모든 핵심 기능 동작
2. **UI 일관성**: 100% 중앙화 시스템 적용
3. **타입 안전성**: TypeScript 에러 0개
4. **빌드 성공**: Production 빌드 성공
5. **성능 기준**: 초기 로드 < 3초

## 🔄 롤백 계획

각 단계마다 태그 생성:
```bash
git tag step-1-dashboard
git tag step-2-auth
git tag step-3-projects
# ...
```

문제 발생 시:
```bash
git reset --hard [previous-tag]
```

---

**예상 완료 시간**: 3일 (총 20-24시간)
**권장 작업 방식**: 단계별 진행, 각 단계 완료 후 커밋 및 푸시
**백업**: 각 주요 단계마다 태그 생성

---

**작성일**: 2025-09-22
**작성자**: Claude Architect