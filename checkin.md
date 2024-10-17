### checkin

display checkin data for clients. Also supports `all` as parameter to list all clients that didn't check in for more than 40 days.
The `40` day limit can be changed by editing the ([line here](https://github.com/humanendpoint/JackaaS/blob/main/bin/slack_handler.py#L374))

Example usage:

`checkin u.sername`

or

`checkin all`