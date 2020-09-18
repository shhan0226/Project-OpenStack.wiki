## 개요
오픈스택 설치 방법은 [이전](https://github.com/shhan0226/Project-OpenStack/wiki/%5B2020%5D-Stein-%EB%B2%84%EC%A0%84-Manual-%EC%84%A4%EC%B9%98) 방법과 같습니다.<br>
본 문서는 ARM서버에서 발생하는 이슈들을 정리함을 목적으로 합니다.

## ARM 서버
- ARM 서버의 성능은 다음과 같다.

|list|description|
|----|-----------|
|Model| V-Raptor DevKit (엑세스랩의 ARM 서버 키트) | 
|CPU|Cortex-A53(ARM), 24 core|  
|Memory|16 GB|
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
   sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] https://mirror.yongbok.net/mariadb/repo/10.5/ubuntu bionic main'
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

- _**[Error-Sol] DevKit UI 정지 후 재시작**_
```bash
# devkit UI 정지
systemctl stop devkit_flask.service
systemctl daemon-reload

# 아파지 재시작
service apache2 restart
```

### Openstack에 Keystone 설정

```bash
# 사용자 환경등록
export OS_USERNAME=admin
export OS_PASSWORD=stack
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3

# 도메인 생성
openstack domain create --description "An Example Domain" example

# 프로젝트 생성
openstack project create --domain default \
  --description "Service Project" service

openstack project create --domain default \
  --description "Demo Project" myproject

# 유저 생성
openstack user create --domain default \
  --password-prompt myuser

# role 생성
openstack role create myrole

# user에 role 등록
openstack role add --project myproject --user myuser myrole

# token 설정
unset OS_AUTH_URL OS_PASSWORD

openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name admin --os-username admin token issue

openstack --os-auth-url http://controller:5000/v3 \
  --os-project-domain-name Default --os-user-domain-name Default \
  --os-project-name myproject --os-username myuser token issue

# 사용자 설정
vi admin-openrc
>
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=admin
export OS_USERNAME=admin
export OS_PASSWORD=stack
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2

vi demo-openrc
>
export OS_PROJECT_DOMAIN_NAME=Default
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_NAME=myproject
export OS_USERNAME=myuser
export OS_PASSWORD=stack
export OS_AUTH_URL=http://controller:5000/v3
export OS_IDENTITY_API_VERSION=3
export OS_IMAGE_API_VERSION=2

. admin-openrc

openstack token issue
```

***

<br>

> **_ARM기반 Stein 버전 설치는 여기까지 진행..._**


<br>


## 2. Image service (glance)

### 데이터베이스에 Glance 등록
```bash
mysql

CREATE DATABASE glance;

GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' \
  IDENTIFIED BY 'stack';

flush privileges;

exit
```

### Openstack에 Glance 설정

```bash
#
. admin-openrc

openstack user create --domain default --password-prompt glance

openstack role add --project service --user glance admin

openstack service create --name glance \
  --description "OpenStack Image" image

openstack endpoint create --region RegionOne \
  image public http://controller:9292

openstack endpoint create --region RegionOne \
  image internal http://controller:9292

openstack endpoint create --region RegionOne \
  image admin http://controller:9292
```

### Glance 서비스 설치 및 설정

```bash
# 서비스 설치
apt install glance

# 환경설정
vi /etc/glance/glance-api.conf
>
[database]
connection = mysql+pymysql://glance:stack@controller/glance

[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = glance
password = stack

[paste_deploy]
flavor = keystone

[glance_store]
stores = file,http
default_store = file
filesystem_store_datadir = /var/lib/glance/images/

# 데이터베이스 등록
su -s /bin/sh -c "glance-manage db_sync" glance

# 서비스 재시작
service glance-api restart
```

### Img 다운로드 및 등록

```bash
# 계정 확인
. admin-openrc

# cirros 다운로드 및 등록
wget http://download.cirros-cloud.net/0.4.0/cirros-0.4.0-x86_64-disk.img

openstack image create "cirros" \
  --file cirros-0.4.0-x86_64-disk.img \
  --disk-format qcow2 --container-format bare \
  --public

openstack image list

# centos7 다운로드 및 등록
wget https://cloud.centos.org/centos/7/images/CentOS-7-x86_64-GenericCloud.qcow2

openstack image create "centos7" \
  --file CentOS-7-x86_64-GenericCloud.qcow2 \
  --disk-format qcow2 --public

# image 리스트 확인
openstack image list
```


***

