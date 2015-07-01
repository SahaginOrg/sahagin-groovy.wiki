## 1. sahagin.jar dependency

Unlike [Sahagin-Java](https://github.com/SahaginOrg/sahagin-java), Sahagin-Groovy does not require any additional JVM argument.

### If you use Maven

Add dependency to your pom.xml file.

```xml
<dependencies>
  <dependency>
    <groupId>org.sahagin</groupId>  
    <artifactId>sahagin-groovy</artifactId>  
    <!-- use the current latest version --> 
    <version>**</version> 
  </dependency>
</dependencies>
```

### If you use Gradle

Add dependency to your build.gradle file.

```groovy
dependencies {
    // use the current latest version
    compile 'org.sahagin:sahagin-groovy:**'
}
```

### If you use jar file directory

Download sahagin-groovy-**.zip from [here](https://github.com/SahaginOrg/sahagin-groovy/releases) and add all jar files in the zip file to the Groovy class path.

## 2. Add annotations

Add @PageDoc annotations to your page object class declarations, and add @TestDoc annotations to your page object methods or any other methods.

Document Work In Progress


