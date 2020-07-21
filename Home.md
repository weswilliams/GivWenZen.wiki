# New
* 1.05 release - complete dependency update to latest stable versions
* 1.04 release - Merged and fixed pull requests to update fitnesse and several other dependencies

# Getting started with GivWenZen

### 1) Clone this repo and run mvn clean install to get the jars and dependencies or download the release zip https://github.com/weswilliams/GivWenZen/releases/tag/1.05

### 2) Go to a command line and cd to the directory you unzipped the files to and run 

    java -jar ./lib/fitnesse-standalone.jar

### 3) Run the example [SliM](http://fitnesse.org/FitNesse.UserGuide.SliM) test at http://localhost/SlimExamples and the [SliM](http://fitnesse.org/FitNesse.UserGuide.SliM)  tests for GWZ http://localhost/GivWenZenTests 

### 4) Create your own example [FitNesses](http://fitnesse.org/FrontPage) page modeled after the example test 

### import and start should go in [SetUp](http://fitnesse.org/FitNesse.UserGuide.SpecialPages) or [SuiteSetUp](http://fitnesse.org/FitNesse.UserGuide.SpecialPages)
    |import|
    |org.givwenzen|
    
    |script|
    |start|giv wen zen for slim|
### this is your test
    |script|
    | given| a ToDo item is due tomorrow |
    | when | the date changes to tomorrow  |
    | then | a notification exists indicating the ToDo is due |
### 5) Create the [StepClass step class] and [StepMethod methods] like the class below ===
```java
package bdd.steps;
    
@DomainSteps
public class ExampleSteps {    
      @DomainStep( “a ToDo item is due (.*)” )
      public void createToDoWithDueDateOf(String date) {
        // do something
      }
    
      @DomainStep( “the date changes to (.*)” )
      public void theDateIs(String date) {
        // do something
      }
    
      @DomainStep( “a notification exists indicating the ToDo is due” )
      public boolean verifyNotificationExistsForDueToDo() {
        // do something
        return false;
      }    
}
```

### 6) Run the test

----
# Dependencies

## required for main classes (see maven for the most accurate dependencies list)
 * *java 10*
 * !path ./lib/junit-4.12.jar
 * commons-logging-1.2.jar
 * javassist-3.25.0-GA.jar
 * log4j-1.2.17.jar
 * guava-27.1-jre.jar
 * failureaccess-1.0.1.jar
 * listenablefuture-9999.0-empty-to-avoid-conflict-with-guava.jar
 * error_prone_annotations-2.2.0.jar
 * j2objc-annotations-1.1.jar
 * animal-sniffer-annotations-1.17.jar
 * checker-qual-2.5.2.jar
 * commons-vfs-20050307052300.jar
 * dom4j-1.6.1.jar
 * slf4j-api-1.7.26.jar
 * slf4j-simple-1.7.26.jar
 * velocity-engine-core-2.0.jar
 * lucene-core-7.1.0.jar
 * lucene-queries-7.1.0.jar
 * lucene-queryparser-7.1.0.jar
 * lucene-sandbox-7.1.0.jar

## additional requirements for test classes (see maven for the most accurate dependencies list)
 * hamcrest-core-1.3.jar
 * junit-4.5.jar
 * mockito-core-2.28.jar
 * fest-assert-1.4.jar
 * fest-util-1..1.6.jar
 * objenesis-2.6.jar 
 * byte-buddy-1.9.10.jar
 * byte-buddy-agent-1.9.10.jar