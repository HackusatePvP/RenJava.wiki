Updating games to the latest game engine can be challenging because sometimes updates can change the framework and API around. This page will help you update your project and where to find key information.

## Updating
Updating RenJava is very easy to do whether you use the public Maven version or the source version. If you are using Maven simply just update the `<version>` tag inside the RenJava dependency to the latest version. If you compiled RenJava from souce just download the new source version and run `mvn clean install`. 

## RenJava sources
RenJava has JavaDoc available inside the sources and comes compiled by both maven and the compiled version from the project. You can view documentation information by hovering over RenJava classes or interfaces. 
![image](https://github.com/HackusatePvP/RenJava/assets/17661627/de3be72c-2843-4c64-b425-f00044b2a7ca)

You can also go to the specific class to view the information. 


![image](https://github.com/HackusatePvP/RenJava/assets/17661627/2db383ad-14a5-4a32-8725-3affae510200)

Okay but why is javadoc so important? Because all API changes regarding RenJava are documented in javadoc. In sources you can also view @APIChanges which go into detail if any changes are made to the specific function. 

## Errors
Your project may have errors once you have updated in may be caused by API changes in the framework. Sometimes classes can get moved around so if the class doesn't exist remove the import and try re-importing it. Some classes can also have name changes if that's the case this wiki should be updated to reflect any class name changes.

Functions can also be moved around and straight up removed if its not necessary. It's very useful if you can view the source code while coding your own game. 

## All set
Once your project is all set with no errors just re-compile it and get the game ready for production. 
