# 초기 세팅
## 1. eclipse
- *.jar 관련 에러 발생 시   
    - [전정프 3.8 가이드](https://www.egovframe.go.kr/wiki/doku.php?id=egovframework:dev3.8:gettingstarted)
         - [maven repository 3.8](https://maven.egovframe.go.kr/publist/HDD1/public/egovframework_v3.8/2_DevelopmentEnvironment/maven_repository_3_8.zip)을 다운
         - 해당 압축파일을 maven repository 경로에 해제
- ```org.xml.sax.SAXParseException; systemId: file:/E:/dev/eGovFrameDev-3.8.0-64bit/workspace/eclipse-workspace/.metadata/.plugins/org.eclipse.wst.server.core/tmp0/wtpwebapps/sampleuiadapterN/WEB-INF/web.xml; lineNumber: 2; columnNumber: 193; "xmlns" 속성이 "web-app" 요소에 대해 이미 지정되었습니다.```

- Missing artifact (Maven 의존성 누락)
    - pom.xml의 repository를 최신으로 교체
    ```
    <repositories>
        <repository>
            <id>central</id>
            <url>https://repo1.maven.org/maven2/</url>
        </repository>
        <repository>
            <id>egovframe</id>
            <url>https://www.egovframe.go.kr/maven/</url>
        </repository>
    </repositories>
    - 그 후, "mvn -U clean package"
    
- ContextLoaderListener ClassNotFoundException

    - 에러   
    **java.lang.ClassNotFoundException: org.springframework.web.context.ContextLoaderListener**


    - 원인  
        spring-webmvc.jar 등 Spring JAR이 배포에 포함 안 됨

        실제 Maven은 의존성을 갖고 있지만, Eclipse WTP가 WEB-INF/lib로 복사 안 함

    - 해결
        Deployment Assembly에 추가

        ***Project → Properties → Deployment Assembly → Add → Java Build Path Entries → Maven Dependencies → Finish***
        → /WEB-INF/lib 로 설정되어 있어야 함 ✅