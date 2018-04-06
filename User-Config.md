# User Config
| Mode  | Saved Data |
| ------------- | ------------- |
| 0  | text of msgs  |
| 1  | msgid, userid, groupid, text, chattype, and text of msgs  |
| 2  | msgid, userid, username, groupid, text, chattype, and text of msgs  |

The respective modes can be enabled by running <code>/optin$</code> and the respective number at the end in a chat where the bot is located at.

# User Config Commands

* <code>/optin</code> enables the logging of messages for you.
* <code>/optout</code> disables the logging of messages for you.
* <code>/checklogging</code> is a simple command which tells you you're current state of logging. 0 is you don't get logged. 1 is you get logged.
* <code>/iwanttodeletemymsgs</code> with this command you delete all the messages that are currently saved from you.
* <code>/updateuserinfo</code> saves your current username so <code>/top</code> can display your name. This will deanonymize you.
* <code>/deleteuserinfo</code> this deletes your current username. This will anonymize you again.
* <code>/userinfo</code> shows userinfo from yourself.