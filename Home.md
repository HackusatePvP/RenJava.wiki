Wiki is under construction. There may be parts that are outdated and unfinished.

## Table of contents
* [Getting Started](https://github.com/HackusatePvP/RenJava/wiki/Getting-Started)

## Troubleshoot
Below is all the known issues that occur when setting up the project. Use `control f` to find your error. If its not listed create an issue report.
### No main manifest attribute
This error occurs because you need to specify the main-class in the shading plugin inside the `pom.xml`. RenJa comes with a main class you just have to call it.

Full shading plugin.
```xml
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
```

Part that is needed.
```xml
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>me.piitex.renjava.Main</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
```
 

## Contact
