The users are divided into different groups, hereby referred to as roles. The roles that exist at the moment is:

- admin
- raid_leader
- raid_assist
- officer
- raider
- member
- guest

There is also a static role, that gives access to the user's own data - this is `user:USER_ID` which is applied to every user.

For example for profile pages, you would require `admin` privileges or `user:USER_ID` - to enable to user to change his/hers own data.

Permissions are added to the JWT tokens, and can be used to unlock certain parts of UI - if anyone tries to "hack" it, they will be denied if they try to do the action in the API, because this will cause the validation of the JWT to fail.