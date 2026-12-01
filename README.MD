# Домашнее задание к занятию "`Система сбора логов Elastic Stack`" - `Симаров Дмитрий`
__________

# Задание 1
По факту, в исходном `help` в `docker-compose.yml` есть еще сервис `some_application` с названием контейнера `some_app`, поэтому их 6:

![Задание 1_1](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/img/01-01.png)

![Задание 1_2](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/img/01-02.png)

![Задание 1_5](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/img/01-05.png)

# Задание 2

![Задание 2_1](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/img/02-01.png)

Изменения в файлах:
 - [docker-compose.yml](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/help/docker-compose.yml)
    - добавил проброс порта 5000 для `logstash`
    ```
        - 5000:5000
    ```


 - [logstash.conf](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/help/configs/logstash.conf)
   - добавил `tcp` input
   - разветвил output на `tcp-json-*` и `logstash-*`

[Вся директория help с моими изменениями](https://github.com/arccos2x-lwr/monitoring_elk_hw/blob/main/help)