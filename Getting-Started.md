## Getting Started

If your project is a plain Java SE application, you need to copy and paste
the following configuration into the `<plugins>` section
of your `pom.xml` file:

```xml
<plugin>
	<groupId>com.excelsiorjet</groupId>
	<artifactId>excelsior-jet-maven-plugin</artifactId>
	<version>0.9.5</version>
	<configuration>
		<mainClass></mainClass>
	</configuration>
</plugin>
```

set the `<mainClass>` parameter<sup>\*</sup>, and use the following command line to build the application:

```
mvn jet:build
```

<sup>\*</sup> For a Tomcat Web application, the `<mainClass>` parameter is not needed.
Instead, you would need to add the `<tomcatHome>` parameter pointing
to a *clean* Tomcat installation, a copy of which will be used
for the deployment of your Web application at build time.
See [Building Tomcat Web Applications](#building-tomcat-web-applications) section below for more details.

An [Invocation Dynamic Library](#invocation-dynamic-libraries) does not need a main class either,
and the main class of a [Windows Service](#windows-services) application must extend a special class `com.excelsior.service.WinService`
of the [Excelsior JET WinService API](https://github.com/excelsior-oss/excelsior-jet-winservice-api).
