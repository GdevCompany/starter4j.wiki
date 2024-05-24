СТАТЬЯ НЕ РАБОТАЕТ. ПРИЧИНА: https://github.com/oracle/graal/issues/3084

### Установка GraalVM

Загрузите GraalVM из репозитория [GraalVM Releases на GitHub](https://github.com/graalvm/graalvm-ce-builds/releases) . Выберите нужную версию Java, после чего разархивируйте архив.<br>
Затем необходимо настроить переменные _PATH_ и _JAVA_HOME_. Необходимо помнить о том, что на машине может быть установлено несколько JDK. Откройте командную строку Windows и выполните следующие команды. 
```
setx /M PATH “C:\Program Files\<graalvm install dir>\bin;%PATH%” 
setx /M JAVA_HOME “C:\Program Files\<graalvm install dir>”
```
Чтобы убедиться, что GraalVM успешно установлен, перезапустите командную строку и выполните  команду:
```
java -version
```
<img align="middle" width="1000" src="https://user-images.githubusercontent.com/48221408/232991717-907036e6-a74a-444c-8060-b8bada12ad9e.jpg"
alt="GraalVM version" />

Добавить поддержку Native Image в GraalVM. GraalVM поставляется с менеджером пакетов, gu, который загружает и устанавливает пакеты, не включенные в основной дистрибутив. 
```
cd %JAVA_HOME%\bin
gu install native-image
```
Проверьте установленные функции, чтобы увидеть, был ли добавлен Native Image:
```
gu list
```
<img align="middle" width="600" src="https://user-images.githubusercontent.com/48221408/232992820-2673427f-9fa7-4142-a554-69693c50207e.jpg"
alt="gu list function" />
### Установка инструментов сборки Visual Studio и Windows 10 SDK 
В Windows для создания собственного образа требуется Visual Studio Code и Microsoft Visual C++ (MSVC).<br>
Загрузите инструменты сборки Visual Studio (среда разработки C) с сайта [visualstudio.microsoft.com.](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16)<br>
Запустите установку Visual Studio Build Tools, запустив .exe файл.<br>
Установите флажок Разработка рабочего стола на C++ в главном окне. Кроме того, справа в разделе «Сведения об установке» выберите Windows 10 SDK и нажмите кнопку «Установить».<br>
Теперь, когда у вас установлены Windows 10 SDK и инструменты Visual Studio, вы можете приступить к использованию GraalVM Native Image.<br>
В Windows native-imageBuilder будет работать только при запуске из командной строки x64 Native Tools.<br>
Используйте эту команду, если у вас установлены инструменты сборки Visual Studio: 
```
C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvars64.bat
```
Кроме того, вы можете запустить командную строку Dev из интерфейса Visual Studio 2019.<br>
<img align="middle" width="400" src="https://user-images.githubusercontent.com/48221408/232994001-13da4078-b532-4696-8741-de75847f80d7.jpg"
alt="vs dev console" />
<br>
Далее из командной строки можно создать собственный исполняемый файл. Перейдите в директорию где находится jar файл и выполните команду:
```
native-image -jar starter.jar starter
```
После чего можно запустить исполняемый файл: 
```
./starter
```





