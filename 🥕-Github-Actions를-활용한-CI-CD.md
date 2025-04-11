## Github Actions 선정 이유
- 자동 배포 파이프라인 구성

## Workflows
### 자동 배포 파이프라인 구성
**✅ 목적**
- main 브랜치에 푸시 시, 개인 레포지토리로 자동 배포되도록 설정

- Vercel을 통한 프론트엔드 자동 배포 구현
- deploy.yml

### PR Preview 자동 배포 설정
**💡 목적**
- main, develop 브랜치로 향하는 PR 생성 시 미리보기 배포 자동화
- 팀원 간 코드 리뷰 효율성 증대 및 디자인/기능 확인 용이
- vercel 무료 버전 인원 제한 문제로 github pages에서도 자동 배포 설정

- pr-preview-vercel.yml

- pr-preview-github-actions.yml
