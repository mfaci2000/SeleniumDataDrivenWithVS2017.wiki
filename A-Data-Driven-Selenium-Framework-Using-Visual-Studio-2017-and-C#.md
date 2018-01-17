This project provides a sample template for building a testing framework using the page object model (POM) architecture. The framework supports a data-driven approach. We use an Excel worksheet (XLSX) to read data and execute the test case for each row in the sheet. 

For this work, we use Visual Studio 2017 community edition with C# and Selenium.  

The framework supports the following test case.
1. Navigate to Googlehome page
2. Enter a search term
3. Click the search button
4. Verify that we landed on the results page

Archtiecture of the Framework
The framework consists of 3 Visual Studio projects.
1. Pages: This project models the application pages. Currently, we have 2 pages: GoogleHomePage and ResultsPage
2. Tests: This project allows testers to write test cases that mimic the manual tests, using the business domain language
3. Browser Library: This project provides support for creating/closing browser instances, based on the various types 

The test case is executed 6 times, once for browser. 
1. EDGE
2. CHROME
3. FIREFOX
4. IE
5. CHROME_HEADLESS
6. FIREFOX_HEADLESS
