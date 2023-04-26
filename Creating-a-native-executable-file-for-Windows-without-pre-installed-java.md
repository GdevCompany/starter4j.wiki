### Install GraalVM

Download GraalVM from the [GraalVM Releases на GitHub](https://github.com/graalvm/graalvm-ce-builds/releases). Select a Java version, then unzip the archive.<br>
Then you need to set the variables _PATH_ и _JAVA_HOME_. Being mindful that there may be multiple JDKs installed on the machine. Open a Windows command prompt and run the following commands. 
```
setx /M PATH “C:\Program Files\<graalvm install dir>\bin;%PATH%” 
setx /M JAVA_HOME “C:\Program Files\<graalvm install dir>”
```
To verify if GraalVM is installed successfully, restart the command prompt and execute command:
```
java -version
```
<img align="middle" width="1000" src="https://user-images.githubusercontent.com/48221408/232991717-907036e6-a74a-444c-8060-b8bada12ad9e.jpg"
alt="GraalVM version" />

Add Native Image support in GraalVM. GraalVM comes with a package manager, gu, that downloads and installs packages not included in the core distribution. 
```
cd %JAVA_HOME%\bin
gu install native-image
```
Check for installed features to see if Native Image was added:
```
gu list
```
<img align="middle" width="600" src="https://user-images.githubusercontent.com/48221408/232992820-2673427f-9fa7-4142-a554-69693c50207e.jpg"
alt="gu list function" />
### Install Visual Studio Build Tools и Windows 10 SDK 
On Windows, for creating Native Image requires Visual Studio Code and Microsoft Visual C++(MSVC).<br>
Download the Visual Studio Build Tools  (C development environment) from [visualstudio.microsoft.com.](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16)<br>
Start the Visual Studio Build Tools installation by clicking on .exe file.<br>
Check the Desktop development with C++ box in the main window. Also, on the right side under «Installation Details», choose Windows 10 SDK, and click the «Install».<br>
Now that you have the Windows 10 SDK and Visual Studio tools installed, you can start using GraalVM Native Image.<br>
On Windows, the native-image builder will only work when it’s executed from the x64 Native Tools Command Prompt.<br>
Use this command if you have the Visual Studio Build Tools installed: 
```
C:\Program Files (x86)\Microsoft Visual Studio\2019\BuildTools\VC\Auxiliary\Build\vcvars64.bat
```
Alternatively, you can launch a Dev command prompt from the Visual Studio 2019.<br>
<img align="middle" width="400" src="https://user-images.githubusercontent.com/48221408/232994001-13da4078-b532-4696-8741-de75847f80d7.jpg"
alt="vs dev console" />
<br>
You can then create your own executable file from the command line. Go to the directory where the jar file is located and run the command:
```
native-image -jar starter.jar starter
```
Then you can run the executable file: 
```
./starter
```