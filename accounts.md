h2. The `accounts` table

This table contains all accounts.

h3. Structure

|Field|Type|Can be null|Default|
|"id"|int(8)|NO||
|"username"|varchar(32)|NO||
|"sha_pass"|varchar(64)|NO|F3341DBCDDA605B1601524B0D01655750CC60E0D|
|"gm_level"|int(4)|NO|0|
|"email"|varchar(64)|YES|NULL|
|"joindate"|date(0)|YES|NULL|
|"lastip"|varchar(32)|YES|NULL|
|"lastlogin"|date(0)|YES|NULL|
|"status"|int(4)|NO|0|

|Field|Type|Attributes|Can be null|Default|Comments|
|"criteria_id":Achievement_criteria_requirement#criteria_id|mediumint(8)|signed|NO|None||
|"type":Achievement_criteria_requirement#type|tintint(3)|unsigned|NO|0||
|"value1":Achievement_criteria_requirement#otherfields|mediumint(8)|unsigned|NO|0||
|"value2":Achievement_criteria_requirement#otherfields|mediumint(8)|unsigned|NO|0||
