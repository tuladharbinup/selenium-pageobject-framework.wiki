**Welcome to the selenium-pageobject-framework wiki!**


simple Selenium Framework utilizing page object model

***

How to setup and run:
***


This framework uses Java 1.8, selenium web driver 3.X, maven, apache POI, testNG and geckodriverv0.14.0 for firefox.

If the current version of geckodriver does not support your firefox, please replace the provided driver with your executable version of geckodriver in the following path:

geekoDriverPath = src\\resources\\geckodriverv0.14.0.exe

by opening configuration file located at /src/com/binupjewelry/config/GlobalConfig.properties

**Recommended to import via eclipse as existing Maven project. **
If needed, update dependency in pom.xml

Run sample test case "SearchAndBuyRingTest.java" as TestNG test.![POM structure](https://cloud.githubusercontent.com/assets/10625539/26386581/67f4a074-3ffc-11e7-9dc4-37c712cfb6aa.png)


