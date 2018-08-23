



The original test scripts come from this link:
https://github.com/ivantay2003/automation_web_java_groundup

In the original scripts - the purpose is to demo quickly how selenium web driver works. 

In this repository, we make use of design patterns to improve the elegancy - readability and maintainability of the scripts

**Explanation of flow in this version 2**

In page object model, we just treat each page as object and call the keywords. This is easier to maintain and reusable. We will only need to focus on the keywords in the individual page objects in the test scripts.

The Configuration is the project settings and WebDriver itself. To configurate the project (like path / drivers / files) , you will need to change here. This is like the center module as the WebDriver (from Configuration) is passed around different classes.

The Configuration will get the Browser Driver (Chrome or Firefox) from the Driver Manager – DriverManager. 

The Common encapsulate some frequently modified api (like Send / Click / ByXPath ). It is inherited by BasePage.

The BasePage will contain the validation and extend the Common class. It will also validate results for different page models. 
Individual pages (with BasePage as extension) are break into individual classes and properties. We only need to call the properties from the page rather than calling WebDriver. The BasePage will also contain properties for validation and screen capture beside inheriting Common properties. The Page Object Manager (PageObjectManager) will handle all the data between the test scenario and the individual page objects. 

All xpath are kept in LOCELEMENT which is called only by the page objects.

User data is using the Data Manager (ExcelExtractionManager). The data will be passed to individual page objects.

In scenario 1, we just need to call 3 page objects through the Page Object Manager (PageObjectManager)  - home page (homePage) , the create account page (createaccountPage) and my account page (myaccountPage) and access all its keywords. We just need to maintain the page objects itself.

