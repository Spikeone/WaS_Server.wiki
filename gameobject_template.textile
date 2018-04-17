h2. The `gameobject_template` table

This table contains all gameobject_template.

h3. Structure

|Field|Type|Can be null|Default|
|"entry":gameobject_template#guid|int(8)|NO||
|"type":gameobject_template#account|int(8)|NO||
|"displayID":gameobject_template#nickname|int(4)|NO|1|
|"name":gameobject_template#race|varchar(64)|NO||
|"scale":gameobject_template#gender|float(0)|NO|1|
|"data0":gameobject_template#level|int(8)|YES|0|
|"data1":gameobject_template#xp|int(8)|YES|0|
|"data2":gameobject_template#money|int(8)|YES|0|
|"data3":gameobject_template#flags1|int(8)|YES|0|
|"data4":gameobject_template#flags2|int(8)|YES|0|
|"data5":gameobject_template#position|int(8)|YES|0|
|"data6":gameobject_template#position|int(8)|YES|0|
|"data7":gameobject_template#position|int(8))|YES|0|
|"scriptName":gameobject_template#position|varchar(64)|YES||
|"comment":gameobject_template#position|varchar(128)|YES||

h3. Description of fields

h4. guid

This is the unique guid of the character.

h4. account

This is the link to the account. That way the character which belongs to a account can be found.

h4. nickname

This is the nickname of the character which should be displayed ingame. This is not the login name of the account.

h4. race

This is the characters race. Currently the following values are used:

|Value|Description|
|||

h4. gender

This is the characters gender. Currently the following values are used

|Value|Description|
|0|female|
|1|male|

h4. level

This is the characters level.

h4. xp

This is the current experience the character has.

h4. money

Money the character has.

h4. flags1

These are the character flags. Following values are currently used:

|Value|Description|
|||

h4. flags2

These are the character flags. Following values are currently used:

|Value|Description|
|||

h4. position

This position is used when loading the character into the world. That way the player starts where he has last been. The map is used to determin which map the player should load after the login level.
