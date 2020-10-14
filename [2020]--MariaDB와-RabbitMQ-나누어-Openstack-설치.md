## 개요
  - Openstack에서 Controller에 설치하는 기본 패키지 중에서, 
  - RabbitMQ를 Compute Node에 이식하는 방법을 작성하였다. 

<br>
<br>

## 설치

### Controller
```bash
#1. 기본 패키지 중, RabbitMQ 설치 안함

#2. Nova 설치 수정
crudini --set /etc/nova/nova.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute

#3. Neutron 설치 수정
crudini --set /etc/neutron/neutron.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute
```
### Compute
```bash
#1. 기본 패키지 중, RabbitMQ 설치함

#2. Nova 설치 수정
crudini --set /etc/nova/nova.conf DEFAULT transport_url rabbit://openstack:stack@compute

#3. Neutron 설치 수정
crudini --set /etc/neutron/neutron.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute
```

## 성능

### 실험환경
- Virtual Box를 이용한 VM을 실험환경으로 사용함
- Controller Node 2대, Compute Node 2대 (총 4대)를 사용함
 
|Node|Controller| |Node|Compute|
|----|----|----|----|----|
|CPU|5 core|    |CPU|4 core|
|memory|8 GB|    |memory|4 GB|
|SSD|50 GB|    |SSD|30 GB|

<br>

### 1. Original Openstack의 메모리 사용률

```bash
# 결과
controller : 4.89 GB
compute : 1.71 GB
```

- Controller

![b1](https://user-images.githubusercontent.com/57717799/96015018-09ed0e00-0e82-11eb-80bd-99bf5432b87f.png)


- Compute

![b2](https://user-images.githubusercontent.com/57717799/96015084-1ec9a180-0e82-11eb-9b53-acd58420bf94.png)

### 2. MariaDB와 RabbitMQ 나눈 Openstack의 메모리 사용률

```bash
# 결과
controller : 4.65 GB
compute : 1.78 GB
```

- Controller

![n1](https://user-images.githubusercontent.com/57717799/96015130-2a1ccd00-0e82-11eb-9ecf-7d82e6dafc46.png)


- Compute

![n2](https://user-images.githubusercontent.com/57717799/96015162-330d9e80-0e82-11eb-845f-d17c04b6258b.png)


## 결과

- Controller의 메모리량은 0.2 GB 정도가 줄어든 것을 확인할 수 있음
- 실제 Horizon을 이용할 때, 기존의 반응 속도보다 빨라진 것을 느낄 수 있었음

<br>

###  이슈

- ubuntu os를 인스턴스로 올릴 때, 에러가 나는 이슈가 있었음. 해당 이슈는 nova에서 flavor를 만들때 disk가 15GB 초과시 발생함
- 대쉬보드로 외부 인터넷 연결 라우터를 만들면 인스턴스는 인터넷 접속이 되는데, Controller node에서는 인터넷이 안되는 문제가 발생함

