# 1. Git Rules

## (1) Commit Message

```
[Tag] message #issue.no
```

### Tag

- `feat` : 새로운 기능에 대한 커밋
- `fix` : 버그 수정에 대한 커밋
- `build` : 빌드 관련 파일 수정에 대한 커밋
- `chore` : 그 외 자잘한 수정에 대한 커밋
- `ci`: CI 관련 설정 수정에 대한 커밋
- `docs` : 도큐먼트에 수정에 대한 커밋
- `style` : 코드 문법 또는 포맷에 대한 수정에 대한 커밋
- `refactor` : 코드 리팩토링에 대한 커밋
- `test` : 테스트 코드 수정에 대한 커밋

### Message

- Language: 한글, 영어 모두 가능
- 구현, 변경 사항 자유롭게 작성

## (2) PR

- 2명 이상 approve하면 PR 날린 사람이 직접 머지
- Review 자율적으로 진행

### PR, Commit 체크리스트

- [ ]  `console.log` 지우고 올리기
- [ ]  .env파일, node_modules 올리지 않기
- [ ]  IP, PORT, SECRET KEY 등 → .env파일에 넣기
- [ ]  주석 밴

## (3) 브랜치 관리

1. main → 배포할때만
2. dev
    1. feat: 새로운 기능 구현
        
        ex. dev/feat/login
        
    2. env: 환경설정 및 변경
    3. fix: 버그 수정

- 각자 브랜치에서 개발을 한 뒤 dev브랜치에 PR를 날림
- origin dev에 merge
    - 배포하고 싶을 때 dev를 main에 merge

# 2. Work Time

- 최소 1시간에 한번 10분 휴식
- 코어타임 이후의 작업은 자율
- 존댓말 금지!!

# 3. 진행 방식

- 모여서 각자 코딩 + 소통

# 4. 리더

**→ 김민석**

- 리더가 하라는 대로 안하면 제적