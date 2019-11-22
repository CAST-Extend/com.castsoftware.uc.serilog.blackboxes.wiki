Welcome to the com.castsoftware.uc.serilog.blackboxes wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining logging methods as target for **CWE-117: Avoid Log forging vulnerabilities** as well as for C/S link resolution inside the .NET analyzer.     

<a name="situation"></a>
# In what situation should you install this extension?
When your .NET application uses Serilog to write to log files.    

How can one notice such a configuration is required ?
When a Serilog method is listed Framework detector report (section Import) or in the .Net analysis log or in Security Analyzer log.     
   

List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |
| -------------------------|:-------------------------------- |:------------------------ |
| Serilog                  | using Serilog;                   | not yet                  |
| Serilog                  | methods of interface ILogger      | not yet                  |
| Serilog                  | methods of class Logger           | not yet                  |

Upside (not yet supported) :      

| Library name             | namespace or class                                               | status   |
| -------------------------|:---------------------------------------------------------------- |:-------- |
| Serilog                  | methods of Helper class                                     | not yet defined| 

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`serilog_addon_2.1.0`** (version will vary) has been loaded correctly as follow:              

2018-11-27 23:27:46,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.serilog.blackboxes.2.1.0\configuration\blackboxes\NET_Serilog.ILogger_NoLink_param.csv.blackbox.xml
 
...    TO BE UPDATED     


2) Check that the search **Process flaw 16 of 20: Log Forging** has couple of entrypoints (the number of calls to logging target methods (info, warn, debug, fatal, verbose, ...). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use Serilog directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "CWE-117: Avoid Log forging vulnerabilities" will be enabled for .NET applications using Serilog library.     
Indeed, on-the-fly blackboxing is aware of these methods, but accurate C/S links and devirtualization was not.     

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods other than logging task should be defined as collection    


## Release Notes

## Version 2.1.0 Release Notes
* Initial publication, after several private test of first target definition
* Defines 14 target methods for LogForging - Interface Serilog.ILogger only      

## Version 2.2.0 Release Notes
* Extention of definition to other methods of Serilog.ILogger as well as class Serilog.Log     
* This should bring 95% coverage of this library    

## Version 2.2.1 Release Notes
* Fix on generic parameters : !!0, !!1 and !!2 defined as ref [rt.jar]T[]     

