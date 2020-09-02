## 개요
프로젝트 구성도는 그림과 같다.

<br>

## References
Manual 설치 참고자료 다음과 같다.
- [OpenStack Installation Guide](https://docs.openstack.org/install-guide/index.html)
- [Identity service – keystone installation for Stein](https://docs.openstack.org/keystone/stein/install/)
- [Image service – glance installation for Stein](https://docs.openstack.org/glance/stein/install/)
- [Placement service – placement installation for Stein](https://docs.openstack.org/placement/stein/install/)
- [Compute service – nova installation for Stein](https://docs.openstack.org/nova/stein/install/)
- [Networking service – neutron installation for Stein](https://docs.openstack.org/neutron/stein/install/)
- [Dashboard – horizon installation for Stein](https://docs.openstack.org/horizon/stein/install/)
- [Block Storage service – cinder installation for Stein](https://docs.openstack.org/cinder/stein/install/)

<br>

## 설치 전 참고 사항
- 프로젝트의 OpenStack 설치 환경은 [ubuntu 18.04.5 Server](https://releases.ubuntu.com/18.04.5/)이다.
  - [`OpenStack Queens is installable direct using Ubuntu 18.04 LTS.`](https://docs.openstack.org/install-guide/preface.html)

- 프로젝트의 python 버전은 3.6.9이다.
  - [`Glance is tested with unit and functional tests running Python 3.5.`](https://docs.openstack.org/glance/stein/install/get-started.html)
  - python3을 이용하여 pip3를 설치하고, python3과 pip3을 python과 pip로 설정한다.
   ```bash
   apt install python3-pip -y
   update-alternatives --install /usr/bin/python python /usr/bin/python3.6 1
   update-alternatives --config python
   sudo -H pip3 install --upgrade pip
   ```
  - 설치 도중 simplejson 오류가 발생하므로, 사전에 simplejson 설치한다.
   ```bash
   sudo pip install simplejson 
   sudo pip install --ignore-installed simplejson
   ```

- 프로젝트의 MariaDB 10.5이다.
  - 10.1과 10.3 버전에서 오류가 발생했다.
  - [MariaDB 10.5 설치 가이드](https://downloads.mariadb.org/mariadb/repositories/#mirror=yongbok)
   ```bash
   sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
   sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] 
   https://ftp.harukasan.org/mariadb/repo/10.5/ubuntu bionic main'
   ```
- 오픈스택 stein 버전 저장소 설정 / 업데이트 / 설치
  - [오픈스택 저장소](https://wiki.ubuntu.com/OpenStack/CloudArchive), [OpenStack packages for Ubuntu](https://docs.openstack.org/install-guide/environment-packages-ubuntu.html)
   ```bash
   sudo add-apt-repository cloud-archive:stein
   apt update && apt dist-upgrade
   apt install python3-openstackclient
   ```

- 오픈스택 버전 확인
  - [OpenStack Client Release Names](https://docs.openstack.org/releasenotes/python-openstackclient/): <br>
Train 4.0.0 / Stein 3.18.0 / Rocky 3.16.0 / Queens 3.14.0 / Pike 3.12.0  Ocata 3.8.1 Newton 3.2.0 Mitaka 2.3.0 Liberty 1.7.3 Kilo 1.0.6 / Juno 0.4.1 / Icehouse 0.3.1
   ```bash
   openstack --version
   ```

<br>


## 0. _기본 패키지 설치_
- 기본 패키지는 Controller Node에 설치한다.

### [Security](https://docs.openstack.org/install-guide/environment-security.html)
- `For OpenStack services, this guide uses SERVICE_PASS to reference service account passwords and SERVICE_DBPASS to reference database passwords.` <br>
: 서비스 계정에는 SERVICE_PASS를 사용하고, 데이터베이스에는 SERVICE_DBPASS를 사용한다.

- 프로젝트의 기본 비밀번호는 "stack"으로 설정한다. stack을 설정할 리스트는 아래와 같다.

|Password name|Description|
|-------------|-----------|
|Database password (no variable used)|Root password for the database|
|ADMIN_PASS|Password of user admin|
|CINDER_DBPASS|Database password for the Block Storage service|
|CINDER_PASS|Password of Block Storage service user cinder|
|DASH_DBPASS|Database password for the Dashboard|
|DEMO_PASS|Password of user demo|
|GLANCE_DBPASS|Database password for Image service|
|GLANCE_PASS|Password of Image service user glance|
|KEYSTONE_DBPASS|Database password of Identity service|
|METADATA_SECRET|Secret for the metadata proxy|
|NEUTRON_DBPASS|Database password for the Networking service|
|NEUTRON_PASS|Password of Networking service user neutron|
|NOVA_DBPASS|Database password for Compute service|
|NOVA_PASS|Password of Compute service user nova|
|PLACEMENT_PASS|Password of the Placement service user placement|
|RABBIT_PASS|Password of RabbitMQ user openstack|


### Host networking
- NIC1(호스트전용): eth1/enp0s3/ens3: 192.168.200.0/24 → 설치시 호스트 설정시 입력
- NIC2(NAT Network, 브리지네트워크): eth2/enp0s8/ens4: 10.0.10.0/24 → provider:enp0s8

|Node|Controller| |Node|Compute|
|----|----|----|----|----|
|CPU|6 core|    |CPU|4 core|
|memory|4 GB|    |memory|4 GB|
|SSD|40 GB|    |SSD|40 GB|
|NIC1|192.168.10.11/24|    |NIC1|192.168.10.12/24|
|NIC2|10.0.10.11/24|    |NIC2|10.0.10.12/24|

- ubuntu18.04.5에서는 Netplan을 이용하여 네트워크를 설정한다. (위의 기술된 내용에 따라 Controller Node와 Compute Node를 설정한다.)
```bash
vi /etc/netplan/00-installer-config.yaml
> # Controller Node 설정
network:
  ethernets:
    enp0s3:
      addresses:
      - 192.168.10.11/24
      nameservers: {}
    enp0s8:
      dhcp4: false
      addresses:
      - 10.0.10.11/24
      gateway4: 10.0.10.1
      nameservers:
        addresses: [8.8.8.8]
  version: 2

# 네트워크 적용
netplan apply
```

- 호스트 설정을 수정한다.(Controller Node과 Compute Node 모두 동일하게 설정한다.)
```bash
vi /etc/hosts
> # 아래 내용 추가
192.168.10.11 controller
192.168.10.12 compute
```

### Network Time Protocol (NTP)
- NTP를 설정하기 전에 인터넷이 되는지, Node 사이에 통신이 되는지 확인한다.
```bash
# 인터넷 확인
ping 8.8.8.8
pung www.google.com

# Compute Node 확인
ping 192.168.10.12
ping compute # Controller Node에서 확인
ping controller # Compute Node에서 확인
```

- Controller Node 설정
```bash
# chrony 패키지 설치
apt install chrony 

# 환경 설정
vi /etc/chrony/chrony.conf
>
server 192.168.10.11 iburst
allow 192.168.10.0/24

# 서비스 재시작
service chrony restart
```

- Compute Node 설정
```bash
# chrony 패키지 설치
apt install chrony

# 환경 설정
vi /etc/chrony/chrony.conf
>
server controller iburst

# 서비스 재시작
service chrony restart
```

- 동작 확인
```bash
chronyc sources
```

### SQL database
```bash
# 패키지 설치
apt install mariadb-server python3-pymysql

# 환경설정
vi /etc/mysql/mariadb.conf.d/99-openstack.cnf
>
[mysqld]
bind-address = 192.168.10.11

default-storage-engine = innodb
innodb_file_per_table = on
max_connections = 4096
collation-server = utf8_general_ci
character-set-server = utf8

# 서비스 재시작
service mysql restart
```

```bash
# MariaDB 초기 설정
# 모두 Y해주고, 패스워드만 stack으로 설정한다.
mysql_secure_installation
```


### Message queue

### Memcached

### Etcd

<br>

## 1. _Identity service (keystone)_

<br>


## 2. _Image service (glance)_

<br>


## 3. _Placement service_ 

<br>


## 4. _Compute service (nova)_

<br>


## 5. _Networking service (neutron)_

<br>


## 6. _Dashboard (horizon)_

<br>


## 7. _Block Storage service (cinder)_


***






