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
* 기능
  * health check
  * env : 설정 가능 환경 목록 제시
  * info : properties 설정들
  * metrics : 매트릭스 정보를 표시 (메모리, 실행 중인 스레드 수, REST 응답 시간 등)
  * trace : 마지막 100개의 HTTP Request
  * dump : 스레드 활동 덤프
  * caches : 사용가능한 캐시 노출
  * conditions : configuration 또는 auto-configuration 되는 class들의 성공 여부와 이유를 설명
  * mappings : Request와 매핑되어 있는 handler 정보를 가져옴
  * logfile : log 정보를 가져옴
* 필요정보만 노출 가능, custom 가능
*  <font color=red>▲ 자주 실행시킨다면 application 성능에 어느 정도 영향을 미치는가? </font>
* intelliJ endpoint 사용
* spring mvc 이용해서 heapdump 가능
* 기본적으로 모두 메모리 저장 = 서버 다운 시 모든 data는 사라짐
* UI 모니터링 tool
  * 스프링부트 Admin : 서버 구동 후 client application의 정보가 웹에 표시
  