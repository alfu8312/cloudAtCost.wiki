# 시작하기
 - VM 생성요청
 - ssh 접속 확인
 - Run Mode 변경

## 사용자생성
 - useradd {username}
 - {username} passwd
 - chmod u+w /etc/sudoers
 - vi /etc/sudoers 추가 (userid ALL=(ALL) NOPASSWD: ALL)
 - chmod u-w /etc/sudoers

## 기본설정
 - (시간대변경) sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime
 - (옵션) vi /etc/hostname, hostname -F /etc/hostname
 - (ES 5이상) sudo sysctl -w vm.max_map_count=262144

## 기본설치(yum insatall/update 등)
 - sudo yum update -y
 - sudo yum install java-1.8.0-openjdk-devel.x86_64 -y
 - wget https://downloads.lightbend.com/scala/2.11.11/scala-2.11.11.tgz

 (python 설치, repo 추가)
 - rpm -qa epel-release
 - yum install epel-release
 - yum install -y https://centos7.iuscommunity.org/ius-release.rpm
 - yum install -y python36u python36u-libs python36u-devel python36u-pip
   (pip 확인해보고 추가 yum install python-pip)

 (python ln 변경)
 - ln -s /bin/python3.6 /bin/python3
 - unlink /bin/python
 - ln -s /bin/python3 /bin/python

 - sudo reboot

## Hadoop + Spark
 - wget http://apache.mirror.cdnetworks.com/hadoop/common/hadoop-2.7.4/hadoop-2.7.4.tar.gz
 - wget http://apache.mirror.cdnetworks.com/spark/spark-2.2.0/spark-2.2.0-bin-hadoop2.7.tgz

## ES + Kibana 
 - wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.3.tar.gz
 - wget https://artifacts.elastic.co/downloads/kibana/kibana-5.6.3-linux-x86_64.tar.gz
