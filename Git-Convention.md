- 브랜치: main, hotfix, release, develop, feature
  - 첫 배포 전까지는 develop 없이 진행
- 브랜치명: feature/#<이슈>[-코멘트]
- feature -> develop : squash merge
- PR 전 rebase
- 커밋 유형
  - FEAT : 새로운 기능의 추가
  - FIX: 버그 수정
  - DOCS: 문서 수정
  - STYLE: 스타일 관련 기능(코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
  - REFACTOR: 코드 리펙토링
  - TEST: 테스트 코트, 리펙토링 테스트 코드 추가
  - CHORE: 빌드 업무 수정, 패키지 매니저 수정(ex .gitignore 수정 같은 경우)
  - RENAME: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
  - REMOVE: 파일을 삭제하는 작업만 수행한 경우



