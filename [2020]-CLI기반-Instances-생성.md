## 개요
- Openstack의 Command를 이용하여 Instances를 생성하는 방법을 작성하였다. <br>
- Openstack의 설치 방법은 [여기](https://github.com/shhan0226/Project-OpenStack/wiki/%5B2020%5D-KVM%EC%9D%98-VM%EA%B8%B0%EB%B0%98-Stein%EB%B2%84%EC%A0%84-Manual-%EC%84%A4%EC%B9%98)를 참조

<br>

## 스크립트 설명

### 섹션
- 스크립트는 '#'를 이용하여 섹션을 나눔

### 명령어
- 모든 명령어는 openstack-utils를 이용함

### 순서
- openstack 설치 이후, vm을 생성하기 위한 전 과정을 작성, 각 섹션 및 순서는 다음과 같음. 

  1. _이미지 다운로드_
  2. _권한설정_ 
  3. _프로젝트 생성_ 
  4. _유저 생성_ 
  5. _flavor(인스턴스 템플릿) 생성_
  6. _외부 네트워크 생성_ 
  7. _외부 네트워크 서브넷 생성_ 
  8. _내부 네트워크 생성_ 
  9. _내부 네트워크 서브넷 생성_ 
  10. _라우터 생성_ 
  11. _라우터에 네트워크 연결_ 
  12. _이미지 생성_ 
  13. _키페어 생성_ 
  14. _시큐리티 생성_
  15. _인스턴스 생성_ 
  16. _floating ip 생성 및 연결_ 
  17. _인스턴스 접속 명령어 출력_

<br>

## 이슈

**[Error]** 
- 인스턴스 생성에 필요한 외부 네트워크를 설정하면, Controller Node의 인터넷이 연결되지 않는 일이 발생함. <br>

**[Solved]**
```bash
# systemd-resolved 설치 확인
systemctl status systemd-resolved

# conf 설정
vi /etc/systemd/resolved.conf 
>
[Resolve]
DNS=8.8.8.8 #주석 제거

# systemd-resolved 등록 및 실행
sudo systemctl start systemd-resolved
sudo systemctl enable systemd-resolved

# resolv.conf 편집
sudo rm /etc/resolv.conf
sudo ln -s /run/systemd/resolve/stub-resolv.conf /etc/resolv.conf

# systemd-resolved 재실행
sudo systemctl restart systemd-resolved

# 확인
nslookup google.com
```

## 실제 스크립트 동작 화면

- admin 계정을 통한 네트워크 및 이미지 설정

```bash
./CLI-NETSET.sh
```
![image](https://user-images.githubusercontent.com/57717799/97331237-7d4c4200-18bc-11eb-92c3-2a82b4d17c51.png)


- myuser 계정을 통한 인스턴스 생성

```bash
./CLI-INSTANCE.sh
```
![image](https://user-images.githubusercontent.com/57717799/97331318-994fe380-18bc-11eb-9d45-020d1c8a8f6f.png)

- 인스턴스 접속 화면
```bash
ssh -i arm-key.pem ubuntu@192.168.0.11
# 주소는 유동IP 설정한 것으로 작성됨
```
![image](https://user-images.githubusercontent.com/57717799/97331463-c1d7dd80-18bc-11eb-8831-7ab20ecb2d8a.png)

- 오픈스택 대쉬보드 인스턴스 동작 화면
![image](https://user-images.githubusercontent.com/57717799/97331645-f481d600-18bc-11eb-99bd-e2279b78f450.png)
