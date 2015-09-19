Preview releases (alpha* versions) are deployed to jcenter.
In order to use preview release in your projects, add our preview repository to `pom.xml`:

```xml
    <repositories>
        <repository>
            <id>protostuff-preview</id>
            <url>http://dl.bintray.com/protostuff/preview</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </repository>
    </repositories>
    <pluginRepositories>
        <pluginRepository>
            <id>protostuff-preview</id>
            <url>http://dl.bintray.com/protostuff/preview</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </pluginRepository>
    </pluginRepositories>
```