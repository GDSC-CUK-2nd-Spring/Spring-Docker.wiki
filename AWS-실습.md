# AWS EC2 생성하기

## 1. AWS EC2 생성하기
### 1-1. 콘솔에 로그인 후 콘솔 창 오른쪽 위 region을 아시아 태평양(서울)로 선택

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/08bc2084-3c2e-4616-9394-c40387fdc020)

### 1-2 검색창에 EC2를 검색

( ⭐ 로 표시된 EC2를 클릭하며 된다. )

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/cd81723f-9614-47af-9608-500f71e23def)


### 1-3 인스턴스 생성하기

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/83dc2c77-1112-4587-b162-cad01769d944)
<br/>
→ 현재 생성한 인스턴스가 없기때문에 실행중인 인스턴스가 0임을 알 수 있다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/a2eaf17f-fed3-4d7b-a537-bad5af9f72e1)
<br/>
- 이름은 비워놔도 된다. [선택사항]
- AMI는 일종의 컴퓨터 세팅 템플릿으로 사용하고자 하는 목적에 따라 OS와 CPU프로세서를 선택하면 된다.
    - 한 AMI로 여러 인스턴스를 생성할 수 있다.
    - 나는 프리티어를 사용할 것이기에 `Ubuntu LTS` 버전을 선택 & 인스턴스 유형도 프리티어이기에 `t2.micro` 를 선택

[아래와 같이 선택]

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5925f988-8d76-4e47-8605-5bfa39a0dcdc)
<br/><br/>

### 1-4. 키 페어(로그인)

→ EC2 서버에 ssh 접속을 하기 위해 생성해야 한다.

- **[방법 1]** 이미 생성한 키페어가 있을 경우
    
    🔻 클릭 후 선택

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/509d2c0e-8f38-4a61-a452-6672357aa532)


- **[방법 2]** 새 키 페어 생성
    
    `새 키 페어 생성`  클릭

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d8e48a67-e627-47c5-9cbb-c052c8cc50cc)
<br/>

해당 키 페어를 생성하게되면 자동으로 `my-SpringStudyTest-key.pem` 파일이 다운로드 된다.

ssh 환경에 접속하기 위해선 해당 키 파일이 존재하는 위치로 가서 `ssh 명령어`를 실행하면 된다.

> 💡**한번 다운로드 받은 후에는 재다운 받을 수 없기에 안전한 곳에 저장해둬야만 한다.**
<br/>

### 1-5. 네트워크 및 스토리지 선택
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/919795df-3962-4c3e-845f-6ba6443a63c8)

생성 이후에 보안그룹을 별도로 설정할 예정이므로 SSH 트래픽 허용을 내 IP로 국한 시켜준다.

스토리지 구성에서 GIB설정 부분이 있는데 프리티어 계정에서는 최소 8에서 최대 30까지만 지원해 준다. 

나는 서버 구축까지만 할거라서 최소 8로 지정하였다.
<br/>

### 생성된 EC2 요약본
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/55f3260a-30bb-4d50-9699-ab81ab4364b0)
<br/>

### EC2 생성 완료
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/a8e3b92b-5808-49a8-a31c-4703f59bc373)

<br/><br/>

# Elastic IP (탄력적 IP) 연결
> **탄력적 IP란?**
> 
> 
> EIP(Elastic IP Address)는 인터넷을 통해 접속할 수 있는 고정적인 공인 IP 주소를 할당할 수 있고, 인스턴스에 연결할 수 있는 서비스다. 
> 모든 인스턴스 또는 네트워크 인터페이스에 탄력적 IP 주소를 연결 가능하며 EIP를 할당받고 삭제하기 전까지 IP 주소를 쭉 유지할 수 있다.
> 
> DNS 서버에서 도메인과 IP주소를 연결할때나 IP 주소가 바뀌지 않고 계속 유지해야할 때 Elastic IP를 사용하면 된다.
> 

**💡주의**

