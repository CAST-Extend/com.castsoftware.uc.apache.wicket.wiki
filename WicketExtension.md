Welcome to the com.castsoftware.uc.apache.wicket wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
   - [Use Cases](#usecases)
- [CAST AIP versions compatibility](#aipcompatibility)
- [CA Ideal and CA Datacom versions compatibility](#caidealcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Source Preprocessing](#preprocessing)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [CA Ideal and CA Datacom metamodels diagram](#diagram)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
   - [List of quality rules - per technical criteria](#rulespertc)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction
This extension adds support, especially end to end transaction identification, for **Apache Wicket** framework. 

<a name="situation"></a>
# In what situation should you install this extension?
When your Java application uses Apache Wicket presentation framework.

<a name="aipcompatibility"></a>
# CAST AIP compatibility

This extension is compatible with all AIP versions from 7.3.6 to 8.3.45, and will be also in future versions.
It relies on Extension SDK.

<a name="caidealcompatibility"></a>
# Apache Wicket versions compatibility

This extension is compatible with all recent versions of Apache Wicket.

Versions encountered in the field:
* Apache Wicket 1.4.18
* Apache Wicket 1.5.7
* Apache Wicket 6.0.1

<a name="supporteddbms"></a>
# Supported DBMS servers (for Quality Rules)  

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4| PG On Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 

<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of a JEE analysis.

<a name="operation"></a>
# Operation instructions
<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Run a normal JEE analysis.   

<a name="analysis"></a>
## Analysis processing

TODO AGR : See PSFT security extension (Application level log)     

<a name="checks"></a>
## Checks to be performed upon analysis

You can check how many custom objects have been created.   
You can check also how many links have been created.   


<a name="expect"></a>
# What results can you expect?
Custom objects will be created in Analysis Service as follow:

<a name="objects"></a>
## List of custom objects
| ID          | icon     | Custom object type    | 
| ------------|:--------:|:----------------------|
| 2123001     |          | Wicket HTML Object|

<a name="links"></a>
## List of links created by the extension   
| link type       | Caller type      | Callee type     | Detection pattern (as of v1.2.0)                                | 
| ----------------|:-----------------|:----------------|:----------------------------------------------------------------|
| callLink        | CAST_Web_File    | Java method     | action=\"\#\{"                                                  |
| referLink       | Java method (or other) |  Wicket HTML Object| wicketRef                                              |
| callLink        | Wicket HTML Object|  Java method (or other)  | Link[<>\w]*\("                                         |

<a name="graphical"></a>
## Sample graphical view in Enlighten

<a name="knownIssues"></a>
# Known issues

- none issue known  

<a name="limitations"></a>
# Limitations and potential enhancements

- Not all patterns are covered at this time.   Missing links could impact the results. Please report the case to enhance the custom extension.    

<a name="rn"></a>
# Release Notes
## Version 1.0.0
First internal version in 2017   

## Version 1.1.0
First internal version in 2009  

## Version 1.2.0
Creation of objects...
Creation of additional links...