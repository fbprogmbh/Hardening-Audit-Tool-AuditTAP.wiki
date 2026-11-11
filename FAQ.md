# Frequently Asked Questions
This section is dedicated to an ever-growing list of frequently asked questions

### Table of contents

  - [When printing html to PDF, color-scheme-formatting is lost](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ#when-printing-html-to-pdf-color-scheme-formatting-is-lost-back-to-toc-)
  - [Can we add specific exclusions to be more compliant?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#can-we-add-specific-exclusions-to-be-more-compliant-back-to-toc-)
  - [When downloading my anti virus scanner detects malicious behavior. What does that mean?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#when-downloading-my-anti-virus-scanner-detects-malicious-behavior-what-does-that-mean-back-to-toc-)
  - [Why is PowerShell console stating commandlet "Save-ATAPHtmlReport" was not found in the module "ATAPAuditor"?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#why-is-powershell-console-stating-commandlet-save-ataphtmlreport-was-not-found-in-the-module-atapauditor-back-to-toc-)
  - [How long does it take to create a report from AuditTAP?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#how-long-does-it-take-to-create-a-report-from-audittap-back-to-toc-)
  - [ATAP exits due to PowerShell being configured to "ConstrainedLanguage"](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#atap-exits-due-to-powershell-being-configured-to-constrainedlanguage-back-to-toc-)
  - [How to change the default folder for ATAPReports](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#how-to-change-the-default-folder-for-atapreports-back-to-toc-)
  - [How to convert reports to xml instead of HTML](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#how-to-convert-reports-to-xml-instead-of-html-back-to-toc-)
  - [Why is setting x rated as false, even though it is on default, which matches the expected value?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#why-is-setting-x-rated-as-false-even-though-it-is-on-default-which-matches-the-expected-value-back-to-toc-)
  - [Can I run multiple reports at the same time?](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#can-i-run-multiple-reports-at-the-same-time-back-to-toc-)

#### When printing html to PDF, color-scheme-formatting is lost [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

It's not a bug, it's a feature of modern browsers to save ink. As per default, the option to print backgrounds is disabled.
To enable this, expand the section "more settings" and enable "Print backgrounds" (Firefox) / "Background graphics" (Google Chrome).

The following screenshot shows this for Firefox browser.  
![image](https://github.com/fbprogmbh/Audit-Test-Automation/blob/master/FAQ/images/FAQ_print%20backgrounds.PNG)


#### Can we add specific exclusions to be more compliant? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

The scenario often described is as follows: Customer uses another antimalware tool than Microsoft Defender. So all Defender related rules will be non compliant as Microsoft Defender is not in "active mode". This leads to higher "non compliance value". 
At this point of time it is not possible to add ecxlusions or rationals. AuditTAP was designed to be easy to handle and create fast, transparent reports. We are thinking about enhancing the product in this direction - but this is not a short term feature change.


#### When downloading my anti virus scanner detects malicious behavior. What does that mean? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

For AuditTAP we are using an open source installer called 'Inno Setup' provided by Jordan Russell. This installer can be detected as a malicious file, which is not the case. This is a common problem which happened to other software providers as well. Here is a link to a stackoverflow question about this topic: 
https://stackoverflow.com/questions/68834409/program-installed-with-inno-setup-seen-as-trojan-wacatac-bml   
If you don't trust this installer at all, you can of course install our tool via PowerShell Gallery or by importing both modules via PowerShell.

#### Why is PowerShell console stating commandlet "Save-ATAPHtmlReport" was not found in the module "ATAPAuditor"? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

This  happens in case PowerShell "Constrained Language Mode" is activated and execution policy is set to "AllSigned". A simple change of execution policy will help here. We recommend to change it only for the single PowerShell session and not permanent for system or user. The following PowerShell will do the trick:

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
```

The following Screenshot shows error and solution: 

![image](https://user-images.githubusercontent.com/23223285/216938169-b92200d4-645b-442c-8d00-de46328e75a0.png)



#### How long does it take to create a report from AuditTAP? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)
Depending on the size of the report you want to create, the time it takes to create varies. Here are some measurements:
* ~ 50 seconds (Google Chrome) 
* ~ 2 minutes 30 seconds (Microsoft Windows 10)
Each Audit-Test takes some time and depending on the amount of tests, the final report needs some time to finalise.

#### ATAP exits due to PowerShell being configured to "ConstrainedLanguage" [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

When PowerShell is configured to "ConstrainedLanguage" mode, contact your system administrator for help.

#### How to change the default folder for ATAPReports? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

You can change the default folder for `Save-ATAPHtmlReport`, which is `Documents\ATAPReports`, by creating and later editing the environment variable `ATAPReportPath`. 
Environment variables can be set for different scopes - please choose the one that fits your needs. The following samples will set the default path to 'C:\ATAPReports'.

Temporary scope: CurrentSession
```PowerShell
$env:ATAPReportPath = 'C:\ATAPReports'
```

Permanent scope: CurrentUser
```PowerShell
[System.Environment]::SetEnvironmentVariable('ATAPReportPath','C:\ATAPReports',[System.EnvironmentVariableTarget]::User)
```
Permanent scope: Machine
```PowerShell
[System.Environment]::SetEnvironmentVariable('ATAPReportPath','C:\ATAPReports',[System.EnvironmentVariableTarget]::Machine)
```

#### How to convert reports to xml instead of HTML [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

For this functionality, it is handy to know the Invoke-ATAPReport command can be used:
Just use the following code snippet, and exchange the variables "Reportname" and "FilePath".

```ps
$Reportname = "Microsoft Windows 11"
$FilePath = "C://YourPath/YourFileName.xml"
ConvertTo-Xml -InputObject (Invoke-ATAPReport -ReportName $ReportName) -As "String" -Depth 10 | Out-File -FilePath $FilePath
```
#### Why is setting x rated as false, even though it is on default, which matches the expected value? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

While a setting that is not explicitly being configured and thus the defaults apply will match certain hardening requirements, MS may at any time change default behaviors, which has happened in the past, sometimes documented, sometimes undocumented. We follow CIS' opinion here and rate this as not passed to account for such situations and encourage secure configuration.

#### Can I run multiple reports at the same time? [[Back to TOC ⤴]](https://github.com/fbprogmbh/Hardening-Audit-Tool-AuditTAP/wiki/FAQ/_edit#frequently-asked-questions)

No, it's not possible to run two tests simultaneously, but you can chain reports together, so they get executed one after another. To do this, use the following format:

```ps
Save-ATAPHtmlReport -ReportName "Microsoft Windows 11" ; Save-ATAPHtmlReport -ReportName "Microsoft Edge"
```
This will create a Report for the Operting system Windows 11, followed by a second report, targeting Microsoft Edge.