
# Welcome to the JackaaS wiki!
<br>

## Background

This was birthed through trying to figure out a project related to device management and simplifying the life of an IT support desk. 
My company at the time also was interested in something like this where you could easily retrieve information, rather than relying on a UI to get data that you had to login to get.


Of course, there are more common ways to do this (build your own frontend for IT Support seems to be the norm these days) as companies want to restrict direct access to management apps.


For this purpose, this Slack app was born, where mostly information can be **retrieved**, but it currently also includes some actionable commands as well (like displaying a filevault key).
<br>

## Noteworthy things

We currently restrict access to users that have access to JAMF, relying on that the user's email associated with Slack is identical to a user in JAMF. 
This was necessary to have *some* kind of security, but the plan is to open up a few commands to the general user in your workspace for transparency. <br>
All commands require an argument, besides `help`, `commands`, `duplicates` and `files`. 

The different pages on the right should include all commands and explanations of what they do, but there are more to come, stay tuned.