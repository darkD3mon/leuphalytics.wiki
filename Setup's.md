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