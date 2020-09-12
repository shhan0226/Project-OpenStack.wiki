## 개요
오픈스택 설치 방법은 [이전](https://github.com/shhan0226/Project-OpenStack/wiki/%5B2020%5D-Stein-%EB%B2%84%EC%A0%84-Manual-%EC%84%A4%EC%B9%98) 방법과 같습니다.<br>
본 설치에서는 ARM서버를 기반해 발생하는 이슈들을 정리함을 목적으로 합니다.

## ARM 서버
- ARM 서버 성능은 다음과 같다.

|list|description|
|----|-----------|
|Model| V-Raptor DevKit (엑세스랩의 ARM 서버 키트) | 
|CPU|Cortex-A53(ARM), 24 core|  
|memory|16 GB|
|SSD|240 GB|
|NIC1|192.168.35.55/24|  


## 설치 전 참고 사항
- 프로젝트의 OpenStack 설치 환경은 [ubuntu 18.04.5 Server](https://releases.ubuntu.com/18.04.5/)이다.
  
- python3 및 pip3 설치
   ```bash
   apt install python3-pip -y
   update-alternatives --install /usr/bin/python python /usr/bin/python3.6 1
   update-alternatives --config python
   sudo -H pip3 install --upgrade pip
   ```

- simplejson 설치
   ```bash
   sudo pip install simplejson 
   sudo pip install --ignore-installed simplejson
   ```

- MariaDB 10.5 설치 설정
   ```bash
   sudo apt-key adv --fetch-keys 'https://mariadb.org/mariadb_release_signing_key.asc'
   sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] 
   https://ftp.harukasan.org/mariadb/repo/10.5/ubuntu bionic main'
   ```
- 오픈스택 stein 버전 저장소 설정 / 업데이트 / 설치
   ```bash
   sudo add-apt-repository cloud-archive:stein
   apt update && apt dist-upgrade
   apt install python3-openstackclient
   ```
- _**[Error] grub-efi 오류**_
  ```bash
  dpkg: error processing package grub-efi-arm64-signed (--configure):
  dependency problems - leaving unconfigured
  No apport report written because the error message indicates its a followup error from a 
  previous failure.
                          Errors were encountered while processing:
  grub-efi-arm64
  grub-efi-arm64-signed
  E: Sub-process /usr/bin/dpkg returned an error code (1)
  ```
  _**[Error-sol] grub 재설정**_
  ```bash
  sudo apt-get purge grub\*

  sudo apt install grub-common
  sudo apt install grub2-common
  # sudo apt-get install grub-efi

  sudo apt-get autoremove
  sudo update-grub
  ```


***

<br>


## 0. 기본 패키지 설치
- 기본 패키지는 Controller Node에 설치한다.

### SQL database
```bash
# 패키지 설치
apt install mariadb-server python3-pymysql

# 환경설정
vi /etc/mysql/mariadb.conf.d/99-openstack.cnf
>
[mysqld]
bind-address = 192.168.35.55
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
- 오픈스택의 모든 명령어를 스케줄링하기 위함

```bash
# 패키지 설치
apt install rabbitmq-server
rabbitmqctl add_user openstack stack
rabbitmqctl set_permissions openstack ".*" ".*" ".*"
```

### Memcached
- 자주 사용되는 정보를 메모리에 저장해 두었다 사용하기 위함

```bash
# 패키지 설치
apt install memcached python3-memcache

# 환경 설정
vi /etc/memcached.conf
>
-l 192.168.35.55

# 서비스 재시작
service memcached restart
```
### Etcd

```bash
# 패키지 설치
apt install etcd
```

- _**[Error] etcd 설치 오류 발생할 경우!**_

```bash
dpkg: error processing package etcd-server (--configure):
 installed etcd-server package post-installation script subprocess returned error exit status 1
dpkg: dependency problems prevent configuration of etcd:
 etcd depends on etcd-server; however:
  Package etcd-server is not configured yet.

dpkg: error processing package etcd (--configure):
 dependency problems - leaving unconfigured
No apport report written because the error message indicates its a followup error from a previous failure.
                          Errors were encountered while processing:
 etcd-server
 etcd
E: Sub-process /usr/bin/dpkg returned an error code (1)
```

- _**[Error-Sol] ARM기반 etcd 설치**_

```bash
# https://packages.ubuntu.com/search?keywords=etcd
# https://computingforgeeks.com/how-to-install-etcd-on-ubuntu-18-04-ubuntu-16-04/

export ETCD_UNSUPPORTED_ARCH=arm64

sudo apt -y install wget
export RELEASE="3.2.17"
wget https://github.com/etcd-io/etcd/releases/download/v${RELEASE}/etcd-v${RELEASE}-linux-arm64.tar.gz

tar xvf etcd-v${RELEASE}-linux-arm64.tar.gz
cd etcd-v${RELEASE}-linux-arm64
sudo mv etcd etcdctl /usr/local/bin
etcd --version

sudo mkdir -p /var/lib/etcd/
sudo mkdir /etc/etcd

sudo groupadd --system etcd
sudo useradd -s /sbin/nologin --system -g etcd etcd
sudo chown -R etcd:etcd /var/lib/etcd/

systemctl daemon-reload
systemctl start etcd.service
```

- etcd 추가 설정

```bash
# 환경설정
vi /etc/default/etcd
>
ETCD_NAME="controller"
ETCD_DATA_DIR="/var/lib/etcd"
ETCD_INITIAL_CLUSTER_STATE="new"
ETCD_INITIAL_CLUSTER_TOKEN="etcd-cluster-01"
ETCD_INITIAL_CLUSTER="controller=http://192.168.10.11:2380"
ETCD_INITIAL_ADVERTISE_PEER_URLS="http://192.168.10.11:2380"
ETCD_ADVERTISE_CLIENT_URLS="http://192.168.10.11:2379"
ETCD_LISTEN_PEER_URLS="http://0.0.0.0:2380"
ETCD_LISTEN_CLIENT_URLS="http://192.168.10.11:2379"

# 서비스 등록 및 재시작
systemctl enable etcd
systemctl restart etcd
```

***

<br>

## 1. Identity service (keystone)

### 데이터베이스에 keystone 등록
```bash
mysql

CREATE DATABASE keystone;

GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' \
IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' \
IDENTIFIED BY 'stack';

flush privileges;

exit
```

### KeyStone 서비스 설치 및 설정
- 인증 서비스를 거쳐 자원에 접근할 수 있도록 하기 위함

```bash
# 서비스 설치
apt install keystone

# 환경설정
vi /etc/keystone/keystone.conf
>
[database]
connection = mysql+pymysql://keystone:stack@controller/keystone

[token]
provider = fernet

# 데이터베이스 등록
su -s /bin/sh -c "keystone-manage db_sync" keystone

keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
keystone-manage credential_setup --keystone-user keystone --keystone-group keystone

# keyston bootstrap
keystone-manage bootstrap --bootstrap-password stack \
  --bootstrap-admin-url http://controller:5000/v3/ \
  --bootstrap-internal-url http://controller:5000/v3/ \
  --bootstrap-public-url http://controller:5000/v3/ \
  --bootstrap-region-id RegionOne

# 아파치 환경설정
vi /etc/apache2/apache2.conf
>
ServerName controller

# 아파치 재시작
service apache2 restart
```

- _**[Error] 아파치 오류**_
```bash
$ service apache2 restart
Job for apache2.service failed because the control process exited with error code.
See "systemctl status apache2.service" and "journalctl -xe" for details.

$ systemctl status apache2.service
● apache2.service - The Apache HTTP Server
   Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
  Drop-In: /lib/systemd/system/apache2.service.d
           └─apache2-systemd.conf
   Active: failed (Result: exit-code) since Sat 2020-09-12 11:44:34 KST; 20s ago
  Process: 8117 ExecStart=/usr/sbin/apachectl start (code=exited, status=1/FAILURE)
 Main PID: 4691 (code=exited, status=1/FAILURE)

Sep 12 11:44:34 ubuntu1804 systemd[1]: Starting The Apache HTTP Server...
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: no listening sockets available, shutting down
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: AH00015: Unable to open logs
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: Action 'start' failed.
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: The Apache error log may have more information.
Sep 12 11:44:34 ubuntu1804 systemd[1]: apache2.service: Control process exited, code=exited status=1
Sep 12 11:44:34 ubuntu1804 systemd[1]: apache2.service: Failed with result 'exit-code'.
Sep 12 11:44:34 ubuntu1804 systemd[1]: Failed to start The Apache HTTP Server.
root@ubuntu1804:~# journalctl -xe
Sep 12 11:43:55 ubuntu1804 systemd[1]: apache2.service: Control process exited, code=exited status=1
Sep 12 11:43:55 ubuntu1804 systemd[1]: apache2.service: Failed with result 'exit-code'.
Sep 12 11:43:55 ubuntu1804 systemd[1]: Failed to start The Apache HTTP Server.
-- Subject: Unit apache2.service has failed
-- Defined-By: systemd
-- Support: http://www.ubuntu.com/support
-- 
-- Unit apache2.service has failed.
-- 
-- The result is RESULT.
Sep 12 11:44:27 ubuntu1804 systemd[1]: Starting The Apache HTTP Server...
-- Subject: Unit apache2.service has begun start-up
-- Defined-By: systemd
-- Support: http://www.ubuntu.com/support
-- 
-- Unit apache2.service has begun starting up.
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: no listening sockets available, shutting down
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: AH00015: Unable to open logs
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: Action 'start' failed.
Sep 12 11:44:27 ubuntu1804 apachectl[8031]: The Apache error log may have more information.
Sep 12 11:44:27 ubuntu1804 systemd[1]: apache2.service: Control process exited, code=exited status=1
Sep 12 11:44:27 ubuntu1804 systemd[1]: apache2.service: Failed with result 'exit-code'.
Sep 12 11:44:27 ubuntu1804 systemd[1]: Failed to start The Apache HTTP Server.
-- Subject: Unit apache2.service has failed
-- Defined-By: systemd
-- Support: http://www.ubuntu.com/support
-- 
-- Unit apache2.service has failed.
-- 
-- The result is RESULT.
Sep 12 11:44:34 ubuntu1804 systemd[1]: Starting The Apache HTTP Server...
-- Subject: Unit apache2.service has begun start-up
-- Defined-By: systemd
-- Support: http://www.ubuntu.com/support
-- 
-- Unit apache2.service has begun starting up.
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: (98)Address already in use: AH00072: make_sock: could not
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: no listening sockets available, shutting down
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: AH00015: Unable to open logs
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: Action 'start' failed.
Sep 12 11:44:34 ubuntu1804 apachectl[8117]: The Apache error log may have more information.
Sep 12 11:44:34 ubuntu1804 systemd[1]: apache2.service: Control process exited, code=exited status=1
Sep 12 11:44:34 ubuntu1804 systemd[1]: apache2.service: Failed with result 'exit-code'.
Sep 12 11:44:34 ubuntu1804 systemd[1]: Failed to start The Apache HTTP Server.
-- Subject: Unit apache2.service has failed
-- Defined-By: systemd
-- Support: http://www.ubuntu.com/support
-- 
-- Unit apache2.service has failed.
-- 
-- The result is RESULT.

```