**인스턴스의 Public IP**는 고정된 IP주소가 아니라 **유동적인 IP주소**이기에 EC2 인스턴스를 STOP하고 상태가 중지 상태에서 새롭게 실행 상태로 변경하면, 기존에 할당받은 IP주소가 변경되어 버리는 현상이 생겨버린다.
만약 DNS 도메인에 EC2 인스턴스의 IP주소를 연결해놓았는데, 이 IP 주소가 바뀌게 된다면 문제가 발생 될 것이다. 이를 해결하고자 AWS에서는 바로 한 번 할당 받으면 절대 바뀌지 않은 Elastic IP를 제공하는 것이다.

즉 Elastic ip는 일종의 고정된 퍼블릭 ip로 ENI에 붙여준다. 그러면 유저가 서비스를 멈췄다가 다시 가동해도 Elastic ip는 변하지 않기 때문에 계속 통신을 할수 있게 된다.

<aside>
💡 **탄력적 IP를 만들고 EC2에 연결하지 않으면 과금이 되기 때문에 주의!!**

실행 중인 인스턴스에 연결된 IP 주소 **(EIP) 한 개는 무료로 사용**
Elastic ip는 사용 자체는 무료지만, 사용하지 않거나 ENI에 붙어있지 않을때는 돈이 나가게 된는 **유료 서비스**이다.

</aside>
<br/>

## 2. 탄력적 IP 할당하기

현재 생성한 탄력적 IP가 없기에 0임을 알 수 있다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/3d9a6e16-4662-499c-a7ca-3559233b9f79)

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5e63a6c7-7a7d-4f84-aa6e-265357d1c194)

네트워크 및 보안 → 탄력적 IP 선택
<br/>

## 2-1. 탄력적 IP 주소 할당받기

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/f1c39f9a-07b9-4bda-bde3-8534062102eb)

할당 받은 탄력적 IP주소가 없기에 아무것도 없음을 확인할 수 있다.

**`탄력적 IP 주소 할당`** 버튼을 눌러 할당한다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/0dceef1c-886a-492c-9d78-65f49095d8b2)
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/79276137-f313-441c-bfd9-d5682442c7f5)

위에 할당 버튼을 누르게 되면 이렇게 탄력적 IP주소가 생성된 것을 알 수 있다.
이제 생성한 탄력적 IP주소와 저번에 생성한 인스턴스와 연결시켜보자.
<br/>

## 2-2. 탄력적 IP 인스턴스와 연결하기
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/fca63d58-76af-4bb6-ae90-975dd23b7db8)

`작업 → 탄력적 IP주소` 연결 선택

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ab3c178c-43a4-4d8c-b99a-0eae96411f1b)

인스턴스와 프라이빗 IP주소를 선택하고 연결하면 된다.

## 탄력적 IP 주소 삭제

**`작업 → 탄력적 IP주소 릴리즈`**에 들어가서 항목을 누르게 되면 정상적으로 삭제된다.

<br/>

# 3. SSH 클라이언트로 서버 접속
**→ EC2 외부 접속하기**

> **SSH란?**
> 
> 
> SSH(Secure Shell)는 원격지 호스트 컴퓨터에 접속하기 위해 사용되는 인터넷 프로토콜이다.
> 
> 셸로 원격 접속을 하는 것이므로 기본적으로 CLI 상에서 작업을 하게 된다. 기본 포트는 22번이다. (SSH는 암호화 기법을 사용하기 때문에, 통신이 노출된다고 하더라도 이해할 수 없는 암호화된 문자로 보인다.)
>
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/8340de1d-d78f-44cb-9c92-0733cd04c200)

**`연결`** 을 클릭

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/f33fa8fc-13a9-4ad2-855f-a62625009204)

**`SSH 클라이언트`** 에 들어가게 되면 설정하는 순서가 나와있다. 그대로 따라서 시행

### 3.0 윈도우 SSH 설정하기
### → 로컬에서 ssh 연결하기

1. windows Terminal 설치
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d0bc7709-f91c-4592-ad08-56cacfbf3cc7)

