## 개요
Openstack의 CLI command를 이용하여 Instances를 생성하는 방법을 작성하였다. <br>
Openstack의 설치 방법은 [여기](https://github.com/shhan0226/Project-OpenStack/wiki/%5B2020%5D-VM%EA%B8%B0%EB%B0%98-Stein%EB%B2%84%EC%A0%84-Manual-%EC%84%A4%EC%B9%98)를 참조
 <br>

## 설명

### 섹션
- 스크립트는 '#'를 이용하여 섹션을 나눔

### 명령어
- 모든 명령어는 openstack-utils를 이용함

### 순서
- openstack 설치 이후, vm을 생성하기 위한 전 과정을 작성함
- 각 섹션 및 순서는 다음과 같음 <br> <br> 
  -> _이미지 다운로드_ <br><br>
  -> _권한설정_ -> _프로젝트 생성_ -> _유저 생성_ -> _flavor(인스턴스 템플릿) 생성_  <br><br>
  -> _외부 네트워크 생성_ -> _외부 네트워크 서브넷 생성_ -> _내부 네트워크 생성_ -> _내부 네트워크 서브넷 생성_ <br><br>
  -> _라우터 생성_ -> _라우터에 네트워크 연결_ <br><br>
  -> _이미지 생성_ -> _키페어 생성_ -> _시큐리티 생성_ <br><br>
  -> _인스턴스 생성_ -> _floating ip 생성 및 연결_ -> _인스턴스 접속 명령어 출력_

