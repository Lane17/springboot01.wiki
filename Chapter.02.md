# Gradle
* mac Path : /usr/local/Cellar/gradle

# Gradle 설치 및 빌드

* 메이븐 - XML 기반, 동적인 행위에 제약
* 그루비 기반
* Ant로 부터 기본적인 빌드 도구 기능
* Maven으로부터 의존 라이브러리 관리 기능 차용
* 멀티 프로젝트 구성 시에 설정 주입 방식 (메이븐 - 상속 구조)

# Gradle Wrapper
* gradlew : 리눅스/맥 용 셸 스크립트
* gradlew.bat : 윈도우용 배치 스크립 
* gradle/wrapper/gradle-wrapper.jar : Wrapper JAR
* gradle/wrapper/gradle-wrapper.properties : 그레이들 설정 정보 프로퍼티 파일

## 자동설치
* gradle wrapper가 프로젝트 첫 설정 시 그레이들 관련 빌드 설정을 자동으로 해준다.
* 버전 변경
  - project 구성 시 : gradle-wrapper.properties의 distrubutionUrl을 원하는 그레들 버전으로 수정
  - gradle 버전업 (ex> 4.8.1로 버전업)
  ```
  $ ./gradlew wrapper --gradle-version 4.8.1
  ```

## 멀티 프로젝트 구성
* 공통 코드를 하나의 프로젝트로 분리하고 재사용 유리

1. <project> setttings.gradle : 그레들 설정파일, 루트 파일 추가
```
rootProject.name = 'demo'
```

2.  <module> build.gradle 
ex> settings.gradle
```
rootProject.name = 'demo'
include 'demo-web'
```

## 환경 프로퍼티 파일 설정
* 키값 형식으로 관리
* src/main/resources, application.properties
* YAML 파일 사용 : application.yml, 기본으로 부트 스타터에 내장

### YAML
* --- 기준으로 profile 설정 나눔
* application-{profile}.yml
```
java -jar ... -D spring.profiles.active=dev
```
* YAML 장점
  - 깊이에 따라 관계구분 : List, Set, Map 바인딩 매핑

###  어노테이션 매핑
* @Value : SpEL
* @ConfigurationProperties : 유연한 바인딩, 메타 데이터 지원 (JSON 제공)

#### @Value
* 키를 정확히 입력, 없는 경우 예외처리 중요
* 계층 : @Value("${property.test.name}")
* 단일키 : @Value("${propertyTest}")
* 디폴트 : @Value("${noKey: default value}")
* 배열 매핑 : @Value("propertyTestArray")
* split 사용 : @Value("#{'${propertyTestList}'.split(',')}")

#### @ConfigurationProperties
* prefix 사용해서 값 바인딩
* @Component 선언 필요
```
@ConfigurationProperties(prefix="fruit")
```
* POJO 타입 매핑도 제
* 유연한 매핑 - 소문자, 케밥 표기법 지원

# 자동 환경 설정
* @SpringBootApplication = @SpringBootConfiguration + @EnableAutoConfiguration + @ComponentScan
* @SpringBootConfiguration : @Configuration 대체, 스프링 부트 전용
* @EnableAutoConfiguration : 설정 자동화
* @ComponentScan : @Configuration 에서 사용할 @Component 설정 클래스 찾음, 디폴트 : 루트 경로

## EnableAutoConfiguration
* @Import(AutoConfigurationImportSelector.class) : 자동 설정 지원
  - selectImports() : 자동 설정할 빈을 결정
  - META-INF/spring.factories : EnableAutoConfiguration 자동설정할 타깃 클래스
  - META-INF/spring-configuration-metadata.json : 자동 설정에 사용할 프로퍼티 정의 파일
  - org/springframework/boot/autoconfigure : 미리 구현해놓은 자동 설정 리스트

---
번외

# Gradle 설정
* compile -> implementation 으로 대체
* implementation 
* compileOnly
* annotationProcessor
* runtimeOnly
* testImplementation
* testCompileOnly

Reference : [Gradle setting][gradlelink1], [Gradle dependency][gradlelink2]

[gradlelink1]: https://docs.gradle.org/current/userguide/java_library_plugin.html#sec:java_library_configurations_graph

[gradlelink2]: https://docs.gradle.org/current/userguide/core_dependency_management.html

# 의존성 관리

> 빌드관리 :
dependency(의존성), publication(발행)

> dependency :
dependency resolution : 프로젝트에 필요한 라이브러리 받기
transitive dependencies : 라이브러리 실행에 필요한 다른 라이브러리 받기

Reference :  [의존성][resolution]

[resolution]: https://m.blog.naver.com/PostView.nhn?blogId=fltltmxjs&logNo=80196592289&proxyReferer=https%3A%2F%2Fwww.google.com%2F

