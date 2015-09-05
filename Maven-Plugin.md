# Generate HTML documentation

Usage:

```xml
<plugin>
    <groupId>io.protostuff</groupId>
    <artifactId>protostuff-compiler-maven-plugin</artifactId>
    <version>2.0.0-SNAPSHOT</version>
    <executions>
        <execution>
            <id>html</id>
            <goals>
                <goal>html</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Plugin defaults:

| Option   | Default value                                  |
|----------|------------------------------------------------|
| `source` | `src/main/proto`                               |
| `target` | `${project.build.directory}/generated-html`    |
