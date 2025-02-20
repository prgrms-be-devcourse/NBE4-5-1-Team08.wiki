- **GitHub Flow 방식**
    1. **Branch 생성**
        - 새로운 기능이나 버그 수정을 위해 새로운 브랜치를 생성
        - 명령어: `git checkout -b {feature/이슈번호}`
        
        > 예: git checkout -b feature/4
        
    2. **Commit 작성**
        - 커밋 전 `CTRL + ALT + L` 적용 (코드 포맷팅 정리)
        - 브랜치에서 변경 사항을 커밋으로 저장
        - 명령어: `git add .` → `git commit -m "내용"`
        
        > 📌 Commit 메시지 컨벤션
        > 
        > 1. `feat`: 새로운 기능 추가
        > 2. `fix`: 버그 수정
        > 3. `docs`: 문서 수정
        > 4. `refactor`: 코드 리팩토링
        > 5. `style`: 코드 스타일 변경 (기능 변경 없음)
        > 6. `chore`: 기타 변경 사항 
        > 예 : `git commit -m “feat : 주문 추가 기능 구현"`

    3. **Pull Request(PR) 생성**
        - 변경 사항을 main 브랜치로 병합하기 위해 PR을 생성
        - 명령어: `git push origin {feature/이슈번호}` 후 GitHub에서 PR 생성
        
        > 📌 PR 규칙
        > 
        > 1. Merge 전 2명 이상 승인 필요
        > 2. PR 설명에 구현한 기능 간단히 작성
        > 3. PR 전 rebase 확인 필수
    4. 리뷰 및 피드백
    5. develop 병합 (Merge)
        - PR이 승인되면 변경 사항을 main 브랜치로 병합.
        - 명령어: `git checkout main` → `git merge {feature/이슈번호}`