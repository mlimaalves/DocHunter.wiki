RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> Detailed explanation of how the XML Project Configuration File works.

# XML Programming Language File
The XML programming language files must be placed in root folder/REGEX/. Each file corresponds to a list of ReGex expressions that will be applied in your project. The expressions are needed to “extract” the documentation information from your source-code: Comment Block, examples, parameters, etc. You may have multiple Programming Languages file, one per project. If there is no XML file for the <programminglanguage/> that was set inside the configurations.xml , the documentation will not be created.

SQL Language Example - Comment Block Selection
------------------
> [**REGEX/sql.xml BACKUP FILE**](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/regex.zip)  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_sql_codeblock_example.png)
>
> **REGEX \<text/> EXPLANATION:**  
> **A:** `\/\*` is used to match the `/*` characters;  
> **B:** `.*` matches as many characters as possible from **A** until **C**;  
> **C:** `\*\/` is use to match from the `*/` characters;  
> `/* … */`  
>
> **REGEX SELECTION RESULT** (the highlighted corresponds to the Regular Expression Match):
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_sql_codeblock_result.png)

SQL Language Example - Observation Selection
------------------
> [**REGEX/sql.xml BACKUP FILE**](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/regex.zip)  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_sql_observation_example.png)
>
> **REGEX \<text/> EXPLANATION:**  
> **A:** `@DESCRIPTION' get an expression that matches the characters sequence;  
> **B:** `.*` matches as many characters as possible from A until the end of the line;  
> `/* … */`  
>
> **REGEX SELECTION RESULT** (the highlighted corresponds to the Regular Expression Match):
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_sql_observation_result.png)
