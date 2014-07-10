This is the main page for developers of RevBayes. You should only read this page if you are interested in developing in the backend of RevBayes. For the general introduction, please read the [introduction](Introduction). 

We will start from here to direct to the different topics about programming in RevBayes. 

  


[TOC]

## Developers-Manual

The basic syntax and use of RevBayes is described in our [user-manual](Introduction). We assume all developers are at least to some extend familiar with using RevBayes. 

You can find a more detailed description of the RevLanguage in the [developers guide](Developers Guide). 

  


## IDE Projects

If you want to get started programming in RevBayes and you want to use one of the standard IDEs, then we have some short tutorials for you how to set these up. Currently we have tutorials for: 

  * [Xcode] 
  * [Xcode_5] 
  * [CMake] 
  * [Netbeans] 

## Developers' Guide: adding a new model

UNDER CONSTRUCTION Implementing a new model: [Model-Implementation-Template]. 

  


## Writing Help Files

RevBayes uses an xml-based help system, which makes it easy to create help files. The help files are essential for creating a good user experience. If you plan to distribute a package containing functions and types to other users (either precompiled or in the Rev language), make sure that you also distribute help files for all objects. 

The help is arranged into help entries. Each help entry should correspond exactly to a function name or type name in the computing environment (case sensitive). The help entries are arranged in files with names that correspond to the lower-case version of the name of the function or type followed by the '.xml' file ending. Normally, each file will contain only one entry, but if functions or types have names that are identical after conversion to lower case, their help entries need to be in the same file. Help entries that are in the same file can be added in any order. All help entries in a file need to be wrapped in a single &lt;revbayes-help&gt; tag. This is also true for single help entries. 

The reason for using a help file system where the entries and files are arranged like this is to allow RevBayes to quickly find the appropriate help entry on the fly by first looking up the correct file and then finding the correct entry in that file. The format of the help entries is different for functions and for types. For more information on the structure of each of these types of help entries, see [Function_Help_Entry] and [Type_Help_Entry]. RevBayes uses the xml files to automatically generate help information in text format in the console, and in html format for the web. 

In order to process the XML-file it has to comply to the xml-standard. One way to make sure it complies is to check it on World Wide Web Consortiums (W3C) [online validator](http://validator.w3.org/). 

## Coding Practices

Before you start working on RevBayes, please have a look first on the [coding practices](Coding_Practices). Don't feel overwhelmed or stopped by these guidelines. We only try to increase the coding quality and standard of the code in RevBayes, but we encourage as many people as possible to contribute to the project. These coding practice should help to follow a common design, especially in formatting and commenting your code. 

## Commit Practices

Before you commit new code, please read the [commit practices](Commit_Practices). Nothing is as annoying as a broken code by an careless commit. Therefore we encourage you to follow our small checklist before you commit the code. 

## Testing

We currently have a very simple test environment. Have a look at the [description](Testing). 
