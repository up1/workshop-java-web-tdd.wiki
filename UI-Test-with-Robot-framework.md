demo.robot
```
*** Settings ***
Library   SeleniumLibrary
Test Teardown   Close Browser

*** Test Cases ***
ตรวจสอบหน้าแรกว่าถูกต้อง
	Open Browser   http://143.198.221.38:8080/somkiat/   browser=chrome
	Maximize Browser Window
	Wait Until Page Contains Element   id:login
	${result}=  Get Value   id:login
	Should Be Equal   ${result}    Login Now !!
```

Download Chrome Driver
* https://chromedriver.chromium.org/downloads


Run on Windows
```
$set PATH=.;%PATH%
$robot demo.robot
```

Run on Mac or Linux
```
$export PATH=.:$PATH
$robot demo.robot
```

### Working with Selenium Grid
```
Open Browser   http://143.198.221.38:8080/somkiat/   browser=chrome
    ...  remote_url=http://159.65.4.4:4444/wd/hub
    ...  desired_capabilities=browserName:chrome
```