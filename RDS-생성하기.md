# RDS 생성하기

> **RDS**(Relational Database Service)**란?<br/>
:** aws RDS란 AWS에서 관계형 데이터베이스를 더 쉽게 설치, 운영 및 확장할 수 있는 웹서비스이다.
****
>
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5424bffd-7ecf-4b76-98fc-0c3a26618543)

RDS는 MySQL이나 오라클 같은 데이터베이스의 설치, 모니터링, 백업, 알람 등 관리를 대신해주며, 하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같이 잦은 운영 작업을 자동화하여 비용 효율적이고 크기 조정 가능한 DB 서비스를 제공한다.
따라서 RDS를 통해 개발자는 DB 인프라를 구성하는데 힘을 들이지 않고, 개발이라는 본질적인 작업에 집중할 수 있게되는 장점이 있다.

- RDS는 데이터베이스 모니터링 기능을 지원해주는데, DB에서 발생하는 여러 로그 (Error Log, General Log 등)를 CloudWatch와 연동하여 확인도 가능하다.
<br/><br/>

## 1. DataBase 생성
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/8c2fa08f-707f-48f2-a9cf-efd1a145a580)
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/48471eca-4130-4cd3-bb1d-4a5b2b5d44cd)

`rds 검색 → RDS ⭐ 클릭 → 데이터베이스 생성`
<br/><br/>

### 1.1 DataBase 옵션 선택

***MySQL로 진행***

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/68125b42-72c3-4c43-944c-185afa9debb9)
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/6ac37459-3741-49f4-b0b6-3f665a388b1e)
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/07e8534c-6106-40cf-9355-a756e57db10c)

현재 `AWS 프리티어 계정`을 사용하고 있기에 템플릿은 프리티어로 설정

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/4b46f4b4-11ef-4f99-833e-f7627f141fab)

💡DB에 접근하기 위해선 `마스터 사용자 이름`과 `마스터 암호`가 사용되기에 기억해놔야 한다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/84c40760-9bbe-4353-b5ff-9c1e398d6db5)

📍주의
스토리지 자동 조정 🔽 클릭하여 스토리지 자동 조정 활성화 체크된 부분을 해제 시켜줘야만 한다. **체크를 해제하지 않으면 임계값이 초과되어있을때 자동으로 스토리지가 늘어나 과금될 수도 있다.**<br><br>

💸 **과금 발생** 💸

퍼블릭 액세스 옵션을 "아니오"로 선택하여 퍼블릭 IP 주소를 데이터베이스에 할당하지 않도록 설정해야 과금이 발생하지 않는다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5a2d28ad-bf95-4845-b2b6-dc8646f4d26a)

EC2랑 연결하는 옵션을 선택해서 생성하면 외부접속이 불가능하다. 그렇기에 연결을 안하는 옵션을 선택해줬다.

서브넷 그룹을 새로 생성해줄 것이기 때문에 새 VPC 생성을 선택해준다.

퍼블릭 액세는 `예`로 해주어야 외부에서 접속할 수 있다. 보안 그룹도 새로 생성해준다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/94f7d6e5-76d1-4e2f-a9dc-6dd94d62fd5a)

데이터베이스 이름을 설정하고, 자동 백업을 비활성화시킨다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/1cfd7349-ad69-43f2-92dd-dc5b15cf1341)

데이베이스 생성 클릭하여 DB 생성 완료하기!

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/f734aafd-f468-4ef4-b4a0-26d41247a312)

<br/><br/>
## 2. 보안그룹 생성

RDS 인스턴스를 생성할 때 보안그룹을 생성해주었다. 
데이터베이스는 서버(탄력적 IP)에서 접근 가능해야 하기 때문에 보안 그룹 설정이 추가로 필요하다.

### 2-1. 보안그룹 확인하기

생성한 DB에 들어간 후 아래쪽으로 스크롤하게 되면 보안그룹 규칙이 있다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/bac570b3-63fa-49ae-a66b-be7c6a6b5b52)4

보안 그룹 규칙을 확인시 기본 설정은 로컬 IP만 인바운드 규칙에 추가되어 있고 아웃바운드는 

0.0.0.0/0으로 설정되어 모든 트래픽에 대해 열려있음을 확인할 수 있다.

