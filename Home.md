Welcome to the com.castsoftware.uc.Moduleconfiguration wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [AIP Console compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [How to use Bat File](#Bat) 
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)

## **Introduction**

The Validation Extension executes page displays the results for the application having been run automatically as part of the after_snapshot extensions. The detail of the validation check results and actions are shown and explained below. <br/>Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required".


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used for an application which will be onboarded/re-scanned through AIP Console.


<a name="AIPcompatibility"></a>
## AIP Console/AIP Core compatibility

This extension is tested in AIP Console 1.14.x on AIP Core 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used.

config.properties file is also available in the same folder which may contains the threshold value for checking the module configuration. Please do not delete this it will impact or raise an error during snapshot.

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers).

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in AIP Console -> Details Page under reports section or "Execute" tab of CMS in "Reports and Logs" section with a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook.<br/>
**Focus of this Extension is:**
The output Excel consists of Summary report for below indicators and the detail reports for few checks:
* Module Name: Provides the names of modules (Full Content or User Defined modules). This check is just for information purpose and is not meant for any decision making.
* Modules Overlap: Provides the information about the overlapped object among different user defined modules. This check will be failed if one or more than one objects are overlapped in different modules else passed.
* Suspicious code in dashboard: Identify if there is a suspicious code (generated files, third party files etc) analyzed and available in dashboard. This check will be failed if any suspicious code is been found else passed.

<a name="Bat"></a>
## How to use Bat File
If we forgot to use the extension during analysis/snapshot time, in that situation we can use the bat tool to get the same output.
Points to check before using bat tool.
1. Bat tool will be available in the same extension which has been downloaded from the CASTEXTEND/Extension Downloader with the name of "com.castsoftware.uc.fpvalidation".
2. In this folder "onboarding.bat" file available. 
3. Right click and open in notepad++.
4. Provide the required details and then execute it.
5. In the same folder config.properties file is also available which contains the threshold value for calculating the Validation ratio. Please do not delete this it will impact or raise an error during snapshot.

<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes
#### Version 1.0.0
- Initial publication
#### Version 1.0.1
Fixed the module validation

