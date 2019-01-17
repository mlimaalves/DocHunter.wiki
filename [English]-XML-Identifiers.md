RegexDocs - A free code tool optimized for creating documentation standards
=============================================================
> How the XML Identifiers are used to transform the raw RegexDocs HTML files into a documentation page.


XML Identifiers
------------------
To generate a single layout for each source-code in your project, there are two different HTML files. These files contain default HTML tags, JavaScript, CSS Styles and the XML IDs reference. The XML IDs names cannot be modified: They are used by RegexDocs to search where the results will be applied in the documentation. XML IDs always begins and ends with & character:

* **HTML/Navigation.HTML:** Creates the Main.html documentation file. It will be used only once for each project since there is only one main page;

* **HTML/Code.HTML:** Creates the source-code documentations file. It might be used many times depending on how many source-codes the projects has;

### EXAMPLE
> _Raw HTML/Code.html vs Documented source-code (final .html file):_
> ![](https://github.com/mlimaalves/RegexDocs/blob/master/wiki/img/xml_identifiers_example.png)  
> _The language identifiers always begin with “&Dic:”. A full XML IDs list can be found [here]._