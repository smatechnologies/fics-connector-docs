---
title: FICS Connector release notes
description: "Version history and change details for the FICS Connector, including new features, improvements, and bug fixes."
sidebar_label: Release notes
tags:
  - Reference
  - Automation Engineer
  - Upgrade
---

# FICS Connector release notes

## 26

### 26.0.3

*12/2026*

This patch release moves every FICS Connector component to .NET Framework 4.8 and updates the bundled SMATechnicalServicesUtilities library.

#### Improvements

**Updated every FICS Connector component to .NET Framework 4.8.** SMAFICSConnector, SMAFICSTemplateEditor, SMAParseResponseFile, SMACreatePasswordFile, SMAManageJSONStrings, SMABuildListFromJSONArray, and SMACreateCSVFromCheckRegister were previously built against .NET Framework 4.5.2, which Microsoft no longer supports. Every component now targets .NET Framework 4.8.

**Updated the bundled SMATechnicalServicesUtilities library to version 18.0.0.456.**

#### Upgrade notes

**Raised the minimum .NET Framework requirement from 4.5.2 to 4.8.** Before upgrading to 26.0.3, confirm that .NET Framework 4.8 (or the later 4.8.1 in-place update) is installed on every Windows machine that runs SMAFICSConnector, SMAFICSTemplateEditor, SMAParseResponseFile, or SMACreatePasswordFile. Windows Server 2022 and Windows 10 version 1903 and later include .NET Framework 4.8. Windows Server 2016 and Windows Server 2019 do not, so install .NET Framework 4.8 on those machines before you upgrade. Refer to [Installation](./installation.md).

### 26.0.2

*11/2026*

This patch release resolves ten issues found in a source review of the FICS Connector toolkit. It includes two security fixes, corrects several cases where a job failed or finished without saving its output, and adds a password prompt to SMACreatePasswordFile.

#### Security fixes

**Fixed an issue where SMAFICSConnector ignored TLS certificate errors and allowed SSL 3 connections.** SMAFICSConnector now rejects an HTTPS connection when the FICS server certificate fails validation, for example because the certificate is expired, the certificate chain is not trusted, or the certificate name does not match the server. SSL 3 is no longer offered. A new `AllowInvalidCertificates` setting allows these connections as a temporary measure. Refer to [Upgrade notes](#upgrade-notes).

**Fixed an issue where the FICS authorization token was written to the SMAFICSConnector log in full.** The log now shows only the first six and last four characters of the token. The token is also masked in the request written by `-VerboseLogging` and in the response written by `-DumpResponseContent`.

#### Improvements

**Added the `-prompt` option to SMACreatePasswordFile.** With `-prompt`, the utility asks for the password twice and does not display it, which keeps the password out of the command line and the command history.

**Updated SMACreatePasswordFile to display the length of the password instead of the password.**

#### Bug fixes

**Fixed an issue where a job could fail intermittently with a `response was null` error.** Without `-DumpResponseContent`, SMAFICSConnector did not wait for the FICS response before processing it. SMAFICSConnector now waits for the complete response in all cases.

**Fixed an issue where a job failed with `Job failed because ApiCallsLeft went to 0` when the limit had not been reached.** This occurred when the FICS response did not include the `ApiCallsLeft` header or the header value was not a number. SMAFICSConnector now logs a warning and continues. Only a value of `0` fails the job.

**Fixed an issue where the output of a completed FICS request was not saved when `ApiCallsLeft` reached `0`.** SMAFICSConnector now saves every output for the request, and then fails the job.

**Fixed an issue where `-OutputFilename` used on its own did not save any output.** SMAFICSConnector now saves `DocumentBase64` and `File` tag contents to the `-OutputFilename` file when `-DocumentBase64TagFilename` or `-FileTagFilename` is not specified.

**Fixed an issue where a property token with a name shorter than three characters, such as `[[ID]]`, failed the job.**

**Fixed an issue where request file errors were written only to the job output and not to the SMAFICSConnector log.** A request file that is missing or cannot be read, or an `SMA_INJECT_FILE` file that cannot be read, is now reported in the log.

**Fixed an issue where a request file that is not valid JSON ended the job with exit code `-532462766`.** SMAFICSConnector now reports `ERROR: The request file is not valid JSON`, followed by the line and position of the error, and exits with code `1`.

**Fixed an issue where SMACreatePasswordFile could store a different password from the one entered and report success.** The utility now stores the `-password` value exactly as it receives it, including `=`, `:`, single quotation marks, and a leading `-` or `/`.

#### Upgrade notes

**Confirm that the FICS server certificate is valid before you upgrade.** Jobs that connect over HTTPS to a FICS server with an expired, untrusted, or mismatched certificate succeeded in earlier versions and fail after the upgrade. If you cannot correct the certificate before you upgrade, set `AllowInvalidCertificates=true` in the `[Web Service Connection Parameters]` section of `SMAFICSConnector.ini`. With this setting, SMAFICSConnector does not authenticate the FICS server and logs a warning on every run. Remove the setting as soon as the certificate is corrected. Refer to [SMAFICSConnector](./sma-fics-connector.md#web-service-connection-parameters).

**Treat SMAFICSConnector logs created by earlier versions as containing a FICS authorization token.** Review where those logs are stored and who they were shared with.

### 26.0.1

*05/2026*

This patch release standardizes every FICS Connector component on .NET Framework 4.5.2 and updates the bundled Newtonsoft.Json library to address a high-severity denial-of-service vulnerability.

#### Bug fixes

**Updated the bundled Newtonsoft.Json library to version 13.0.4 across every FICS Connector component to address [CVE-2024-21907](https://nvd.nist.gov/vuln/detail/CVE-2024-21907) / [GHSA-5crp-9r3c-p9vr](https://github.com/advisories/GHSA-5crp-9r3c-p9vr).** This is a CVSS 7.5 (High) denial-of-service vulnerability that affects all Newtonsoft.Json versions prior to 13.0.1. A specially crafted JSON payload passed to the library's JSON deserialization method can trigger a stack overflow and crash the consuming application. The attack is network-reachable and requires no authentication, no elevated privileges, and no user interaction, which means any deployment that deserializes JSON from an untrusted source is exposed. The FICS Connector, SMA FICS Template Editor, SMA Parse Response File, and the supporting internal libraries are all now on the patched 13.0.4 release. Prior releases shipped with Newtonsoft.Json 10.0.3, which is within the affected version range.

#### Improvements

**Standardized every FICS Connector component on .NET Framework 4.5.2.** Components were previously built against a mix of .NET Framework 4.5, 4.5.2, and 4.6.1, which created inconsistent build and runtime requirements. Aligning every component on 4.5.2 simplifies the supported configuration, removes a stale 4.6.1 target that no longer reflected the code in use, and lets the build pipeline drop older targeting packs.

#### Upgrade notes

**Raised the minimum .NET Framework requirement from 4.5 to 4.5.2.** Before upgrading to 26.0.1, confirm that .NET Framework 4.5.2 (or a later in-place update such as 4.6, 4.7, or 4.8) is installed on every Windows machine that runs the FICS Connector, the SMA FICS Template Editor, the SMA Parse Response File utility, or the SMA Create Password File utility. Machines that already meet the previous 4.5 requirement via a 4.5.2 or newer in-place update need no further action.
