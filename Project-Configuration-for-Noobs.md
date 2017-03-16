Skip whichever section does not apply to you.

### Git Configuration

Install the GUI friendly GitHub Desktop: https://desktop.github.com/
Go Tools and Options (the cog icon on the top right) and click Options
Change the Clone Path to your desired development directory: e.g. C:\Development\git
Under Accounts, click Add account and log into your GitHub account

### Node/Grunt Configuration

Install node.js: https://nodejs.org/en/
Open up your favorite terminal (CMD or cygwin) and install the Grunt command line using npm install -g grunt-cli in the terminal
Navigate to the root project directory in the terminal e.g. cd C:\Development\git\moe-sounds
Run npm install to install all the project dependencies (this should create a node_modules folder in the root folder)
Don't worry about committing this, the .gitignore file should ignore this directory
Run grunt watch in the root directory to kick of the grunt watch plugin, this is what auto compiles and moves files around as per the Gruntfile.js configuration
This step has to be run every time you work on the project (if you want it to auto compile)

### Java Configuration

Install the latest version of Java

### Tomcat Configuration

Download the latest zip (Windows zip) stable version of Tomcat
Extract the zip to your desired location e.g. C:\Development\Tomcat\apache-tomcat-8.0.32

### Eclipse Configuration

Install Eclipse IDE for Java EE Developers: http://www.eclipse.org/downloads/
Extract the zip folder to your desired location e.g. C:\Users\NYPD\AppData\Local\Eclipse Mars
Run eclipse.exe (probably want to create a shortcut for this bad boy)
Choose whichever project workspace location you want e.g. C:\Development\Eclipse Mars Workspace
Once eclipse started up, go to Help and click Install New Software
Under Work With select M2E - http://download.eclipse.org/technology/m2e/releases/
Click the Maven Integration for Eclipse checkbox and install that
Next go to Window / Preferences / Server / Runtime Environments
Click on Add... and select Apache / Apache Tomcat v8.0. Click next and for installation directory select the place you extracted tomcat to e.g. 'C:\Development\Tomcat\apache-tomcat-8.0.32. Click finish
If you want to be dark and edgy install this: http://marketplace.eclipse.org/content/eclipse-moonrise-ui-theme and go to Window / Preferences / General / Appearance and select MoonRise (standalone) as you main theme
Import Project into Eclipse

In the Project Explorer section of eclipse, right click and click Import > Import...
Filter for Existing Maven Projects and click next
For root directory choose wherever GitHub Desktop cloned the project into e.g. C:\Development\git\moe-sounds and click finish
Right click your tomcat server in the Servers tab and click on Add and Remove... and add the moe-apps project to the configured side and click Finish
Now double click the tomcat server to open up the Overview window. Go to the Modules tab and click Edit... on the moe-apps entry and delete everything inside the Path: input box then click ok. Then press Ctrl + S to save the tomcat configuration
Now just right click the tomcat server and click on Start. Then open up your netscape browser and go to 127.0.0.1:8080 to access the moe-app website