# Claude Cowork Security Guideline

General rules for using Claude Cowork more safely. They apply to every user and have two parts: working on your own computer (local), and using connectors.

## Table of Contents

- [**1. Working on your computer**](#1-working-on-your-computer)
  - [1.1 Data and folders](#11-data-and-folders)
  - [1.2 Approval modes](#12-approval-modes)
  - [1.3 When Claude asks for permission](#13-when-claude-asks-for-permission)
  - [1.4 Files and web pages from unknown sources](#14-files-and-web-pages-from-unknown-sources)
  - [1.5 Web, browser and Claude in Chrome](#15-web-browser-and-claude-in-chrome)
- [**2. Using connectors**](#2-using-connectors)
  - [2.1 Before you connect](#21-before-you-connect)
  - [2.2 Approval mode](#22-approval-mode)
  - [2.3 While using a connector](#23-while-using-a-connector)
  - [2.4 Content written by outsiders](#24-content-written-by-outsiders)
- [**3. Your responsibility**](#3-your-responsibility)

## 1. Working on your computer

Applies when you work with data, folders, files, the web and the browser on your own computer.

### 1.1 Data and folders

- Do not select large folders such as Desktop or Documents.
- Select only a folder that contains exactly the files needed for the current task.
- Keep a backup of important files in the working folder.
- Do not give Cowork sensitive data, or folders that contain sensitive data.

Sensitive data includes:

- Credentials, secrets and API keys.
- Customer or partner data and documents, such as personal data and documents covered by a non-disclosure agreement (NDA).
- Financial and HR data.

### 1.2 Approval modes

| Mode | When to use |
| --- | --- |
| **Manually approve** | Use it most of the time, especially when editing or deleting existing files, working with a new account, website or tool, and for actions that are hard to undo, such as sending a message. **Required** when the session has a connector. |
| **Automatically approve** | Only for low-risk work: reading or creating new files in the working folder, such as reading and summarizing a document or drafting a new one. Do **not** use it when the session has a connector. |

Do not use **Skip all approvals**.

### 1.3 When Claude asks for permission

#### Read the confirmation box

- Read carefully whether what Claude asks to do matches your request. If it does not, deny it.
- Be extra careful when Claude asks to:
  - delete or overwrite files;
  - run commands unrelated to your request;
  - send messages or emails;
  - send data outside (to another website or service).

#### Editing or deleting files

- State the full file name, including the extension, in your request (if Cowork picks the file itself, it may pick a duplicate or a file with a similar name).
- Do not make vague requests such as "edit the report file" or "delete the old files".
- Before you approve, compare the file name in the confirmation box with the name you gave.

Example request:

```text
Edit the file "weekly-report-3.docx" in the selected folder: change the date to Friday.
```

#### Bulk operations

- If you cannot name each file (for example "delete all .tmp files" or "clean up the folder"), make Cowork list every file that will be affected.
- Let Cowork proceed only after you have confirmed.

Example request:

```text
List every file that will be deleted. Do nothing until I confirm.
```

### 1.4 Files and web pages from unknown sources

Prompt injection is an instruction hidden in a file or web page (white text, tiny text, comments, and so on) to trick Claude into doing something you did not ask for. Claude has built-in protection, but you also need to control what you feed it.

- Do not give Cowork a file or web page when you do not know where it came from.
- A file with a known source but written by someone outside the company (a file from a customer, a file downloaded from the web) is also untrusted content.
- Use a file only after you are sure it is trustworthy: you know where it came from and you have checked its content.

### 1.5 Web, browser and Claude in Chrome

- Do not put sensitive data in web search queries.
- Let the browser and Claude in Chrome visit only trusted sites: the vendor's official site, technical documentation, internal sites.
- Do not open links received in emails or messages from unknown senders.
- Close any tab that contains sensitive information before using Claude in Chrome.

## 2. Using connectors

A connector lets Cowork work with your account's permissions, and the content it reads may have been written by outsiders. Take extra care when using one.

Gmail, Google Drive, Google Sheets, Google Docs and similar services are only examples. These rules apply to every connector.

### 2.1 Before you connect

- Connect only connectors from reputable providers such as Google, Slack or Notion.
- Do not connect third-party connectors, or connectors added by URL.
- Read which permissions the connector asks for before you sign in.
- Enable only the connectors the current task needs.
- Disconnect any connector you no longer use (Customize → Connectors).

### 2.2 Approval mode

Use **Manually approve** for every session that has a connector, even when it only reads.

Reason: you can see and control every action Claude takes through the connector (which file it reads, what it edits), and stop it in time if there is a prompt injection.

### 2.3 While using a connector

- Read the confirmation box carefully: what Claude is about to do, with which file, email or channel, and where it is sent. If it does not match your request, deny it.
- When editing or deleting a file on Drive, state the full file name (including the extension), the folder that contains it, or paste the file link.
- For bulk edits or deletions (many files, many rows or cells), make Cowork list everything that will be affected and confirm with you before it proceeds.
- Do not ask Cowork to read emails, files or documents that contain sensitive data.

### 2.4 Content written by outsiders

Any content read from a service through a connector can carry a prompt injection. For example:

- Gmail: anyone can email you (customers, strangers, advertisers), so an email can carry a prompt injection, for example an email that tells "the AI" to do something.
- Drive, Sheets, Docs: a file shared by an outsider can contain instructions in the file name, white text, hidden cells or sheets, and comments.

#### What to do

- Make sure the content of an email, file or document is safe (you know exactly where it came from) before you ask Cowork to read it.
- Ask Cowork to process only files, spreadsheets and documents created by the company.

## 3. Your responsibility

You are responsible for everything Claude does on your behalf:

- Content it posts and messages it sends.
- Data it accesses or changes.
- Compliance with the terms of the websites Claude visits.

See also: [Use Cowork safely](https://support.claude.com/en/articles/13364135-use-cowork-safely) (Anthropic documentation).
