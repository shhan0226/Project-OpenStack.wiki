> _**Welcome to the Project-OpenStack wiki!**_

***

# Project-OpenStack

오픈스택 설치 및 운영 스터디를 위한 저장소입니다

<br>

# Table of Contents
- [2020] Stein 버전 Manual 설치
## [2020] Stein 버전 Manual 설치

### 프로젝트 레퍼러스
- [OpenStack Installation Guide](https://docs.openstack.org/install-guide/index.html)
- [Identity service – keystone installation for Stein](https://docs.openstack.org/keystone/stein/install/)
- [Image service – glance installation for Stein](https://docs.openstack.org/glance/stein/install/)
- [Placement service – placement installation for Stein](https://docs.openstack.org/placement/stein/install/)
- [Compute service – nova installation for Stein](https://docs.openstack.org/nova/stein/install/)
- [Networking service – neutron installation for Stein](https://docs.openstack.org/neutron/stein/install/)
- [Dashboard – horizon installation for Stein](https://docs.openstack.org/horizon/stein/install/)
- [Block Storage service – cinder installation for Stein](https://docs.openstack.org/cinder/stein/install/)

<br>

### 설치 전 참고 사항
- 프로젝트의 OpenStack 설치 환경은 ubuntu 18.04이다.
  - [`OpenStack Queens is installable direct using Ubuntu 18.04 LTS.`](https://docs.openstack.org/install-guide/preface.html)

- 프로젝트의 python 버전은 3.6.9이다.
  - [`Glance is tested with unit and functional tests running Python 3.5.`](https://docs.openstack.org/glance/stein/install/get-started.html)
  - python3을 이용하여 pip3를 설치, python3과 pip3을 python과 pip로 설정
   ```bash
   apt install python3-pip -y
   update-alternatives --install /usr/bin/python python /usr/bin/python3.6 1
   update-alternatives --config python
   sudo -H pip3 install --upgrade pip
   ```
  - 설치 도중 simplejson 오류가 발생함, 사전에 simplejson 설치함
   ```bash
   sudo pip install simplejson 
   sudo pip install --ignore-installed simplejson
   ```

- 프로젝트의 MariaDB 10.5이다.
  - 10.1과 10.3 버전에서 오류가 발생하였음.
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


### 0. _기본 패키지 설치_

### Security


### Host networking

### Network Time Protocol (NTP)

### SQL database

### Message queue

### Memcached

### Etcd

<br>

### 1. _Identity service (keystone)_

<br>


### 2. _Image service (glance)_

<br>


### 3. _Placement service_ 

<br>


### 4. _Compute service (nova)_

<br>


### 5. _Networking service (neutron)_

<br>


### 6. _Dashboard (horizon)_

<br>


### 7. _Block Storage service (cinder)_


***






