# Q&A
### JAR vs WAR
|   | JAR   | WAR  |
|---|---|---|
|   |Java Archive   |Web Application Archive/Resource   |
|   |자유로운 아카이브 구조   |WEB-INF, META-INF 정의된 구조   |
|   |excutable JAR라면 부가적인 소프트웨어없이 커맨드라인에서 실행   |Servlet/JSP 환경에서 배포되어 실행|
|   |java class, libraries, resources, metadata file모두 포함 | 배포디스크립터가 있음 (web.xml) |

### Spring Actuator 역할 
* application 상태를 종합적으로 정리해서 제공
* health check