<br>


## 3. Placement service

### 데이터베이스에 Placement 등록

```bash
mysql

CREATE DATABASE placement;

GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'localhost' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON placement.* TO 'placement'@'%' \
  IDENTIFIED BY 'stack';

flush privileges;

exit
```

### Openstack에 Placement 설정
```bash
# placement 등록 및 설정
. admin-openrc

openstack user create --domain default --password-prompt placement

openstack role add --project service --user placement admin

openstack service create --name placement \
  --description "Placement API" placement

# Placement endpoint 설정
openstack endpoint create --region RegionOne \
  placement public http://controller:8778

openstack endpoint create --region RegionOne \
  placement internal http://controller:8778

openstack endpoint create --region RegionOne \
  placement admin http://controller:8778
```

### Placement 서비스 설치 및 설정
```bash
# 패키지 설치 
apt install placement-api

# 환경설정
vi /etc/placement/placement.conf
>
[placement_database]
connection = mysql+pymysql://placement:stack@controller/placement

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = placement
password = stack

# 데이터베이스 등록
su -s /bin/sh -c "placement-manage db sync" placement
# 무시) /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1280, "Name 'alembic_version_pkc' ignored for PRIMARY key.")

# 서비스 재시작
service apache2 restart

#
. admin-openrc

placement-status upgrade check

pip install osc-placement
openstack --os-placement-api-version 1.2 resource class list --sort-column name
openstack --os-placement-api-version 1.6 trait list --sort-column name
```


***

<br>


## 4. Compute service (nova)

### Controller Node

- 데이터베이스에 nova 등록

```bash
mysql

CREATE DATABASE nova_api;
CREATE DATABASE nova;
CREATE DATABASE nova_cell0;

GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'localhost' \
  IDENTIFIED BY 'stack';
GRANT ALL PRIVILEGES ON nova_api.* TO 'nova'@'%' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' \
  IDENTIFIED BY 'stack';
GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'localhost' \
  IDENTIFIED BY 'stack';
GRANT ALL PRIVILEGES ON nova_cell0.* TO 'nova'@'%' \
  IDENTIFIED BY 'stack';

flush privileges;

exit
```

- Openstack에 Nova 등록

```bash
#
. admin-openrc

openstack user create --domain default --password-prompt nova

openstack role add --project service --user nova admin

openstack service create --name nova \
  --description "OpenStack Compute" compute

#
openstack endpoint create --region RegionOne \
  compute public http://controller:8774/v2.1

openstack endpoint create --region RegionOne \
  compute internal http://controller:8774/v2.1

openstack endpoint create --region RegionOne \
  compute admin http://controller:8774/v2.1
```
- Nova 서비스 설치 및 설정
 
```bash
#
apt install nova-api nova-conductor nova-consoleauth \
  nova-novncproxy nova-scheduler

#
vi /etc/nova/nova.conf
>
[api_database]
connection = mysql+pymysql://nova:stack@controller/nova_api

[database]
connection = mysql+pymysql://nova:stack@controller/nova

[DEFAULT]
transport_url = rabbit://openstack:stack@controller
my_ip = 192.168.10.11
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = stack

#
vi /etc/nova/nova.conf
>
[vnc]
enabled = true
server_listen = $my_ip
server_proxyclient_address = $my_ip

[glance]
api_servers = http://controller:9292

[oslo_concurrency]
lock_path = /var/lib/nova/tmp

[placement]
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = stack

# 데이터베이스 등록
su -s /bin/sh -c "nova-manage api_db sync" nova
su -s /bin/sh -c "nova-manage cell_v2 map_cell0" nova
su -s /bin/sh -c "nova-manage cell_v2 create_cell --name=cell1 --verbose" nova
su -s /bin/sh -c "nova-manage db sync" nova

# 무시) /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1831, 'Duplicate index `block_device_mapping_instance_uuid_virtual_name_device_name_idx`. This is deprecated and will be disallowed in a future release')
#  result = self._query(query)
# /usr/lib/python3/dist-packages/pymysql/cursors.py:165: Warning: (1831, 'Duplicate index `uniq_instances0uuid`. This is deprecated and will be disallowed in a future release')
#  result = self._query(query)

su -s /bin/sh -c "nova-manage cell_v2 list_cells" nova

# 서비스 재시작
service nova-api restart
service nova-consoleauth restart
service nova-scheduler restart
service nova-conductor restart
service nova-novncproxy restart
```

### Compute Node

- Openstack에 Nova 설정

