## 개요
Openstack에서 Controller에 설치하는 기본 패키지 중, RabbitMq를 Compute Node에 나누어 설치하는 방법을 작성하였다. <br>

<br>

## 설치

### Controller
```bash
#1. 기본 패키지 중, RabbitMq 설치 안함

#2. Nova 설치 수정
crudini --set /etc/nova/nova.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute

#3. Neutron 설치 수정
crudini --set /etc/neutron/neutron.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute
```
### Compute
```bash
#1. 기본 패키지 중, RabbitMq 설치함

#2. Nova 설치 수정
crudini --set /etc/nova/nova.conf DEFAULT transport_url rabbit://openstack:stack@compute

#3. Neutron 설치 수정
crudini --set /etc/neutron/neutron.conf DEFAULT transport_url rabbit://openstack:${STACK_PASSWD}@compute
```

## 성능

### 실험환경
|Node|Controller| |Node|Compute|
|----|----|----|----|----|
|CPU|5 core|    |CPU|4 core|
|memory|8 GB|    |memory|4 GB|
|SSD|50 GB|    |SSD|30 GB|


### 1. Original Openstack의 메모리 사용률

```bash
# 결과
controller : 4.89 GB
compute : 1.68 GB
```

- Controller









# 