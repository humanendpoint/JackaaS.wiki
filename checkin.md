### checkin

display checkin data for clients. Also supports `all` as parameter to list all clients that didn't check in for more than 40 days.
The `40` day limit can be changed by editing the ([line here](https://github.com/humanendpoint/JackaaS/blob/b4a5d6c3f8ce19aff55d2f8bfa0bf3f8d74c5f20/bin/slack_handler.py#L374))

Example usage:

`checkin u.sername`

or

`checkin all`