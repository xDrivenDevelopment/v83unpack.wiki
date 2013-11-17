# Mini howto: Установка jenkins и его использование с 1С для синхронизации хранилища и git.

## Введение

[jenkins-ci](http://jenkins-ci.org/) - сервер непрерывной интеграции.
[Описание непрерывной интеграции в wikipedia](http://ru.wikipedia.org/wiki/%D0%9D%D0%B5%D0%BF%D1%80%D0%B5%D1%80%D1%8B%D0%B2%D0%BD%D0%B0%D1%8F_%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D1%8F) 

Jenkins будем использовать как сервер для запуска по расписанию определенных команд. 

## Установка 

Зависимоcти: 

* [java](http://java.com/en/download/)
* [jenkis-ci](http://jenkins-ci.org/)  
>   в отличии от официальных рекомендаций я использую запуск jenkins не в качестве сервиса, а просто запуск через bat файл. Поэтому скачиваю не инсталятор, а простой [war файл](http://mirrors.jenkins-ci.org/war/latest/jenkins.war). Запуск произвожу с помощью bat файла. В bat файле определяем переменную JENKINS_HOME - путь к каталогу, где у нас будет хранится все настройки и данные наших задач. По умолчанию в данном каталоге и будут находится наши выполняемые задачи и данные, для этих задач, так называемые job's workspace. Вот такой простой bat файл, позволяет вам добавить в автозагрузку запуск сервера jenkins. По умолчанию запускается на 8080 порте, в любом браузере переходим по адресу [localhost:8080](http://localhost:8080). 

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

        Структура каталога D:\builds\ будет состоять из каталога ant и jenkins, git.
        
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

У jenkins есть 3 базовых группы выполнения job :

1. Подготовительный - определяется необходимость выполнения задачи, то ли по расписанию, то ли по другому условию (например изменились исходные коды, проекта). 
2. Запуск сборки, тут может выполнятьса несколько шагов. 
3. Анализ результата - определяется успешно/неуспешно было выполненно, какие действия необходимо выполнить после выполнения задачи, например: отправить письмо о неуспешности или запустить другую задачую. 

При создании задачи, нам необходимо определить как минимум первые 2 шага. Для этого нам необходимо создать хранилище гит, для этого создадим новый проект git по пути D:\builds\git\upp , согласно [справке](https://github.com/pumbaEO/v83unpack/wiki) создадим в этой папке 2 файла 
AUTHORS (можно оставить пустым) и VERSION(начальную версию ставим какую пожелаем, если у вас более 1000 версий, вряд ли вам будет выгодно сейчас запускать полную синхронизацию - это будет очень долго) и сделаем первый коммит. 

Так же необходима, так называемая "сервисная база", взять можно [здесь](https://drive.google.com/file/d/0B-qWqFSX4qILek53TFljSmpfZEU/edit?usp=sharing), простая база, созданна на основе "Инстументы разработчика", пользователь admin, папроль 1. 

Заходим по адрессу [localhost:8080](http://localhost:8080). Создаем новую задачу(проект), выбираем пункт "_Новая задача(New Job)_", пишем произволное наименование, например **sync1CtoGit** и выбираем "Build a free-style software project" [красивые скрнишоты на официальной странице есть](https://wiki.jenkins-ci.org/display/JENKINS/Building+a+software+project). 

В разделе _"Управление исходным кодом(		
Source Code Management)_ в разделе _Multiple SCMs_ нажимаем _"Add SCM"_ и в выпадающием списке выбираем _"Git"_, в поле "Repository URL" указываем путь к репозиторию v83unpack, это может быть как сетеовой путь(https://github.com/pumbaEO/v83unpack.git), так и локальный (d:\builds\git\v83unpack). По умолчанию клонирование указанного репозитария будет происходить в корень проекта, нам этого не надо, т.к. там будет распологаться еще множество необходимых нам файлов, поэтому укажем путь для клонирования в v83unpack. Раздел "Additional Behaviours", нажимаем "Add" и "Check out to a sub-directory" ![Рисунок с выбором подпапки][jenkinsv83unpackgit] в появившемся поле _"Local subdirectory for repo"_ указываем **v83unpack**

Добавляем еще один репозиторий исходного кода, повторяем только теперь указываем путь к созданному нами репозиторию **D:\builds\git\upp** и _"Local subdirectory for repo"_ указываем как **src** . 

Можно запускать проект, в результате по пути **D:\builds\jenkins\jobs\sync1CtoGit\workspace** будет создана папка и в ней будут 2 папки **v83unpack** и **src**
>>    в случаии ошибки клонирования, заходим в настройки jenkins (Глобальные настройки) и настраиваем путь к git. 

Копируем в каталог **D:\builds\jenkins\jobs\sync1CtoGit\workspace**  предварительно скаченную "сервисную базу", путь будет выглядеть так **D:\builds\jenkins\jobs\sync1CtoGit\workspace\ibservice** , копируем в корень папки **workspace** файл [build.xml](https://drive.google.com/file/d/0B-qWqFSX4qILTC1MTnhvWUZlSTQ/edit?usp=sharing). 

Добавляем _"Шаг сборки (Add build step)"_ и выбираем _Выполнить команду Windows (Execute Windows batch command)_ и пишем такой набор комманд:
```
chcp 1251
echo f | xcopy q:\repo\upp\1cv8ddb.1CD %WORKSPACE%\1cv8ddb.1CD
ant syncrepo

```
Обратим внимание на строчку 
``` 
echo f | xcopy q:\repo\upp\1cv8ddb.1CD %WORKSPACE%\1cv8ddb.1CD
``` 
путь q:\repo\upp\1cv8ddb.1CD указывает на файл базы данных хранилища 1С. 

Все файлы скопированы, можно запускать синхронизацию для задачи **sync1CtoGit** выбираем команду _"Собрать сейчас"_ , переходим на шаг сборки и смотрим вывод консоли ![Рисунок с просмотром ошибки отсутствия авторов][jenkinsconsoleoutput]

Видим на рисунке, что не удалось найти автора для следующей итерации и поэтому не прошла синхронизация. Uuid автора есть, имя как выглядит в хранилище тоже есть, поэтому можем смело добавить эти данные в файл AUTHORS нашего git хранилища, сделать commit и снова запустить синхронизацию. 
После некоторого ожидания, можно будет увидеть как в локальном репозитории src постепенно добавляются версии синхронизированные с хранилищем. 
![Рисунок просмотр лога для git в каталоге jenkins][gitlogviewInJenkinsWorkspace]





[jenkinsv83unpackgit]: ./jenkinsv83unpackgit.png 
[jenkinsconsoleoutput]: ./jenkinsconsoleoutput.png
[gitlogviewInJenkinsWorkspace]: ./gitlogview.png








    