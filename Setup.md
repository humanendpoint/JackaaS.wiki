## What you need
- A Google Cloud Platform project with access to admin Google Cloud Functions.
- A Slack app
- Access to add JAMF API clients
<br>

## Setup

- Ensure you have added all secrets required to GitHub Secrets, they are all included in the sections right below this Setup wiki page. Doublecheck naming.
- After you've forked the repo; you can use the `example.yml` workflow to update your own function. This way, that workflow will check for any updates to the code in my original repo, and update files automatically in your fork if so. I would rename it to something else than `example` though.
- Run the workflow to upload the function scripts to GCF