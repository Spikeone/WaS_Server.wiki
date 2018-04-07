h2. The `accounts` table

This table contains all accounts.

h3. Structure

|Field|Type|Can be null|Default|
| ------------- |:-------------:| -----:| -----:|
|"id"|int(8)|NO||
|"username"|varchar(32)|NO||
|"sha_pass"|varchar(64)|NO|F3341DBCDDA605B1601524B0D01655750CC60E0D|
|"gm_level"|int(4)|NO|0|
|"email"|varchar(64)|YES|NULL|
|"joindate"|date(0)|YES|NULL|
|"lastip"|varchar(32)|YES|NULL|
|"lastlogin"|date(0)|YES|NULL|
|"status"|int(4)|NO|0|

