# Getting Started
This is a full guide to setup a RenJava application and run it. Note, this is a Windows 10/11 guide. The project is compatible with Linux and Mac but the instructions may vary. There is a lot of spoon feeding as I want this guide to help those who have never used Java before.

## Requirements
* Java - Please look at the [README.md](https://github.com/HackusatePvP/RenJava/blob/master/README.md) for the exact java version you need. (Can install this within Intellij)
* IDEA - (Integrated development environment application). I will be using [IntelliJ Community](https://www.jetbrains.com/idea/download/) for this guide.
  * Note: Be wary of terms and licenses. Typically, Community Edition is not allowed for commercial purposes. Since this guide is just a demo, there is no commercial intent. This is not legal advice.

## Installing RenJava
You can clone RenJava using the GitHub desktop application or Git commands. You can also download it as a zip and extract it to your projects folder.
Next open the folder with Intellij. You will have to trust the project to use it.

![intell](https://github.com/HackusatePvP/RenJava/assets/17661627/a2a76bba-dfc1-4740-9298-c0f3f4c9da65)
![open](https://github.com/HackusatePvP/RenJava/assets/17661627/1b1fa5a5-b7e6-4d66-be36-be6f353684eb)
![trust](https://github.com/HackusatePvP/RenJava/assets/17661627/27369fb8-acdc-41c7-ae90-bef13e55be17)

Now you will have to setup the project SDK (software development kit) to the Java version requirement. You can download JDK (java development kit) from Intellij if you do not have it installed already. Select `File -> Project Structure -> Project`. Then click on the SDK drop down box and select the proper JDK or `Download JDK`. If you are downloading JDK set the proper version and use amazon-corretto for the second box. Set the language level to the correct Java version. Now click on the `Modules` side menu option. Select the Language level drop down box and set it the correct Java version. At the bottom of the menu click `Apply` and exit the menu.

**IMPORTANT**
The screenshot below is outdated and shows the incorrect java version. Do not use Java 17. Use the current supported Java version. 

![image](https://github.com/HackusatePvP/RenJava/assets/17661627/526cb852-fdd4-44d2-8e8b-1c761c7a8124)

Next in the Maven side panel run `mvn install`. This will create a couple of jar files in the `target` directory.

![maven control](https://github.com/HackusatePvP/RenJava/assets/17661627/63af74c9-bd8d-4bac-8cec-0673b7f912e0)
![mvn run](https://github.com/HackusatePvP/RenJava/assets/17661627/356672a0-fa1b-4d1b-92b6-51005a2560ce)

RenJava is now installed onto your computer. When you run the install command it will install the project to your local maven repository. `C:\Users\You\.m2\repository\me\piitex\renjava` Please ensure this directory exists and replace `You` with your computers username.

## Project Setup
Next you need to create your own project. Select `file -> New -> Project.` Ensure the build system is set to Maven and the language is set to Java. Define the Java jdk to the version RenJava supports. If you do not have a JDK you can download it within Intellij. Configure the advanced settings to properly define the projects group id and artifact. If you are new to maven to keep things simple follow this naming scheme. Group id should be `me.you.game` where you is your alias or name. Artifact should be the name of your game, for the following guide my project and artifact will be called `HeroAdventure`. Next press create.

**IMPORTANT** The screen shot below is outdated. Please do not use Java 17, instead, use the proper java version.

![new project](https://github.com/HackusatePvP/RenJava/assets/17661627/3af2ab27-a20b-4e66-80e6-01f6ca457436)

When you create the project and open the window intellij should automatically open the pom.xml. If not please open the pom file and paste in the following. Do **NOT** change anything here. You can paste this anywhere past the <properties> section.
```xml
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.4</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>me.piitex.renjava.Main</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```
After this you will have to add RenJava as a dependency. This step is tricky because my RenJava version will be different from yours. Please check the `pom.xml` file in your RenJava project folder and find the version at the top.

![renjava version](https://github.com/HackusatePvP/RenJava/assets/17661627/cf82f5f1-b51c-48e8-b764-15719f81a6fb)

Now paste the following into YOUR projects pom.xml. and replace <version> with the version you got above. This can go anywhere below the <properties> section.
```xml
    <dependencies>
        <dependency>
            <groupId>me.piitex</groupId>
            <artifactId>RenJava</artifactId>
            <version>0.1.164-beta</version>
        </dependency>
    </dependencies>
```

Next delete the `Main` class and make a new class which is the name of your Artifact. In my case I will make HeroAdventure. If you are new to Intellij simply right click on the last package/folder to open up the context menu.
![image](https://github.com/HackusatePvP/RenJava/assets/17661627/02d5e097-a9ce-4812-95b6-f01a86f61c4c)
![image](https://github.com/HackusatePvP/RenJava/assets/17661627/2f9a0808-0214-4e6e-9147-bc02069134d8)

Press `enter` key to create the class. Now we have to make our class `extends` the `RenJava` class.
```java
import me.piitex.renjava.RenJava;

public class HeroAdventure extends RenJava {
}
```
Note: Your class will highlight red with errors. Press `ALT+Enter` to open a context menu. You can also hover over the highlighted part to view the keybinds.

![image](https://github.com/HackusatePvP/RenJava/assets/17661627/9039b0ec-929b-40b8-b0ee-2d39a260666b)

Next select `Implement methods`. You can select this by clicking on the option or pressing `enter`. On the next screen make sure everything is selected and select `ok` or press `enter` again.

![image](https://github.com/HackusatePvP/RenJava/assets/17661627/45d2428e-1f96-4c15-bdf5-f82e2211bfa8)
![implement](https://github.com/HackusatePvP/RenJava/assets/17661627/2dce0b05-5ff5-4faf-b831-1ab1fc5cb9af)

Now you should have the following.
```java
package me.piitex.game;

import me.piitex.renjava.RenJava;
import me.piitex.renjava.gui.Container;
import me.piitex.renjava.gui.Window;

public class HeroAdventure extends RenJava {
    @Override
    public void preEnabled() {
        
    }

    @Override
    public void createBaseData() {

    }

    @Override
    public Window buildSplashScreen() {
        return null;
    }

    @Override
    public Container buildMainMenu(boolean rightClick) {
        return null;
    }

    @Override
    public void createStory() {

    }

    @Override
    public void start() {

    }
}
```
Now for the last step. For our class we need to annotate it with `Game` and `Configuration`. This tells the framework information and general configuration for the application.
```java
package me.piitex.game;

import me.piitex.renjava.RenJava;
import me.piitex.renjava.api.Game;
import me.piitex.renjava.configuration.Configuration;
import me.piitex.renjava.gui.Container;
import me.piitex.renjava.gui.Window;

@Game(name = "Hero Adventure", author = "piitex", version = "1.0.0")
@Configuration(title = "{name} {version}", width = 1920, height = 1080)
public class HeroAdventure extends RenJava {
    @Override
    public void preEnabled() {
        
    }

    @Override
    public void createBaseData() {

    }

    @Override
    public Window buildSplashScreen() {
        return null;
    }

    @Override
    public Container buildMainMenu(boolean rightClick) {
        return null;
    }

    @Override
    public void createStory() {

    }

    @Override
    public void start() {

    }
}
```

### Game
The game annotation is used to gather details about the game. This information is used for loggers and information in the `about` menu.

### Configuration
* Title - The title is the title for the window. You can use the following placeholders
  * {name} - Is the name provided in the `Game` annotation.
  * {version} - Is the version provided in the `Game` annotation.
  * {author} - Is the author provided in the `Game` annotation.
* width - This is NOT the window width. This is the base resolution for the game. If you don't know what that is set it to 1920.
* height- This is NOT the window height. This is the base resolution for the game. If you don't know what that is set it to 1080.
* windowIconPath - You can leave this as default or change it. Only change it if you have a window icon file.

Now you are done setting up the project. The wiki is still under construction, the next steps will be linked at a later date.