Welcome to the com.castsoftware.labs.cobol.callusingdata wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

<a name="introduction"></a>
# Introduction 
This extension helps understand the Cobol Data interface used by two Cobol Programs that are calling each other with a CALL USING statement: it will create REFER links between the matching Cobol Data items on callee and caller side.   

<a name="situation"></a>
# In what situation should you install this extension?
When your application contains COBOL programs executing CALL USING statements and in situations where you need to understand the data being shared between programs via those calls, for instance to .

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions 8.3.0 and above. And will be also in future versions.   
It has been tested with AIP 8.3.44.   
It requires com.castsoftware.mainframe extension version 1.0.18-funcrel or later.
It relies on Extension SDK.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS 3 | CSS 4| PostgreSQL 10+ on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST Analysis.  

Configuration requirements: 
- A "Save data..." option has to be selected in the Mainframe Analysis Configuration
Note that "Save data found in copybooks" is not needed.

![Required analysis option "Data to generate"](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/c09f81158b9a2f5cb6511419c502beb093f3671b/MainframeAnalysisOptions.png)

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions

Perform a normal Mainframe Analyzers analysis for the COBOL part.   
Perform a normal IBM RPG Analyzer analysis (Product extension) for the CL400 and DDS400 part.   

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
At End of analysis (Mainframe analyzer and RPG Universal Analyzer + any other analysis unit will have already run), the Extension point End Application is launched.   
There the com.castsoftware.labs.tools.foribm.i extension will link CL and called COBOL programs, as well as COBOL File links and DDS400  objects of same name.

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:   
Application Extension log : check for any syntax error   (Python Traceback) 
     this log is stored in Log folder, along with the RPG and Mainframe jobs logs 

![Sample log with correct execution and links found](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/53bbdb5ae340f7e86c1ddc8dc1d5f61f3d8e5240/LogFileSample.png)

<a name="expect"></a>
# What results can you expect?
New links will be created.

<a name="links"></a>
## List of links between custom objects
| link type       | Caller type     | Callee type     | Comment                                                         | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
| REFER           | COBOL Data      | COBOL Data      |  REFER link between the Cobol Data defined in the caller        |
|                 |                 |                 |  and referenced in the callee as a parameter                    |
<a name="graphical"></a>
## Sample graphical view in Enlighten

![Sample graphical view showing the referencing and referenced data](https://github.com/joseartero/com.castsoftware.labs.cobol.callusingdata/blob/53bbdb5ae340f7e86c1ddc8dc1d5f61f3d8e5240/LinksCreatedView.png)

The extension is responsible for the useLink (U) from CL400 Program to COBOL Program (top of graphical view).
It also creates the matchLink (X) from COBOL Program to DDS400 LF and PF (bottom of graphical view).

<a name="rules"></a>
## List of quality rules
none


<a name="KnownIssues"></a>
# Known issues

- The CLOC report does identify **a lot of commented code, especially for RPG400 and CL400**. Consider this is code, and so make the sum comment + code to have an idea of the size of the code.   
This is a known limitation from CLOC tool itself : See [Limitations](http://cloc.sourceforge.net/#Limitations).  
Limitation persists even after addition of new command line parameter `--strip-str-comments` with cloc-1.88. It gives same LoC count as current config.      

<a name="Limitations"></a>
# Limitations and potential enhancements

- CL to COBOL : Pattern for CALL MY_LIB/MY_PROG not supported by standard dependency ? TO BE INVESTIGATED
      However, a assured Calllink would be better than the unsure Uselink created by RPG AU to Mainframe AU dependency  
- COBOL to DDS400 : other types of files (Printer file not supported in v1.1.0 --> TO DO in next release.   
- SQL Analyzer objects : when using RPG Analyzer 3.1 branch, the SQL Analyzer must be used for DDS/DDL analysis: supported since Version 1.4.2     
- Add bookmark to the link created : create_link('matchLink', cobol_FileLink, lf_or_pf)  allow now a last parameter : Bookmark   

<a name="RN"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version   
