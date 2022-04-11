This section will describe the steps to help you create config files to run your application.
For tests, we use http://localhost:81/, which is configured for nginx, since requests such as HTTP get, HTTP head are required, and the launcher also has a resume file.<br>
<br>
First you need to load the core starter project and test project
```
git clone https://github.com/gdevby/desktop-starter-launch-update-bootstrap.git
git clone https://github.com/gdevby/starter-app.git
```
Go to the directory and build the project
```
cd desktop-starter-launch-update-bootstrap 
mvn clean install
```
After that, you need to go to the config-generator directory to create configs
```
cd config-generator
``` 
This module supports a number of arguments with which you can customize applications for yourself, you can see the full list of arguments [README.md](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/config-generator/README.md).
After that, run the executable jar file with the command
```
java -jar target/config-generator-1.0.jar -url http://localhost:81/
``` 
In this example, we indicated that our configs will be available at _http://localhost:81/_. <br>
Each version of the application has its own config, for example, starter-app/1.0/appConfig.json<br>
When the launcher is started it takes the latest starter-app/appConfig.json config on the server.<br>

After that, two directories will appear:
1) _jres_configuration_default_ at the project root _config-generator_, which stores the generated jre configs. <br>
2) _target/out/starter-app_ (or any other name that you specify), contains configuration files for your desktop application.<br>

Now we need to upload the configuration files to the server, for this we need:
1) Copy directory _starter-app_ to the server from _target/out/starter-app_
2) Copy directory _jres_configuration_default_ in _starter-app_
3) Copy directory _jres_default_ in _starter-app_ from _starter-app/example-compiled-app/jres_default_

An example of how the structure should look like on the server can be found by clicking on [link](https://github.com/gdevby/starter-app/tree/master/example-compiled-app/server). 
<br>

There are two ways to start downloading and running our test desktop application: <br>
1)Installer. You can find out how to create an installer for your OS in the section [**Creating Installers**](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/wiki/Creating-Installers)<br>
2)Starter-core. To do this, go to the directory starter-core and run the command
```
java -jar target/starter-core-1.0.jar -uriAppConfig http://locahost:81/starter-app/
```
_starter-app is the name of your application that you specified when generating configs. The default is starter-app_
<br>

For the release application, you need to change the value in the starter-core module in the by.gdev.model.StarterAppConfig#DEFAULT_CONFIG class to your URI and compile this module.

*The launcher will wait for the message "starter can be closed" in the log from the running desktop application, this means that the program has started correctly and when the launcher receives this message it will complete its process. And the desktop application process will continue to work.