DocHunter - A free code tool optimized for creating documentation standards
=============================================================
> Detailed explanation of how the XML Project Configuration File works.

# XML Programming Language File
The XML programming language files must be placed in root folder/REGEX/. Each file corresponds to a list of ReGex expressions that will be applied in your project. The expressions are needed to “extract” the documentation information from your source-code: Comment Block, examples, parameters, etc. You may have multiple Programming Languages file, one per project. If there is no XML file for the <programminglanguage/> that was set inside the configurations.xml , the documentation will not be created.

SQL Language Example - Comment Block Selection
------------------
> [**REGEX/sql.xml BACKUP FILE**](https://github.com/mlimaalves/DocHunter/blob/master/wiki/files/regex.zip)  
> ![](https://github.com/mlimaalves/DocHunter/blob/master/wiki/img/xml_sql_codeblock_example.png)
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
> **A:** `@DESCRIPTION` matches the characters sequence;  
> **B:** `.*` matches as many characters as possible from A until the end of the line;  
> `/* … */`  
>
> **REGEX SELECTION RESULT** (the highlighted corresponds to the Regular Expression Match):
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_sql_observation_result.png)

XML Nodes Explanation
------------------
[**REGEX/sql.xml BACKUP FILE**](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/files/regex.zip)  

| XML NODE | DESCRIPTION | REGULAR EXPRESSION FLAGS |
| -------- | ----------- | ------------------------ |
| `regex-> item id='commentblock'` | Main Identifier node. Detects the Comment Block lines that contains the documentation information. | **global** stops after the first match; **single line** considers the source code as a single line file (line feeds will be ignored); **case insensitive** match. |
| `regex-> item id='parameters'` | Inside the commentblock, detects the parameters/arguments used by the source-code. | **global** finds all matches (multiple results are possible); **multi line** considers the line feeds as valid characters; **case insensitive** match. |
| `regex-> item id='return'` | Inside the commentblock, detects the return information. | **global** stops after the first match **multi line** considers the line feeds as valid characters; **multi line** considers the line feeds as valid characters; **case insensitive** match. |
| `regex-> item id='examples'` | PInside the commentblock, detects the examples/texts of the source-code. | **global** stops after the first match **multi line** considers the line feeds as valid characters; **case insensitive** match. |
| `regex-> item id='observations'` | Inside the commentblock, detects the examples/observations/descriptions that were documented. | **global** stops after the first match; **multi line** considers the line feeds as valid characters; **case insensitive** match. |
| `regex-> item id='todo'` | Inside the commentblock, detects the To Do/Pending development list that is currently documented. | **global** stops after the first match; **multi line** considers the line feeds as valid characters; **case insensitive** match. |