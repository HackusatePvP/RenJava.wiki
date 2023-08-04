Make sure you have at least setup the main menu of your game or the jar will not launch.
```java
    @Override
    public MainTitleScreenView buildTitleScreen() {
        MainTitleScreenView screenView = new MainTitleScreenView(this);
        return screenView;
    }
```

## Maven
To compile simply run the maven command `clean install`. You might get two jar files use the one with the highest file size.
![image](https://github.com/HackusatePvP/RenJava/assets/17661627/b144ccaa-d453-45da-8b72-eca07ba4c1f4)

To run the jar use the java command. `java -jar yourjarname.jar` In my case it would be; `java -jar Ren-Test-1.0-SNAPSHOT.jar`. Run the command to make sure everything works. If you have any errors that may be my fault check [troubleshooting](https://github.com/HackusatePvP/RenJava/wiki#troubleshoot).
