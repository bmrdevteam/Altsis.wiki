# 01 MongoDB Atlas | 메인 DB

**There are two types of DB**; Root DB and academy DB
- Root DB(`root-db`)
    - 아카데미 도큐먼트와 사용자(소유자) 도큐먼트가 저장된다.
- Academy DB(`{academyId}-db`)
    - 아카데미 관련 도큐먼트가 저장된다.
        - 학교, 사용자(관리자, 매니저, 멤버), 학기, …

## 데이터 모델 설계
![image](https://user-images.githubusercontent.com/19641212/234261100-e7f226cc-3635-4b61-a081-febdbbaafee1.png)
🔗 [ERD: https://dbdiagram.io/d/62df68a80d66c746554cf4ad](https://dbdiagram.io/d/62df68a80d66c746554cf4ad)

⚠️ 최신 구조는 `backend>models` 확인

| **No** | **Model** | **Indexes** | **Fields (특이사항)** | 
| :----: | :--------:|  :--------: | :-------- | 
|   01   | <img src="https://user-images.githubusercontent.com/19641212/234277021-a3ff3a5c-cc5d-498c-8d74-041fa25bc7fd.png" width="52" height="52"> <br/> **Academy** <br/> **아카데미** 정보 | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> <tr> <td>academyId_1</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | `dbName`: academy를 생성할 때 `{{academyId}}-db`로 자동 설정됨 <br/> `isActivated`: `false`인 경우 아카데미 로그인이 제한됨 <br/>  |
|   02   | <img src="https://user-images.githubusercontent.com/19641212/234277021-a3ff3a5c-cc5d-498c-8d74-041fa25bc7fd.png" width="52" height="52"> <br/> **Academy** <br/> **아카데미** 정보 | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> <tr> <td>academyId_1</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | `dbName`: academy를 생성할 때 `{{academyId}}-db`로 자동 설정됨 <br/> `isActivated`: `false`인 경우 아카데미 로그인이 제한됨 <br/>  |


# 02 Redis Cloud | 캐시 DB
## 로그인 세션 
## 소켓 정보

# 03 AWS S3 | 파일 저장소
## Academy의 archive 파일
## 백업 파일
## 로그