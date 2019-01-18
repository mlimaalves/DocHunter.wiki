RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> Detailed explanation of how and what the XML Language File works.

XML Language File
------------------
The XML language files must be placed in root folder/LANGUAGES/. Each file corresponds to a different language that can be applied in your project based on the available Dictionary IDs text. If you have more than one project configured, each project can have a different language. If you set in the configurations.xml file a language that does not exists in the LANGUAGES folder, the XML IDs will not be replaced.  

A full list of the ISO 639-1 Standard Language Codes can be found [here](http://www.lingoes.net/en/translator/langcode.htm).  

The Dictionary IDs have of the same concept of Document IDs from the previous setp. They are defined inside each LANGUAGES/xml file. There is already a translation for the Portuguese, Spanish and English languages, and new languages can be added by creating a new file following the ISO Standard (e.g. pt-BR.xml, fr-FR.xml). The texts can be fully customized by the users.  

XML Nodes Explanation
------------------
[Language file node list](abc)  

| XML NODE | DESCRIPTION |
| --- | --- |
| `translation->item id='btn_search'->text` | Changes the Search Button Background text according to the language that was set. |
| `translation->item id='tab_documentation'->text` | Changes the Documentation Tab Title text. |
| `translation->item id='tab_history'->text` | Changes the Changesets / History Tab Title text. |
| `translation->item id='tab_errors'->text` | Changes the Documentation Errors Tab Title text. |
| `translation->item id='crd_todo'->text` | Changes the To Do List Card Title text. |
| `translation->item id='crd_examples'->text` | Changes the Examples/Tests Card Title text. |
| `translation->item id='crd_params'->text` | Changes the Parameters /Arguments Card Title text. |
| `translation->item id='crd_return'->text` | Changes the Return Card Title text. |
| `translation->item id='crd_code'->text` | Changes the Source-Code Box Card Title text. |
| `translation->item id='crd_code'->text` | Changes the Source-Code Box Card Title text. |

> `translation->item id='**btn_search**'->text ` 
> 

> 
>   

> translation->item id='**tab_history**'->text  
>  

> translation->item id='**tab_errors**'->text  
>   

> translation->item id='**crd_todo**'->text  
> Changes the To Do List Card Title text.  

> translation->item id='**crd_examples**'->text  
> Changes the Examples/Tests Card Title text.  

> translation->item id='**crd_params**'->text  
> Changes the Parameters /Arguments Card Title text.  

> translation->item id='**crd_return**'->text  
> Changes the Return Card Title text  

> translation->item id='**crd_code**'->text  
> Changes the Source-Code Box Card Title text.  

> translation->item id='**err_commentblock**'->text  
> Comment Block not found Errortext. When there is no Comment Block identified by the Regular Expression in the source-code, this error will be showed in the Errors Tab.   

> translation->item id='**err_param**'->text  
> Parameter Format Errortext.  When one Parameter identified by the Regular Expression in the source-code does not match the correct format, this error will be showed in the Errors Tab.   

> translation->item id='**err_paramnotfound**'->text  
> Parameter not found Errortext.  When there are no Parameters identified by the Regular Expression in the source-code, this error will be showed in the Errors Tab.   

> translation->item id='**err_return**'->text  
> Return Format Errortext.  When te Return identified by the Regular Expression in the source-code does not match the correct format, this error will be showed in the Errors Tab.  

> translation->item id='**err_returnnotfound**'->text  
> Return not found Errortext.  When there is no Return identified by the Regular Expression in the source-code, this error will be showed in the Errors Tab.