## Contents

  * [Plain Java SE Applications](#plain-java-se-applications)
  * [Other Application Types](#other-application-types)
  * [Configurations Other Than `<mainClass>`](#configurations-other-than-mainclass)


## Plain Java SE Applications

If your project is a plain Java SE application, you need to copy and paste
the following configuration into the `<plugins>` section
of your `pom.xml` file:

```xml
<plugin>
	<groupId>com.excelsiorjet</groupId>
	<artifactId>excelsior-jet-maven-plugin</artifactId>
	<version>1.3.1</version>
	<configuration>
		<mainClass></mainClass>
	</configuration>
</plugin>
```

set the `<mainClass>` parameter, and use the following command line to build the application:

```
mvn jet:build
```

## Other Application Types

<sup>\*</sup> For a Tomcat Web application, the `<mainClass>` parameter is not needed.
Instead, you would need to add the `<tomcatHome>` parameter pointing
to a *clean* Tomcat installation, a copy of which will be used
for the deployment of your Web application at build time.
See the [Tomcat Web Applications](Tomcat-Web-Applications) section for more details.

A [Spring Boot Application](Spring-Boot-Applications) and
an [Invocation Dynamic Library](Invocation-Dynamic-Libraries) do not need a main class either,
and the main class of a [Windows Service](Windows-Services) application must extend a special class `com.excelsior.service.WinService`
of the [Excelsior JET WinService API](https://github.com/excelsior-oss/excelsior-jet-winservice-api).

## Configurations Other Than `<mainClass>`

For the complete list of parameters, refer to
the Javadoc of `@Parameter` field declarations of the
[AbstractJetMojo](https://github.com/excelsior-oss/excelsior-jet-maven-plugin/blob/master/src/main/java/com/excelsiorjet/maven/plugin/AbstractJetMojo.java)
and [JetMojo](https://github.com/excelsior-oss/excelsior-jet-maven-plugin/blob/master/src/main/java/com/excelsiorjet/maven/plugin/JetMojo.java)
classes.
Most of them have default values derived from your `pom.xml` project,
such as the `<outputName>` parameter specifying the name of the resulting executable.
