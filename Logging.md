# 관련 모듈
`winston`, `winston-daily-rotate-file`, `morgan`, `s3-streamlogger-daily`

# 로컬 환경에서의 로깅
- `backend>logs` 폴더에 로그 파일 생성됨

# 배포 환경에서의 로깅
- AWS S3의 로그 버킷에 로그 파일 생성됨
- `raw` 폴더에 실시간 로그 기록됨
    - 실시간 로그 파일 이름은 서버가 실행된 시간으로, 실제 서버가 기록되는 시간과는 무관하다
- 매일 자정에 AWS Lambda 스케줄러가 실행되어 전날 로그를 `archived` 폴더로 옮긴다
    - ex) 2023년 1월 10일에 기록된 로그는 2023년 1월 11일 자정에 `archived/2023-01-10` 폴더로 옮겨진다
 
# 로그 구성
요청 시각, http, http 버전, ip 주소, user.academyId, user._id, method(POST, GET, ...), url, req.body, res.status, response time(ms), referrer, user agent
