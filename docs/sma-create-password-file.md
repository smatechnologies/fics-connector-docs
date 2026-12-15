---
title: SMACreatePasswordFile
description: "Command-line reference for SMACreatePasswordFile, the utility that encrypts a password and stores it in a file for use in FICS Connector configuration files."
sidebar_label: SMACreatePasswordFile
tags:
  - Reference
  - System Administrator
  - Getting Started
---

# SMACreatePasswordFile

## What is it?

SMACreatePasswordFile is a command-line utility that encrypts a password and stores it in a file. The encrypted file path can then be referenced in FICS Connector configuration files instead of storing a plain-text password.

- Use this utility when setting up FICS Connector configuration files that require a password
- Use this utility to replace any plain-text password stored in a configuration file with an encrypted alternative

:::tip Example

```
SMACreatePasswordFile.exe -file=mypassword.dat -password=<password>
```

To be asked for the password instead of entering it on the command line:

```
SMACreatePasswordFile.exe -file=mypassword.dat -prompt
```

:::

## Command line options

| Option | Description |
|---|---|
| `-file` | Defines the name of the file to create that will contain the encrypted password. Specify it in the form `-file=<filename>`. |
| `-password` | Defines the password to encrypt. Specify it in the form `-password=<password>`. Everything after the `=` is stored exactly as the utility receives it. An empty password is not accepted. |
| `-prompt` | Asks for the password instead of reading it from the command line. The utility asks for the password twice and does not display what you enter. The password file is created only when both entries match. |

Specify either `-password` or `-prompt`. If you specify neither, the utility exits with an error and does not wait for input. If you specify both, the utility uses the `-password` value and does not ask for the password.

:::note Windows changes some characters before the utility receives them
With `-password`, the password passes through the Windows command line first:

- Double quotation marks are removed.
- A password that is not enclosed in double quotation marks ends at the first space.
- At a command prompt, the characters `< > | & ^ %` have a special meaning.

Enclose a password that contains a space in double quotation marks. For a password that contains a double quotation mark or any of the characters `< > | & ^ %`, use `-prompt`.
:::

:::note Supplying the password to `-prompt` as piped input
When the password is piped to the utility instead of entered at the console, it must contain only printable ASCII characters. If there is no console and no piped input, for example when the utility runs as an OpCon job, `-prompt` exits with an error.
:::

:::caution A password given with `-password` is visible on the command line
SMACreatePasswordFile displays the length of the password, not the password. With `-password`, the password is still part of the command line, which makes it visible to anything that can read the process list or a command history.

To keep the password off the command line, use `-prompt`. If you use `-password`, run the utility in a private session rather than a shared or recorded one, and clear the command history afterwards.
:::

:::caution An encrypted password file still needs protecting
The password is encrypted with a key that is built into the utility and is the same on every installation, and that utility is included in the same distribution as the file it protects. Anyone who has both the file and the product can recover the password.

The encryption keeps the password out of a readable configuration file, which is worth having. It does not make the file safe to circulate. Restrict its permissions to the account that runs the job, keep it out of source control, and protect it wherever it is backed up.
:::

## Exit codes

| Code | Meaning |
|---|---|
| `0` | The password file was created. |
| `1` | The password file was not created. The utility displays the reason. |

The utility exits with `1` in the following cases:

- Neither `-password` nor `-prompt` is specified.
- `-password` is specified with no value or an empty value.
- `-file` is not specified, or the file cannot be written.
- The two passwords entered at the prompt do not match, or no password is entered.
- `-prompt` is specified and there is no console or piped input to read the password from.
- A password entered at the prompt contains a control character, such as Esc or a Ctrl key combination. Tab is accepted.
- Piped input contains a character outside printable ASCII.

**Related topics:**

- [FICS Connector overview](./overview.md)
- [SMAFICSConnector](./sma-fics-connector.md)
- [Installation](./installation.md)

## FAQs

**Why should I avoid storing passwords in plain text?**

Plain-text passwords in configuration files are a security risk. SMACreatePasswordFile encrypts the password so that the configuration file references a file path rather than the password itself.

**Does the encrypted file protect the password completely?**

No. The encryption key is built into the utility and is identical on every installation, and the utility ships alongside the file. It keeps the password out of a readable configuration file, which is the point, but the file still needs treating as a secret — restricted permissions, out of source control, and protected in backups.

**Where do I reference the encrypted password file?**

Specify the path to the encrypted file in the `OpConDBPassword` field of the relevant FICS Connector configuration file (for example, `SMAParseResponseFile.ini`).

**Which characters need special handling in a password?**

With `-password`, Windows removes double quotation marks and ends an unquoted password at the first space, and the command prompt gives the characters `< > | & ^ %` a special meaning. Enclose a password that contains a space in double quotation marks. For a password that contains a double quotation mark or any of the characters `< > | & ^ %`, use `-prompt`.

**How do I keep the password out of the command history?**

Use `-prompt`. The utility asks for the password twice and does not display it, so the password is not part of the command line.

## Glossary

**Encrypted password file** — A file created by SMACreatePasswordFile that stores a password in an encrypted format. The file path is referenced in FICS Connector configuration files in place of a plain-text password. The encryption key is the same on every installation, so the file needs protecting like the credential it holds.

**`-file`** — The command-line option that specifies the name and path of the output file where the encrypted password is stored.

**`-prompt`** — The command-line option that makes the utility ask for the password instead of reading it from the command line.
