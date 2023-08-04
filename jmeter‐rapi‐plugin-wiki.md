Welcome to the jmeter-rapi-plugin wiki!

# Needed JMeter, Java version ⚠️

* JMeter version 5.5
* **Java 11 or above**

# Download Guide ⏬

Choose one method to install

## Method 1: Using Plugins Manager to install

> Download [plugins-manager.jar](https://jmeter-plugins.org/get/) and put it into lib/ext directory, then restart JMeter.
> 
> https://jmeter-plugins.org/install/Install/

![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/3b6e68e6-c322-4f99-8c07-504db8d949ea)

![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/889685c5-4bcb-4e9f-b8ae-a3d4b647ef2a)


After that search rapi

<img width="1018" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/82c4e591-18c7-4e40-ae41-7415ba9c1d52">

Click button `Apply Changes and Restart JMeter`

<img width="258" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/f979f2e2-3d75-4ed9-b932-ffe977824052">

### Note
When using Method 1 to download, the following files will be found in the respective directories:

Under `apache-jmeter/lib/ext/`:
- `rapi-jmeter-plugins-1.0.1.jar`

Under `apache-jmeter/lib/`:
- `rapi-jmeter-report-1.0.4.jar`
- `json-simple-1.1.1.jar`
- `opencsv-5.7.1.jar`
- `rapi-api-java-1.0.1.jar`

Please make sure to place these files in their corresponding directories as mentioned above during the installation process.

## Method 2: Install manually
To install the Rapi JMeter plugin manually, follow these steps:

1. Download the [rapi-jmeter-plugins-1.0.1-jar-with-dependencies.jar](https://github.com/bobcode99/jmeter-rapi-plugin/releases/download/v1.0.1/rapi-jmeter-plugins-1.0.1-jar-with-dependencies.jar) file.

2. Place the downloaded JAR file under the `apache-jmeter/lib/ext/` directory.
    


# Introduction 

## Each elements

These plugins is can let you run Rapi test case inside JMeter.

Inside these plugins have these:

1. Sampler
	1. `@rapi - Rapi Sampler`

	Need provide test case's path, which browser run the test case, and enable the log or not.

	<img width="830" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/d5090a59-64f4-4f85-bc31-ef3d33d99226">

	![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/f3e714c8-0a4c-4d8f-973f-ba7257624136)

2. Config Element
	1. `@rapi - Rapi Runner Config`
	
	Need to provide the [Rapi Runner](https://github.com/RapiTest/rapi-runner/releases) path, and the [Selenium Server](https://www.selenium.dev/downloads/) URL.

	<img width="817" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/dcf8792e-2741-4c3d-8643-a5ae583565b5">
	
	You may need to add the browser additional argument by adding these Browser Config:
	
	![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/d649de92-7bb6-430e-9e7c-d1fe842a460d)


	2. `@rapi - Chrome Config`

	The Chrome browser additional argument config.
	
	3. `@rapi - Firefox Config`
	
	The Firefox browser additional argument config.
	
	4. `@rapi - Edge Config`
	
	The MicrosoftEdge browser additional argument config.

3. Listener
	1. `@rapi - Rapi Result Generator`
	
	Parse the Rapi `.json` result inside the `.csv`, generate the load-test report.

	![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/9ebc6504-92b6-42a0-b3ce-8a92132fd0c7)
	
	<img width="830" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/1c529754-fda0-464b-a971-8019e1fcbd68">

Timeline report details please check [Timeline-report-wiki](https://github.com/bobcode99/jmeter-rapi-plugin/wiki/Timeline-report-wiki).

## Setup JMeter Test Plan

### Note⚠️

* `@rapi - Rapi Runner Config` only need to set one time.

Example:

![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/af8eef23-087b-47f1-a88a-b953f305208b)

* Number of Threads (users): 5

* Duration (seconds): 3600

* Meaning: 5 Chrome will run runs Rapi Test Case continuously for 60 minutes. 

# Quick-start 

1. Download these:

    1. Java

    2. [Rapi runner](https://github.com/RapiTest/rapi-runner/releases) 

    3. Selenium server

    4. [JMeter](https://jmeter.apache.org/download_jmeter.cgi) (Version 5.5)

    5. [jmeter-rapi-plugin](https://github.com/bobcode99/jmeter-rapi-plugin/wiki#using-plugins-manager-to-install)

1. Get the [sample Rapi test case](https://github.com/SideeX/example/raw/main/example_testsuites/clickAt_example.zip). 

    Unzip it, the testcase path: `/home/user/Downloads/clickAt_example/clickAt.html`

    (You also can record test case by using Rapi Recorder) 

2. Start the Selenium server.

    If you using Selenium 4.9.0 

    You can start selenium server by running

    ```bash
    java -jar selenium-server-4.9.0.jar standalone --selenium-manager true
    ```

3. Open JMeter, open the [sample test-plan](https://github.com/bobcode99/jmeter-rapi-plugin/blob/main/test-plan/test-plan-rapi-sample.jmx) 
    
    Make sure that the Rapi runner path, test case file path, browser additional arguments have been set.

4. Start test by click the Start button 

    <img width="32" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/12f107fe-646d-4ad9-80d7-8289ad821ae0">
    
    
    ![圖片](https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/02acb956-1f1c-4499-896a-ec092f37d094)

    If the `Number Of Threads` inside `Thread Group` value is `3`. That means the sampler will run 3 times at the same times, in other words there will be 3 browser execute the test case.

5. Generate report

    Select `@rapi - Rapi Result Generator`.

    Click `Browse...` to select the .csv

    After select, click `Generate Report`. The report will automatically use the default browser to open.

# Generate Report

1. Using `@rapi - Rapi Result Generator`
2. Using [Command line tools](https://github.com/bobcode99/jmeter-rapi-plugin/wiki/Rapi-Report-Generator-Command-line-tools)

# Distributed JMeter Rapi

![Distributed jmeter rapi](https://user-images.githubusercontent.com/39816893/246041351-6ac3330f-3c7d-4984-ad0f-6946fed891a4.png)

JMeter provide [Distributed Testing](https://jmeter.apache.org/usermanual/jmeter_distributed_testing_step_by_step.html). You can also run this plugin in Distributed Test.

⚠️ Note that each Worker Nodes also need have open Selenium Server, [Rapi runner](https://github.com/RapiTest/rapi-runner/releases) installed on specific path.

Recommended use Kubernetes to run the Distributed Testing with Rapi plugin load test. Please check: [distributed-jmeter-rapi-k8s](https://github.com/bobcode99/distributed-jmeter-rapi-k8s)

# Useful link

- Chrome/Edge additional args: https://peter.sh/experiments/chromium-command-line-switches/
- Firefox: https://wiki.mozilla.org/Firefox/CommandLineOptions#Browser
- Rapi User Guide: https://hackmd.io/@Rapi/book

