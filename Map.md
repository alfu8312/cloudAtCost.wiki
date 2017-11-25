## 아키텍처
* db+서버 : elasticsearch
* 프론트 : vue.js + vuetify
* 데이타크롤링 : crontab + logstash
* 시각화 : kibana + d3


## 설치
 (Elastic stack)
* wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.0.0.tar.gz
* wget https://artifacts.elastic.co/downloads/kibana/kibana-6.0.0-linux-x86_64.tar.gz
* wget https://artifacts.elastic.co/downloads/logstash/logstash-6.0.0.tar.gz

## 설정
 (elasticsearch)  
* (profile에 추가) ulimit -u 8192
* (profile에 추가) ulimit -n 65536
* sysctl -w vm.max_map_count=262144
* (elastic.yml에 추가) network.host: 0.0.0.0

(kibana)
* (kibana.yml에 추가) server.host: "0.0.0.0"