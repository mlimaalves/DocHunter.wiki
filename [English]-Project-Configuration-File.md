RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> Detailed explanation of how and what the XML Project Configuration File works.

XML Project Configuration File
------------------
The XML project configuration file must be placed in root folder/configurations.xml. There should be only one configuration file per application. You can set up to 5 different projects in the same application. You can use the XMLWizard.exe, which is a WPF Form that makes the RegexDocs configuration easier:  

**EXAMPLE**
> _XMLWizard.exe configuration:_  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xmlwizard_example.png)  
> The example contains one project only. After clicking Save, the above XMLWizard.exe example generated [this configurations.xml](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/configurations.zip) file.
 
The configurations.xml contains several nodes and attributes. The following table contains a list explaining each one of them:  

XML Nodes Explanation
------------------
[Project Configuration file backup](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/configurations.zip)  

| XML NODE | DESCRIPTION | MANDATORY? |
| -------- | ----------- | ---------- |
| `configurations-> service-> servicename` | Windows Service name. | No. Used only if the installation requires an Windows Service to automatically run RegexDocs). |
| `configurations-> service-> displayname` | Windows Service display name. | No. Used only if the installation requires an Windows Service to automatically run RegexDocs). |
| `configurations-> service-> servicedescription` | Windows Service description. | No. Used only if the installation requires an Windows Service to automatically run RegexDocs). |
| `configurations-> projects-> project` | Project node. Every project configuration is inside it. | Yes. The project configurations will be inside this node. |
| `configurations-> projects-> project nId='?'` | Project attribute. nId goes from 1 to 5 (one nId for each project). | Yes. Used to identify the project order during the documentation creation. |
| `configurations-> projects-> project type='?'` | Project type. Must be one **local** (when the project files are stored in a local/network drive or **tfvc** (Team Foundation Version Control) Project. | Yes. Used to identify how the history will appear and where the data will come from. |
| `configurations-> projects-> project-> title` | Project title. Any string can be placed here. | Yes. Used in the .html page title and headers. |
| `configurations-> projects-> project-> language` | A full list of the ISO 639-1 Standard Language Codes can be found [here](http://www.lingoes.net/en/translator/langcode.htm). | Yes. Also, the language .xml file must be placed inside the LANGUAGES/ folder. Detailed documentation [here](https://github.com/mlimaalves/RegexDocs/wiki/%5BEnglish%5D-XML-Language-File). |
| `configurations-> projects-> project-> extension` | File extension that will be used for the project documentation. Must contain a dot character. | Yes. Files that are not from the same extension will be ignored in the Documentation. |
| `configurations-> projects-> project-> programminglanguage` | Programming Language that will be used for the project documentation. Any string can be placed here. | Yes. Also, the programming language .xml file must be placed inside the REGEX/ folder. |
| `configurations-> projects-> project-> deletefiles` | Indicates if the htmlfolder files must be deleted during each execution. **true** (deletes every file to always recreate the documentation) or **false** (deletes only the out of date documentation files according to the SHA-1 key stored in the HTML meta Tag. | No. If it is not filled, the files will not be deleted. |
| `configurations-> projects-> project-> localfolder` | Full directory of where the source-code files are. | Yes. This is where your documentation source-codes and comment blocks comes from. |
| `configurations-> projects-> project-> html-> htmlfolder` | Full directory of where the html documentation files must be placed. | Yes. This is the destination folder of your documentation. |
| `configurations-> projects-> project-> tfvc-> name` | TFS Project name. Do not add $/ in the beginning of the string. | Used only if it is an Team Foundation Server / TFVC Project. |
| `configurations-> projects-> project-> tfvc-> history` | Indicates if the Team Foundation Version Control Changesets must be downloaded and placed in the documentation. **true** (download the entire changeset history of the file) or **false** (does not download and hides the History Tab). | Used only if it is an Team Foundation Server / TFVC Project. |
| `configurations-> projects-> project-> tfvc-> serverurl` | TFS Project URL. | Used only if it is an Team Foundation Server / TFVC Project. |
| `configurations-> projects-> Project-> tfvc-> networkcredential-> username` | A valid TFS Member that has access to your project defined in the <name/> Tag. | Used only if it is an Team Foundation Server / TFVC Project. |
