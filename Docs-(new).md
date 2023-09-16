# Backend REAME.md

이 리드미는 백엔드 구조와 설치 가이드라인을 설명합니다.


## 사용 기술

**서버 개발**

- **Node.js**

**데이터베이스**

- **MongoDB Cloud**: 메인 DB입니다.
  - 학교 데이터는 관계가 많아서 sql이 적합할 수 있지만 서비스의 가장 큰 특징인 커스터마이징 기능을 살리기 위해서는 객체 형태로 저장할 수 있는 MongoDB가 적합하다고 판단했습니다. 
- **Redis Cloud**: 일시적이고 빠르게 가져와야 하는 데이터를 저장합니다.
  - 로그인 세션 저장
  - 알림 수신 시 실시간 알림을 위한 소켓 정보 저장
  - 수강신청 시 실시간 대기번호 전송을 위한 소켓 정보 저장

**파일 저장소**

- **AWS S3**
  - 프로필 사진 버킷
    - `/original/` 경로에 프로필 사진 업로드되면 AWS Lambda가 트리거되어 사진을 리사이징하고 `/thumb/` 경로에 저장됩니다.
  - 아카데미 파일 버킷
    - 학생 기록(archive) 파일 저장 
    - 백업 파일 저장
  - 로깅 버킷
    - `/raw/` 경로에 배포 환경 로그가 실시간으로 저장됩니다.
    -  정각이 되면 AWS Lambda가 트리거되어 전날의 로그를 `/yyyy-mm-dd/` 경로로 옮깁니다.

**배포 환경**

- **AWS S3**: 클라이언트가 빌드되어 배포됩니다.
- **AWS CloudFront**: 클라이언트에 도메인 주소를 적용해고 https 통신을 적용하기 위해 사용합니다. 
  - 캐싱으로 속도 향상에 이점을 줄 수 있지만 현재는 변경사항을 바로 적용하기 위해 적용하지 않았습니다.
- **AWS EC2, Docker**: EC2 인스턴스에 Docker로 서버 컨테이너가 실행됩니다.
- **ALB**: https 통신을 적용하기 위해 사용합니다. 
  - Auto Scaling도 고려했으나 적용하지 않았습니다.

**배포 자동화**

- **Github Actions**: dev 브랜치에서 backend, frontend 브랜치를 생성한 후 푸쉬하면 각각 클라이언트, 서버가 배포된 후 슬랙에 알림을 전송합니다.

## 실행 가이드라인

### 환경 설정

프로젝트를 실행하려면 다음 환경 변수를 설정해야 합니다. 관리자에게 키를 받거나 새로 설정하세요.

```yaml
URL: cors 설정을 위한 클라이언트 주소
SERVER_PORT: 서버를 실행할 포트

DB_URL: MongoDB 클러스터 연결 URI
REDIS_URL: Redis 연결 URI
session_key: 세션 저장에 사용할 암호키

GOOGLE_CLIENT_ID: 
- 구글 로그인에 사용되는 client ID (구글 클라우드에서 생성)

# S3에 프로필 사진을 저장하기 위한 환경 변수
s3_accessKeyId: AWS S3 업로드 권한을 가진 IAM의 keyId
s3_secretAccessKey: secretAccessKey
s3_region: s3 region
s3_bucket: 버킷명

# S3에 파일을 저장하기 위한 환경 변수
s3_accessKeyId2: AWS S3 업로드 권한을 가진 IAM의 keyId
s3_secretAccessKey2: secretAccessKey
s3_bucket2: 버킷명

# s3에 로그를 저장하기 위한 환경 변수
s3_bucket3: 버킷명

# 수강 정보의 평가 정보를 암호화하기 위한 환경 변수 (mongoose-encryption)
ENCKEY_E: 공개키
SIGKEY_E: 비밀키

# 학생 기록 정보를 암호화하기 위한 환경 변수 (mongoose-encryption)
ENCKEY_A: 공개키
SIGKEY_A: 비밀키

saltRounds: 비밀번호 해싱을 위한 설정값 (passport)
```



### 실행 가이드라인

1. 프로젝트를 클론합니다.

2. `프로젝트 디렉토리 > backend`로 이동합니다.

3. 의존성 패키지를 설치합니다. 

   `yarn`

4. cross-env, nodemon을 전역으로 설치합니다.

   `yarn global add cross-env`
   `yarn global add nodemon`

5. `.env` 파일을 생성하고, 필요한 환경 변수 값을 설정합니다.

6. 서버를 실행합니다.

   `yarn dev`



### 처음 실행 시✨

