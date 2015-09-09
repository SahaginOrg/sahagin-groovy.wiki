The set up step to use Sahagin-Groovy with Geb.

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

Add @PageDoc annotations to your Geb page object class declarations, add "testDoc" options to content DSLs.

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

You can also add @TestDoc annotations to test methods just like Sahagin-Java, see [2. Add annotations](https://github.com/SahaginOrg/sahagin-java/wiki/Getting-started#2-add-annotations).

Content DSLs without testDoc option, or classes or methods without the annotations, are also displayed on the Sahagin report, so you don't need to add them to all your content DSLs, classes and methods.

## 3. Screen capture set up

To take screen captures, call GebAdapter.setAdapter method with Geb Browser instance used in each test at Spock setup method or JUnit @Before method or other test set up method.

The following code is Geb and Spock example:

```Groovy
import geb.spock.GebSpec
import org.sahagin.groovy.runlib.external.adapter.geb.GebAdapter

class SampleSpec extends GebSpec {

    def setUp() {
        GebAdapter.setAdapter(getBrowser())
    }

    ....
}
```

and the following code is Geb and JUnit4 example:

```Groovy
import geb.junit4.GebTest
import org.sahagin.groovy.runlib.external.adapter.geb.GebAdapter

class SampleSpec extends GebTest {

    @Before
    void setup() {
        GebAdapter.setAdapter(getBrowser())
    }

    ....
}
```

## 4. Create configuration file sahagin.yml

Create a file "sahagin.yml" on the Groovy project root directory.

Then change the "testDir" value to the directory your test files are located.

```yaml
# Sahagin configuration file written by YAML style.

groovy:
  # Root directory of test Groovy files
  # (absolute path or relative path from this YAML file).
  # All test methods and methods or content DSLs with TestDoc 
  # must be located under this directory.
  testDir: src/test/java
```

## 5. Run test and generate report

Run your Spock or JUnit tests.

After the tests run, the HTML report sahagin-rerpot/index.html is generated on the sahagin.yml directory.

<img src="https://github.com/SahaginOrg/sahagin-groovy/blob/master/wiki-images/SahaginEclipseGroovyProject.jpg" height="300px"/>

Document Work In Progress
