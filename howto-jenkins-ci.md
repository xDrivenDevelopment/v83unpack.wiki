# Mini howto: Установка jenkins и его использование с 1С для синхронизации хранилища и git.

## Введение

[jenkins-ci](http://jenkins-ci.org/) - сервер непрерывной интеграции.
[Описание непрерывной интеграции в wikipedia](http://ru.wikipedia.org/wiki/%D0%9D%D0%B5%D0%BF%D1%80%D0%B5%D1%80%D1%8B%D0%B2%D0%BD%D0%B0%D1%8F_%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D1%8F) 

Jenkins будем использовать как серерв для запуска по расписанию определленных комманд. 

## Установка 

Зависимоти: 

* [java](http://java.com/en/download/)
* [jenkis-ci](http://jenkins-ci.org/)  
: в отличии от официальных рекомендаций я использую запуск jenkins не в качестве сервиса, а просто запуск через bat файл. Поэтому скачиваю не инсталятор, а простой [war файл](http://mirrors.jenkins-ci.org/war/latest/jenkins.war). Запуск произвожу с помощью bat файла. В bat файле определяем переменную JENKINS_HOME - путь к каталогу, где у нас будет хранится все настройки и данные наших задач. По умолчанию в данном каталоге и будут находится наши выполняемые задачи и данные, для этих задач, так называемые job's workspace. Вот такой простой bat файл, позволяет вам добавить в автозагрузку запуск сервера jenkins. По умолчанию запускается на 8080 порте, в любом браузере переходим по адресу [localhost:8080](http://localhost:8080). 

```

cd /d D:\work\jenkins
set JENKINS_HOME=D:\work\jenkins
start /MIN java -jar jenkins.war
rem java -jar jenkins.war

```
* [ant](http://ant.apache.org/bindownload.cgi)
: архив необходимо распакотать в любом удобном месте, указать переменную ANT_HOME, путь к распакованому архиву. Дополнительно в переменную PATH надо указать путь к bat файлу запуска ant, при указаннии переменной ANT_HOME, можно добавить в PATH такой путь %ANT_HOME%\bin;
```
set ANT_HOME=d:\builds\ant
set PATH=%PATH%;%ANT_HOME%\bin;
```

* [git](http://git-scm.com/)
* [v83unpack](https://github.com/pumbaEO/v83unpack)

## Запуск 

Итоговый bat файл будет выглядеть, так : 
```
set ANT_HOME=d:\builds\ant
set PATH=%PATH%;%ANT_HOME%\bin;

cd /d D:\builds\jenkins
set JENKINS_HOME=D:\builds\jenkins
start /MIN java -jar jenkins.war
rem java -jar jenkins.war
```

        Структура каталога D:\builds\ будет состоять из каталога ant и jenkins.
        
После запуска bat файла, переходим по адрессу [localhost:8080](http://localhost:8080), удостоверились, что jenkins запустился. Необходимо настроить плагины, для настройки необходимо перейти _Manage Jenkins(Настройки)_ ->  _Manage Plugins(Настройка плагинов)_ -> _Обновить все плагины_ -> _Перезапустить jenkins_ 

Установить необходимые плагины(для установки выбираем вкладку _Avialable(Доступные)_: 

* [**Git Plugin**](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin)
* **[FSTrigger Plugin](https://wiki.jenkins-ci.org/display/JENKINS/FSTrigger+Plugin)** - служит для определения изменения файлов и запуска задач, при изменении, в частности использую для определения, что в базе данных хранилища, что поменялось и необходимо запустить синхронизацию;
* [**Copy Artifact Plugin**](https://wiki.jenkins-ci.org/display/JENKINS/Copy+Artifact+Plugin) - для копирования файлов между проектами, например, одна задача проверяет изменения файлов и копирует их, вторая задача копирует эти же файлы не по сети, а с локального жесткого диска;
* **[Multiple SCMs Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Multiple+SCMs+Plugin)** - для возможности в одном сборочном каталоге располагать несколько репозитариев; 
* **JUnit** - для парсинга результатов тестов и вывода их уже установлен по умолчанию, устанавливать не надо отдельно. 
 
Отмечаем галочками необходимый набор плагинов и нажимаем "Download and install after restart"

Перезапускаем jenkins. 

##Создание задачи

Заходим по адрессу [localhost:8080](http://localhost:8080)






    