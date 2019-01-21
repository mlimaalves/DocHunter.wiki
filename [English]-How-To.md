RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> This is a step by step on how to execute RegexDocs in a Windows environment.

# How To
> 1. Download the [lastest release files](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/Release.zip) or access the [code page](https://github.com/mlimaalves/RegexDocs) to download and rebuild the executable.  

> 2. After setting up the necessary XML files from the previous steps (i.e. [configurations.xml](https://github.com/mlimaalves/RegexDocs/wiki/%5BEnglish%5D-Project-Configuration-File), [language files](https://github.com/mlimaalves/RegexDocs/wiki/%5BEnglish%5D-XML-Language-File) and [regex files](https://github.com/mlimaalves/RegexDocs/wiki/%5BEnglish%5D-XML-Programming-Language-File)), it is pretty easy to start RegexDocs;  

> 2. From the root folder, double click `RegexDocs.exe` to execute RegexDocs;  

> 3. RegexDocs will open in the normal Console Mode. The console will show a lot of information to make you understand what is going on behind the Windows Process:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/howto_console.png)  

> 4. Each RegexDocs execution updates a console.log file, located in the root folder of your application. The log file contains exactly the same text that was shown in the console mode. This way, you will be able to analyze, understand and copy the entire Windows Process steps. The execution above generated the following console.log file:  
> `[Process 24520][12/10/2018 - 22:49:07] Console Mode: YES.`  
> `[Process 24520][12/10/2018 - 22:49:07] Starting project 1...`  
> `[Process 24520][12/10/2018 - 22:49:07] Starting the HTML files creation...`  
> `[12/10/2018 - 22:49:08] 5 of 5 files processed.`  
> `[Process 24520][12/10/2018 - 22:49:08] HTML Files Creation Status: CONCLUDED.`  
> `[Process 24520][12/10/2018 - 22:49:22] Project 1 Documentation Status: CONCLUDED.`  
> `[Process 24520][12/10/2018 - 22:49:22] Starting project 2...`  
> `[Process 24520][12/10/2018 - 22:49:22] Starting the TFS Server Connection...`  
> `[Process 24520][12/10/2018 - 22:49:24] Currend Instance ID: 693f8768-c7f7-48cc-8c6f-c4a86fd487bb`  
> `[Process 24520][12/10/2018 - 22:49:24] Configuring Workspace...`  
> `[Process 24520][12/10/2018 - 22:49:24] Starting the Project Download: $/TFS - Fareva LOU IT...`  
> `[Process 24520][12/10/2018 - 22:49:24] Download statis: CONCLUDED.`  
> `[Process 24520][12/10/2018 - 22:49:24] Starting the Changesets update...`  
> `[Process 24520][12/10/2018 - 22:49:25] Creating .#tfvc files...`  
> `[12/10/2018 - 22:50:07] 626 of 626 changesets processed.`  
> `[Process 24520][12/10/2018 - 22:50:07] Starting the HTML files creation...`  
> `[12/10/2018 - 22:50:15] 626 of 626 files processed.`  
> `[Process 24520][12/10/2018 - 22:50:15] HTML Files Creation Status: CONCLUDED.`  
> `[Process 24520][12/10/2018 - 22:50:15] Project 2 Documentation Status: CONCLUDED.`  
> `[Process 24520][12/10/2018 - 22:50:15] The Update of every project was executed.`  

> 5. You may pass the `-install` parameter to make RegexDocs a Windows Service. The Service Name, Display Name and Description are defined in the configurations.xml file by using the \<servicename/>, \<displayname/> and \<servicedescription/> Tags, respectively.  This is a very useful feature if you want to schedule automatic executions every time you startup your computer/server or simply Start and Stop the Windows Service to execute RegexDocs again:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/howto_install.png)  

> 6. You may pass the `-uninstall` parameter to make remove the installed RegexDocs Windows Service. This action does not delete the application files and its folders:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/howto_uninstall.png)