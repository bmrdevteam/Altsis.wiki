# MongoDB Atlas | 메인 DB

## There are two types of DB; Root DB and academy DB
- Root DB(`root-db`)
    - 아카데미 도큐먼트와 사용자(소유자) 도큐먼트가 저장된다.
- Academy DB(`{academyId}-db`)
    - 아카데미 관련 도큐먼트가 저장된다.
        - 학교, 사용자(관리자, 매니저, 멤버), 학기, …

## 데이터 모델 설계
⚠️ 최신 구조는 `backend>models` 확인
# Redis Cloud | 캐시 DB
## 로그인 세션 
## 소켓 정보

# AWS S3 | 파일 저장소
## Academy의 archive 파일
## 백업 파일
## 로그