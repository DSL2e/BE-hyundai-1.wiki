> .gradle : Gradle 빌드 도구가 프로젝트를 빌드하는데 사용하는 설정과 캐시파일들이 저장(개발자가 편집하는 경우 거의 없음)

<br>

> .idea : IntelliJ IDEA IDE (통합 개발 환경)에서 프로젝트에 대한 설정 파일과 메타데이터를 저장하는 디렉토리

<br>

> grade :  Gradle 빌드 도구에 대한 설정 파일 및 메타데이터가 저장되는 디렉토리

<br>

>  src
 - main : 소스 코드 저장
   - (Spring boot apllication 설정) resources/application.yml  
application.yml - 스프링 부트 애플리케이션의 설정을 관리하는 파일
1. 서버 포트 설정
2. 데이터 베이스 연결 설정
3. 로깅 설정
4. 프로파일 설정
5. 기타 설정
 - Test : 테스트 코드 

<br>
 
> .gitignore : git 저장소에 안올릴 파일 지정

<br>

> build.gradle : 프로젝트의 의존성, 플러그인, 테스크 등 빌드에 필요한 설정이 기술

ex.
 - plugins 블록 : 사용할 플로그인 지정
~~~
plugins {
    id 'java'
    id 'idea'
}
~~~

 - 프로젝트 정보 설정 : 그룹명, 버전, java 소스 코드 호환성 등을 설정
~~~
group 'codesquad'
version '1.0-SNAPSHOT'
sourceCompatibility = 11
~~~

 - repositories 블록 : 프로젝트에서 사용할 외부 라이브러리를 검색할 곳 지정 
~~~
repositories {
    mavenCentral()
}
~~~

 - dependencies 블록: 프로젝트에서 사용할 라이브러리 의존성 지정
~~~
dependencies {
    implementation 'ch.qos.logback:logback-classic:1.2.3'
    implementation 'com.google.guava:guava:29.0-jre'
    implementation 'ch.qos.logback:logback-classic:1.2.3'
    implementation 'com.github.jknack:handlebars:4.2.0'
}
~~~

<br>

> gradlew : gradle의 명령 파일. macOS과 Linux용

<br>

> gradle.bat : gradle의 명령 파일. windows 용

<br>

> setting.gradle : 프로젝트 설정 정보 파일