> RDS 보안 그룹은 EC2 보안 그룹이랑 별도로 관리하지 않고 같은 곳에서 관리한다. 
보안 그룹을 편집하기 위해서는 EC2 대시보드로 이동하거나 저 보안 그룹 이름을 클릭해 페이지를 열어야 한다.
>

<br/><br/>

### 2-2. 보안그룹 편집하기

**`EC2 → 보안그룹 → 생성한 DB 클릭 → 인바운드 규칙편집`**

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/31e14da0-4ffc-4b4b-8fac-3290414a64e3)

<br/><br/>

### 2-3. RDS 접속 테스트

**`RDS → 데이터베이스 → 생성한 DB로 이동`**

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ae4cd149-cf46-4040-ba3a-3b4c76bed282)

RDS에 접속하기 위해 연결 & 보안에서 엔드포인트와 포트 번호를 확인한다. ( + 앞에서 생성한 마스터 이름과 암호)

<br/><br/>

## 3. 데이터베이스 연결하기

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/a2f385af-1528-441c-9d32-f02a3c38db5c)

+ 클릭 → DataSource → MySQL 클릭

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d9f03412-0cb6-4b9c-af8e-499db16ac549)

> - Host: RDS 엔드포인트
- User: RDS 생성 시 입력했던 정보
- Password: RDS 생성 시 입력했던 정보
- Database : RDS 생성 시 입력했던 초기 데이터베이스명
> 

### 📍오류 발생

`[28000][1045] Access denied for user 'awstest'@'123.456.78.910' (using password: YES).`

→ 위 에러는 옳바르지 않은 비밀번호를 입력했을 경우 나타는 에러

`(using password: No)`
-> 뒤에가 No로 되어있을 경우에는 비밀번호를 입력하지 않아 발생하는 에러

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/0a7aec54-1129-492c-84c2-1897cb4197b3)

비밀번호를 제대로 입력하니 성공적으로 연결됨을 확인할 수 있었다.

<br/><br/>

## 3. RDS **파라미터 그룹 설정하기**

> **파라미터 그룹이란?**

DB 옵션을 설정하기 위해 AWS 에서 제공하는 기능으로 파라미터 그룹을 생성하면 
그룹 DB 버전에 맞는 프로퍼티 값들을 제공한다.
사용자는 이 값을 수정하여 DB 의 옵션을 변경할 수 있다.
> 

### 3-1. 파라미터 그룹 생성하기

**`RDS → 파라미터 그룹 -> 파라미터 그룹 생성`**

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/8612519d-ae80-4e54-bd99-d21ea7d338d0)

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/b339021e-a178-4123-9f3b-0d82963420d0)

앞에서 생성한 데이터베이스에 맞게 설정한 후 생성하기

<br/><br/>

### 3-2. 파라미터 그룹 편집하기

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/f0d4e487-e75b-4fec-b8fd-23e7b8adc1d6)


`time_zone` 검색한 후 `Asia/Seoul` 로 변경

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/c62d3846-4071-48c0-b23d-140fd05cf457)

`character_set` 검색한 후에 나오는 값을 모두 `utf8mb4`로 변경

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/c4ad84f5-5c7c-4518-bbae-215f950fc8cb)

`utf8mb4`이란? 이모지까지 지원해주는 utf8

`collation` 검색한 후에 나오는 값을 `utf8mb4_general_ci`로 변경

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ddcf2616-59cd-4b3e-ba29-4e22ee528cad)

`max_connections` 검색한 후에 값을 150으로 수정

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/844a5f0b-ca46-44b3-bfa6-8a05fb097efa)

모든 변경사항들은 값을 작성 후 오른쪽 위에 변경사항 저장을 눌러야만 한다.

<br/><br/>

### 3-3. RDS 파라미터 그룹 변경하기

**`RDS → 데이터베이스 → 수정 → 추가구성`**

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/faba8696-1b21-4ef0-be94-12a1ed750769)

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/b066d34e-20ad-48d5-90d8-f9b061c20b13)

<br/><br/>

- 참고
[https://inpa.tistory.com/entry/AWS-📚-RDS-개념-아키텍쳐-정리-이론편]
[https://velog.io/@jmjmjmz732002/Github-Action-Docker-EC2-Nginx-활용한-Springboot-CICD-구축하기-2-RDS-생성하기]


