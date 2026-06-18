Развертывание артефактов в Maven Central выполняется с помощью плагина ``central-publishing-maven-plugin``.

Основная настройка публикации находится в главном файле ``pom.xml`` проекта:
```
<plugin>
    <groupId>org.sonatype.central</groupId>
    <artifactId>central-publishing-maven-plugin</artifactId>
    <version>0.10.0</version>
    <extensions>true</extensions>
    <configuration>
        <publishingServerId>central</publishingServerId>
    </configuration>
</plugin>
```

Для публикации используется профиль deploy, который выполняет следующие действия:
* подписывает артефакты с помощью GPG;
* генерирует архив с исходным кодом (sources);
* генерирует архив с документацией (javadoc).

Данные артефакты являются обязательными требованиями Maven Central.

### Настройка учетных данных

Для авторизации необходимо добавить учетные данные пользовательского токена в файл ``settings.xml`` Maven. Токен создается в Sonatype Central Portal.

```
<settings>
  <servers>
    <server>
      <id>central</id>
      <username><!-- token username --></username>
      <password><!-- token password --></password>
    </server>
  </servers>
</settings>
```

Идентификатор сервера (id) должен совпадать со значением параметра ``publishingServerId``, указанного в настройках плагина.

### Настройка GPG

Публикуемые артефакты должны быть подписаны GPG-ключом. Для этого необходимо создать пару ключей (публичный и приватный) и настроить профиль Maven с идентификатором публичного ключа:

```
  <profiles>
    <profile>
      <id>gpg</id>
        <properties>
          <gpg.keyname><!-- id --></gpg.keyname>
        </properties>
    </profile>
  <profiles>

  <activeProfiles>
    <activeProfile>gpg</activeProfile>
  </activeProfiles>
```

### Выполнение публикации
Из корневого каталога проекта выполнить команду:

``mvn clean deploy -P deploy``

Во время выполнения сборки GPG запросит пароль от приватного ключа для подписи артефактов. После успешного завершения загрузки артефактов необходимо перейти на страницу Deployments в Sonatype Central Portal и подтвердить публикацию.

Дополнительные настройки плагина можно найти в документации: https://central.sonatype.org/publish/publish-portal-maven
