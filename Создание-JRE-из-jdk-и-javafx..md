Можно уменьшить размер скачанных файлов приложением. Каждая JRE создается под свою операционную систему (Linux, Windows, macOS), и под архитектуру x64 или arm для макоси.

# Создание JRE.

1. Перейдите по ссылке https://www.oracle.com/java/technologies/downloads/#java17. В зависимости от версии вашей операционной системы, скачайте нужную вам JDK. В нашем примере это операционная система Linux версии x64 Compressed Archive (ссылка: https://download.oracle.com/java/17/latest/jdk-17_linux-x64_bin.tar.gz).

2. Далее перейдите по этой ссылке https://gluonhq.com/products/javafx/. Выберите 17 версию JavaFX, операционную систему Linux и тип jmods. И скачайте данную версию. В нашем примере по ссылке https://download2.gluonhq.com/openjfx/17.0.11/openjfx-17.0.11_linux-x64_bin-jmods.zip.

3. Создайте папку в которую переместите скачанные вами два архива. И разъархивируйте их в этой же папке. В нашем примере папка находится в директории jre17 (путь /home/pavel/jre17), и две наши разъархивированные JDK по пути /home/pavel/jre17/jdk-17_linux-x64_bin и /home/pavel/jre17/openjfx-17.0.11_linux-x64_bin-jmods.

4. Используя универсальную команду вы создадите готовую директорию вашего JRE. Откройте терминал, введите команду cd /home/pavel/jre21 (ПОЯСНЕНИЯ: Вместо /home/pavel введите именно ваше название данной директории), и вставьте данную команду:
home/pavel/jre17/jdk-17_linux-x64_bin/jdk-17.0.11/bin/jlink --module-path /home/pavel/jre17/openjfx-17.0.11_linux-x64_bin-jmods/javafx-jmods-17.0.11 --add-modules java.se,jdk.crypto.cryptoki,javafx.web,javafx.swing --bind-services --output build/jre-17.0.11-linux-x64

5. В директории /home/pavel/jre17 создаться директория build в которой будет хранится ваша JRE с названием jre-17.0.11-linux-x64. Данную директорию заархивируйте в тип .zip. 

Вот и вся инструкция для создания собственного JRE, эту JRE можно использовать для вашего приложения, которое будет запускать пускатель.

# Создание JRE для пускателя.

1. Перейдите по ссылке https://www.oracle.com/java/technologies/downloads/#java17. В зависимости от версии вашей операционной системы, скачайте нужную вам JDK. В нашем примере это операционная система Linux версии x64 Compressed Archive (ссылка: https://download.oracle.com/java/17/latest/jdk-17_linux-x64_bin.tar.gz).

2. Создайте папку в которую переместите скачанный вами архив. И разъархивируйте его в этой же папке. В нашем примере папка находится в директории jre17 (путь /home/pavel/jre17), и наша разъархивированная JDK по пути /home/pavel/jre17/jdk-17_linux-x64_bin.

3. Используя универсальную команду вы создадите готовую директорию вашего JRE. Откройте терминал, введите команду cd /home/pavel/jre21 (ПОЯСНЕНИЯ: Вместо /home/pavel введите именно ваше название данной директории), и вставьте данную команду: home/pavel/jre17/jdk-17_linux-x64_bin/jdk-17.0.11/bin/jlink --add-modules java.se,jdk.crypto.cryptoki --bind-services --output build/jre-17.0.11-linux-x64.

4. В директории /home/pavel/jre17 создаться директория build в которой будет хранится ваша JRE с названием jre-17.0.11-linux-x64. Данную директорию заархивируйте в тип .zip.

Вот и вся инструкция для создания JRE пускателя, эту JRE можно использовать для запуска пускателя.