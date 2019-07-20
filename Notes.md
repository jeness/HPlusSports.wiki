# Client Server Arichitecture:
+ web client send request to web server
+ web server response to web client
+ communcation through HTTP

# CGI(Common Gateway Interface) scripts:
- Programs that help web servers generate dynamic webpages
- Not feasible, since this creates a new process for every new request
- Pulls down the performance
- Traditional way

# Servlets:
- Robust server-side programming to generate dynamic web content
- Efficient as opposed to CGI scripts - creates a thread for every new request
- Works along with all JVM features, such as platform independence, object orientation, multithreading, and garbage collection

# Setup Approaches:
1. export in eclipse as .war pacakge and use startup.bat to start the apache tomcat to launch the war file
2. Maven or Gradle - set up the entire project structure and configure build path with all libraries necessary
3. JBoss, WebLogic, GlassFish, or any Java EE - compliant containers/servers for hosting the application
4. Jenkins: Ask the build tool to deploy and run the project on the server
5. NetBeans or IntelliJ IDE for development
6. Any other relational database