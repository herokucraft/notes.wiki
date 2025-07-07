
Перечисленные ниже действия сократили время загрузки на моей системе примерно на 65-70%, у вас результаты могут быть не такими впечатляющими, но все еще должны быть внушительными. 

Первым делом заменим OpenJDK. Так аргументы смогут работать эффективнее. 

Для слабых и средних компьютеров следует выбрать [GraalVM CE 21 (AOT)](https://github.com/graalvm/graalvm-ce-builds/releases/tag/jdk-21.0.2). Она позволит сэкономить драгоценную ОЗУ. 

Для хороших и мощных ПК следует выбрать [Zulu 21 LTS](https://www.azul.com/downloads/?version=java-21-lts#zulu). Она позволит по максимуму использовать возможности хорошего железа.

Переходим на страницу и скачиваем архив под нужную систему и архитектуру. Распаковываем в удобное место. Затем, переходим в настройки лаунчера/версии и выбираем там нашу JVM по пути /распакованный_архив/bin/javaw(.exe)

Теперь перейдем к кастомным аргументам Java. На этом этапе можете выключить выделение ОЗУ в лаунчере, т.к. мы сделаем это самостоятельно, через аргументы. Существующие аргументы тоже можно удалить. 

Аргументы для слабых/средних ПК: 

`-Xms3G -Xmx6G -XX:+UseG1GC -XX:MaxGCPauseMillis=150 -XX:G1HeapRegionSize=2M -XX:InitiatingHeapOccupancyPercent=40 -XX:MaxMetaspaceSize=512M -XX:TieredStopAtLevel=1 -XX:CICompilerCount=1 -XX:+UseStringDeduplication -XX:+PerfDisableSharedMem -Djava.awt.headless=true`

Аргументы для хороших/мощных ПК:

`-Xms10G -Xmx14G -XX:+UseZGC -XX:MaxGCPauseMillis=100 -XX:ConcGCThreads=6 -XX:+UseLargePages -XX:MaxMetaspaceSize=1G -XX:+AlwaysPreTouch -XX:TieredStopAtLevel=4 -XX:ParallelGCThreads=8 -XX:+UseNUMA -XX:+PerfDisableSharedMem -Djava.awt.headless=true`

Параметры -Xms и -Xmx вы можете подкорректировать под свою систему, в варианте для слабых/средних ПК ориентир идет на 8 ГБ ОЗУ, а для хороших/мощных на 32 ГБ.  

Готово! Теперь Minecraft должен запускаться заметно шустрее!



