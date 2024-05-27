## Putty 이용해서 설치진행
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/ed16e39e-29b2-4f8f-a90f-2115b399f238)

-> 예전에 생성해놓은 EC2 서버에 접속

`ssh -i {**KEY_PATH**} {**USER**}@{**SERVER_IP**}`

- {**KEY_PATH**} - EC2서버 쪽에서 인증에 사용될 키페어(.pem)파일의 경로
- {**USER**} - 접속한 서버에서 사용할 User계정, Ubuntu운영체제를 선택할 경우 기본으로 ubuntu계정 사용
- {**SERVER_IP**} - 접속하고자 하는 서버의 IP주소(우리가 EC2서버에 부여한 탄력적 IP주소)

EC2 서버에 접속하게 되면 `ubuntu@ip-172-31-42-103:~$` 앞에가 다음과 같이 되어 있다.

<br/><br/>

## 1. EC2 인스턴스에 Docker 설치하기

1. **패키지 업데이트**
    
    `sudo apt update`
    
![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/be3cc681-d0f3-40a5-9abe-87de8a68d8fd)


2. **Docker 설치에 필요한 필수 패키지 설치**
    
    `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/3eb1eb7f-a0fb-4838-a21d-a58bb3699e71)


3. **docker repository 등록**
    
    `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/992d382f-655f-480a-92f4-a568eee598a1)

4. **다시 업데이트**
    
    `sudo apt update`
    
5. **Docker 설치**
    
    `sudo apt install docker-ce`
    
<br/><br/>

    📍**오류발생**
    
    `E: Package 'docker-ce' has no installation candidate`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/7a9020e2-8c3b-4b40-ba52-923947fb6c18)

위와 같은 오류가 발생하여  sudo apt-get update  관리자 권환으로 실행하였다.

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/cbb922e6-b74f-41ae-9d68-78885da6da74)

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/7467bd81-a563-47dc-b7c0-5333af272afa)

관리자 권한으로 실행하고도 Docker를 설치하려고 했는데 위와 같은 오류가 발생하였따. 

<aside>
💡 문제는 아마도 Docker 패키지가 APT 저장소에 아직 추가되지 않았거나 추가되었지만 시스템이 해당 저장소를 찾지 못하는 것입니다.

</aside>

이라는 답변을 ChatGPT로부터 받았고 

`curl -fsSL [https://get.docker.com](https://get.docker.com/) -o [get-docker.sh](http://get-docker.sh/)
sudo sh [get-docker.sh](http://get-docker.sh/)`

이 코드를 실행하였더니

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/3dd949ad-b251-48f2-a4bd-11da2b04c881)

Docker가 잘 설치되었음을 알 수 있었다.

<br/><br/>

6. **도커가 잘 설치되었는지 버전확인**
`$ docker -v`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/5ced2f12-8211-4c81-95fd-2c1430cbebc9)

<br/><br/>

## 2. Docker 실행하기

1. **Docker 활성화**

`sudo systemctl enable docker`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/d867b0c7-9ab6-4937-ba0b-1316563598e3)

2. **Docker  실행**
`sudo service docker start`

3. **Docker 상태 확인**
`service docker status`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/47ab03ce-1517-45eb-9b2e-1820e8c19b23)

여기까지 잘 작동되었다면 Docker 환경 구축은 완료된 것이다! 👍

4. **사용자 추가**
`sudo usermod -aG docker ubuntu`

<br/><br/>

## 3. EC2 인스턴스에 docker-compose 설치하기

1. **Docker-compose 설치**
`sudo curl \
     -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" \
     -o /usr/local/bin/docker-compose`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/00af38b6-e6cc-45c1-89f3-49e1f87bd9c1)

2. **실행 권한 적용**
`sudo chmod +x /usr/local/bin/docker-compose`

3. **Docker-compose 설치 확인**
`docker-compose --version`

![image](https://github.com/GDSC-CUK-2nd-Spring/Spring-Docker/assets/112852595/f75b60d3-f3d7-4dc3-b25e-24bd04381518)

Docker compose 설치완료👍
