# 시작하기
 - ssh 접속 확인
 - Run Mode 변경

## 사용자생성
 - useradd {username}
 - {username} passwd
 - chmod u+w /etc/sudoers
 - vi /etc/sudoers 추가 (userid ALL=(ALL) NOPASSWD: ALL)
 - chmod u-w /etc/sudoers

## yum insatall/update