연결한 MongoDB 클러스터에 루트 DB와 아카데미 DB가 없는 경우 아래 과정을 거쳐야 합니다.

1. **데이터베이스 접속** (프로그램: MongoDB Atlas)

![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/5616b123-8da1-47ea-bcb7-a3a3450fbdb9)

![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/9a618cd4-2977-47c2-93f6-b0456537f1b7)

2. 이 상태에서 서버를 실행하면 `root` 데이터베이스와 `academies` 컬렉션이 생성됩니다.

   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/be6534b1-00b8-43cf-9eee-ff2d27eb258a)

3. `academies` 컬렉션에 루트 아카데미 도큐먼트를 다음과 같이 생성합니다.
   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/a2e60467-0d89-4cf0-8c49-a369864a4582)

4. 아카데미가 생성되었는지 확인하기 위해 클라이언트를 실행합니다. 다음과 같은 아카데미 입장 화면이 나오면 아카데미 ID에 `root`를 입력하고 입장이 정상적으로 이루어지는지 확인합니다.
   ![녹화_2023_09_13_17_26_06_930](https://github.com/bmrdevteam/school-information-system/assets/19641212/be2c3c58-1147-4d60-9852-cec58bff3ab2)

5. `root` 데이터베이스에 `users` 컬렉션을 추가합니다.
   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/c891ebb3-7de1-4a87-9eac-86f19a853faa)
   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/f81caa7c-4430-4d94-b9d7-d71430a5bca0)

6. 소유자 도큐먼트를 다음과 같이 생성합니다
   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/e3bf2a28-7254-4745-86d4-a670cc52844d)

7. 사용자 계정이 생성되었는지 확인하기 위해 로그인 화면에서 아이디에 위에서 설정한 userId를 입력하고 비밀번호를 임의로 입력한 후 '비밀번호가 틀렸습니다'라는 메시지가 나오는지 확인합니다. 
   ![녹화_2023_09_13_17_27_44_774](https://github.com/bmrdevteam/school-information-system/assets/19641212/924d2155-b2a7-4ea4-9aa0-0a2f92fbc1d2)

8. `backend>src>_passport>localStrategy2.js` 파일에서 로그인 시 입력한 비밀번호와 사용자 비밀번호를 비교하는 코드(사진에서 35~29번 줄)를 주석처리하고 서버를 재실행합니다. **로그인 후에는 반드시 주석을 풀어주셔야 합니다.**
   ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/0487e48c-871f-49c9-a530-83fae1186ed4)

