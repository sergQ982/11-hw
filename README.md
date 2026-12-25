# Домашнее задание к занятию "ELK" - Сенин С.Д.

### Задание 1. Elasticsearch 

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный. 

*Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name*.
### *Ответ:*
<img width="932" height="586" alt="image" src="https://github.com/user-attachments/assets/1c30effd-064a-4c99-b0ad-20a9a12a474b" />


---

### Задание 2. Kibana

Установите и запустите Kibana.

*Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty*.
### *Ответ:*
<img width="1280" height="747" alt="image" src="https://github.com/user-attachments/assets/ea2f1a8b-4da7-46e9-8bbc-335df0755b9e" />


---

### Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.*
### *Ответ:*
<img width="1280" height="664" alt="image" src="https://github.com/user-attachments/assets/cdf49384-f819-4bb1-85ff-6161212005cc" />


---

### Задание 4. Filebeat. 

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat. 

*Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.*
### *Ответ:*
<img width="1280" height="752" alt="image" src="https://github.com/user-attachments/assets/c69d279e-9f6f-49bd-985a-01e647aa9105" />


---
