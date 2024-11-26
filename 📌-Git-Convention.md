- ### Commit Convention

| 커밋 태그   | 설명       |
|-----------|-------------|
| feat     | 새로운 기능 추가   |
| fix     | 버그 수정   |
| docs     | 문서 추가/수정   |
| style     | 코드 포맷팅, 세미콜론 누락 등 (코드 변경 X)  |
| refactor     | 코드 리팩토링     |
| test     | 테스트 코드 추가/수정   |
| comment    | 필요한 주석 추가/수정   |
| chore     | 빌드 작업, 패키지 매니저 설정 등   |
| setting     | 개발 환경 셋팅   |

```
< Commit Message 예시 >

# 기능 추가
feat: 회원가입 유효성 검사 추가

# 버그 수정
fix: 모바일에서 버튼 크기 깨지는 현상 수정

# 문서 수정
docs: README 배포 가이드 추가

# 코드 스타일 변경
style: 들여쓰기 2칸으로 통일

# 리팩토링
refactor: 중복 코드 유틸 함수로 분리

# 테스트
test: 회원가입 컴포넌트 테스트 추가

# 주석
comment: 상세페이지에 대한 설명 주석 추가

# 기타 설정
chore: eslint 설정 업데이트
```

- ### Branch Convention

```
main : 최종 배포 브랜치

develop : 기능 개발 환경 브랜치

feature/페이지or기능 : 맡은 페이지 or 기능 단위의 브랜치
ex) feature/auth, feature/mypage, feature/review,
```