- 참고
    
    https://wookim789.tistory.com/34
    https://jow1025.tistory.com/307
    
    https://jmlim.github.io/etc/2019/07/15/window10-cmd-openssh/

### → Putty 이용해서 ssh 연결하기  (이걸로 진행)

1️⃣ **PuttyGen**을 통해 `**.pem`** 파일을 이용하여 `PuTTY Private Key` 생성<br/>
2️⃣ PuTTY Configuration 
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ecc93666-15a4-4474-b4ad-60db7a2ed134)

 Host Name 부분에는 생성한 인스턴스의 public IPv4 주소를 작성

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/43edad73-9f1f-424c-9fb9-5c15e89a2aaf)

Connection → Data 부분에 로그인시 사용할 username을 작성

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d1553cdf-23a7-4249-9c38-38aae928064f)

Connection → Auth → Credentials 에 private key file for authentication부분에 위에서 만든 `PuTTY Private Key` 파일 load

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d3eabbdf-e24c-40ee-86cb-b67cce0032f9)

Saved Sessions에 저장하고자 하는 이름을 작성한 후 Save를 누른다. 

나는 awsStudy-test 라는 이름으로 저장을 하였다. 이렇게 하게 되면 다음에 접속하였을때 해당 제목을 무르고 Open 버튼을 누르게 되면 아래와 같이 연결이 되게 된다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/b104e461-8b1a-4ffd-bc3b-1a5f1e2a6948)

### 하다가 오류 발생 + 해결방안

📍 `No supported authentication methods available (server sent: publickey)` 오류 발생

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/09c7c8b8-0083-43c3-87f8-c829d1b93759)

**➡️ 원인**

PuTTY Key Generator를 통해 `.PEM` 파일을 putty private key로 변환할때 개인키 저장이 아닌 공개키 저장을 하여서 발생한 문제였다. 

**➡️ 해결방법**
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/bc2f592d-180d-4338-91af-b0b0cde30d87)

`Save private key`를 클릭하여 생성하기

<br/>

## 4. 보안그룹 설정하기

> AWS EC2 보안그룹 설정 이유?
EC2에서는 보안그룹 규칙을 통해 EC2 인스턴스로 들어오고 나가는 트래픽을 세부적으로 제어할 수 있도록 해줌으로써 허용된 IP에서만 접근하도록 설정할 수 있도록 한다.

-인바운드 : 외부에서 EC2 인스턴스 내부로의 접근을 허용
-아웃바운드 : EC2 인스턴스 내부에서 외부로의 접근을 허용
>

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/799939fa-6709-40f4-846f-025797811c9d)
→ 현재 22번 포트의 내 IP에 대해서 TCP 연결을 허용하도록 설정되어 있다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/75ba2d54-c103-4359-8b9e-b54d5a8e0aa8)

`네트워크 및 보안 → 보안 그룹 → 보안 그룹` 생성을 클릭하여 새로운 보안 그룹을 생성한다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ed73eaa6-4bad-4d84-bfd7-818cbd856784)

보안 그룹 이름과 설명을 추가한다.
<br/>

### 4-1. 인바운드 규칙 편집

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5c05a2bc-e28a-4630-b862-626bae011ddd)
다음과 같이 인바운드 규칙을 설정

로컬 PC에서 서버에 접속할 수 있도록 SSH를 추가하고 소스로는 내 IP주소로 지정한다.

**✋ 프로젝트 진행 시 프로젝트원 각각의 로컬 PC IP 주소를 전부 추가해줘야한다 !!**
<br/>

### 4-2. 아웃바운드 규칙 편집

아웃바운드 규칙은 따로 설정할 필요가 없어서 규칙 편집하지 않고 보안 그룹 생성한다.
<br/>

### 4-3. 새로 생성한 보안그룹 인스턴스에 적용하기
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/a9c9d919-451b-499c-8792-82fd4becbafb)

`작업 → 보안 → 그룹 변경`을 눌러 보안그룹을 새롭게 생성한 규칙 보안그룹으로 변경한다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/35eca793-931f-47a3-ae87-ff9eecdc9ee5)
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/95d2ef6e-453b-4fa1-ac51-0d237d72681b)

