# Eclipse
1. Git repository clonen 
2. Java view 
3. New -> Other -> Git repository
4. Rechtsklick -> configure -> convert to maven project
5. Rechtsklick -> Run as.. -> Maven build -> Goals: clean install 

Checkout new Branch

1. Java view
2. Repository -> Team -> switch to... -> other
3. remote tracking -> select Branch
4. checkout...
5. create new local branch

# Server
1. Per Terminal in /target gehen
2. java -jar leuphanytics-0.0.1-SNAPSHOT.jar
3. localhost:8080 aufrufen

Alternative: 
1. Eclipse Marketplace
2. "Spring Tool" suchen
3. Sprint Tools(aka Spring IDE...) installieren
4. Project -> run as -> Sprint boot App 
5. Localhost:8080 aufrufen

# Build Maven project Terminal
Runs and starts the application:
mvn clean package spring-boot:run

Creates jar which can be shared
mvn clean install

# Add RIOT API and OJDBC to Maven

## Riot Api Java
Terminal:
`mvn install:install-file -DgroupId=com.github.rithms -DartifactId=riot-api-java -Dversion=3.9.0 -Dpackaging=jar -Dfile=riot-api-java-3.9.jar -DgeneratePom=true`

Pom.xml
`<dependency>`
			`<groupId>com.github.rithms</groupId>`
			`<artifactId>riot-api-java</artifactId>`
			`<version>3.9.0</version>`
		`</dependency>`

## OJDBC 8
mvn install:install-file -DgroupId=com.oracle -DartifactId=ojdbc8 -Dversion=12.2.0.1.0 -Dpackaging=jar -Dfile=ojdbc8.jar -DgeneratePom=true