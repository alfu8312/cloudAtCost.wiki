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

## 시간대변경
 - ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

## yum insatall/update
 - sudo yum update -y
 - 