보안그룹이 생성된 규칙으로 잘 변경된 것을 확인할 수 있다.<br><br>

💸과금 주의💸

EC2용 AWS 프리 티어에는 2024년 2월 1일부터 처음 12개월 동안 매월 750시간의 퍼블릭 IPv4 주소 사용이 포함된다.
매달 750시간 이상 사용하는 경우, 혹은 계정에는 할당되었으나 EC2 인스턴스에 연결하지 않은 유휴 퍼블릭 IPv4 주소에는 요금이 부과되는 점을 유의해야 한다.
<br/><br/><br/>

- 참고
    
    [[https://velog.io/@server30sopt/AWS-EC2-개념-정리](https://velog.io/@server30sopt/AWS-EC2-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC)](https://velog.io/@server30sopt/AWS-EC2-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC)
    
    [[https://inpa.tistory.com/entry/AWS-📚-EC2-개념-사용-구축-세팅-💯-정리-인스턴스-EBS-AMI](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-EC2-%EA%B0%9C%EB%85%90-%EC%82%AC%EC%9A%A9-%EA%B5%AC%EC%B6%95-%EC%84%B8%ED%8C%85-%F0%9F%92%AF-%EC%A0%95%EB%A6%AC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-EBS-AMI)](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-EC2-%EA%B0%9C%EB%85%90-%EC%82%AC%EC%9A%A9-%EA%B5%AC%EC%B6%95-%EC%84%B8%ED%8C%85-%F0%9F%92%AF-%EC%A0%95%EB%A6%AC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-EBS-AMI)
    
    [[https://velog.io/@jmjmjmz732002/Github-Action-Docker-EC2-Nginx-활용한-Springboot-CICD-구축하기-1-EC2-생성하기](https://velog.io/@jmjmjmz732002/Github-Action-Docker-EC2-Nginx-%ED%99%9C%EC%9A%A9%ED%95%9C-Springboot-CICD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0-1-EC2-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)](https://velog.io/@jmjmjmz732002/Github-Action-Docker-EC2-Nginx-%ED%99%9C%EC%9A%A9%ED%95%9C-Springboot-CICD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0-1-EC2-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
    
    [[https://inpa.tistory.com/entry/AWS-📚-탄력적-IP-Elastic-IP-EIP-란-무엇인가](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-%ED%83%84%EB%A0%A5%EC%A0%81-IP-Elastic-IP-EIP-%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-%ED%83%84%EB%A0%A5%EC%A0%81-IP-Elastic-IP-EIP-%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)
    
    [[https://inpa.tistory.com/entry/AWS-📚-EC2-외부-접속SSH-5가지-방법-PuTTy-GIT-BASH-FileZilla-CMDER-mobaxterm?category=947439](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-EC2-%EC%99%B8%EB%B6%80-%EC%A0%91%EC%86%8DSSH-5%EA%B0%80%EC%A7%80-%EB%B0%A9%EB%B2%95-PuTTy-GIT-BASH-FileZilla-CMDER-mobaxterm?category=947439)](https://inpa.tistory.com/entry/AWS-%F0%9F%93%9A-EC2-%EC%99%B8%EB%B6%80-%EC%A0%91%EC%86%8DSSH-5%EA%B0%80%EC%A7%80-%EB%B0%A9%EB%B2%95-PuTTy-GIT-BASH-FileZilla-CMDER-mobaxterm?category=947439)
    
    [[https://codemonkyu.tistory.com/entry/AWSEC2-윈도우에서-인스턴스-접속하기-12](https://codemonkyu.tistory.com/entry/AWSEC2-%EC%9C%88%EB%8F%84%EC%9A%B0%EC%97%90%EC%84%9C-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0-12)](https://codemonkyu.tistory.com/entry/AWSEC2-%EC%9C%88%EB%8F%84%EC%9A%B0%EC%97%90%EC%84%9C-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0-12)