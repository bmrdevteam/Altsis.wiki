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

| **No** | **Model** | **Indexes** | **Description** | 
| :----: | :--------:|  :--------: | :-------- | 
|   01   | <img src="https://user-images.githubusercontent.com/19641212/234277021-a3ff3a5c-cc5d-498c-8d74-041fa25bc7fd.png" width="52" height="52"> <br/> **Academy** <br/> **아카데미** | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> <tr> <td>academyId_1</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | <ul><li>academy 도큐먼트는 root DB에 저장된다. </li><li>`dbName`: academy를 생성할 때 `{{academyId}}-db`로 자동 설정됨. </li><li> `isActivated`: `false`인 경우 아카데미 로그인이 제한됨. </li></ul>  |
|   02   | <img src="https://user-images.githubusercontent.com/19641212/234435318-890513bf-7ad3-4315-b826-af102fd0774d.png" width="52" height="52"> <br/> **School** <br/> **학교** | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> <tr> <td>schoolId_1</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | <ul><li>한 아카데미에 여러 학교가 생성될 수 있다.</li><li>사용자들은 여러 학교에 등록될 수 있다.</li><li>`formArchive`: 기록 양식; 학교별로 지정한다 </li></ul>  |
|   03   | <img src="https://user-images.githubusercontent.com/19641212/234435489-934321e9-76a4-4b0a-94b5-a4b2050fd5f6.png" width="52" height="52"> <br/> **Form** <br/> **양식** | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | <ul><li>양식은 모든 학교에서 사용할 수 있다</li><li>`type`: `timetable`\|`syllabus`\|`evaluation`</li><li>`archived`: `true`인 경우 보관된 양식</li></ul>  |
|   04   | <img src="https://user-images.githubusercontent.com/19641212/234436512-54819802-eaf8-484b-bec2-38f228e17431.png" width="52" height="52"> <br/> **User** <br/> **사용자** | <table> <thead>  <tr> <th>Name</th> <th>Property</th> </tr> </thead> <tbody> <tr> <td>_id</td> <td><code>UNIQUE</code></td> </tr> <tr> <td>userId_1</td> <td><code>UNIQUE</code></td> </tr> </tbody> </table> | <ul><li>`password`: bcrypt 모듈로 암호화하여 저장한다. </li><li>`auth`: `owner`\|`admin`\|`manager`\|`member`;<br/>권한에 대한 자세한 내용은 이 문서 참고</li></ul>  |


# 02 Redis Cloud | 캐시 DB
## 로그인 세션 
## 소켓 정보

# 03 AWS S3 | 파일 저장소
## Academy의 archive 파일
## 백업 파일
## 로그