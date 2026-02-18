# oddball-code-challenge-repo-1771429403360-it-it-systems-administrator

# Coding Challenge

## Problem Description
Billy, as part of your application for the IT Systems Administrator position, you will be tasked with managing user authentication and communication tools within a simulated organization. This challenge is designed to test your skills at an intermediate level in managing Okta for identity management, Google Workspace for email and document collaboration, and Slack for team communication.

## Requirements
1. Create a script that automates user provisioning in Okta based on CSV input.
2. Implement a function to fetch user details from Google Workspace and send a summary message to a Slack channel.
3. Ensure error handling is in place for all API interactions.
4. Write unit tests to validate the functionality of your script.

## Technical Specifications  
- Language: Python 3.x
- Use the Okta API for user management.
- Use Google Workspace API for fetching user details.
- Use Slack API for sending messages to a channel.
- CSV input format must include user email, first name, last name, and role.
- Ensure your script can handle at least 100 user entries in the CSV.

## Starter Files

### File 1: `user_provisioning.py`
```python
import csv
import requests

OKTA_API_TOKEN = 'your_okta_api_token'
OKTA_DOMAIN = 'your_okta_domain'
GOOGLE_API_KEY = 'your_google_api_key'
SLACK_WEBHOOK_URL = 'your_slack_webhook_url'

def provision_users(csv_file):
    with open(csv_file, mode='r') as file:
        reader = csv.DictReader(file)
        for row in reader:
            create_okta_user(row)

def create_okta_user(user_data):
    url = f'https://{OKTA_DOMAIN}/api/v1/users?activate=true'
    headers = {
        'Authorization': f'SSWS {OKTA_API_TOKEN}',
        'Content-Type': 'application/json'
    }
    payload = {
        "profile": {
            "firstName": user_data['first_name'],
            "lastName": user_data['last_name'],
            "email": user_data['email'],
            "login": user_data['email'],
            "role": user_data['role']
        }
    }
    response = requests.post(url, json=payload, headers=headers)
    if response.status_code != 200:
        print(f"Error creating user {user_data['email']}")

# Add more functions here as needed...
```

### File 2: `slack_notification.py`  
```python
import requests

SLACK_WEBHOOK_URL = 'your_slack_webhook_url'

def send_slack_notification(message):
    payload = {
        "text": message
    }
    response = requests.post(SLACK_WEBHOOK_URL, json=payload)
    if response.status_code != 200:
        print("Failed to send message to Slack")

def fetch_user_summary_from_google():
    # Simulated function for Google Workspace API interaction
    return "User summary from Google Workspace"

if __name__ == "__main__":
    user_summary = fetch_user_summary_from_google()
    send_slack_notification(user_summary)
```

### File 3: `requirements.txt`
```
requests==2.25.1
```

## Sample Data (if applicable)
Here is an example of what the CSV input file should look like:

```csv
email,first_name,last_name,role
john.doe@example.com,John,Doe,admin
jane.smith@example.com,Jane,Smith,user
```

## Evaluation Criteria
- Correctness: The script should successfully provision users in Okta and send notifications to Slack.
- Code Quality: The code should be clean, well-organized, and follow best practices.
- Error Handling: All API calls should have appropriate error handling.
- Testing: Unit tests should cover critical parts of the code.

## Submission Instructions
Please submit your solution as a zip file containing the following:
1. All the Python scripts you created.
2. A README file explaining how to run your code and any assumptions made.
3. The sample CSV file used for testing.

Make sure your code is executable and does not contain any syntax errors.