```bash
# 서비스 설치
apt install nova-compute

# 환경 설정
vi /etc/nova/nova.conf
>
[DEFAULT]
transport_url = rabbit://openstack:stack@controller
my_ip = 192.168.10.12
use_neutron = true
firewall_driver = nova.virt.firewall.NoopFirewallDriver

[api]
auth_strategy = keystone

[keystone_authtoken]
auth_url = http://controller:5000/v3
memcached_servers = controller:11211
auth_type = password
project_domain_name = Default
user_domain_name = Default
project_name = service
username = nova
password = stack

# 환경설정
vi /etc/nova/nova.conf
>
[vnc]
enabled = true
server_listen = 0.0.0.0
server_proxyclient_address = $my_ip
novncproxy_base_url = http://controller:6080/vnc_auto.html

[glance]
api_servers = http://controller:9292

[oslo_concurrency]
lock_path = /var/lib/nova/tmp

[placement]
region_name = RegionOne
project_domain_name = Default
project_name = service
auth_type = password
user_domain_name = Default
auth_url = http://controller:5000/v3
username = placement
password = stack

# 가상화 고속
egrep -c '(vmx|svm)' /proc/cpuinfo

# 환경설정
vi /etc/nova/nova-compute.conf
>
[libvirt]
virt_type = qemu

# 서비스 재시작
service nova-compute restart
```

### Controller Node에 Compute Node 등록
```bash
. admin-openrc
su -s /bin/sh -c "nova-manage cell_v2 discover_hosts --verbose" nova

vi /etc/nova/nova.conf
>
[scheduler]
discover_hosts_in_cells_interval = 300
```

#### _[ERROR sol] compute 노드 인식 안될 경우_
```bash
# Controller Node
nova-manage cell_v2 discover_hosts
```

### Verify (Controller Node)
```bash
. admin-openrc

openstack compute service list
openstack catalog list
openstack image list

nova-status upgrade check
```


***

<br>

## 5. Networking service (neutron)
- Nova가 자체 처리하는 네트워크인 nova-network
- SDN으로 테넌트(=프로젝트)별 가상 네트워크 생성할 Neutron으로 구분됨

#### SDN (Software Defined Networking)
- 네트워크 제어 기능(Control Plane)이 물리적 네트워크와 분리되도록 프로그래밍한 네트워크 구조이다.
- 데이터 전달 기능(Data Plane)과 하드웨어 스위치에 네트워크 제어 기능을 분리한다.

#### ML2 (Modular Layer 2)
- SDN개념을 이용해 다양한 플러그인을 지원하기에 나온 기능
- ML2 플러그인에는 타입 드라이버(네트워크 동작 방식)와 매커니즘 드라이버(네트워크 연동 방식)로 구성되고,
- 타입 드라이버에는 VLAN, GRE, VxLAN, Flat 등이 있으며, 터널링 네트워크을 위한 방식
- 매커니즘 드라이버는 OpenvSwitch, Hyper-v 등이 있다.
- 터널링 네트워크는 물리적으로 떨어져 있지만 동일 네트워크 망에 연결된 것 처럼 만들기 위해 사용함
- Openvswitch, Linuxbridge의 직접 사용이 없어지고, ML2의 3rd Party Plugin으로 대체됨
- 현재는 Openvswitch, Linuxbridge 같은 다양한 네트워크 형태와 메커니즘을 사용함

#### 셀프서비스 (Networking Option 2: Self-service networks)
- 기본적인 네트워크 방식은 인스턴스에 프로바이더 네트워크 할당만 가능함
- 프로바이더 네트워크 서비스에 L3(ip부여 및 라우팅하는 기능)을 추가함
- 일반 사용자도 라우터 같은 네트워크를 관리가 가능함
- VxLan 오버레이 네트워크 사용

## Neutron

### Controller Node
- 컨트롤 노드에는 네트워크 매니지먼트, ML2 플러그인, 리눅스 네트워크 유틸리티, Linuxbridge 에이전트, 라우터를 관리하는 L3 에이전트, DHCP 에이전트, 메타데이터 에이전트가 설치됨

#### 데이터베이스에 Neutron 등록

```bash
mysql -u root -p

CREATE DATABASE neutron;

GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'localhost' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON neutron.* TO 'neutron'@'%' \
  IDENTIFIED BY 'stack';

flush privileges;
exit
```

