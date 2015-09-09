## 1. sahagin-groovy.jar dependency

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

```Groovy
import org.sahagin.runlib.external.PageDoc
import org.sahagin.runlib.external.TestDoc

@PageDoc("Contact page")
class ContactPage {

    @TestDoc("set name '{name}'")
    void setName(String name) {
        ....
    }

    @TestDoc("name")
    String getName() {
        ....
    }

    @TestDoc("set mail address '{0}'")
    public void setMail(String email) {
        ....
    }

    ....
}
```

- Methods or classes without the annotations are also displayed on the Sahagin report, so you don't need to add the annotations to all your classes and methods.
- Use {parameter name} or {parameter index start from 0} to include method argument information in @TestDoc
- @TestDoc description of the get methods such as "getName" method should be noun such as "name" rather than verb such as "get name". Then, assertEquals(contactPage.getName(), 'user A') becomes "check that name equals to 'user A'", for example.

We think maybe you want to use Sahagin with Geb. If you use Geb and it's page object, you can add test method descriptions by adding "testDoc" option to content DSL as below:

```Groovy
import geb.Page
import org.sahagin.runlib.external.PageDoc
import org.sahagin.runlib.external.TestDoc

@PageDoc("Contact page")
class ContactPage extends Page {
    static url = "...."
    static content = {
        name (testDoc: "name") { $(name: "your-name") }
        mail (testDoc: "mail address") { $(name: "your-mail") }
        ....
    }
    
    ....
}
```

Document Work In Progress