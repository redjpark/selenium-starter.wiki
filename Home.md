Welcome to the selenium-starter wiki!
# Java Project accessing Mills site

## Creating a new maven project for Eclipse

### From Eclipse:

1. Create new Maven project: new > Maven > Maven Project
2. Check 'Create a simple project' and 'Use default Workspace Location'
3. Put 'webdriver.tutorial' in both Artifact: Group Id and Artifact Id.
4. Finish.
5. Add dependencies (from the section below) to pom.xml by double clicking pom.xml and selecting pom.xml tab.
6. Add WebDriverTest.java (from the section below) to src/test/java.
7. Import Before and After.
8. Save.
9. Run as JUnit test.


### From Command line:
 (http://www.mkyong.com/maven/how-to-create-a-java-project-with-maven/)

    % mvn archetype:generate -DgroupId=webdriver.tutorial -DartifactId=webdriver.tutorial -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

    ## delete the test file under src/test/java
    ## delete junit dependency section from pom.xml

    % mvn eclipse:eclipse

    # Importing into Eclipse as a project
    # Select “File -> Import… -> General->Existing Projects into Workspace”

## Add dependencies to pom.xml

	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.9</version>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.seleniumhq.selenium</groupId>
			<artifactId>selenium-java</artifactId>
			<version>2.45.0</version>
		</dependency>
	</dependencies>


## Add the first WebDriver test case to the project

Add a new test file: tutorial.webdriver.WebDriverTest.java

	package tutorial.webdriver;
	
	import junit.framework.Assert;
	
	import org.junit.Test;
	import org.openqa.selenium.WebDriver;
	import org.openqa.selenium.firefox.FirefoxDriver;

	public class WebDriverTest {
		
		WebDriver driver;
	
		@Before
		public void setup() {
			driver = new FirefoxDriver();
		}

		@Test
		public void testWebDriver() {
			driver.get("http://www.mills.edu");
			
			String expected = "Liberal Arts College";
			String title = driver.getTitle();
			Assert.assertTrue(title.startsWith(expected));
					
			pause(10000);
			
		}
		
		@After
		public void cleanup() {
			if (driver != null) {
				driver.quit();
			}
		}
	
		public void pause(long millis) {
			try {
				Thread.sleep(millis);
			} catch (InterruptedException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}

	}


## Now run it from your terminal

    % mvn test 


***

# Add ability to take screenshot and save it to current directory

## Add the following code at the bottom of the `tutorial.webdriver.WebDriverTest.java`

	public void takeScreenshot(String name) {
		File screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
		try {
			FileUtils.copyFile(screenshot, new File(name));
		} catch (IOException e) {
			e.printStackTrace();
		}
	}

## Insert the following line before `pause(10000);`

		takeScreenshot("screenshot.png");
		
		pause(10000);
		
	}

## Now run the test again, and open the screenshot that you have taken:

    % mvn test
    % open screenshot.png


***

# Finally, Add a code to assert that a text is present located through a CSS selector.

## Add a helper method to assert the presence of a text through CSS selector

	public void assertTextPresent(String css, String expectedText) {
		WebElement we = driver.findElement(By.cssSelector(css));
		String actualText = we.getText();
		Assert.assertTrue(actualText.contains(expectedText));
	}

## Now invoke the method from the test case

	@Test
	public void testWebDriver() {
		driver.get("http://www.mills.edu");
		
		String expected = "Liberal Arts College";
		String title = driver.getTitle();
		Assert.assertTrue(title.startsWith(expected));
		
		assertTextPresent("div#footer .addr", "5000 MacArthur Blvd");
				
		takeScreenshot("screenshot.png");
		
		pause(10000);
		
	}
	
## Now, run the test again
    % mvn test

# Here's the full list of the test case file.

package tutorial.webdriver;

	import java.io.File;
	import java.io.IOException;

	import junit.framework.Assert;

	import org.apache.commons.io.FileUtils;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;
	import org.openqa.selenium.By;
	import org.openqa.selenium.OutputType;
	import org.openqa.selenium.TakesScreenshot;
	import org.openqa.selenium.WebDriver;
	import org.openqa.selenium.WebElement;
	import org.openqa.selenium.firefox.FirefoxDriver;

	public class WebDriverTest {
		
		WebDriver driver;
		
		@Before
		public void setup() {
			driver = new FirefoxDriver();
		}
		
		@Test
		public void testWebDriver() {
			driver.get("http://www.mills.edu");
			
			String expected = "Liberal Arts College";
			String title = driver.getTitle();
			Assert.assertTrue(title.startsWith(expected));
			
			assertTextPresent("div#footer .addr", "5000 MacArthur Blvd");
					
			takeScreenshot("screenshot.png");
			
			pause(10000);
			
		}
		
		@After
		public void cleanup() {
			if (driver != null) {
				driver.quit();
			}
		}
		
		public void pause(long millis) {
			try {
				Thread.sleep(millis);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}
		
		public void takeScreenshot(String name) {
			File screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
			try {
				FileUtils.copyFile(screenshot, new File(name));
			} catch (IOException e) {
				e.printStackTrace();
			}
		}
		
		public void assertTextPresent(String css, String expectedText) {
			WebElement we = driver.findElement(By.cssSelector(css));
			String actualText = we.getText();
			Assert.assertTrue(actualText.contains(expectedText));
		}

	}


***

# Primer for CSS and XPath locator

* https://saucelabs.com/resources/selenium/css-selectors

# Doing assertions/validations on the page content

## How to assert that a link is present on the page displayed

### Find the link with the full text of the link

    WebElement link = driver.findElement(By.linkText("full text of the link"));
    Assert.assertNotNull(link);

### Find the link with the partial text of the link

    WebElement link = driver.findElement(By.partialLinkText("full text of the link"));
    Assert.assertNotNull(link);

## How to assert that an element is present from it's **classname**

    WebElement className = driver.findElement(By.cssSelector(a));
    String actualText = className.getText();
    Assert.assertNotNull(actualText);

## How to assert that an element is present from it's **tagname**

    WebElement tagName = driver.findElement(By.tagName(a));
    String actualText = tagName.getText();
    Assert.assertNotNull(actualText);

## How to assert that an element is present from it's **id**

    WebElement id = driver.findElement(By.id(a));
    String actualText = id.getText();
    Assert.assertNotNull(actualText);

## How to assert that an element is present from it's **name**
 
    WebElement name = driver.findElement(By.name(a));
    String actualText = name.getText();
    Assert.assertNotNull(actualText);

## How to assert that an element is present from it's **cssSelector**

    WebElement selector = driver.findElement(By.cssSelector(a));
    String actualText = selector.getText();
    Assert.assertNotNull(actualText);
 
## How to assert that an element is present from it's **XPath**

    WebElement xpth = driver.findElement(By.xpath(a));
    String actualText = xpth.getText();
    Assert.assertNotNull(actualText);

## How to assert that a button is present on the page displayed

## How to assert that a text field is present on the page pisplayed

    WebElement tf = driver.findElement(By.name(a));
    Assert.assertNotNull(tf);

## How to assert that a text is present on the page displayed

    WebElement txt = driver.findElement(By.cssSelector(a));
    String actualText = txt.getText();
    Assert.assertNotNull(actualText);

# Clicking on a link

    public void clickLinkPresent(String a) {
    	WebElement link = driver.findElement(By.linkText(a));
    	link.click();
    }
    
    public void assertTitle(String a, String b) {
    	Assert.assertTrue(a.contains(b));
    }

# Entering text into a text field

# Clicking on a button


***

# Exercise using http://www.mills.edu/admission/graduate/request_info.php

    driver.get("http://www.mills.edu/admission/graduate/request_info.php");

Then do the following:
## Selecting from a drop down list

### Select Month, Day, and enter Year

    public void assertMonth(String m) {
    	Select drop = new Select(driver.findElement(By.name("addr1_from_mm_in")));
    	drop.selectByValue(m);
    	WebElement assMonth = driver.findElement(By.name("addr1_from_mm_in"));
    	String str = assMonth.getAttribute("value");
    	//System.out.println(str);
    	Assert.assertTrue(str.equals(m));	
    }
    
    public void assertDay(String d) {
    	Select drop = new Select(driver.findElement(By.name("addr1_from_dd_in")));
    	drop.selectByValue(d);
    	WebElement assDay = driver.findElement(By.name("addr1_from_dd_in"));
    	String str = assDay.getAttribute("value");
    	//System.out.println(str);
    	Assert.assertTrue(str.equals(d));
    }
    
    public void assertYear(String yr) {
    	WebElement yearTextBox = driver.findElement(By.name("addr1_from_yyyy_in"));
    	yearTextBox.clear();
    	yearTextBox.sendKeys(yr);
    	String str = yearTextBox.getAttribute("value");
    	Assert.assertTrue(str.equals(yr));
    	//System.out.println(str);
    }

### Select Term of Entry

    public void assertTermOfEntry(String toe) {
    	Select entry = new Select(driver.findElement(By.name("term_code_in")));
    	entry.selectByValue(toe);
    	WebElement assTOE = driver.findElement(By.name("term_code_in"));
    	String str = assTOE.getAttribute("value");
    	Assert.assertTrue(str.equals(toe));
    	//System.out.println(str);
    }

## Select from the option list displayed
(How I learned about Mills College:)

    public void assertOptionListDisplayed(String opStr) {
    	Select option = new Select(driver.findElement(By.name("lend_code_in")));
    	option.selectByValue(opStr);
    	WebElement assOLD = driver.findElement(By.name("lend_code_in"));
    }

## Clicking on 'Reset' button

    public void clickReset() {
    	WebElement reset = driver.findElement(By.xpath("//td[@class='dddefault']/input[@type='reset']"));
    	reset.click();
    }

***

# Handling iframes

## How to switch to a new iframe to access WebElements on the page
    driver.switchTo().defaultContent();//To get to outermost iframe
    driver.switchTo().frame(0);//To enter into one iframe
    driver.switchTo().frame("id_of_frame");//to get to specific iframe

## How to get back to the main page from an iframe
    driver.switchTo().defaultContent();//To get to outermost iframe

# Handling Timeouts

## How to use Implicit Waits to tell WebDriver to wait for certain duration until every target WebElemnt is displayed on the page

    driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);

## How to use Explicit Waits to tell WebDriver to wait for a specify WebElement for a specified duration

    WebElement element = wait.until(ExpectedConditions.elementToBeClickable(By.id("someid")));

# Advanced Features
use http://www.mills.edu/admission/graduate/request_info.php for this section.

## List all the link text to console

## Clicking on 'Reset' via getAttribute() method.
You can do this by finding the List\<WebElement> with By.tagName("input"), and then go through the value of "type" using getAttribute() to locate the 'Reset' button, and click on it.
    
        public void clickAttReset() {
    	//WebElement reset = driver.findElement(By.tagName("input"));
    	List<WebElement> reset = driver.findElements(By.tagName("input"));
    	for (WebElement in : reset) {
    		if (in.getAttribute("type").equals("reset")) {
    			in.click();
    			break;
    		}
    	}
    }

## Using isSelected() on each of the option values attached to "How I learned about Mills College:"
Locate the selection box for "How I learned about Mills College:", and for each items in the list, check if it is selected or not

    public void listOptionsSelected() {
    	Select op = new Select(driver.findElement(By.name("lend_code_in")));
    	List<WebElement> options = op.getOptions();
    	for (WebElement option : options) {
    		String str = option.getText();
    		if (option.isSelected()) {
    			System.out.println(str + " is selected.");
    		} else {
    			System.out.println(str);
    		}
    	}
    }

## Selecting multiple items of "How I learned about Mills College:" section with Actions
Locate the selection box for "How I learned about Mills College:", and select items at first, third, and fourth position using `Actions`
You have to hit `Control` key and hold it while selecting the first, third, and the fourth items to make the multiple selections.

    Actions action = new Actions(driver);
    action.keyDown(Keys.CONTROL)
        .click(first)
        .click(third)
        .click(fourth)
        .keyUp(Keys.CONTROL)
        .build()
        .perform();
Code:

    public void multipleSelections(int first, int third, int fourth) {
    	Select op = new Select(driver.findElement(By.name("lend_code_in")));
    	List<WebElement> options = op.getOptions();
    	op.deselectAll();
    	Actions action = new Actions(driver);
    	action.keyDown(Keys.CONTROL)
    		.click(options.get(first))
    		.click(options.get(third))
    		.click(options.get(fourth))
    		.keyUp(Keys.CONTROL)
    		.build()
    		.perform();
    	System.out.println("\nNEWLIST\n");
    	listOptionsSelected();
    }

## Using WebDriver.Navigate to handle browser actions Back/Forward/Refresh
1. Visit the site: http://www.mills.edu
2. Click on 'Graduate Programs'
3. Click on 'REQUEST INFO TODAY'
4. use `driver.navigate().back()` to go back to the previous page
5. validate the you are on the previous page ('Graduate Programs' page)
6. use `driver.navigate().forward()` to get back to the 'REQUEST INFO TODAY' page
7. validate that you are on 'REQUEST INFO TODAY' page
8. use `driver.navigate().refresh()` and validate that you are on the same page

Code:

    public void assertNavigation(String dir, String title) {
    	if (dir.equals("back")) {
    		driver.navigate().back();
    	} else if (dir.equals("forward")){
    		driver.navigate().forward();
    	} else //otherwise refresh {
    		driver.navigate().refresh();
    	assertTitle(title);
    }

    public void assertTitle(String title) {
    	String pageTitle = driver.getTitle();
    	Assert.assertTrue(pageTitle.equals(title));
    }

## Handling Cookies
Print out all values of browser cookies with `driver.manage().getCookies()`
    
    public void getCookies() {
    	Set<Cookie> cookies = driver.manage().getCookies();
    	for (Cookie cookie : cookies) {
    		System.out.println(cookie);
    	}
    }
# Using PageObject pattern for Web UI automation
Getting back to http://www.mills.edu/admission/graduate/request_info.php to reimplement page interactions using PageObject pattern.
We are going to fill-in the following entries:
* First Name
* Last Name
* Address Line 1
* City
* State or Province
* ZIP or Postal Code
* Term of Entry
* Program
* How I learned about Mills College

## create a class for the PageObject for `RequestInfoPage.java`
Add a new java class for `RequestInfoPage.java` and associate each one of the above entries with Java Annotation @FindBy.
Then add java methods for interacting with each one of the entries above.

    public class RequestInfoPage {

        private WebDriver driver;

        public RequestInfoPage(WebDriver driver) {
            this.driver = driver;
            PageFactory.initElements(driver, this);
        }

        @FindBy(name="first_name_in")
        WebElement firstName;

        @FindBy(name="last_name_in")
        WebElement lastName;

        .... others like this

        public void enterFirstName(String firstName) {
            firstName.sendKeys(firstName);
        }

        ....
    }

From the test code: `TestRequestInfoPage.java`

    public class TestRequestInfoPage {

        private WebDriver driver;
        private RequestInfoPage page;

        @Before
        public void before() {
            driver = new FirefoxDriver();
            page = new RequestInfoPage(driver);

            driver.get(...your url...);
        }

        @Test
        public void testSubmitData() {
            page.enterFirstName("firstname");
            page.enterLastName("lastname");
            page.selectState("CA");
            ...
            page.selectProgram("Computer Science");
            ....
            page.clickReset();
        }
    }

code:
    	package webdriver.tutorial;
	
	//import java.util.List;
	
	import org.openqa.selenium.By;
	import org.openqa.selenium.WebDriver;
	import org.openqa.selenium.WebElement;
	import org.openqa.selenium.support.FindBy;
	import org.openqa.selenium.support.PageFactory;
	
	public class RequestInfoPage {
	
	    private WebDriver driver;
	
	    public RequestInfoPage(WebDriver driver) {
	        this.driver = driver;
	        PageFactory.initElements(driver, this);
	    }
	
	    @FindBy(name="first_name_in")
	    WebElement firstName;
	
	    @FindBy(name="last_name_in")
	    WebElement lastName;
	    
	    @FindBy(name="addr1_str1_in")
	    WebElement address;
	    
	    @FindBy(name="addr1_city_in")
	    WebElement city;
	    
	    @FindBy(name="addr1_stat_code_in")
	    WebElement state;
	    
	    @FindBy(name="addr1_zip_in")
	    WebElement zip;
	    
	    @FindBy(name="term_code_in")
	    WebElement toe;
	    
	    @FindBy(name="majr_code_in")
	    WebElement program;
	    
	    @FindBy(name="lend_code_in")
	    WebElement learnedAbtMills;
	
	    public void enterFirstName(String first) {
	    	firstName.sendKeys(first);
	    }
	
	    public void enterLastName(String last) {
	    	lastName.sendKeys(last);
	    }
	    
	    public void enterAddress(String addy) {
	    	address.sendKeys(addy);
	    }
	    
	    public void enterCity(String c) {
	    	city.sendKeys(c);
	    }
	    
	    public void enterState(String st) {
	    	state.sendKeys(st);
	    }
	    
	    public void enterZIP(String z) {
	    	zip.sendKeys(z);
	    }
	    
	    public void enterTOE(String t) {
	    	toe.sendKeys(t);
	    }
	    
	    public void enterProgram(String pgm) {
	    	program.sendKeys(pgm);
	    }
	    
	    public void enterLearned(String lbm) {
	    	learnedAbtMills.sendKeys(lbm);
	    }
	    
	    public void reset() {
	    	/**List<WebElement> inputList = driver.findElements(By.tagName("input"));
	    	for (WebElement input : inputList) {
	    		if (input.getAttribute("type").equals("reset")) {
	    			input.click();
	    			break;
	    		}
	    	}*/
	    	WebElement reset = driver.findElement(By.xpath("//input[@type='reset']"));
	    	System.out.println(reset.getAttribute("value"));
	    	reset.click();
	    }
	    
	    public void submit() {
	    	WebElement input = driver.findElement(By.name("button_text_in"));
	    	input.click();
	    }
	    
	    public void setNames(String first, String last) {
	    	firstName.sendKeys(first);
	    	lastName.sendKeys(last);
	    }
	    
	    public void setAddress(String a, String c, String s, String z) {
	    	address.sendKeys(a);
	    	city.sendKeys(c);
	    	state.sendKeys(s);
	    	zip.sendKeys(z);
	    }
	    
	    
	    
	}
    
    	package webdriver.tutorial;
	
	//import java.util.List;
	
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;
	//import org.openqa.selenium.By;
	import org.openqa.selenium.WebDriver;
	//import org.openqa.selenium.WebElement;
	import org.openqa.selenium.firefox.FirefoxDriver;
	//import org.openqa.selenium.support.FindBy;
	
	public class TestRequestInfoPage {
	
	    private WebDriver driver;
	    private RequestInfoPage page;
	
	    @Before
	    public void before() {
	        driver = new FirefoxDriver();
	        page = new RequestInfoPage(driver);
	
	        driver.get("http://www.mills.edu/admission/graduate/request_info.php");
	        driver = driver.switchTo().frame(0);
	    }
	
	    @Test
	    public void testSubmitData() {
	        page.enterFirstName("firstname");
	        page.enterLastName("lastname");
	        page.enterAddress("123 Address Ave.");
	        page.enterCity("Some City");
	        page.enterState("CA");
	        page.enterZIP("12345");
	        page.enterTOE("Fall 2016");
	        page.enterProgram("English, MFA Fiction");
	        page.enterLearned("Graduate fair");
	        pause(5000);
	        page.reset();
	        page.submit();
	        page.setNames("My", "Name");
	        page.setAddress("123 Address", "Some City", "NY", "10101");
	        
	        pause(5000);
	    }
	    
	    @After
	    public void cleanUp() {
	    	if (driver != null) {
	    		driver.quit();
	    	}
	    }
	    
	    
	    public void pause(long millis) {
	        try {
	            Thread.sleep(millis);
	        } catch (InterruptedException e) {
	            // TODO Auto-generated catch block
	            e.printStackTrace();
	        }
	    }
	    
	    
	}
