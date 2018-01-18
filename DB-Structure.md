# Databasestructure & nice to know
## Databasestructure
### messagetable

| Field  | Type | Key | Usage |
| ------------- | ------------- | :---: | ------------- |
| msgid | double | PK  | store's the id of the message |
| userid | double | PK & FK  | store's the userid |
| groupid | double | PK | store's the groupid |
| text | varchar(255) | ---- | store's the text of the message |
| chattype | varchar(255) | ---- | store's the userid |
| time | timestamp | PK | saves time of the message received |

***
### optintable

| Field  | Type | Key | Usage |
| ------------- | ------------- | :---: | ------------- |
| userid | double | PK & FK | against this is checked if a message should be saved |
| username | varchar(255) | ---- | this value is filled with a username if the user decides to share it |

### Nice to know
There are two pools which connect to the database this is because:
* There can be two separate accounts for writing and reading-only from the database which increases security
