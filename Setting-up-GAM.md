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

.py file that pulls a fresh look at google userbase and creates users in service desk:

"
 gam print users fields primaryEmail,givenName,familyName > google_users.csv

import csv
import json
import requests
import base64

# Define Jira credentials and base URL
JIRA_BASE_URL = 'https://sachintestbusiness.atlassian.net'  # Your Jira base URL
JIRA_EMAIL = 'sachin@sachintestbusiness.com'  # Your Jira email
JIRA_API_TOKEN = 'ATATT3xFfGF0s_trHnb_bHWNE0ODAMBaOCBuUbJtUuusoU7LeaU82cOZa9hZ_jme4cb5KkH-GtMpS-NSb0GDusa6ri1E8Qa3l4pKI0poqK4PGCb80T8Rm_iG15PcpsqjRYts5UI7bOJB8vCieJsOqXc9a9M-9OCMcMTKdjGhFaXsxXUOcn76TqE=23E16794'  # Replace with your actual Jira API token

# Function to get users from the CSV file
def get_google_users_from_csv(csv_file_path):
    users = []
    with open(csv_file_path, mode='r', newline='', encoding='utf-8') as csvfile:
        reader = csv.DictReader(csvfile)
        print(f""Column Names: {reader.fieldnames}"")  # Debugging line to show column names
        for row in reader:
            try:
                full_name = f""{row['name.givenName']} {row['name.familyName']}""
                users.append({
                    'primaryEmail': row['primaryEmail'],
                    'fullName': full_name
                })
            except KeyError as e:
                print(f""Expected keys not found in row: {row}"")
    return users

# Function to add users as customers to Jira Service Desk
def add_users_to_jira(users):
    # Create the basic authentication header
    auth_string = f""{JIRA_EMAIL}:{JIRA_API_TOKEN}""
    auth_bytes = auth_string.encode('utf-8')
    auth_header = base64.b64encode(auth_bytes).decode('utf-8')
    
    for user in users:
        url = f""{JIRA_BASE_URL}/rest/servicedeskapi/customer""
        headers = {
            ""Authorization"": f""Basic {auth_header}"",
            ""Content-Type"": ""application/json""
        }
        data = {
            ""email"": user['primaryEmail'],
            ""displayName"": user['fullName']  # Adding the displayName field
        }
        response = requests.post(url, headers=headers, data=json.dumps(data))
        
        if response.status_code == 201:
            print(f""Successfully added {user['primaryEmail']} as a customer."")
        else:
            print(f""Failed to add {user['primaryEmail']}. Status Code: {response.status_code}. Response: {response.text}"")

# Main workflow
if __name__ == ""__main__"":
    csv_file_path = r'C:\GAM7\google_users.csv'  # Update this path if necessary
    google_users = get_google_users_from_csv(csv_file_path)
    print(google_users)  # For debugging
    add_users_to_jira(google_users)  # Add users to Jira
"

