### create group

create smart or static group. Requires a few more options than the rest of the commands, and these are below.

#### criterion name:

This means what you want to base the group on, the same as picking criteria when using the UI to create a group. This is not applicable to static groups.

#### is_smart:

Boolean - required to determine what type of group you want to create.

#### computers:

if `is_smart` is set to false, you also need to provide the clients to include in your static group.

Example usage:

`create group <group_name> <criterion_name> [and_or] [computers]`