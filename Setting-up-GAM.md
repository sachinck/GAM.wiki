Create Google Cloud Project	
"Create new Google Cloud Project Name: Jira User Sync"

Enable Admin SDK	
APIs & Service > Library > Admin SDK > Enable

Create Credentials
*Cloud Admin account must have Organizational Policy Administrator enabled, if not enabled, enable via IAM section on Domain Cloud Org Level * Organization Administrator as well * Change organizational policy default to not enforced for Disable service account key creation ""Set policy OFF"" Credentials > Service Account Name the service account ex: Jira User Sync Service Account Add description Skip Roles and user delegation for now Download JSON key under KEYS by ""ADD KEY"" Save on credential manager "

Delegate Domain Wide Authority
"Navigate to Google Workspace Administration
Security > API Controls > Manage Domain Wide Delegation
Add new > get the client ID from the JSON file
Set Auth scope to https://www.googleapis.com/auth/admin.directory.user.readonly"

Authorize Service Account
Set up Jira API Access

Generate API Token
"Log into your Jira instance.
Go to Account Settings > Security > API Token.
Click on Create API Token. Name it (e.g., Jira User Sync Token) and save it."

Store Jira Credentials
You’ll need your Jira username and the API token you generated for authentication.

Download Bash Git:

