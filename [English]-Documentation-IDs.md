RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> The Documentation IDs are used to correctly fill the documentation content, replacing the &ID& text with the information. They are placed in specific parts of the Navigation.HTML and Code.HTML files

XML Identifiers
------------------
This is a list of the current XML Documentation IDs that are used by the C# codes:  
> * **&nameArea&:** Used in the external CSS Styles and JavaScript href Tags. This allows the documentation folder to be copied and pasted anywhere. Instead of fixing the directories (e.g. C:\TEMP\Project), RegexDocs uses ./ to dynamically set the working files (e.g. ./TEMP/Project):  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_namearea_identifier.png)
------------------
> * **&fileProtocolArea&:** This ID is used to change the HTML Page Titles in your Internet browser. The Title text is equal to the <title/> Tag in the configurations.xml file:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_fileprotocol_identifier.png)
------------------
> * **&searchArea&:** Contains the Search Bar Items list. Each Item in the list will be a source-code file that can be accessed through by typing in the Search Bar:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_search_identifier.png)
------------------
> * **&breadcrumbArea&:** Creates the Breadcrumb Bar based on the folder hierarchy (each folder will be a different Item in the Breadcrumb Bar. The first Breadcrumb Item is always the Project Title, containing an hyperlink for the main page:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_breadcrumb_identifier.png)
------------------
> * **&treeArea&:** Contains the whole Tree View JavaScript Code. The Tree uses Twitter’s Bootstrap Tree View API. The API documentation is available here. The Tree will be available in the main page, which a hyperlink for each source-code file in the project:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_tree_identifier.png)
------------------
> * **&HistoryTabArea&:** For cloud-based projects only. Dynamically creates the History Tab, which contains the Synchronized Commits / Check-ins information. To make it visible, the <history/> Tag must be true inside the configurations.xml file: 
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_historytab_identifier.png)
------------------
> * **&Doc:Description&:** Contains the Observation content from the comment block:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_description_identifier.png)
------------------
> * **&Doc:ToDoList&:** Contains the To Do List Card content from the comment block:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_todo_identifier.png)
------------------
> * **&Doc:SyntaxArea&:** Contains the Example Card content from the comment block:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_syntax_identifier.png)
------------------
> * **&Doc:Param&:** Contains the Parameters Card content from the comment block:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_param_identifier.png)
------------------
> * **&Doc:Return&:** Contains the Return Card content from the comment block:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_return_identifier.png)
------------------
> * **&Doc:CodeBoxArea&:** Contains the Codebox Card content, which is the entire source-code itself. There is the possibility to manually drag the box borders to fit the code lines in the screen:  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_doc_codebox_identifier.png)
------------------
> * **&ErrorArea&:** Contains the file Errors Tab content. Each identified error will be a new Card in the Error List. The default error texts are inside the language file. They accept Character Data (<![CDATA[]]>) Tags in their content, which means that you may customize the font style as you want:  
**LANGUAGES/en-us.xml:**  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_error_file.png)
**RESULT:**  
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_id_error_result.png)
