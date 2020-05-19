Welcome to the DataStage-Extension-Description-Template wiki!

>Target audience: This document is to be used in the use of Extension made available by the Community of CAST Users "DataStage Extension" by IT professionals experienced in operating CAST AIP platform for Application analysis.

***

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.

## AIP Console Compatibility Instruction
 Onboarding apps using UA nor UI profiles is not supported. The reason is identical: the common mechanism of all our analyzers including UA/UI based relies on Analysis Units (AU). As of now Console doesn't allow the creation of such AUs manually. It relies exclusively on Discoverers that create the AU automatically. Discoverers for UA/UI don't exist yet.

# 1. Description
The Extension should be used in the following situations:
AI Admins who need to analyze applications which use IBM InfoSphere DataStage ETL script tool. This is IBM Information Platforms Solutions suite. It uses a graphical notation to construct data integration solutions and is available in various versions such as the Server Edition, the Enterprise Edition, and the MVS Edition. If your application contains IBM InfoSphere DataStage ETL script  source code and you want to view these object types and their links with other objects, then you should install this extension.

## 1.1 Version
The table below indicates the current version of the Extension and history of versions.

* Version: 1.3
* Date: 15 Sep 2016 
* Key notes: Current version

## 1.2 Use Cases
The Extension is covering the following use cases: please indicate here the Use cases of the Extension.

* Technology: Datastage
* Techno type: ETL
* KD: Yes
* FP count: Yes
* Sizing: Yes
* Quality: No

# 2. Compatibility

## 2.1 CAST AIP Compatibility
The following table gives the list of CAST AIP configurations where the Extension has been implemented:

|CAST AIP Release   | Has previously worked |  In version of Extension |
| ------------- | ----------------- |  ------------------ | -------------   |
| 8.1   | Yes   | Current version (V1.3)   |
| 8.0   | Yes   | Current version (V1.3)   |
| 7.3x  | Yes   | Current version (V1.3)   |

## 2.2 Other Technology Compatibility
The Extension has been implemented in the following context:
DBMS Servers Compatibility
* CAST AIP Release: 7.3.6 +/8.0x/8.1x
* CSS2 - compatible
* Oracle - not compatible
* Microsoft - not compatible

## 2.3 Recent Implementation
* Date: September 2016
* Cast version: 7.3x
* Extension version: V1.3
* Key notes: Current version

# 3. Prerequisites & Installation

## 3.1 Prerequisites
The following table gives the complete list of technical prerequisites to be met before installing the Extension:
* An installation of any compatible release of CAST AIP (see table above)

## 3.2. Installation Instructions
* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed

# 4. How to Use

## 4.1 Features and Environment
This extension can be used when the source code which uses IBM InfoSphere DataStage ETL script .
you can create a user defined universal analyzer job by selecting Datastage technology from the list
 
## 4.2 Analysis Strategy
The Shell scripts or Perl scripts which call the Datastage job to be analyzed
Shell and Perl files should be analyzed with its own analyzer

## 4.3 Extension of Technology Coverage, with UA/UI
In case of UA/UI, the Extension is extending technology coverage for CAST operations. The specifics below indicate how to operate such Extension.

|Source Code Type   | Required Extension |  Mandatory/Optional | Comments   |
| ------------- | ----------------- |  ------------------ | -------------   |
| Datastage  | *.dsx   | Mandatory   | DataStage repository export. Please note this export can be also be XML export (extension .xml), but not accepted by the UI configuration   |
| JCL   | *.jcl   | Optional   | Error job control. what is running on the MF ?  |
| Shell   | *.Sh   | Mandatory  | DS job execution launch and control. Generated code  |
| Perl   | *.pl   | Mandatory   | DS job execution launch and control. Generated code  |

### Pre-processors for UAs/UIs
Pre-processing : Several steps are required to pre-process the source code for a correct analysis. Following are the steps:
* Go To Tools -> Preprocessor folder
* Copy files inside input (location of files to be processed) folder
* Double click on launch.bat, batch file and look for correct execution in Windows Console
* Pre-processed files will be generated in Output folder. Check for output results, it mainly consists of object definitions
* Copy the Output folder to the Source folder for Packaging
 
### Analyzing source code of specific technology
* The Shell scripts or Perl scripts which call the Datastage job to be analyzed
* Shell and Perl files should be analyzed with its own analyzer
* Create a user defined universal analyzer job by selecting Datastage technology from the list

## 4.4 Documentation History
Datastage.docx

# 5. What results can be expected
Once the analysis/snapshot generation has completed. The following objects, links will be available in CAST Enlighten/TCC.

## 5.1 Outputs
No additional information is available

## 5.2 Objects
After analysis, you should get the list of all object types in module section. The following objects will be displayed in CAST Enlighten.

* DataStage CHashed FileStage
* DataStage CTransformer Stage
* DataStage CTrx Output
* DataStage CHashed Input
* DataStage CHashed Output
* DataStage CTrx Input
* DataStage CCustom Stage
* DataStage CSeqFile Stage
* DataStage CSeq Input
* DataStage CRoutine
* DataStage CCustom Output
* DataStage CCustom Input
* DataStage CODBC Stage
* DataStage CJob Defn
* DataStage CODBC Output
* DataStage CAnnotation
* DataStage STAGETYPE
* DataStage User Table
* DataStage Code Section
* DataStage ROUTINE
* DataStage FUNCTION
* DataStage Target TABLE
* DataStage CContainer View
* DataStage DB File OPS
* DataStage File Access
* DataStage JOB
* Enlighten DataStage

This translates to the following in CAST Enlighten:

## 5.3 Links
Information is currently not available

## 5.4 Quality Rules
No Quality rules available for this Extension

# 6. Known Limitations
Nothing specific 

## 6.1 Limitations
No additional information is available

## 6.2 Possible Evolutions
No additional information is available

# 7. Components Present in the Package
* DataStageMetaModel.xml : This file contains information that the Universal Analyzer uses when analyzing the source code of your language - this includes:
  * Object definition (what objects will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
  * Link definition (what links will be identified, will they be stored in the CAST Analysis Service, can they be displayed in CAST Enlighten…)
* DataStageLanguagePattern.xml : This file contains the information about how to actually analyze the language. To define how to analyze a language, you need to define the following elements in the file:
  * Where the language starts/stops in a file; useful when several languages are mixed together in a file
  * How comments are defined
  * How strings are defined
  * All the reserved keywords
  * All the types of objects and the patterns used to find these objects in the source code
  * Embedded SQL (if it exists) start and end tags

# 8. Version of Documentation Used
Version 2.1 of "Extension - Template description page" is used for this document.




 
