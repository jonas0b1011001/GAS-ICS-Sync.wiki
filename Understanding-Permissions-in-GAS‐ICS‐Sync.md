# Overview

The GAS-ICS-Sync project requires specific permissions to function correctly. This document explains why these permissions are requested, what they are used for, and how they may be restricted manually if necessary.

# Requested Permissions and Their Uses
## 1. https://www.googleapis.com/auth/script.scriptapp

Why is this requested?
This permission allows the script to manage and deploy itself, including setting up triggers and running automatically.

What it allows the script to do:
* Setting up triggers for automatic synchronization.
* Managing script properties and configurations.
* Ensuring the script runs at scheduled intervals without manual intervention.

Relevant Documentation:
1. Google Apps Script: ScriptApp
2. Managing Triggers

## 2. https://www.googleapis.com/auth/tasks

Why is this requested?
This permission allows the script to create, edit, organize, and delete tasks in Google Tasks.

What it allows the script to do:
* Synchronizing tasks between Google Tasks and other systems.
* Managing task lists and updating task statuses.

Relevant Documentation:
1. Google Tasks API
2. Tasks API Authorization

## 3. https://www.googleapis.com/auth/script.send_mail

Why is this requested?
This permission enables the script to send emails on behalf of the user.

What it allows the script to do:
* Sending notification emails about new updates.
* Automating email summaries about changes done to your calendar.

Relevant Documentation:
1. Google Apps Script: MailApp
2. Sending Emails from a Script

## 4. https://www.googleapis.com/auth/calendar

Why is this requested?
This permission allows the script to access and manage all calendars the user can access using Google Calendar.

What it allows the script to do:
* Reading events from your Google Calendar.
* Creating, updating, and deleting events in your Google Calendar.
* Synchronizing events between your Google Calendar and ICS files.

Relevant Documentation:
1. Google Calendar API
2. Calendar API Authorization

## 5. https://www.googleapis.com/auth/script.external_request

Why is this requested?
This permission enables the script to make external HTTP requests.

What it allows the script to do:
* Fetching ICS files from external URLs.
* Sending synchronization updates to external systems.
* Accessing other APIs that might be needed for extended functionality.

Relevant Documentation:
1. Google Apps Script: URL Fetch Service
2. Authorization for External Services

# Restricting Permissions Manually

While the requested permissions are necessary for full functionality, you can manually restrict them to enhance security. However, please note that doing so may limit some features of the application.
Steps to Restrict Permissions

## Modify OAuth Scopes in the Script:
You can edit the OAuth scopes directly in the appsscript.json configuration file of the project.

```
{
  "timeZone": "Etc/GMT",
  "oauthScopes": [
    "https://www.googleapis.com/auth/calendar.readonly",
    "https://www.googleapis.com/auth/script.external_request",
    "https://www.googleapis.com/auth/tasks.readonly",
    "https://www.googleapis.com/auth/script.send_mail"
  ],
  "exceptionLogging": "STACKDRIVER"
}
```

In this example, the permissions have been adjusted to provide read-only access where applicable.

Relevant Documentation:
Manifest Files

### Review and Approve the New Permissions:
When you run the script after modifying the scopes, Google will prompt you to review and approve the new set of permissions.

### Use Least Privilege Principle:
Always choose the minimum necessary permissions for your use case. For example, if you do not intend to sync tasks, it's safe to remove the tasks permission.

## Potential Impact of Restricting Permissions

### Read-only Calendar Access:
You will not be able to create, update, or delete events in your Google Calendar.
Synchronization will be limited to fetching events from Google Calendar without making any changes.

### Limited Task Management:
Restricting tasks to read-only access will prevent the script from creating or modifying tasks.

### Limited Email Sending:
Removing the send mail permission will disable email notifications.

### Limited External Requests:
If external requests are restricted, the script may not fetch ICS files, defeating the whole purpose of the script.

### Script Management Restrictions:
If script management permissions are restricted, automatic triggers and certain configurations may not be set up correctly.

# Conclusion
The permissions requested by GAS-ICS-Sync are essential for its intended functionality, including managing calendar events, tasks, and sending emails, as well as connecting to external services. However, you can manually restrict these permissions to align with your security preferences, understanding that doing so may limit some features. Always review and adjust permissions based on the principle of least privilege to maintain a balance between functionality and security.