#### Openstack에 Neutron 등록
```bash
#
. admin-openrc

openstack user create --domain default --password-prompt neutron

openstack role add --project service --user neutron admin

openstack service create --name neutron \
  --description "OpenStack Networking" network

# endpoint 생성
openstack endpoint create --region RegionOne \
  network public http://controller:9696

openstack endpoint create --region RegionOne \
  network internal http://controller:9696

openstack endpoint create --region RegionOne \
  network admin http://controller:9696
```

#### Networking Option 2: Self-service networks
- 오픈스택 뉴트론의 기본적인 데이터베이스, 키스톤, 메시지큐 들의 접속 정보를 설정한다.
```bash
# 서비스 설치 및 설정
apt install neutron-server neutron-plugin-ml2 \
  neutron-linuxbridge-agent neutron-l3-agent neutron-dhcp-agent \
  neutron-metadata-agent

# 환경설정
vi /etc/neutron/neutron.conf
>
[database]
connection = mysql+pymysql://neutron:stack@controller/neutron

[DEFAULT]
core_plugin = ml2
service_plugins = router
allow_overlapping_ips = true
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
notify_nova_on_port_status_changes = true
notify_nova_on_port_data_changes = true

[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = stack

[nova]
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = nova
password = stack

[oslo_concurrency]
lock_path = /var/lib/neutron/tmp
```

#### ml2 설정
- 네트워크 타입을 vxlan으로 설정
- 메커니즘 드라이버는 Linuxbridge, Ml2 플로글인을 사용
```bash
vi /etc/neutron/plugins/ml2/ml2_conf.ini
>
[ml2]
type_drivers = flat,vlan,vxlan
tenant_network_types = vxlan
mechanism_drivers = linuxbridge,l2population
extension_drivers = port_security

[ml2_type_flat]
# Flat 네트워크를 provider로 지정한다.
flat_networks = provider

[ml2_type_vxlan]
vni_ranges = 1:1000

[securitygroup]
enable_ipset = true

# 브리지 설정
vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
>
[linux_bridge]
physical_interface_mappings = provider:enp0s8
# 프로바이더와 연결될 물리 네트워크 디바이스 이름을 입력한다.

[vxlan]
enable_vxlan = true
local_ip = 192.168.10.11
l2_population = true
# local_IP은 내부망 ip를 입력한다.

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver

# 
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables

# 인터페이스 드라이버를 설정한다.
vi /etc/neutron/l3_agent.ini
>
[DEFAULT]
interface_driver = linuxbridge

# nova_metadata_host는 컨트롤 노드의 내부용 ip를 설정
# metadata_proxy_shared_secret에는 임의의 비밀번호를 입력, nova.conf에도 동일
vi /etc/neutron/dhcp_agent.ini
>
[DEFAULT]
interface_driver = linuxbridge
dhcp_driver = neutron.agent.linux.dhcp.Dnsmasq
enable_isolated_metadata = true
```
#### Neutron 서비스 설정
```bash
vi /etc/neutron/metadata_agent.ini
>
[DEFAULT]
nova_metadata_host = controller
metadata_proxy_shared_secret = stack

# metadata_proxy_shared_secret 값을 동일하게 입력
vi /etc/nova/nova.conf
>
[neutron]
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = stack
service_metadata_proxy = true
metadata_proxy_shared_secret = stack

# Neuron 데이터베이스에 테이블 생성
su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron

# 서비스 재설정
service nova-api restart
service neutron-server restart
service neutron-linuxbridge-agent restart
service neutron-dhcp-agent restart
service neutron-metadata-agent restart
service neutron-l3-agent restart
```

### Compute Node
- 컴퓨트 노드에는 리눅스 네트워크 유틸리티, 네트워크를 실제 수행하는 Linuxbridge 에이전트가 설치됨
#### Neutron 서비스 설치 및 설정
```bash
apt install neutron-linuxbridge-agent

#
vi /etc/neutron/neutron.conf
>
[DEFAULT]
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone

[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = stack

[oslo_concurrency]
lock_path = /var/lib/neutron/tmp
```

#### Networking Option 2: Self-service networks
```bash
vi /etc/neutron/plugins/ml2/linuxbridge_agent.ini
>
[linux_bridge]
physical_interface_mappings = provider:enp0s8
# physical_interface_mappings에는 프로바이더와 연결될 물리 네트워크 디바이스 이름을 입력

[vxlan]
enable_vxlan = true
local_ip = 192.168.10.12
l2_population = true
# local_ip에는 내부용 ip를 입력

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver

#
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables

#
vi /etc/nova/nova.conf
>
[neutron]
url = http://controller:9696
auth_url = http://controller:5000
auth_type = password
project_domain_name = default
user_domain_name = default
region_name = RegionOne
project_name = service
username = neutron
password = stack

# 서비스 재시작
service nova-compute restart
service neutron-linuxbridge-agent restart
```

