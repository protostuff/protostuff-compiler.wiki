Protostuff does not support configurable formatting for generated code. Instead, this responsibility is delegated to external tools. For example, you can use [formatter-maven-plugin](https://github.com/revelc/formatter-maven-plugin).

Sample configuration:

```xml
<plugin>
    <groupId>net.revelc.code</groupId>
    <artifactId>formatter-maven-plugin</artifactId>
    <version>0.5.2</version>
    <executions>
        <execution>
            <phase>generate-sources</phase>
            <goals>
                <goal>format</goal>
            </goals>
            <configuration>
                <directories>
                    <directory>${project.build.directory}/generated-sources/proto</directory>
                </directories>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Please note that `formatter-maven-plugin` configuration should be declared after `protostuff-maven-plugin`.