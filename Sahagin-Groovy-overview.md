## What is Sahagin-Groovy?

Sahagin-Groovy is Groovy implementation for [Sahagin](https://github.com/SahaginOrg/sahagin-java), which provides highly readable HTML test script viewer and test result report.

Sahagin-Groovy supports Geb, Spock, JUnit4, and can easily generate their result reports.

See [Sahagin overview](https://github.com/SahaginOrg/sahagin-java/wiki/Sahagin-overview) for more information about Sahagin.

## Spock and Geb page object example

Let's dig in with Spock and Geb page object example.

This is the Geb page object class with Sahagin-Groovy testDoc:

(TODO)

and this is the Spock and Geb test code with the page object:

(TODO)

After executing the test, the HTML report is generated. (This example test seemed to have failed.)

<img src="https://github.com/SahaginOrg/sahagin-groovy/blob/master/wiki-images/SahaginReport.jpg" height="400px" />

## Supported environments

The current latest version of Sahagin-Groovy supports:

- Groovy2.4 or later (Maybe Sahagin-Groovy also works with older version Groovy, but it is unconfirmed)
- Spock, JUnit4
- Geb

If you want support for other test frameworks or languages, please request us by creating new [issue](https://github.com/SahaginOrg/sahagin-groovy/issues).

## Next step

The next step is [[Getting started]].