#### Verify
- 외부망의 경우 admin 계정만 생성 가능함
- 프로바이더 네트워크 선택에서 터널링 네트워크를 제외하면 flat만 사용 가능함
- flat은 l2 네트워크 망을 의미
- DHCP서버는 외부망시 사용x (pool 할당 권장), 내부망의 경우 사용
- pool할당하지 않을 경우 동일 네트워크 대역대가 자동 할당됨
```bash
# 뉴트론 서비스 확인
neutron ext-list

# 뉴트론 에이전트 확인
neutron agent-list

```

### cf) 네트워크 분석 도구

#### ip netns
- 네트워크 네임스페이스 명령어는 인터페이스, 라우팅, 터널을 관리하기 위한 범용 네트워크 도구이다.
- 이름공간(네임 스페이스)를 이용해 다른 네임스페이스와 통신이 가능하도록 한다.
- 네임 스페이스에 가상 이더넷을 할당 할 수 있으며,  양방향 파이프으로 물리적 인터페이스를 할당할 수 있다.

- Cntroller Node
```bash
# Openstack에서는 네트워크 디바이스가 필요하기에, 가상 네트워크를 생성함
# 가상 네트워크 구성을 위핸 가상 라우터와 DHCP 서버가 요구됨
$ sudo ip netns show
qdhcp-faf46c26-7d24-486f-8054-d889400b6cec (id: 1)
qrouter-3b17e658-8969-4b10-933f-c9f39586fc64 (id: 0)

# 가상 라우터의 IP 매핑 확인
$ sudo ip netns exec qrouter-3b17e658-8969-4b10-933f-c9f39586fc64 ifconfig

# DHCP 설정 확인
$ sudo ip netns exec qdhcp-faf46c26-7d24-486f-8054-d889400b6cec ifconfig
```

#### 물리 브리지 확인
```bash
ip a s br-ex
```

#### Linuxbridge
- 브리지 제어 유틸 설치
```bash
sudo apt-get install bridge-utils
```
- ip 확인
```bash
ip addr show
```
- 브리지 설정 확인
```bash
brctl show
brctl showmacs br0
```

#### OpenvSwitch
- 가상 네트워크 현황 확인
```bash
sudo ovs-vsctl show
```
- 내부용 가상 브리지,  br-int
- 컴퓨트 노드의 인스턴스간의 통신, br-tun 브리지
- 외부 통신하는 br-enp0s8 브리지
- br-enp0s8에는 외부와 통신할 때 실제 사용은 enp0s8

#### 라우터 확인
```bash
$ route -n
$ netstat -rn

# 라우팅 확인
$ ip route get 10.0.10.11
```


***

<br>


## 6. Dashboard (horizon)
### Horizon서비스 설치 및 설정
```bash
# 서비스 설치
apt install openstack-dashboard

# 환경설정
vi /etc/openstack-dashboard/local_settings.py
>
OPENSTACK_HOST = "192.168.10.11"
ALLOWED_HOSTS = '*'
OPENSTACK_KEYSTONE_URL = "http://%s:5000/v3" % OPENSTACK_HOST
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
OPENSTACK_KEYSTONE_DEFAULT_DOMAIN = 'default'
OPENSTACK_KEYSTONE_DEFAULT_ROLE = "user"
TIME_ZONE = "Asia/Seoul"
OPENSTACK_API_VERSIONS = {
    "identity": 3,
    "image": 2,
    "volume": 3,
}

#CACHES = {
#    'default': {
#         'BACKEND': 'django.core.cache.backends.memcached.MemcachedCache',
         'LOCATION': '192.168.10.11:11211',
#    }
#}
#OPENSTACK_NEUTRON_NETWORK = {
#    ...
#    'enable_router': False,
#    'enable_quotas': False,
#    'enable_ipv6': False,
#    'enable_distributed_router': False,
#    'enable_ha_router': False,
#    'enable_lb': False,
#    'enable_firewall': False,
#    'enable_vpn': False,
#    'enable_fip_topology_check': False,
#}
# SESSION_ENGINE = 'django.contrib.sessions.backends.cache'

# 아파치 설정
vi /etc/apache2/conf-available/openstack-dashboard.conf
>
WSGIApplicationGroup %{GLOBAL}

# 서비스 재시작
service apache2 reload
```


