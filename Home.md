Welcome to the jmeter-rapi-plugin wiki!

# Introduction

These plugins is can let you run Rapi test case inside JMeter.

Inside these plugins have these:

1. Sampler
	1. `@rapi - Rapi Sampler`

	Need provide test case's path, which browser run the test case, and enable the log or not.

	<img width="830" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/d5090a59-64f4-4f85-bc31-ef3d33d99226">

2. Config Element
	1. `@rapi - Rapi Runner Config`
	
	Need to provide the [Rapi Runner](https://github.com/RapiTest/rapi-runner/releases) path, and the [Selenium Server](https://www.selenium.dev/downloads/) URL.

	<img width="817" alt="圖片" src="https://github.com/bobcode99/jmeter-rapi-plugin/assets/39816893/dcf8792e-2741-4c3d-8643-a5ae583565b5">
	
	You may need to add the browser additional argument by adding these Browser Config:
	
	2. `@rapi - Chrome Config`
	
	The Chrome browser additional argument config.
	
	3. `@rapi - Firefox Config`
	
	The Firefox browser additional argument config.
	
	4. `@rapi - Edge Config`
	
	The MicrosoftEdge browser additional argument config.

	You can 

	
3. Listener
	1. `@rapi - Rapi Result Generator`
	
	Parse the Rapi `.json` result inside the `.csv`, generate the load-test report.
	

Useful link:

- Chrome/Edge additional args: https://peter.sh/experiments/chromium-command-line-switches/
- Firefox: https://wiki.mozilla.org/Firefox/CommandLineOptions#Browser