9.  서버를 재실행한 후 로그인합니다. 
   ![녹화_2023_09_13_17_31_24_852](https://github.com/bmrdevteam/school-information-system/assets/19641212/8ff6c478-d364-4615-92de-a1625d03f4a1)

10. 비밀번호를 변경합니다. **8번에서 설정한 주석을 해제**한 후 서버를 재실행합니다. 로그아웃 후 설정한 비밀번호로 로그인이 되는지 확인합니다.
    ![녹화_2023_09_13_17_33_36_431](https://github.com/bmrdevteam/school-information-system/assets/19641212/4ae29955-cfbb-44f0-8b02-2b5c9cb76263)

11. 소유자 > 아카데미 목록 페이지에서 아카데미를 생성합니다. 
    https://github.com/bmrdevteam/school-information-system/assets/19641212/33a6a9a7-d313-4c8e-aebb-257df688dac1 (영상 참고) 

12. 다음과 같이 `root` 데이터베이스에 academies 컬렉션에 academy 도큐먼트가 생성됩니다.

    ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/316a08fb-6a42-43d6-98c8-4ad081782620)

13. 다음과 같이 `knu-db`라는 아카데미 데이터베이스가 생성되고 users 컬렉션에 아카데미 관리자 계정 도큐먼트가 생성됩니다.
    ![image](https://github.com/bmrdevteam/school-information-system/assets/19641212/918ad0ff-a1a2-4595-9fcb-e617687e78fd)

14. 아카데미 관리자로 로그인한 후 학교/사용자를 생성하여 기능을 테스트할 수 있습니다.



## 서버 구조

프로젝트는 다음과 같은 구조로 이루어져 있습니다.

- 라우트(Route): HTTP 요청을 라우팅합니다.
- 컨트롤러 (Controller): 라우팅된 요청을 처리합니다. 데이터베이스와 상호작용하며 필요한 데이터 처리를 수행합니다.
- 모델 (Model): 데이터베이스에 저장될 데이터 스키마를 설정합니다.

**개선점 제안**: 서비스 계층 추가하여 비즈니스 로직 분리



## 데이터베이스 구조

- MongoDB 클러스터 내에 두 종류의 데이터베이스가 있습니다.
  - 루트 DB(`root`): 아카데미 도큐먼트와 소유자 권한을 가진 사용자 도큐먼트가 저장된다.
  - 아카데미 DB(`{academyId}-db`): 가입된 아카데미별로 도큐먼트가 저장된다. ex) `knu-db`
- 각 데이터베이스에는 동일한 구조의 컬렉션이 생성됩니다.

**루트 DB**

- academies: 가입된 아카데미 
- users: 아카데미를 생성/관리할 수 있는 소유자 계정

**아카데미 DB**

- users: 관리자 계정을 포함한 아카데미 사용자 계정
- schools: 학교 정보
  - 학교 별로 기록 양식을 설정할 수 있습니다.
- seasons: 학교에 생성된 학기 정보
  - 학기 별로 권한과 양식을 설정할 수 있습니다.
  - 권한: 수업 개설/수강신청/평가 권한
  - 양식: 강의실, 교과목, 강의계획서 양식, 평가 양식
- registrations: 학기 등록 정보
  - user A, school B, season C가 있을 때 user A를 school B에 등록한 후에 season C에 학생 또는 선생으로 등록할 수 있습니다. 
- syllabus: 강의계획서
- enrollment: 수강 정보
  - user A, syllabus B가 있을 때 user A가 B 수업에 수강신청을 하면 enrollment C가 생성됩니다.
  - 수강 정보에는 평가 정보(evaluation)가 포함되고, 평가 정보는 암호화되어 저장됩니다.
- archive: 기록 정보
  - 학교 사용자에 대한 기록 정보를 저장합니다
  - 암호화되어 저장됩니다
- forms: 양식
  - 학교 별로 강의계획서, 시간표, 문서 등의 양식을 생성하고 정의합니다
- notification: 알림
  - 수업의 멘토인 선생님은 수강생들에게 알림을 전송할 수 있습니다



## 개선점 제안

### 동시성 문제

- 수강신청은 신청 순서가 중요하다. `p-queue`를 사용해서 순차적으로 처리하게 했는데, 인스턴스가 두 대 이상이 되면 순차적으로 처리할 수 있을지 의문이 든다. 다른 해결 방법이 필요할 것 같다.

### 미들웨어 분리

- 에러 처리 미들웨어 분리

  모든 컨트롤러 코드에 `try-catch`문을 사용하고 있는데, 에러 처리 미들웨어를 분리하는게 좋을 것 같다.

- 로깅 미들웨어 분리

  모든 컨트롤러 코드에서 에러를 catch했을 때 로깅을 하고 있는데, 로깅 처리 미들웨어를 분리하는게 좋을 것 같다.

### 로깅

- 모든 내용을 로깅하고 있는데 개인정보 보호를 위해 일부 내용만 담거나 로깅 방식을 바꾸면 좋을 것 같다.  

### 서비스 계층 추가

- 컨트롤러에 중복되는 코드가 많고 가독성이 좋지 않아서 컨트롤러 계층과 모델 계층 사이에 서비스 계층을 추가해서 비즈니스 로직을 작성하면 좋을 것 같다.

### 테스트 작성

- 기능을 하나 바꾸면 연결된 다른 기능들에 영향이 갈 수 있는데 이를 찾아내기 어렵다.

# Frontend REAME.md

이 리드미는 프론트엔드 구조와 설치 가이드라인을 설명합니다.

## 사용 기술

**서비스 개발**

- **React**

## 실행 가이드라인

### 환경 설정

프로젝트를 실행하려면 다음 환경 변수를 설정해야 합니다. 관리자에게 키를 받거나 새로 설정하세요.

```yaml
REACT_APP_GOOGLE_CLIENT_ID='구글 로그인에 사용되는 client ID (구글 클라우드에서 생성)'
REACT_APP_SERVER_URL='cors 설정을 위한 클라이언트 주소'
PORT=서버를 실행할 포트
```
**example**
```yaml
REACT_APP_GOOGLE_CLIENT_ID='[개인키].apps.googleusercontent.com'
REACT_APP_SERVER_URL='http://localhost:8080'
PORT=3030
```
### 실행 가이드라인

1. 프로젝트를 클론합니다.

2. `프로젝트 디렉토리 > frontend`로 이동합니다.

3. 의존성 패키지를 설치합니다. 

   `yarn`

4. `.env` 파일을 생성하고, 필요한 환경 변수 값을 설정합니다.

5. 서버를 실행합니다.

   `yarn start`
