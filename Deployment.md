# 배포 설계 | AWS

## 클라이언트 배포
- AWS S3
- AWS CloudFront
- AWS Route53
- AWS Certificate Manager(ACM)
    - https 통신을 위한 SSL 인증서 발급

## 서버 배포
- AWS EC2
- AWS ALB(Application Load Balancer)
    - https 통신을 위해 적용함
- AWS Route53
    - 서브도메인으로 서버 주소 할당

# CI/CD | Gihub Actions
## 배포용 Access Token을 발급받고 Github secret에 등록 방법
1. Personal Access Token 생성:
  - GitHub 계정으로 로그인합니다.
  - 오른쪽 상단의 프로필 사진을 클릭하고, "Settings"로 이동합니다.
  - 왼쪽 메뉴에서 "Developer settings" 아래의 "Personal access tokens"을 선택합니다.
  - "Generate token"을 클릭하고 필요한 권한을 선택합니다.
  - 배포에 필요한 권한을 선택해야 하며, worlflow, write:packages, delete:packages를 선택합니다.
  - 토큰을 생성하고 안전한 장소에 복사합니다.
2. GitHub Secrets에 등록:
  - 레포지토리로 이동하여 "Settings"를 클릭합니다.
  - 왼쪽 메뉴에서 "Secrets"를 선택하고, "New repository secret"을 클릭하여 새로운 시크릿을 추가합니다.
  - 시크릿 이름(GHCR_TOKEN_아이디)을 지정하고, 앞서 생성한 Personal Access Token 값을 입력합니다.
## 클라이언트 배포 자동화
- See `.github > workflows > frontend-pipeline.yml`
- frontend 브랜치에 push가 일어나면 배포가 시작됨
- CI/CD
    1. Github container registry에서 캐시 받아옴
    2. Github secrets에 저장된 값으로 .env파일 생성
    3. 모듈 설치 후 빌드
    4. 빌드 파일 s3 클라이언트 배포용 버켓에 업로드
    5. 슬랙 알림

## 서버 배포 자동화
- See `.github > workflows > backend-pipeline.yml`
- backend 브랜치에 push가 일어나면 배포가 시작됨
- CI
    1. GitHub 컨테이너 레지스트리에 로그인
    2. Github secrets에 저장된 값으로 .env파일 생성
    3. `bakcend>Dockerfile`로 Docker image 빌드하고 Github container registry에 push
    4. 슬랙 알림
- CD
    1. action runner로 등록된 ec2에서 실행됨
    2. Github container registry에 로그인 후 Docker image pull
    3. Docker container 실행
        - `--restart on-failure` 옵션으로 서버가 다운됐을 때 자동으로 재실행되도록 설정
    4. 슬랙 알림