***

<br>


## 7. Block Storage service (cinder)

### Controller Node
- 데이터베이스에 Cinder 등록
```bash
mysql

CREATE DATABASE cinder;

GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'localhost' \
  IDENTIFIED BY 'stack';

GRANT ALL PRIVILEGES ON cinder.* TO 'cinder'@'%' \
  IDENTIFIED BY 'stack';

flush privileges;
exit
```

- Openstack에 Cinder 설정
```bash
#
. admin-openrc

openstack user create --domain default --password-prompt cinder

openstack role add --project service --user cinder admin

openstack service create --name cinderv2 \
  --description "OpenStack Block Storage" volumev2

openstack service create --name cinderv3 \
  --description "OpenStack Block Storage" volumev3

# v2 endpoint 설정
openstack endpoint create --region RegionOne \
  volumev2 public http://controller:8776/v2/%\(project_id\)s

openstack endpoint create --region RegionOne \
  volumev2 internal http://controller:8776/v2/%\(project_id\)s

openstack endpoint create --region RegionOne \
  volumev2 admin http://controller:8776/v2/%\(project_id\)s

# v3 endpoint 설정
openstack endpoint create --region RegionOne \
  volumev3 public http://controller:8776/v3/%\(project_id\)s

openstack endpoint create --region RegionOne \
  volumev3 internal http://controller:8776/v3/%\(project_id\)s

openstack endpoint create --region RegionOne \
  volumev3 admin http://controller:8776/v3/%\(project_id\)s
```

- Cinder 서비스 설치 및 설정
```bash
apt install cinder-api cinder-scheduler

vi /etc/cinder/cinder.conf
>
[database]
connection = mysql+pymysql://cinder:stack@controller/cinder

[DEFAULT]
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
my_ip = 192.168.10.11

[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = cinder
password = stack

[oslo_concurrency]
lock_path = /var/lib/cinder/tmp

# 데이터베이스 등록
su -s /bin/sh -c "cinder-manage db sync" cinder

# 환경설정
vi /etc/nova/nova.conf
>
[cinder]
os_region_name = RegionOne

# 서비스 재시작
service nova-api restart
service cinder-scheduler restart
service apache2 restart
```

### Storage Node
- 어떤 Node에 설치해도 상관 없음

- Cinder서비스 설치 및 설정
```bash
apt install lvm2 thin-provisioning-tools

# Create the LVM
pvcreate /dev/vdb
vgcreate cinder-volumes /dev/vdb
#pvcreate /dev/sdb
#vgcreate cinder-volumes /dev/sdb

# 환경설정
vi /etc/lvm/lvm.conf
>
devices {
filter = [ "a/vdb/", "r/.*/"]
# filter = [ "a/sda/", "a/sdb/", "r/.*/"]

#... 주석 처리
#data_alignment_offset_detection = 1
#thin_pool_metadata_require_separate_pvs = 0
#thin_pool_autoextend_threshold = 100
}

# Cinder 서비스 설치
apt install cinder-volume

# 환경설정
vi /etc/cinder/cinder.conf
>
[database]
connection = mysql+pymysql://cinder:stack@controller/cinder

[DEFAULT]
transport_url = rabbit://openstack:stack@controller
auth_strategy = keystone
my_ip = MANAGEMENT_INTERFACE_IP_ADDRESS(192.168.10.11)
enabled_backends = lvm
glance_api_servers = http://controller:9292

[keystone_authtoken]
www_authenticate_uri = http://controller:5000
auth_url = http://controller:5000
memcached_servers = controller:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = cinder
password = stack

[lvm]
volume_driver = cinder.volume.drivers.lvm.LVMVolumeDriver
volume_group = cinder-volumes
target_protocol = iscsi
target_helper = tgtadm

[oslo_concurrency]
lock_path = /var/lib/cinder/tmp

# 서비스 재시작
service tgt restart
service cinder-volume restart
```

### Verify
```bash
cinder service-list
```



### backup service (block storage node)
- 설치하지 않아도 동작에 이상이 없다.
```bash
# 패키지 설치
apt install cinder-backup

# 환경설정
vi /etc/cinder/cinder.conf
>
[DEFAULT]
backup_driver = cinder.backup.drivers.swift
backup_swift_url = SWIFT_URL

# 
openstack catalog show object-store

#
service cinder-backup restart
```