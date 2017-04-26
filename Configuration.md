Tinybot-rtc's configuration extends pinylib-rtc's configuration with these setting:

**B\_PREFIX** - The prefix for commands.

**B\_KEY** - This key is a unique bot controller key, the key should be at least 6 characters long. With this key a user can gain access to certain commands that are only else avaible to moderators. Choose who you give this key to with care. **NOTE**: *Only a user using the room owner account or a super moderator can change this key.*

**B\_SUPER\_KEY** - This key is a unique super moderator key, the key should be at least 8 characters long. With this key a user has unlimited access to all commands. This key should NOT be shared. **NOTE**: *It is only possible to be a super moderator if the bot is using the room owner account.*

**B\_MAX\_MATCH\_BANS** - The maximum bans when using wildcard ban.

**B\_PUBLIC\_CMD** - If set to True, then the public commands can be used by any user.

**B\_GREET** - Greet user upon joining the room.

**B\_ALLOW\_GUESTS** - Allow/disallow guests e.g users not signed in to tinychat.

**B\_ALLOW\_LURKERS** - Allow/disallow lurkers.

**B\_ALLOW\_GUESTS\_NICKS** - Allow/disallow guest nicks e.g guest-xxx

**B\_USE\_KICK\_AS\_AUTOBAN** - Use kick instead of ban for auto bans.

**B\_NICK\_BANS\_FILE\_NAME** - The name of the file that contains nicks that are auto banned/kicked. The location of the file is \rooms\roomname\

**B\_NICK\_BANS** - Do not change **NOTE:** *This was added to cut down on reads from file.*

**B\_ACCOUNT\_BANS\_FILE\_NAME** - The name of the file that contains accounts that are auto banned/kicked. The location of the file is \rooms\roomname\

**B\_ACCOUNT\_BANS** - Do not change **NOTE:** *This was added to cut down on reads from file.*

**B\_STRING\_BANS\_FILE\_NAME** - The name of the file that contains strings(words) that are auto banned/kicked. The location of the file is \rooms\roomname\

**B\_STRING\_BANS** - Do not change **NOTE:** *This was added to cut down on reads from file.*

**B\_DEBUG\_FILE\_NAME** - The name of tinybots debug log.