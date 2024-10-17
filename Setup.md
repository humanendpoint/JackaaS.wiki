## Setup
<br>
The main part here is ensuring that the secrets are created in your cloned/forked GitHub repo, and that the GCP service account, Slack app and JAMF client has the necessary permissions.
<br>
<br>

## What you need
- A Google Cloud Platform project with access to admin Google Cloud Functions. Also understanding of what the different cloud function options do.
- A Slack app
- Access to add JAMF API clients
<br>

### Slack permissions:

  On behalf of users:

    - View information about a user’s identity
    - View people in a workspace
    - View email addresses of people in a workspace
  On behalf of the app:

    - Send messages as @jackaas with a customized username and avatar
    - Send messages as @jackaas
    - View messages and other content in direct messages that JackaaS has been added to
  
  Add the secrets and tokens as GitHub secrets with the following names:

    SLACK_BOT_TOKEN
    SLACK_SIGNING_SECRET
    SLACK_USER_TOKEN

### JAMF privileges:

  - Create Device Name Patterns
  - Read Computer Check-In
  - Read Computers
  - Read Jamf Content Distribution Server Files 
  - Read Device Name Patterns 
  - Send Computer Remote Lock Command 
  - Read Smart Computer Groups 
  - Read Computer Inventory Collection 
  - View Disk Encryption Recovery Key 
  - Create Smart Computer Groups 
  - Read Computer Extension Attributes 
  - Read Accounts 
  - Read Scripts


### A few more GitHub secrets:
  - `GCF_NAME`
  - `GCF_REGION` 
  - `GCF_PROJECT`
  - `PROJECT_ID`
  - `GCF_SERVICE_ACCOUNT`
  - `JAMF_CLIENT_ID`
  - `JAMF_CLIENT_SECRET`
  - `SLACK_BOT_TOKEN`
  - `SLACK_SIGNING_SECRET`
  - `SLACK_USER_TOKEN`

- And a secret for `COMPANY_DOMAIN` as well.