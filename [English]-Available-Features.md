RegexDocs - Available features
=============================================================

This is a list of the available RegexDocs features.

Static HTML Documentation
------------------
The documentation files are generated with a HTML extension. These files have references to a main page (main.html), CSS styles and JavaScript functions. Once the documentation is generated, the source-code modifications have no impact inside it and vice-versa, unless you want to update the documentation with the latest modifications.

Customizable Pages and Styles
------------------
The raw HTML, CSS and JavaScript files are stored inside the RegexDocs folder, which means that these files can be tested and modified with your own preferences, e.g. colors, positions, fonts are totally open for customizations.

Language Support
------------------
The documentation titles, buttons and boxes are stored inside a XML file. The file name identifies the language following the ISO Standard (e.g. pt-BR.xml, en-US.xml, fr-FR.xml).
The original RegexDocs application files already have three languages available: pt-BR (Brazilian Portuguese), en-US (American English) and es-MX (Mexican Spanish). 
The language for each source-code project can be modified at any time.

Programming Language Support
------------------
Not only the ISO Languages can be implemented, but also programming languages as you wish.
Following the principle that your documentation will be a standardized block comment inside your source-code, the comment will be read and distributed inside the HTML page without any user interaction.
The comment standard and programming language of your project can be modified at any time.

Bootstrap Framework
------------------
The front-end framework is totally based on Bootstrap 4.0, which means that you will certainly have a modern interface and mobile-friendly documentation. Bootstrap also reduces the usage of CSS styles, making your layout customizations and code interpretation even easier to do.

Automatic Source-Code Tree
------------------
In the main page of each project (main.html), a tree will be created to organize your source-code files, allowing the user to easily pick the desired code to check its documentation.

Source-Code File Search
------------------
With a navigation bar in the top of the documentation, you can type the source-code file name. It will bring results faster than any search tool.
You can dynamically search for the files by typing only a part of its name: As you type the characters, the results will be refreshed, giving the user a friendly way to dig inside the documentation.

Free of Plugins, IDEs, Compiler,  Source Code Management
------------------
RegexDocs can be executed without any extra software, not matter which programming language you are using. The integrations use separated DLLs. Basically you only need .NET framework installed and internet connection to download the latest source-codes (if your project is a cloud-based one).

Error Listing
------------------
You can use your own block comment standard to identify the documentation information. If anything is missing or there is no block identified, there will be an Error List tab showing everything that went wrong. This forces your developers to follow a single way to document, based on your own standards or in the company policies.

Standardized comment sections
------------------
The Regular Expressions used to identify the comment block content are totally customizable. You may set the programming language expressions to reach the company standards. They obligate the comments to follow the same pattern, otherwise, the errors will be shown in a specific Tab.

Fast Documentation Update
------------------
Each time that you run RegexDocs, a SHA-1 Cryptography Key will be generated for each file. The key is used as a comparison filter during the next documentation update: For example, if the project has 1.000 source-codes already documented, but only 5 were modified between the last and current RegexDocs execution, only these 5 files will be updated (RegexDocs already knows that the rest of the files are in their final version, making the process run much faster).
This configuration can be modified at any time.

Changeset Listing (for cloud-based projects only)
------------------
Not only the TFS Integration downloads the latest source-code available in the cloud, but it also stores the changesets that were made for each file, each day, by each user. These changesets will be organized in a separated tab inside the documentation.



