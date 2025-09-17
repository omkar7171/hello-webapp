# Hello WebApp (Java 17 + Maven + Tomcat 10)

A simple "Hello World" web application using Java 17, built with Maven, deployable as a WAR on Tomcat 10.

## Usage

1. Build WAR:
   ```bash
   mvn clean package
   ```
2. Deploy the `target/hello-webapp.war` to Tomcat 10's `webapps/` directory.
3. Start Tomcat and visit:
   - http://localhost:8080/hello-webapp/
   - http://localhost:8080/hello-webapp/hello
