## Branch Strategy

### 메인 브랜치
- **`main`**: 최종 배포 브랜치
- **`dev`**: 기능 개발 통합 브랜치

### 기능별 브랜치
- **형식**: `feature/페이지-or-기능`
- **예시**:
  - `feature/auth`
  - `feature/mypage`
  - `feature/review`

### 브랜치 병합 규칙
1. `feature` 브랜치에서 작업 완료 후 `dev`로 PR 생성
2. 코드 리뷰 후 승인된 PR만 `dev`로 병합
3. 배포 준비가 완료되면 `dev`에서 `main`으로 병합
