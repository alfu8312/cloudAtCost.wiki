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

## yum insatall/update
 - sudo yum update -y
 - sudo yum install java-1.8.0-openjdk-devel.x86_64 -y
 - 