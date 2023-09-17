# 01 MongoDB Atlas | 메인 DB

**There are two types of DB**; Root DB and academy DB
- Root DB(`root-db`)
    - 아카데미 도큐먼트와 사용자(소유자) 도큐먼트가 저장된다.
- Academy DB(`{academyId}-db`)
    - 아카데미 관련 도큐먼트가 저장된다.
        - 학교, 사용자(관리자, 매니저, 멤버), 학기, …

## 데이터 모델 설계
- https://bmrdevteam.github.io/altsis-docs/api/Models.html
- `backend>models` 폴더 내의 각 모델 파일에서 jsdoc으로 문서를 정의한다
- `npm run jsdoc` 실행 시 `backend>docs`에 html 파일이 생성됨 -> 이를 개발 문서 업로드 레포에 업로드한다

# 02 Redis Cloud | 캐시 DB
- 로그인 세션 저장
- 알림 수신 시 실시간 알림을 위한 소켓 정보 저장
- 수강신청 시 실시간 대기번호 전송을 위한 소켓 정보 저장

# 03 AWS S3 | 파일 저장소
- 프로필 사진 
- 기록 파일 
- 아카데미 백업 파일
- 로그 