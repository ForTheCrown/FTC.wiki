# Table of contents
1. [Guild](#net_forthecrown_commands_guild)
    - /g chat
    - /guild
    - /g chunks
    - /g join
    - /g help
    - /g discover
    - /g toggleperm
    - /g l
    - /g leave
    - /g invite
    - /g delete
    - /g multiplier
    - /g info
    - /g create
    - /g kick
    - /g set
    - /g demote
    - /g promote
2. [Home](#net_forthecrown_commands_home)
    - /sethome
    - /deletehome
    - /homelist
    - /home
3. [Economy](#net_forthecrown_commands_economy)
    - /deposit
    - /becomebaron
    - /pay
    - /shop
    - /shophistory
    - /withdraw
    - /sell
    - /editshop
4. [User](#net_forthecrown_commands_user)
    - /user_titles
    - /user_earnings
    - /user_timestamps
    - /user_tab
    - /user_cosmetics
    - /user_alts
    - /ftcuser
5. [Admin](#net_forthecrown_commands_admin)
    - /cooldown
    - /ftcstruct
    - /dungeons
    - /sc
    - /sudo
    - /endopener
    - /launch
    - /illegalworlds
    - /vanish
    - /joininfo
    - /royalsword
    - /getpos
    - /makeaward
    - /memory
    - /speed
    - /npc
    - /gm
    - /time
    - /gift
    - /ftcsave
    - /creative
    - /broadcast
    - /world
    - /top
    - /spectator
    - /getoffset
    - /sign
    - /teleport
    - /survival
    - /adventure
    - /ftcreload
    - /invstore
    - /hologram
    - /playertime
    - /tp_exact
    - /skull
    - /scripts
    - /resourceworld
    - /structfunction
6. [Tpa](#net_forthecrown_commands_tpa)
    - /tpdenyall
    - /tpdeny
    - /tpcancel
    - /tpask
    - /tpaskhere
    - /tpacancel
    - /tpaccept
7. [Punish](#net_forthecrown_commands_punish)
    - /ban
    - /mute
    - /unban
    - /kick
    - /ipban
    - /notes
    - /smite
    - /jail
    - /seperate
    - /unbanip
    - /punish
    - /jails
    - /unsoftmute
    - /unjail
    - /unmute
    - /softmute
8. [Item](#net_forthecrown_commands_item)
    - /itemname
    - /items
    - /enchant
    - /lore
    - /item_data
    - /item_attribute_modifiers
9. [Markets](#net_forthecrown_commands_markets)
    - /unmerge
    - /mergeshop
    - /marketappeal
    - /unclaimshop
    - /marketevict
    - /shoptrust
    - /marketediting
    - /transfershop
    - /market
10. [Uncategorized](#net_forthecrown_commands)
    - /eavesdrop_muted
    - /playtime
    - /rank
    - /near
    - /gemtop
    - /profile
    - /cartography
    - /dynmaptoggle
    - /playerridingtoggle
    - /topvoters
    - /nickname
    - /ftc_me
    - /enderchest
    - /fly
    - /votes
    - /marriagechattoggle
    - /deathtop
    - /loom
    - /kittycannon
    - /leave
    - /hat
    - /workbench
    - /reply
    - /guildtop
    - /grindstone
    - /paytoggle
    - /marrytoggle
    - /profiletoggle
    - /tell
    - /toggleinvites
    - /back
    - /rankchat
    - /smithingtable
    - /eavesdrop_dm
    - /ignore
    - /eavesdrop_mchat
    - /afk
    - /baltop
    - /balance
    - /beezooka
    - /suicide
    - /setspawn
    - /gems
    - /staffchattoggle
    - /eavesdrop_gchat
    - /itembreakwarning
    - /disposal
    - /toggleemotes
    - /eavesdrop_signs
    - /ignoreac
    - /mail
    - /stonecutter
    - /settings
    - /playtimetop
    - /feed
    - /repair
    - /guildrankchat
    - /challenges
    - /cosmetics
    - /flist
    - /heal
    - /godmode
    - /hulksmash
    - /say
    - /toggleguildchat
    - /ignorelist
    - /tpatoggle
    - /crowntop
    - /wild
11. [Marriage](#net_forthecrown_commands_marriage)
    - /marry
    - /divorce
    - /marryaccept
    - /marrydeny
    - /marriagechat
12. [Usables](#net_forthecrown_commands_usables)
    - /warp
    - /kit
    - /area_triggers
    - /usable_block
    - /usable_entity
    - /interactable
13. [Waypoint](#net_forthecrown_commands_waypoint)
    - /createwaypoint
    - /listwaypoints
    - /invite
    - /homewaypoint
    - /waypoints
    - /movein
    - /visit
14. [Emotes](#net_forthecrown_commands_emotes)
    - /pog
    - /jingle
    - /scare
    - /bonk
    - /hug
    - /pet
    - /mwah
    - /poke
15. [Help](#net_forthecrown_commands_help)
    - /bank
    - /shophelp
    - /findpost
    - /rules
    - /discord
    - /posthelp
    - /ip
    - /map
    - /help
    - /spawn
# Guild <a name="net_forthecrown_commands_guild"></a>
# /g chat <a name="net_forthecrown_commands_guild_GuildChatNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `gc`  
## Usages
```yaml
/g chat <message>
# Sends a message into the guild chat

/g chat <guild> <message>
# Sends a message into a guild's chat
```

# /guild <a name="net_forthecrown_commands_guild_GuildCommands$CommandGuild"></a>
Guild command  
  
Permission: `ftc.guild`  
Aliases: `g`  
## Usages
```yaml
/guild help
# Shows help information

/guild info
# Displays info about your guild

/guild info <guild>
# Displays info about a specific guild

/guild l
# Lists all guilds

/guild set name <name>
# Sets your guild's name

/guild set leader <player>
# Sets your guild's leader

/guild set waypoint
# Sets your guild's waypoint to the waypoint you're looking
# at, or the closest one to you

/guild set discordAnnouncements
# Sets whether guild announcements are
# forwarded to the guild's discord channel

/guild set unlimitedMembers <guild> <true | false>
# Sets whether a guild can have unlimited members

/guild set unlimitedMembers <guild>
# Checks whether a guild has unlimited members.

/guild set unlimitedChunks <guild> <true | false>
# Sets whether a guild can have unlimited chunks

/guild set unlimitedChunks <guild>
# Checks whether a guild has unlimited chunks.

/guild invite <user>
# Invites a player to your guild

/guild invite <user> cancel
# Cancels a sent invite

/guild invite accept <guild>
# Accepts a guild join invite

/guild invite deny <guild>
# Denies a guild join invite

/guild kick <user>
# Kicks a user out of your guild

/guild kick <user> <guild>
# Kicks a user out of a guild

/guild join join <guild>
# Joins a guild

/guild leave
# Leaves the current guild you're in

/guild chunks list
# Displays thechunks your guild owns

/guild chunks claim
# Claims the chunk you're in for your guild

/guild chunks unclaim
# Unclaims the chunk you're in for your guild

/guild chunks unclaimall
# Unclaims ALL chunks owned by your guild

/guild chunks list <guild>
# List the chunks of a guild

/guild chunks claim <guild
# Claims the chunk you're in for a guild

/guild chunks unclaim <guild>
# Unclaims the chunk you're in for a guild

/guild chunks unclaimall <guild>
# Unclaims all the chunks of a guild

/guild chat <message>
# Sends a message into the guild chat

/guild chat <guild> <message>
# Sends a message into a guild's chat

/guild create <name>
# Creates a new guild with the name

/guild delete
# Deletes your guild

/guild delete <guild>
# Deletes a guild

/guild discover
# Opens a menu to find guilds to join

/guild multiplier
# Opens the multiplier menu

/guild multiplier add player=<player> type=<guild | global> length=<time> value=<multiplier>
# Adds a multiplier

/guild multiplier manual
# Shows the current manual modifier

/guild multiplier manual <value: number(0..)>
# Sets the current manual modifier to a <value>

/guild multiplier <player> <type: global | guild>
# Lists all <type> multipliers a <player> has

/guild multiplier <player> <type: global | guild> remove <index>
# Removes a <type> multiplier from <player>.
# Use /g multiplier <player> <type> to list a <player>'s
# multipliers

/guild multiplier <player> <type: global | guild> clear
# Clears all <type> multipliers a <player> has

/guild promote <user>
# Promotes a user

/guild promote <user> <guild>
# Promotes a user in a guild

/guild demote <user>
# Demotes a user

/guild demote <user> <guild>
# Demotes a user in a guild
```

# /g chunks <a name="net_forthecrown_commands_guild_GuildChunkNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g chunks list
# Displays thechunks your guild owns

/g chunks claim
# Claims the chunk you're in for your guild

/g chunks unclaim
# Unclaims the chunk you're in for your guild

/g chunks unclaimall
# Unclaims ALL chunks owned by your guild

/g chunks list <guild>
# List the chunks of a guild

/g chunks claim <guild
# Claims the chunk you're in for a guild

/g chunks unclaim <guild>
# Unclaims the chunk you're in for a guild

/g chunks unclaimall <guild>
# Unclaims all the chunks of a guild
```

# /g join <a name="net_forthecrown_commands_guild_GuildJoinNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g join join <guild>
# Joins a guild
```

# /g help <a name="net_forthecrown_commands_guild_GuildHelpNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `ghelp`  
## Usages
```yaml
/g help
# Shows help information
```

# /g discover <a name="net_forthecrown_commands_guild_GuildDiscoveryNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `discoverguilds`, `guilddiscovery`, `gdiscover`  
## Usages
```yaml
/g discover
# Opens a menu to find guilds to join
```

# /g toggleperm <a name="net_forthecrown_commands_guild_GuildPermNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  

# /g l <a name="net_forthecrown_commands_guild_GuildListNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `guildlist`, `glist`  
## Usages
```yaml
/g l
# Lists all guilds
```

# /g leave <a name="net_forthecrown_commands_guild_GuildLeaveNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g leave
# Leaves the current guild you're in
```

# /g invite <a name="net_forthecrown_commands_guild_GuildInviteNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g invite <user>
# Invites a player to your guild

/g invite <user> cancel
# Cancels a sent invite

/g invite accept <guild>
# Accepts a guild join invite

/g invite deny <guild>
# Denies a guild join invite
```

# /g delete <a name="net_forthecrown_commands_guild_GuildDeleteNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `guilddelete`, `gdelete`  
## Usages
```yaml
/g delete
# Deletes your guild

/g delete <guild>
# Deletes a guild
```

# /g multiplier <a name="net_forthecrown_commands_guild_GuildMultiplierNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g multiplier
# Opens the multiplier menu

/g multiplier add player=<player> type=<guild | global> length=<time> value=<multiplier>
# Adds a multiplier

/g multiplier manual
# Shows the current manual modifier

/g multiplier manual <value: number(0..)>
# Sets the current manual modifier to a <value>

/g multiplier <player> <type: global | guild>
# Lists all <type> multipliers a <player> has

/g multiplier <player> <type: global | guild> remove <index>
# Removes a <type> multiplier from <player>.
# Use /g multiplier <player> <type> to list a <player>'s
# multipliers

/g multiplier <player> <type: global | guild> clear
# Clears all <type> multipliers a <player> has
```

# /g info <a name="net_forthecrown_commands_guild_GuildInfoNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g info
# Displays info about your guild

/g info <guild>
# Displays info about a specific guild
```

# /g create <a name="net_forthecrown_commands_guild_GuildCreateNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `createguild`, `gcreate`  
## Usages
```yaml
/g create <name>
# Creates a new guild with the name
```

# /g kick <a name="net_forthecrown_commands_guild_GuildKickNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g kick <user>
# Kicks a user out of your guild

/g kick <user> <guild>
# Kicks a user out of a guild
```

# /g set <a name="net_forthecrown_commands_guild_GuildSetNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
Aliases: `gset`  
## Usages
```yaml
/g set name <name>
# Sets your guild's name

/g set leader <player>
# Sets your guild's leader

/g set waypoint
# Sets your guild's waypoint to the waypoint you're looking
# at, or the closest one to you

/g set discordAnnouncements
# Sets whether guild announcements are
# forwarded to the guild's discord channel

/g set unlimitedMembers <guild> <true | false>
# Sets whether a guild can have unlimited members

/g set unlimitedMembers <guild>
# Checks whether a guild has unlimited members.

/g set unlimitedChunks <guild> <true | false>
# Sets whether a guild can have unlimited chunks

/g set unlimitedChunks <guild>
# Checks whether a guild has unlimited chunks.
```

# /g demote <a name="net_forthecrown_commands_guild_GuildChangeRankNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g demote <user>
# Demotes a user

/g demote <user> <guild>
# Demotes a user in a guild
```

# /g promote <a name="net_forthecrown_commands_guild_GuildChangeRankNode"></a>
Guild command, see '/help guild' for more info  
  
Permission: `ftc.guild`  
## Usages
```yaml
/g promote <user>
# Promotes a user

/g promote <user> <guild>
# Promotes a user in a guild
```
# Home <a name="net_forthecrown_commands_home"></a>
# /sethome <a name="net_forthecrown_commands_home_CommandSetHome"></a>
Sets a home where you're standing  
  
Permission: `ftc.commands.home`  
## Usages
```yaml
/sethome
# Sets your default home, named 'home'

/sethome <home name>
# Sets a home to where you're standing
```

# /deletehome <a name="net_forthecrown_commands_home_CommandDeleteHome"></a>
Deletes a home  
  
Permission: `ftc.commands.home`  
Aliases: `removehome`, `remhome`, `yeethome`, `delhome`  
## Usages
```yaml
/deletehome
# Deletes your home named 'home'

/deletehome <home>
# Deletes <home>

/deletehome <player>:<home>
# Deletes a <player>'s <home>
```

# /homelist <a name="net_forthecrown_commands_home_CommandHomeList"></a>
Lists all your homes  
  
Permission: `ftc.commands.home`  
Aliases: `homes`, `listhomes`  
## Usages
```yaml
/homelist
# Lists your homes

/homelist <user>
# Lists the <user>'s homes
```

# /home <a name="net_forthecrown_commands_home_CommandHome"></a>
Takes you to one of your homes  
  
Permission: `ftc.commands.home`  
## Usages
```yaml
/home
# Teleports you to your home named 'home'

/home <home>
# Teleports you to <home>

/home <player>:<home>
# Teleports to the <player>'s <home>
```
# Economy <a name="net_forthecrown_commands_economy"></a>
# /deposit <a name="net_forthecrown_commands_economy_CommandDeposit"></a>
Allows you to deposit coins into your balance  
  
Permission: `ftc.commands.deposit`  
## Usages
```yaml
/deposit
# Deposits all held coins

/deposit all
# Deposits all coins in your inventory
```

# /becomebaron <a name="net_forthecrown_commands_economy_CommandBecomeBaron"></a>
Allows you to become a baron  
  
Permission: `ftc.commands.becomebaron`  
## Usages
```yaml
/becomebaron
# Allows you to become a baron
```

# /pay <a name="net_forthecrown_commands_economy_CommandPay"></a>
Pay another player  
  
Permission: `ftc.commands.pay`  
## Usages
```yaml
/pay <players> <amount: number(1..)> [<message>]
# Pays all <players> an <amount> of rhines [message] specifies
# an optional message to send to players being paid.
```

# /shop <a name="net_forthecrown_commands_economy_CommandShop"></a>
Opens the shop menu  
  
Permission: `ftc.commands.shop`  

# /shophistory <a name="net_forthecrown_commands_economy_CommandShopHistory"></a>
Shows the history of the shop you're looking at  
  
Permission: `ftc.commands.shophistory`  
## Usages
```yaml
/shophistory
# Shows the history of the shop you're looking at
```

# /withdraw <a name="net_forthecrown_commands_economy_CommandWithdraw"></a>
Get cold coins from your balance  
  
Permission: `ftc.commands.withdraw`  
## Usages
```yaml
/withdraw <amount>
# Withdraws a coin worth <amount>

/withdraw <amount> <coins>
# Withdraws <coins>, each worth <amount>
```

# /sell <a name="net_forthecrown_commands_economy_CommandSell"></a>
Sells an item your holding  
  
Permission: `ftc.commands.sell`  
## Usages
```yaml
/sell
# Sells an item your holding
```

# /editshop <a name="net_forthecrown_commands_economy_CommandEditShop"></a>
Allows you to edit a shop  
  
Permission: `ftc.commands.shopedit`  
Aliases: `shopedit`, `signshop`  
# User <a name="net_forthecrown_commands_user"></a>
# /user_titles <a name="net_forthecrown_commands_user_UserTitlesNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/user_titles <user>
# Displays a user's active title,
# available titles and tier

/user_titles <user> tier
# Shows a user's tier

/user_titles <user> tier <tier>
# Sets the user's tiers

/user_titles <user> title
# Show's a user's active title

/user_titles <user> title <title>
# Sets a user's active title

/user_titles <user> available_titles
# Lists a user's available titles

/user_titles <user> available_titles add <title list>
# Adds all titles to a user

/user_titles <user> available_titles remove <title list>
# Removes all titles from a user
```

# /user_earnings <a name="net_forthecrown_commands_user_UserEarningsNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `userearnings`  
## Usages
```yaml
/user_earnings <user> auto_sell
# Lists a user's auto sell materials

/user_earnings <user> auto_sell clear
# Clears a user's auto sell materials list

/user_earnings <user> auto_sell add <material>
# Adds a material to a user's auto sell list

/user_earnings <user> auto_sell remove <material>
# Removes a material from a user's auto sell list

/user_earnings <user> earned
# Lists how many Rhines a user has earned
# from every material they've sold

/user_earnings <user> earned clear
# Clears all the user's earnings data

/user_earnings <user> earned set <material> <amount: number>
# Sets the <amount> the user has earned
# from the <material>

/user_earnings <user> earned add <material> <amount: number(1..)>
# Adds <amount> to the earned amount

/user_earnings <user> earned remove <material> <amount: number(1..)>
# Removes <amount> from the earnings of
# <material>
```

# /user_timestamps <a name="net_forthecrown_commands_user_UserTimeNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/user_timestamps <user>
# Shows a user's time fields as
# human-readable dates

/user_timestamps <user> set <time field> <time stamp: number>
# Sets the <time field> to the given <time stamp>
# value, the <time stamp> is a UNIX millisecond
# time stamp

/user_timestamps <user> set <time field> -now
# Sets the <time field> to the current
# moment in time.

/user_timestamps <user> unset <time field>
# Resets the <time field> for a user
```

# /user_tab <a name="net_forthecrown_commands_user_UserTabNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/user_tab <user> <prefix | suffix | tabName>
# Shows the current value

/user_tab <user> <prefix | suffix | tabName> -clears
# Clears the value

/user_tab <user> <prefix | suffix | tabName> <text>
# Sets the value
```

# /user_cosmetics <a name="net_forthecrown_commands_user_UserCosmeticsNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `user_effects`, `usercosmetics`, `usereffects`  
## Usages
```yaml
/user_cosmetics <user> <effect type>
# Shows a user's active and available <effect types>

/user_cosmetics <user> <effect type> set <cosmetic>
# Sets the user's active <effect type>

/user_cosmetics <user> <effect type> unset
# Clears the user's active <effect type> cosmetic

/user_cosmetics <user> <effect type> clear
# Clears the user's available
# <effect type> cosmetics

/user_cosmetics <user> <effect type> add <cosmetic>
# Adds the <cosmetic> to the user's
# cosmetic effect list

/user_cosmetics <user> <effect type> remove <cosmetic>
# Removes the <cosmetic> from the user's
# available cosmetics list
```

# /user_alts <a name="net_forthecrown_commands_user_UserAltNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/user_alts <user>
# Lists a <user>'s alt accounts and main account,
# if they have them

/user_alts <user> add <alt>
# Adds a <target> as an alt for a <user>

/user_alts <user> remove <alt>
# Removes a <target> as an alt for a <user>

/user_alts <user> clear
# Clears all alt accounts that belong to a <user>
```

# /ftcuser <a name="net_forthecrown_commands_user_UserCommands$UserCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `users`, `user`  
## Usages
```yaml
/ftcuser <user> timestamps
# Shows a user's time fields as
# human-readable dates

/ftcuser <user> timestamps set <time field> <time stamp: number>
# Sets the <time field> to the given <time stamp>
# value, the <time stamp> is a UNIX millisecond
# time stamp

/ftcuser <user> timestamps set <time field> -now
# Sets the <time field> to the current
# moment in time.

/ftcuser <user> timestamps unset <time field>
# Resets the <time field> for a user

/ftcuser <user> titles
# Displays a user's active title,
# available titles and tier

/ftcuser <user> titles tier
# Shows a user's tier

/ftcuser <user> titles tier <tier>
# Sets the user's tiers

/ftcuser <user> titles title
# Show's a user's active title

/ftcuser <user> titles title <title>
# Sets a user's active title

/ftcuser <user> titles available_titles
# Lists a user's available titles

/ftcuser <user> titles available_titles add <title list>
# Adds all titles to a user

/ftcuser <user> titles available_titles remove <title list>
# Removes all titles from a user

/ftcuser <user> cosmetics <effect type>
# Shows a user's active and available <effect types>

/ftcuser <user> cosmetics <effect type> set <cosmetic>
# Sets the user's active <effect type>

/ftcuser <user> cosmetics <effect type> unset
# Clears the user's active <effect type> cosmetic

/ftcuser <user> cosmetics <effect type> clear
# Clears the user's available
# <effect type> cosmetics

/ftcuser <user> cosmetics <effect type> add <cosmetic>
# Adds the <cosmetic> to the user's
# cosmetic effect list

/ftcuser <user> cosmetics <effect type> remove <cosmetic>
# Removes the <cosmetic> from the user's
# available cosmetics list

/ftcuser <user> earnings auto_sell
# Lists a user's auto sell materials

/ftcuser <user> earnings auto_sell clear
# Clears a user's auto sell materials list

/ftcuser <user> earnings auto_sell add <material>
# Adds a material to a user's auto sell list

/ftcuser <user> earnings auto_sell remove <material>
# Removes a material from a user's auto sell list

/ftcuser <user> earnings earned
# Lists how many Rhines a user has earned
# from every material they've sold

/ftcuser <user> earnings earned clear
# Clears all the user's earnings data

/ftcuser <user> earnings earned set <material> <amount: number>
# Sets the <amount> the user has earned
# from the <material>

/ftcuser <user> earnings earned add <material> <amount: number(1..)>
# Adds <amount> to the earned amount

/ftcuser <user> earnings earned remove <material> <amount: number(1..)>
# Removes <amount> from the earnings of
# <material>

/ftcuser <user> tab <prefix | suffix | tabName>
# Shows the current value

/ftcuser <user> tab <prefix | suffix | tabName> -clears
# Clears the value

/ftcuser <user> tab <prefix | suffix | tabName> <text>
# Sets the value

/ftcuser <user> alts
# Lists a <user>'s alt accounts and main account,
# if they have them

/ftcuser <user> alts add <alt>
# Adds a <target> as an alt for a <user>

/ftcuser <user> alts remove <alt>
# Removes a <target> as an alt for a <user>

/ftcuser <user> alts clear
# Clears all alt accounts that belong to a <user>
```
# Admin <a name="net_forthecrown_commands_admin"></a>
# /cooldown <a name="net_forthecrown_commands_admin_CommandCooldown"></a>
Controls various cooldowns  
  
Permission: `ftc.commands.cooldown`  
## Usages
```yaml
/cooldown <user> <category>
# Shows how long a <user> is on cooldown in a <category>

/cooldown <user> <category> add [<length>]
# Adds a <user> into a <category>'s cooldown.
# If <length> is not set, the cooldown will never end

/cooldown <user> <category> remove
# Removes a <user> from a cooldown in a <category>
```

# /ftcstruct <a name="net_forthecrown_commands_admin_CommandFtcStruct"></a>
Command to place, create and manage FTC structures  
  
Permission: `ftc.admin`  
Aliases: `ftcstructure`, `structure`, `struct`  
## Usages
```yaml
/ftcstruct create <name>
# Creates a Structure from your selected
# region and gives it the <name>

/ftcstruct create <name> [ignore_blocks=<block tags>] [ignore_entities=<entity type list>] [include_functions=<true | false>]
# Creates a Structure with the given parameters
# -ignore_blocks: A list of blocks that'll be ignored
#   when the Structure is being scanned
# -ignore_entities: A list of entity types that won't be
#   included in the Structure
# -include_functions: Whether to include structure functions
#   in the Structure or not

/ftcstruct <structure name> palette add <name>
# Creates a Palette from your selected
# region and gives it the <name>

/ftcstruct <structure name> palette add <name> [ignore_blocks=<block tags>] [ignore_entities=<entity type list>] [include_functions=<true | false>]
# Creates a Palette with the given parameters
# -ignore_blocks: A list of blocks that'll be ignored
#   when the Palette is being scanned
# -ignore_entities: A list of entity types that won't be
#   included in the Palette
# -include_functions: Whether to include structure functions
#   in the Palette or not

/ftcstruct <structure name> palette remove <name>
# Removes a palette with <name> from a <structure>

/ftcstruct <structure name> place
# Places the structure where you're standing

/ftcstruct <structure name> remove
# Deletes a <structure>

/ftcstruct <structure name> place [rotation=<rot>] [offset=<x,y,z>] [pivot=<x,y,z>] [pos=<x,y,z>] [place_entities=<true | false>] [ignore_air=<true | false>] [palette=<name>]
# Places a <structure> with the parameters
# 
# -rotation: The rotation applied to the structure
# -offset: Offset applied to the structure
# -pivot: The pivot used when placing the structure
# -pos: The position the structure is placed at
# -place_entities: Whether to place entities
# -ignore_air: If true, then existing blocks in the world
#   won't be overridden if they would be overriden by air
# -palette: the name of structure palette to place

/ftcstruct <structure name> header view
# Shows the structure's header data

/ftcstruct <structure name> header put <compound tag>
# Places the <compound tag> into a <structure>'s
# header data

/ftcstruct <structure name> header remove <nbt path>
# Removes the element at the specified <nbt path>
# in a <structure>'s header data
```

# /dungeons <a name="net_forthecrown_commands_admin_CommandDungeons"></a>
Admin command to manage the dungeons  
  
Permission: `ftc.commands.dungeons`  
## Usages
```yaml
/dungeons spawndummy [<location: x,y,z>]
# Spawns a punching bag
# if [location] is not set, spawns it
# where you're standing

/dungeons debug apples <boss>
# Gives you a <boss>'s golden apple

/dungeons debug <boss> kill
# Kills a boss, if it's alive

/dungeons debug <boss> attemptSpawn
# Attempts to spawn the boss, as if
# a normal player were using the spawn boss
# slime in a boss room

/dungeons debug <boss> spawn
# Spawns the boss, if it
# hasn't already been spawned
```

# /sc <a name="net_forthecrown_commands_admin_CommandStaffChat"></a>
Sends a message to the staff chat  
  
Permission: `ftc.staffchat`  
Aliases: `staffchat`  
## Usages
```yaml
/sc <message>
# Sends a <message> to the staff chat
```

# /sudo <a name="net_forthecrown_commands_admin_CommandSudo"></a>
Forces another user to perform a command or to write in chat  
  
Permission: `ftc.commands.sudo`  
## Usages
```yaml
/sudo <user> <command>
# Forces a <user> to perform a <command>

/sudo <user> chat:<message>
# Forces a <user> to write in chat
```

# /endopener <a name="net_forthecrown_commands_admin_CommandEndOpener"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  

# /launch <a name="net_forthecrown_commands_admin_CommandLaunch"></a>
Rockets a player in a given direction  
  
Permission: `ftc.admin`  
Aliases: `rocket`  
## Usages
```yaml
/launch <entities>
# Launches every selected entity in
# the direction you're looking

/launch <entities> <velocity: x,y,z>
# Sets the velocity of every entity

/launch <entities> add <velocity: x,y,z>
# Adds to the velocity of every entity
```

# /illegalworlds <a name="net_forthecrown_commands_admin_CommandIllegalWorlds"></a>
Command to manage illegal worlds
An illegal world is any world to which a player cannot TP or /home into  
  
Permission: `ftc.admin`  
## Usages
```yaml
/illegalworlds
# Lists all 'illegal worlds'

/illegalworlds add <world>
# Adds a world to the illegal worlds list

/illegalworlds remove <world>
# Removes a world from the illegal worlds list
```

# /vanish <a name="net_forthecrown_commands_admin_CommandVanish"></a>
Makes you or another player vanish  
  
Permission: `ftc.vanish`  
Aliases: `v`  
## Usages
```yaml
/vanish
# Silently vanishes/unvanishes you

/vanish -joinLeaveMessage
# Vanishes/unvanishes you, and broadcasts a
# Join/leave message

/vanish <player>
# Silently vanishes/unvanishes a <player>

/vanish <player> -joinLeaveMessage
# Vanishes/unvanishes a <player>, and
# broadcasts a Join/leave message
```

# /joininfo <a name="net_forthecrown_commands_admin_CommandJoinInfo"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  

# /royalsword <a name="net_forthecrown_commands_admin_CommandRoyalSword"></a>
An FTC command (default description)  
  
Permission: `ftc.royalsword`  
## Usages
```yaml
/royalsword create <owner: player>
# Creates a sword with an <owner>

/royalsword update
# Forces your held sword to update
# the lore and sword data, this is
# normally done after killing any mob
# with the sword, or after using a sword's
# ability

/royalsword upgrade
# Upgrades your held sword by 1 level

/royalsword ability
# Shows the active ability of your held sword

/royalsword ability <ability> [<level: number(1..)>]
# Sets the active ability of your held sword
# If <level> is not set, defaults to 1

/royalsword ability cooldown <ticks>
# Adds a cooldown override to the ability of the sword
# you're holding

/royalsword ability cooldown remove_override
# Removes the cooldown override of the sword you're holding

/royalsword ability remaining_uses <uses: number(0..)>
# Sets the remaining uses of the ability of the
# sword you're holding

/royalsword ability remaining_uses infinite
# Sets the remaining uses to 'infinite' for the
# ability of the sword you're holding.
# This means the ability will never run out of uses

/royalsword data
# Displays the Sword data

/royalsword data view [<path: nbt path>]
# Displays Sword data, if [path] is set, shows only
# data at that path

/royalsword data insert <path: nbt path> <tag>
# Inserts a <tag> into Sword data at a <path>

/royalsword data merge <tag>
# Merges a <tag> into Sword data

/royalsword data set <tag>
# Completely overwrites the existing Sword data
# and sets it to <tag>
```

# /getpos <a name="net_forthecrown_commands_admin_CommandGetPos"></a>
Gets the accurate position of a player  
  
Permission: `ftc.commands.getpos`  

# /makeaward <a name="net_forthecrown_commands_admin_CommandMakeAward"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.makeaward`  

# /memory <a name="net_forthecrown_commands_admin_CommandMemory"></a>
Displays current memory usage information  
  
Permission: `ftc.commands.memory`  
Aliases: `mem`  
## Usages
```yaml
/memory
# Displays current memory usage information
```

# /speed <a name="net_forthecrown_commands_admin_CommandSpeed"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  

# /npc <a name="net_forthecrown_commands_admin_CommandNPC"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.npc`  

# /gm <a name="net_forthecrown_commands_admin_CommandGameMode"></a>
Sets your or another player's gamemode  
  
Permission: `ftc.commands.gamemode`  
Aliases: `gamemode`  
## Usages
```yaml
/gm <game mode>
# Sets your game mode to <game mode>

/gm <game mode> <player>
# Sets a <player>'s game mode to <game mode>
```

# /time <a name="net_forthecrown_commands_admin_CommandTime"></a>
Sets the time in your world  
  
Permission: `ftc.commands.time`  
## Usages
```yaml
/time set <day | noon | night | midnight>
# Sets the time in your world to a 
# corresponding constant

/time set <time: world time>
# Sets the world time

/time add <time: world time>
# Adds to <time> the world's time

/time get [<world>]
# Gets the current world time in [world].
# If [world] is not set, gets the time in
# the world you're in
```

# /gift <a name="net_forthecrown_commands_admin_CommandGift"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  

# /ftcsave <a name="net_forthecrown_commands_admin_SaveReloadCommands"></a>
Saves the FTC plugin, or a single module  
  
Permission: `ftc.admin`  
## Usages
```yaml
/ftcsave
# Saves the entire FTC plugin

/ftcsave <module>
# Saves the <module>
```

# /creative <a name="net_forthecrown_commands_admin_CommandSpecificGameMode"></a>
Sets your gamemode to creative  
  
Permission: `ftc.commands.gamemode.creative`  
Aliases: `gmc`  
## Usages
```yaml
/creative
# Sets your gamemode to creative

/creative <player>
# Sets a <player>'s gamemode to creative
```

# /broadcast <a name="net_forthecrown_commands_admin_CommandBroadcast"></a>
Broadcasts a message to the entire server.  
  
Permission: `ftc.broadcast`  
Aliases: `announce`, `bc`, `ac`  
## Usages
```yaml
/broadcast <message>
# Broadcasts a <message> to the entire server
```

# /world <a name="net_forthecrown_commands_admin_CommandWorld"></a>
Teleports you or another player into a world  
  
Permission: `ftc.commands.teleport`  
## Usages
```yaml
/world <world>
# Teleports you into a <world>

/world <world> <user>
# Teleports a <user> into a <world>
```

# /top <a name="net_forthecrown_commands_admin_CommandTop"></a>
Teleports you to the top block in your X and Z pos  
  
Permission: `ftc.admin`  

# /spectator <a name="net_forthecrown_commands_admin_CommandSpecificGameMode"></a>
Sets your gamemode to spectator  
  
Permission: `ftc.commands.gamemode.spectator`  
Aliases: `gmsp`  
## Usages
```yaml
/spectator
# Sets your gamemode to spectator

/spectator <player>
# Sets a <player>'s gamemode to spectator
```

# /getoffset <a name="net_forthecrown_commands_admin_CommandGetOffset"></a>
Gets the offset between 2 selected points  
  
Permission: `ftc.admin`  
## Usages
```yaml
/getoffset
# Gets the offset between 2 selected points
```

# /sign <a name="net_forthecrown_commands_admin_CommandSign"></a>
Allows you to edit a sign  
  
Permission: `ftc.commands.sign`  
Aliases: `editsign`  
## Usages
```yaml
/sign <pos: x,y,z> clear
# Clears the sign of all text

/sign <pos: x,y,z> copy
# Copies the sign's content

/sign <pos: x,y,z> paste
# Pastes your copied sign contents onto a sign

/sign <pos: x,y,z> <line: number(1..4)> <text>
# Sets a sign's <line> to <text>

/sign <pos: x,y,z> <line: number(1..4)> -clear
# Clears <line>

/sign <pos: x,y,z> type <type>
# Sets the sign's type

/sign <pos: x,y,z> glow <true | false>
# Makes a sign glow/not glow
```

# /teleport <a name="net_forthecrown_commands_admin_CommandTeleport"></a>
FTC's version of the vanilla /tp command  
  
Permission: `ftc.commands.teleport`  
Aliases: `tp`, `teleport`, `eteleport`, `etp`  

# /survival <a name="net_forthecrown_commands_admin_CommandSpecificGameMode"></a>
Sets your gamemode to survival  
  
Permission: `ftc.commands.gamemode`  
Aliases: `gms`  
## Usages
```yaml
/survival
# Sets your gamemode to survival

/survival <player>
# Sets a <player>'s gamemode to survival
```

# /adventure <a name="net_forthecrown_commands_admin_CommandSpecificGameMode"></a>
Sets your gamemode to adventure  
  
Permission: `ftc.commands.gamemode.adventure`  
Aliases: `gma`  
## Usages
```yaml
/adventure
# Sets your gamemode to adventure

/adventure <player>
# Sets a <player>'s gamemode to adventure
```

# /ftcreload <a name="net_forthecrown_commands_admin_SaveReloadCommands"></a>
Reloads the FTC plugin, or a single module  
  
Permission: `ftc.admin`  
## Usages
```yaml
/ftcreload
# Reloads the entire FTC plugin

/ftcreload <module>
# Reloads the <module>
```

# /invstore <a name="net_forthecrown_commands_admin_CommandInvStore"></a>
Lets you give players separate inventories  
  
Permission: `ftc.admin`  
## Usages
```yaml
/invstore save <player> <category: quoted string> [-doNotClear]
# Saves a <player>'s inventory in a <category>
# If the '-doNotClear' flag is not set, the player's
# inventory is cleared after it's stored away

/invstore return <player> <category: quoted string> [-doNotClear]
# Returns all items a <player> has stored in a <category>
# If the '-doNotClear' flag is not set, the player's inventory
# is cleared before any items are returned
# This command will also remove the items from storage

/invstore swap <player> <category: quoted string>
# Swaps a <player>'s current inventory with the one stored in
# <category>. If the player has no stored inventory in <category>
# then no items are returned.
# In either case, the player's current items are saved in
# the <category>

/invstore give <player> <category: quoted string> [-doNotClear]
# Works like the 'return' argument, except, it doesn't
# remove the items from storage
```

# /hologram <a name="net_forthecrown_commands_admin_CommandHologram"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  

# /playertime <a name="net_forthecrown_commands_admin_CommandPlayerTime"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `ptime`  

# /tp_exact <a name="net_forthecrown_commands_admin_CommandTeleportExact"></a>
Command for more precise teleportation  
  
Permission: `ftc.commands.teleport`  
## Usages
```yaml
/tp_exact world=<world> x=<cord> y=<cord> z=<cord> [yaw=<value>] [pitch=<value>]
# Teleports you to the location specified in the parameters
```

# /skull <a name="net_forthecrown_commands_admin_CommandSkull"></a>
Gets a player's skull  
  
Permission: `ftc.commands.skull`  
## Usages
```yaml
/skull <player>
# Gets a <player>'s skull
```

# /scripts <a name="net_forthecrown_commands_admin_CommandScripts"></a>
Command to use scripts  
  
Permission: `ftc.admin`  
Aliases: `script`  
## Usages
```yaml
/scripts eval <java script code>
# Runs the given JavaScript code

/scripts run <script file> [args=<args array>] [close_after=<true | false>] [method=<name>]
# Runs the given script file's global function
# If the <args> argument is present, the set string array
# is added into the script.
# If <close_after> is set to 'true' or not set at all, the
# script is closed after execution, else, it stays loaded
# <method> specifies the name of the method to run after
# the global scope has been executed

/scripts delete <script file>
# Deletes a <script file>
```

# /resourceworld <a name="net_forthecrown_commands_admin_CommandResourceWorld"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `rw`  

# /structfunction <a name="net_forthecrown_commands_admin_CommandStructFunction"></a>
Ignore this command  
  
Permission: `ftc.commands.structfunction`  
# Tpa <a name="net_forthecrown_commands_tpa"></a>
# /tpdenyall <a name="net_forthecrown_commands_tpa_CommandTpDenyAll"></a>
Denies all incoming tpa requests  
  
Permission: `ftc.commands.tpa`  
## Usages
```yaml
/tpdenyall
# Denies all incoming tpa requests
```

# /tpdeny <a name="net_forthecrown_commands_tpa_CommandTpDeny"></a>
Denies a tpa request  
  
Permission: `ftc.commands.tpa`  
Aliases: `tpadeny`  
## Usages
```yaml
/tpdeny
# Denies a tpa request
```

# /tpcancel <a name="net_forthecrown_commands_tpa_CommandTpCancel"></a>
Cancels a teleport  
  
Permission: `ftc.commands.tpa`  
## Usages
```yaml
/tpcancel
# Cancels a teleport
```

# /tpask <a name="net_forthecrown_commands_tpa_CommandTpask"></a>
Asks a to teleport to a player.  
  
Permission: `ftc.commands.tpa`  
Aliases: `tpa`, `tprequest`, `tpr`, `etpa`, `etpask`  
## Usages
```yaml
/tpask <player>
# Asks to teleport to a <player>
```

# /tpaskhere <a name="net_forthecrown_commands_tpa_CommandTpaskHere"></a>
Asks a player to teleport to them.  
  
Permission: `ftc.commands.tpahere`  
Aliases: `tpahere`, `eptahere`, `etpaskhere`  
## Usages
```yaml
/tpaskhere <player>
# Asks a <player> to teleport to you
```

# /tpacancel <a name="net_forthecrown_commands_tpa_CommandTpaCancel"></a>
Cancels a tpa request  
  
Permission: `ftc.commands.tpa`  
## Usages
```yaml
/tpacancel
# Cancels a tpa request
```

# /tpaccept <a name="net_forthecrown_commands_tpa_CommandTpaAccept"></a>
Accepts a tpa request  
  
Permission: `ftc.commands.tpa`  
## Usages
```yaml
/tpaccept
# Accepts a tpa request
```
# Punish <a name="net_forthecrown_commands_punish"></a>
# /ban <a name="net_forthecrown_commands_punish_PunishmentCommand"></a>
Punishes a user with a Ban  
  
Permission: `ftc.punish.ban`  
Aliases: `fban`, `banish`, `fbanish`  
## Usages
```yaml
/ban <user> [reason=<reason>] [length=<length: time>]
# Punishes a user with a Ban
# If [length] is not set, the punishment will
# not end automatically
```

# /mute <a name="net_forthecrown_commands_punish_PunishmentCommand"></a>
Punishes a user with a Mute  
  
Permission: `ftc.punish.mute`  
## Usages
```yaml
/mute <user> [reason=<reason>] [length=<length: time>]
# Punishes a user with a Mute
# If [length] is not set, the punishment will
# not end automatically
```

# /unban <a name="net_forthecrown_commands_punish_PardonCommand"></a>
Pardons a user, if they've been Banned  
  
Permission: `ftc.punish.ban`  
Aliases: `pardon`, `pardonban`  
## Usages
```yaml
/unban <user>
# Pardons a <user>
```

# /kick <a name="net_forthecrown_commands_punish_PunishmentCommand$CommandKick"></a>
Punishes a user with a Kick  
  
Permission: `ftc.punish.kick`  
Aliases: `fkick`, `kickplayer`  
## Usages
```yaml
/kick <user> [reason=<reason>] [length=<length: time>]
# Punishes a user with a Kick
# If [length] is not set, the punishment will
# not end automatically
```

# /ipban <a name="net_forthecrown_commands_punish_PunishmentCommand"></a>
Punishes a user with a IpBan  
  
Permission: `ftc.punish.banip`  
Aliases: `banip`, `fbanip`, `fipban`  
## Usages
```yaml
/ipban <user> [reason=<reason>] [length=<length: time>]
# Punishes a user with a IpBan
# If [length] is not set, the punishment will
# not end automatically
```

# /notes <a name="net_forthecrown_commands_punish_CommandNotes"></a>
Shows all admin notes of a player  
  
Permission: `ftc.punish.notes`  
## Usages
```yaml
/notes <user>
# Views a <user>'s staff notes

/notes <user> add <text>
# Adds a staff note to a <user>

/notes <user> remove <index>
# Removes a staff note from a <user>
```

# /smite <a name="net_forthecrown_commands_punish_CommandSmite"></a>
Smites a user lol. This command will deal damage  
  
Permission: `ftc.admin`  
## Usages
```yaml
/smite <user>
# Smites a <user>
```

# /jail <a name="net_forthecrown_commands_punish_CommandJail"></a>
Jails a user  
  
Permission: `ftc.punish.jail`  
## Usages
```yaml
/jail <user> <jail> [length=<length: time>] [reason=<reason>]
# Jails the <user> in the <jail>
# If the [length] is not set, the user will
# be jailed forever.
```

# /seperate <a name="net_forthecrown_commands_punish_CommandSeparate"></a>
Seperates/unseparates 2 players  
  
Permission: `ftc.punish.separate`  
## Usages
```yaml
/seperate <user 1> <user 2>
# Separates/unseparates 2 players
```

# /unbanip <a name="net_forthecrown_commands_punish_PardonCommand"></a>
Pardons a user, if they've been IpBanned  
  
Permission: `ftc.punish.banip`  
Aliases: `pardonip`, `ippardon`, `pardonipban`  
## Usages
```yaml
/unbanip <user>
# Pardons a <user>
```

# /punish <a name="net_forthecrown_commands_punish_CommandPunish"></a>
Opens the punishment menu for a specific user  
  
Permission: `ftc.commands.punish`  
Aliases: `p`  
## Usages
```yaml
/punish
# Opens the punishment menu for a specific user
```

# /jails <a name="net_forthecrown_commands_punish_CommandJails"></a>
Lists all jails  
  
Permission: `ftc.punish.jail`  
Aliases: `jaillist`, `listjails`  
## Usages
```yaml
/jails
# Lists all jails
```

# /unsoftmute <a name="net_forthecrown_commands_punish_PardonCommand"></a>
Pardons a user, if they've been SoftMuted  
  
Permission: `ftc.punish.softmute`  
Aliases: `pardonsoftmute`  
## Usages
```yaml
/unsoftmute <user>
# Pardons a <user>
```

# /unjail <a name="net_forthecrown_commands_punish_PardonCommand"></a>
Pardons a user, if they've been Jailed  
  
Permission: `ftc.punish.jail`  
Aliases: `pardonjail`  
## Usages
```yaml
/unjail <user>
# Pardons a <user>
```

# /unmute <a name="net_forthecrown_commands_punish_PardonCommand"></a>
Pardons a user, if they've been Muted  
  
Permission: `ftc.punish.mute`  
Aliases: `pardonmute`  
## Usages
```yaml
/unmute <user>
# Pardons a <user>
```

# /softmute <a name="net_forthecrown_commands_punish_PunishmentCommand"></a>
Punishes a user with a SoftMute  
  
Permission: `ftc.punish.softmute`  
## Usages
```yaml
/softmute <user> [reason=<reason>] [length=<length: time>]
# Punishes a user with a SoftMute
# If [length] is not set, the punishment will
# not end automatically
```
# Item <a name="net_forthecrown_commands_item"></a>
# /itemname <a name="net_forthecrown_commands_item_ItemNameNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `nameitem`, `renameitem`, `itemrename`  
## Usages
```yaml
/itemname <text>
# Sets the name of the item you're holding
# Note:
# If the <text> is a JSON component (eg: {"text":"Item Name"})
# The name won't automatically become non-italic
# and white, you'll be required to manually set them to
# that configuration

/itemname -clear
# Clears the name of the item you're holding
```

# /items <a name="net_forthecrown_commands_item_ItemModCommands$ItemStacksCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `itemstacks`, `itemstack`, `item`  
## Usages
```yaml
/items enchant <enchantment> [<level: number(1..)>]
# Applies the <enchantment> to your held item
# with [level]. If [level] is not given, then
# a level of 1 is used.
# If the item is a book, enchanting it turns it
# into an enchanted book

/items enchant clear
# Clears all your held item's enchantments

/items lore clear
# Clears your held item's lore

/items lore add <text>
# Adds <text> to your held item's lore
# Note:
# If the <text> is a JSON component (eg: {"text":"Item Name"})
# The name won't automatically become non-italic
# and white, you'll be required to manually set them to
# that configuration

/items lore remove <index>
# Removes the lore on the given line

/items lore remove at <index>
# Removes the lore on the given line

/items lore remove between <start index> <end index>
# Removes all lore between the 2 lines

/items name <text>
# Sets the name of the item you're holding
# Note:
# If the <text> is a JSON component (eg: {"text":"Item Name"})
# The name won't automatically become non-italic
# and white, you'll be required to manually set them to
# that configuration

/items name -clear
# Clears the name of the item you're holding

/items data
# Displays the Item data

/items data view [<path: nbt path>]
# Displays Item data, if [path] is set, shows only
# data at that path
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/items data insert <path: nbt path> <tag>
# Inserts a <tag> into Item data at a <path>
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/items data merge <tag>
# Merges a <tag> into Item data
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/items data set <tag>
# Completely overwrites the existing Item data
# and sets it to <tag>
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/items attributes clear
# Clears the item's Attribute Modifiers

/items attributes remove <attribute>
# Removes all modifiers which modify the
# <attribute> value

/items attributes remove attr <attribute>
# Same as above

/items attributes remove slot <equipment slot>
# Removes all modifiers which apply to the
# <equipment slot>
```

# /enchant <a name="net_forthecrown_commands_item_EnchantmentNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/enchant <enchantment> [<level: number(1..)>]
# Applies the <enchantment> to your held item
# with [level]. If [level] is not given, then
# a level of 1 is used.
# If the item is a book, enchanting it turns it
# into an enchanted book

/enchant clear
# Clears all your held item's enchantments
```

# /lore <a name="net_forthecrown_commands_item_ItemLoreNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `itemlore`, `lores`, `itemlores`  
## Usages
```yaml
/lore clear
# Clears your held item's lore

/lore add <text>
# Adds <text> to your held item's lore
# Note:
# If the <text> is a JSON component (eg: {"text":"Item Name"})
# The name won't automatically become non-italic
# and white, you'll be required to manually set them to
# that configuration

/lore remove <index>
# Removes the lore on the given line

/lore remove at <index>
# Removes the lore on the given line

/lore remove between <start index> <end index>
# Removes all lore between the 2 lines
```

# /item_data <a name="net_forthecrown_commands_item_ItemDataNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `item_tags`, `itemnbt`, `itemdata`, `itemtags`  
## Usages
```yaml
/item_data
# Displays the Item data

/item_data view [<path: nbt path>]
# Displays Item data, if [path] is set, shows only
# data at that path
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/item_data insert <path: nbt path> <tag>
# Inserts a <tag> into Item data at a <path>
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/item_data merge <tag>
# Merges a <tag> into Item data
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.

/item_data set <tag>
# Completely overwrites the existing Item data
# and sets it to <tag>
# Note: the <tag> and <path> roots are the item's raw NBT
# Not the 'tag' element.
```

# /item_attribute_modifiers <a name="net_forthecrown_commands_item_ItemAttributeNode"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/item_attribute_modifiers clear
# Clears the item's Attribute Modifiers

/item_attribute_modifiers remove <attribute>
# Removes all modifiers which modify the
# <attribute> value

/item_attribute_modifiers remove attr <attribute>
# Same as above

/item_attribute_modifiers remove slot <equipment slot>
# Removes all modifiers which apply to the
# <equipment slot>
```
# Markets <a name="net_forthecrown_commands_markets"></a>
# /unmerge <a name="net_forthecrown_commands_markets_CommandUnmerge"></a>
Unmerges the shop you own with the shop it's merged with  
  
Permission: `ftc.markets`  
Aliases: `marketunmerge`, `shopunmerge`, `unmergeshop`, `unmergemarket`  
## Usages
```yaml
/unmerge
# Unmerges the shop you own with the shop it's merged with
```

# /mergeshop <a name="net_forthecrown_commands_markets_CommandMergeShop"></a>
Request to merge your shop with someone else's  
  
Permission: `ftc.markets`  
Aliases: `mergemarket`, `shopmerge`, `marketmerge`  
## Usages
```yaml
/mergeshop <user>
# Requests to merge your shop with a <user>'s shop

/mergeshop <user> confirm
# Confirms a merge request that came from a <user>

/mergeshop <user> deny
# Denies a merge request that came from a <user>

/mergeshop <user> cancel
# Cancels a merge request sent to a <user>
```

# /marketappeal <a name="net_forthecrown_commands_markets_CommandMarketAppeal"></a>
Appeals an automated market eviction  
  
Permission: `ftc.markets`  
## Usages
```yaml
/marketappeal
# Appeals an automated market eviction
```

# /unclaimshop <a name="net_forthecrown_commands_markets_CommandUnclaimShop"></a>
Makes you unclaim your shop in Hazelguard  
  
Permission: `ftc.markets`  
Aliases: `unclaimmarket`  
## Usages
```yaml
/unclaimshop
# Makes you unclaim your shop in Hazelguard
```

# /marketevict <a name="net_forthecrown_commands_markets_CommandMarketWarning"></a>
Issues/revokes a shop eviction  
  
Permission: `ftc.markets.warning`  
Aliases: `shopevict`, `evictshop`, `evictmarket`  
## Usages
```yaml
/marketevict <user | shop> <value> <time> <reason>
# Starts a market eviction with <reason>.
# The owner will be evicted after <time> has passed

/marketevict <user | shop> <value> undo
# Cancels a shop eviction
```

# /shoptrust <a name="net_forthecrown_commands_markets_CommandShopTrust"></a>
Trusts/untrusts a player in your shop  
  
Permission: `ftc.markets`  
Aliases: `shopuntrust`, `markettrust`, `marketuntrust`  
## Usages
```yaml
/shoptrust <user>
# Trusts/untrusts a <user>
```

# /marketediting <a name="net_forthecrown_commands_markets_CommandMarketEditing"></a>
Allows/disallows shop members to edit sign shops in your shop  
  
Permission: `ftc.markets`  
Aliases: `toggleshopediting`, `togglemarketediting`  
## Usages
```yaml
/marketediting
# Allows/disallows shop members to edit sign shops in your shop
```

# /transfershop <a name="net_forthecrown_commands_markets_CommandTransferShop"></a>
Transfers a player's shop in Hazelguard to another player  
  
Permission: `ftc.markets`  
Aliases: `transfermarket`, `shoptransfer`, `markettransfer`  
## Usages
```yaml
/transfershop <user>
# Transfers the shop you own to a <user>
```

# /market <a name="net_forthecrown_commands_markets_CommandMarket"></a>
General purpose commands to manage markets  
  
Permission: `ftc.admin`  
Aliases: `markets`, `shops`  
## Usages
```yaml
/market refresh_all
# Refreshes all existing shops
# This will just ensure every shop's entrance
# exists and is displaying the correct info

/market create <region name>
# Creates a new shop, linked to <region name>.
# Every shop has to be linked to a world guard
# region for membership and protection

/market list
# Lists all existing markets

/market <shop name>
# Lists info about the <shop>

/market <shop name> claim <user>
# Claims the <shop> for the <user>.
# Only works if the shop is not already claimed

/market <shop name> connections <other shop> <add | remove>
# Adds/removes a 'connection' with another
# shop. Connections allow shops to be merged

/market <shop name> delete
# Deletes the shop

/market <shop name> entrances add
# Adds a shop entrance, with the notice set
# as your position, the sign position as the
# block above you and the direction being the
# direction you're facing

/market <shop name> entrances add <notice: x,y,z> <sign: x,y,z> [<direction>]
# Adds a shop entrance with the given parameters
# If [direction] is not set, uses your direction

/market <shop name> entrances remove <index>
# Removes the entrance with the given index

/market <shop name> entrances merge <other shop>
# Merges <shop name> with <other shop>

/market <shop name> unmerge
# Unmerges the shop

/market <shop name> price <price: number(-1..)>
# Sets the shop's price, 0 means free
# If the price is -1, then the shop will use
# a default price set in the markets config

/market <shop name> wg_region
# Displays info about the <shop>'s world guard region

/market <shop name> unclaim
# Unclaims the shop, just removes the owner

/market <shop name> unclaim_complete
# Unclaims the shop, removes the owner and then
# resets the shop

/market <shop name> reset
# Resets the shop
```
# Uncategorized <a name="net_forthecrown_commands"></a>
# /eavesdrop_muted <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles spying on people's muted messages  
  
Permission: `ftc.admin`  
Aliases: `seemuted`, `see_muted`  
## Usages
```yaml
/eavesdrop_muted
# Toggles spying on people's muted messages

/eavesdrop_muted <player>
# Toggles eavesDrop_muted for a <player>
```

# /playtime <a name="net_forthecrown_commands_UserMapCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.playtime`  
## Usages
```yaml
/playtime
# Shows you your Playtime-Hours

/playtime <player>
# Shows you <player>'s Playtime-Hours

/playtime <player> add <amount: number>
# Adds <amount> of Playtime-Hours to <player>

/playtime <player> set <amount: number>
# Sets the Playtime-Hours of <player> to <amount>

/playtime <player> remove <amount: number>
# Removes <amount> from the Playtime-Hours of <player>

/playtime <player> delete
# Deletes the <player>'s Playtime-Hours data
```

# /rank <a name="net_forthecrown_commands_CommandRank"></a>
Allows you to set your rank  
  
Permission: `ftc.commands.rank`  
Aliases: `ranks`  
## Usages
```yaml
/rank
# Opens the rank menu
```

# /near <a name="net_forthecrown_commands_CommandNear"></a>
Shows nearby players  
  
Permission: `ftc.commands.near`  
Aliases: `nearby`  
## Usages
```yaml
/near <radius: number(1..100,000)>
# Shows all players with a <radius>

/near <user> [<radius: number(1..100,000)>]
# Shows all players near to a <user>
# and within an optional [range]
```

# /gemtop <a name="net_forthecrown_commands_UserMapTopCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.gemtop`  
Aliases: `topgems`  
## Usages
```yaml
/gemtop
# Shows you the Gem Top

/gemtop <page> [<page size: number(5..20)>]
# Shows you the Gem Top on <page>
# If [page size] is not set, then it defaults to 10
```

# /profile <a name="net_forthecrown_commands_CommandProfile"></a>
Displays a user's information  
  
Permission: `ftc.commands.profile`  
Aliases: `user`, `playerprofile`, `gameprofile`  
## Usages
```yaml
/profile
# Shows your profile

/profile <player>
# Shows you a <player>'s profile
```

# /cartography <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens a cartography table  
  
Permission: `ftc.commands.cartography`  
## Usages
```yaml
/cartography
# Opens a cartography table
```

# /dynmaptoggle <a name="net_forthecrown_commands_ToggleCommand$1"></a>
Toggles others being able to see you on dynmap  
  
Permission: `ftc.default`  
## Usages
```yaml
/dynmaptoggle
# Toggles others being able to see you on dynmap

/dynmaptoggle <player>
# Toggles dynmapHide for a <player>
```

# /playerridingtoggle <a name="net_forthecrown_commands_ToggleCommand$2"></a>
Toggles being able to ride other players  
  
Permission: `ftc.default`  
Aliases: `ridingtoggle`, `playerriding`  
## Usages
```yaml
/playerridingtoggle
# Toggles being able to ride other players

/playerridingtoggle <player>
# Toggles playerRiding for a <player>
```

# /topvoters <a name="net_forthecrown_commands_UserMapTopCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.topvoters`  
Aliases: `votetop`  
## Usages
```yaml
/topvoters
# Shows you the Top voters

/topvoters <page> [<page size: number(5..20)>]
# Shows you the Top voters on <page>
# If [page size] is not set, then it defaults to 10
```

# /nickname <a name="net_forthecrown_commands_CommandNickname"></a>
Sets your nickname  
  
Permission: `ftc.commands.nickname`  
Aliases: `nick`  
## Usages
```yaml
/nickname
# Clears your nickname

/nickname -clear
# Clears your nickname

/nickname <nick>
# Sets your nickname
```

# /ftc_me <a name="net_forthecrown_commands_CommandMe"></a>
I have no idea what the point of this command is -Julie  
  
Permission: `ftc.default`  
Aliases: `me`  
## Usages
```yaml
/ftc_me <action: string>
# Broadcasts the <action> in chat
# Lets you trick people into thinking you died
# by doing '/me was blown up by Creeper'
```

# /enderchest <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens your Ender Chest  
  
Permission: `ftc.commands.enderchest`  
Aliases: `ec`, `echest`  
## Usages
```yaml
/enderchest
# Opens your Ender Chest
```

# /fly <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles flying  
  
Permission: `ftc.admin`  
## Usages
```yaml
/fly
# Toggles flying

/fly <player>
# Toggles flying for a <player>
```

# /votes <a name="net_forthecrown_commands_UserMapCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.votes`  
## Usages
```yaml
/votes
# Shows you your Votes

/votes <player>
# Shows you <player>'s Votes

/votes <player> add <amount: number>
# Adds <amount> of Votes to <player>

/votes <player> set <amount: number>
# Sets the Votes of <player> to <amount>

/votes <player> remove <amount: number>
# Removes <amount> from the Votes of <player>

/votes <player> delete
# Deletes the <player>'s Votes data
```

# /marriagechattoggle <a name="net_forthecrown_commands_ToggleCommand$3"></a>
Toggles all your messages going to marriage chat  
  
Permission: `ftc.marry`  
Aliases: `mchattoggle`, `mct`, `mctoggle`  
## Usages
```yaml
/marriagechattoggle
# Toggles all your messages going to marriage chat

/marriagechattoggle <player>
# Toggles marriageChatToggle for a <player>
```

# /deathtop <a name="net_forthecrown_commands_CommandLeaderboard"></a>
Shows you an objective's leaderboard on the side of your screen  
  
Permission: `ftc.default`  

# /loom <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens the loom inventory  
  
Permission: `ftc.commands.loom`  
## Usages
```yaml
/loom
# Opens the loom inventory
```

# /kittycannon <a name="net_forthecrown_commands_CommandDumbThing"></a>
Shoots a kitten at people  
  
Permission: `ftc.commands.kittycannon`  
## Usages
```yaml
/kittycannon
# Shoots a kitten at people
```

# /leave <a name="net_forthecrown_commands_CommandLeave"></a>
I'm out :D  
  
Permission: `ftc.default`  
Aliases: `exit`  

# /hat <a name="net_forthecrown_commands_CommandHat"></a>
Places the item in your hand on your head  
  
Permission: `ftc.commands.hat`  
## Usages
```yaml
/hat
# Places the item in your hand on your head
```

# /workbench <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens a workbench  
  
Permission: `ftc.commands.workbench`  
Aliases: `wb`, `craftingtable`  
## Usages
```yaml
/workbench
# Opens a workbench
```

# /reply <a name="net_forthecrown_commands_CommandReply"></a>
Send a message to the last person to send you a message  
  
Permission: `ftc.commands.message`  
Aliases: `er`, `ereply`, `respond`, `r`  
## Usages
```yaml
/reply <message>
# Sends a <message> to the last person that
# messaged you / you messaged.
```

# /guildtop <a name="net_forthecrown_commands_UserMapTopCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.guildtop`  
Aliases: `topguilds`, `gtop`  
## Usages
```yaml
/guildtop
# Shows you the Top by Guild Exp

/guildtop <page> [<page size: number(5..20)>]
# Shows you the Top by Guild Exp on <page>
# If [page size] is not set, then it defaults to 10
```

# /grindstone <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens the grindstone menu  
  
Permission: `ftc.commands.grindstone`  
## Usages
```yaml
/grindstone
# Opens the grindstone menu
```

# /paytoggle <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles being able to pay and be payed  
  
Permission: `ftc.commands.pay.toggle`  
## Usages
```yaml
/paytoggle
# Toggles being able to pay and be payed

/paytoggle <player>
# Toggles paying for a <player>
```

# /marrytoggle <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles being able to marry and have people send you proposals  
  
Permission: `ftc.marry`  
Aliases: `togglemarry`  
## Usages
```yaml
/marrytoggle
# Toggles being able to marry and have people send you proposals

/marrytoggle <player>
# Toggles acceptingProposals for a <player>
```

# /profiletoggle <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles your profile being private or public  
  
Permission: `ftc.commands.profile`  
Aliases: `profileprivate`, `profilepublic`  
## Usages
```yaml
/profiletoggle
# Toggles your profile being private or public

/profiletoggle <player>
# Toggles profilePrivate for a <player>
```

# /tell <a name="net_forthecrown_commands_CommandTell"></a>
Sends a message to a player  
  
Permission: `ftc.commands.message`  
Aliases: `emsg`, `tell`, `whisper`, `w`, `msg`, `etell`, `ewhisper`, `pm`, `dm`, `t`, `message`  
## Usages
```yaml
/tell <player> <message>
# Sends a <message> to <player>
# Donators can use color codes and emotes
```

# /toggleinvites <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles being able to invite and be invited to regions  
  
Permission: `ftc.waypoints`  
Aliases: `allowinvites`, `denyinvites`  
## Usages
```yaml
/toggleinvites
# Toggles being able to invite and be invited to regions

/toggleinvites <player>
# Toggles regionInvites for a <player>
```

# /back <a name="net_forthecrown_commands_CommandBack"></a>
Teleports you to your previous location  
  
Permission: `ftc.commands.back`  
Aliases: `return`  
## Usages
```yaml
/back
# Teleports you to your previous location
```

# /rankchat <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing ranks in chat  
  
Permission: `ftc.default`  
Aliases: `chatranks`  
## Usages
```yaml
/rankchat
# Toggles seeing ranks in chat

/rankchat <player>
# Toggles rankedNameTags for a <player>
```

# /smithingtable <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens the smithing table  
  
Permission: `ftc.commands.smithingtable`  
Aliases: `smithing`  
## Usages
```yaml
/smithingtable
# Opens the smithing table
```

# /eavesdrop_dm <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles spying on people's DMs  
  
Permission: `ftc.admin`  
Aliases: `seedms`, `see_dms`  
## Usages
```yaml
/eavesdrop_dm
# Toggles spying on people's DMs

/eavesdrop_dm <player>
# Toggles eavesDrop_dm for a <player>
```

# /ignore <a name="net_forthecrown_commands_CommandIgnore"></a>
Makes you ignore/unignore another player  
  
Permission: `ftc.commands.ignore`  
Aliases: `ignoreplayer`, `unignore`, `unignoreplayer`, `block`, `unblock`  
## Usages
```yaml
/ignore <user>
# Ignores/unignores a <user>
```

# /eavesdrop_mchat <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing what people say in marriage dms  
  
Permission: `ftc.admin`  
Aliases: `seemchat`, `seemarriage`, `see_mchat`, `see_marriage`  
## Usages
```yaml
/eavesdrop_mchat
# Toggles seeing what people say in marriage dms

/eavesdrop_mchat <player>
# Toggles eavesDrop_mChat for a <player>
```

# /afk <a name="net_forthecrown_commands_CommandAfk"></a>
Marks or un-marks you as AFK  
  
Permission: `ftc.default`  
Aliases: `away`  
## Usages
```yaml
/afk
# Sets you afk/unafk

/afk <message>
# AFKs you with an AFK message
```

# /baltop <a name="net_forthecrown_commands_UserMapTopCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.baltop`  
Aliases: `balancetop`, `banktop`, `topbals`, `topbalances`  
## Usages
```yaml
/baltop
# Shows you the Top balances

/baltop <page> [<page size: number(5..20)>]
# Shows you the Top balances on <page>
# If [page size] is not set, then it defaults to 10
```

# /balance <a name="net_forthecrown_commands_UserMapCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.balance`  
Aliases: `bal`, `bank`, `cash`, `money`, `ebal`  
## Usages
```yaml
/balance
# Shows you your Rhines

/balance <player>
# Shows you <player>'s Rhines

/balance <player> add <amount: number>
# Adds <amount> of Rhines to <player>

/balance <player> set <amount: number>
# Sets the Rhines of <player> to <amount>

/balance <player> remove <amount: number>
# Removes <amount> from the Rhines of <player>

/balance <player> delete
# Deletes the <player>'s Rhines data
```

# /beezooka <a name="net_forthecrown_commands_CommandDumbThing"></a>
Shoots a bee :D  
  
Permission: `ftc.commands.beezooka`  
## Usages
```yaml
/beezooka
# Shoots a bee :D
```

# /suicide <a name="net_forthecrown_commands_CommandSuicide"></a>
Commits suicide D:  
  
Permission: `ftc.commands.suicide`  
## Usages
```yaml
/suicide
# Commits suicide D:
```

# /setspawn <a name="net_forthecrown_commands_CommandSetSpawn"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
## Usages
```yaml
/setspawn world
# Sets the world's spawn to where you are

/setspawn world <pos: x,y,z>
# Sets the world's spawn to <pos>

/setspawn server
# Sets the server's spawn to where you are

/setspawn server <pos: x,y,z>
# Sets the server's spawn to <pos>
```

# /gems <a name="net_forthecrown_commands_UserMapCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.gems`  
## Usages
```yaml
/gems
# Shows you your Gems

/gems <player>
# Shows you <player>'s Gems

/gems <player> add <amount: number>
# Adds <amount> of Gems to <player>

/gems <player> set <amount: number>
# Sets the Gems of <player> to <amount>

/gems <player> remove <amount: number>
# Removes <amount> from the Gems of <player>

/gems <player> delete
# Deletes the <player>'s Gems data
```

# /staffchattoggle <a name="net_forthecrown_commands_CommandSelfOrUser"></a>
Toggles all chat messages going to staff chat  
  
Permission: `ftc.staffchat`  
Aliases: `sct`, `sctoggle`  
## Usages
```yaml
/staffchattoggle
# Toggles all chat messages going to staff chat for yourself

/staffchattoggle <player>
# Toggles all chat messages going to staff chat for a <player>
```

# /eavesdrop_gchat <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing guild chats  
  
Permission: `ftc.admin`  
## Usages
```yaml
/eavesdrop_gchat
# Toggles seeing guild chats

/eavesdrop_gchat <player>
# Toggles eavesDrop_guildChat for a <player>
```

# /itembreakwarning <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing item breaking warnings  
  
Permission: `ftc.default`  
Aliases: `itemdurability`, `durabilitywarnings`  
## Usages
```yaml
/itembreakwarning
# Toggles seeing item breaking warnings

/itembreakwarning <player>
# Toggles durabilityAlerts for a <player>
```

# /disposal <a name="net_forthecrown_commands_CommandSelfOrUser"></a>
Opens a menu to dispose of items for yourself or another player  
  
Permission: `ftc.commands.disposal`  
Aliases: `bin`  
## Usages
```yaml
/disposal
# Opens a menu to dispose of items for yourself

/disposal <player>
# Opens a menu to dispose of items for a <player>
```

# /toggleemotes <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles being able to emote to people and for people to emote at you  
  
Permission: `ftc.emotes`  
Aliases: `emotetoggle`  
## Usages
```yaml
/toggleemotes
# Toggles being able to emote to people and for people to emote at you

/toggleemotes <player>
# Toggles emotes for a <player>
```

# /eavesdrop_signs <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing what people write on signs  
  
Permission: `ftc.admin`  
Aliases: `seesigns`, `see_signs`  
## Usages
```yaml
/eavesdrop_signs
# Toggles seeing what people write on signs

/eavesdrop_signs <player>
# Toggles eavesDrop_signs for a <player>
```

# /ignoreac <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing automated server announcements  
  
Permission: `ftc.commands.ignoreac`  
Aliases: `ignorebroadcasts`, `ignorebc`, `ignoreannouncements`  
## Usages
```yaml
/ignoreac
# Toggles seeing automated server announcements

/ignoreac <player>
# Toggles ignoringBroadcasts for a <player>
```

# /mail <a name="net_forthecrown_commands_CommandMail"></a>
Lets you send, read and claim items from mail  
  
Permission: `ftc.mail`  
## Usages
```yaml
/mail [<page>] [<page size: number(5..20)>]
# Shows you your mail, page and page
# size are optional arguments

/mail send <user> <message>
# Sends a <user> a <message>

/mail send_item <user> <message>
# Sends a <user> a <message> and then
# opens a menu to send an item with the mail

/mail clear
# Clears all your mail
# messages that have unclaimed items
# will not cleared

/mail claim <index: number>
# Claims the mail at the given index
# This will mostly not be needed, as
# the [claim] button will do this for you

/mail read_other <user> [<page>] [<page size: number(5..20)>]
# Reads a user's mail

/mail clear <user>
# Clears ALL of the user's mail, even unclaimed mail

/mail send -all <message>
# Sends a <message> to ALL users, even offline

/mail send_item -all <message>
# Sends a <message> with an item to
# ALL users, even offline

/mail send_admin [users | -all] message=<message> [item=<item>] [rhines=<amount>] [gems=<gems>] [tag=<tag>] [script=<claim script>]
# Sends a message to either all users or a specific user
# with the given parameters
```

# /stonecutter <a name="net_forthecrown_commands_ToolBlockCommands"></a>
Opens the stone cutter menu  
  
Permission: `ftc.commands.stonecutter`  
## Usages
```yaml
/stonecutter
# Opens the stone cutter menu
```

# /settings <a name="net_forthecrown_commands_CommandSettings"></a>
Opens the settings book  
  
Permission: `ftc.commands.settings`  
Aliases: `options`  
## Usages
```yaml
/settings
# Opens the settings book
```

# /playtimetop <a name="net_forthecrown_commands_UserMapTopCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.playtimetop`  
Aliases: `nolifetop`, `topplayers`  
## Usages
```yaml
/playtimetop
# Shows you the Top by playtime

/playtimetop <page> [<page size: number(5..20)>]
# Shows you the Top by playtime on <page>
# If [page size] is not set, then it defaults to 10
```

# /feed <a name="net_forthecrown_commands_CommandSelfOrUser"></a>
Feeds yourself or a player  
  
Permission: `ftc.commands.feed`  
## Usages
```yaml
/feed
# Feeds yourself

/feed <player>
# Feeds a <player>
```

# /repair <a name="net_forthecrown_commands_CommandSelfOrUser"></a>
Repairs the item you're holding  
  
Permission: `ftc.commands.repair`  
## Usages
```yaml
/repair
# Repairs an item held by yourself

/repair <player>
# Repairs an item held by a <player>
```

# /guildrankchat <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles seeing ranks in guild chat  
  
Permission: `ftc.guild`  
Aliases: `gcranks`, `gchatranks`  
## Usages
```yaml
/guildrankchat
# Toggles seeing ranks in guild chat

/guildrankchat <player>
# Toggles guildRankedNameTags for a <player>
```

# /challenges <a name="net_forthecrown_commands_CommandChallenges"></a>
Opens the challenge book  
  
Permission: `ftc.challenges`  
## Usages
```yaml
/challenges
# Opens the challenge book

/challenges list
# Lists all loaded challenges

/challenges list_active
# Lists all active challenges

/challenges give_points <challenge> <player> [<points: number(1..)>]
# Gives [points] for a <challenge> to a <player>
# If [points] is not set, defaults to 1

/challenges trigger <challenge> <player>
# Triggers a <challenge> for a <player>
# What 'triggering' means, varies based on implementation

/challenges complete_all <category> <user>
# Completes all active challenges in a <category> for a
# <user>

/challenges reset [<category>]
# Resets all challenges in a [category]. If a [category] is
# not set, it resets all categories

/challenges items <challenge> set_active [<item>]
# Sets an [item] to be a <challenge>'s active item
# If [item] is not set, then your held item is used

/challenges items <challenge> reroll
# Forces a <challenge> to re-roll it's chosen item

/challenges items <challenge> chests
# Lists all chests a <challenge> is getting items from
# Note:
# Chests are the 'item sources' from which item challenges
# pick their items at random. These chests have to exist in
# in the actual world

/challenges items <challenge> chests add [<block: x,y,z>]
# Adds a chest item source to a <challenge>
# If <block> is not set, the block you are looking at
# is used instead

/challenges items <challenge> chests remove <index>
# Removes a chest item source from a <challenge> at <index>
# To find the <index> do /challenges items <challenge> chests

/challenges items <challenge> chests clear
# Clears all chest item sources from a <challenge>
```

# /cosmetics <a name="net_forthecrown_commands_CommandCosmetics"></a>
Opens the cosmetics menu  
  
Permission: `ftc.default`  
## Usages
```yaml
/cosmetics
# Opens the cosmetics menu
```

# /flist <a name="net_forthecrown_commands_CommandList"></a>
Lists all players on the server  
  
Permission: `ftc.commands.list`  
Aliases: `list`, `elist`, `playerlist`  

# /heal <a name="net_forthecrown_commands_CommandSelfOrUser"></a>
Heals yourself or another player  
  
Permission: `ftc.commands.heal`  
## Usages
```yaml
/heal
# Heals yourself

/heal <player>
# Heals a <player>
```

# /godmode <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles god mode  
  
Permission: `ftc.admin`  
Aliases: `god`, `togglegod`, `togglegodmode`  
## Usages
```yaml
/godmode
# Toggles god mode

/godmode <player>
# Toggles godMode for a <player>
```

# /hulksmash <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles whether you quickly teleport to poles or hulk smash onto them  
  
Permission: `ftc.waypoints`  
Aliases: `togglehulk`, `togglehulksmash`  
## Usages
```yaml
/hulksmash
# Toggles whether you quickly teleport to poles or hulk smash onto them

/hulksmash <player>
# Toggles hulkSmashing for a <player>
```

# /say <a name="net_forthecrown_commands_CommandSay"></a>
Says a message in chat  
  
Permission: `ftc.default`  

# /toggleguildchat <a name="net_forthecrown_commands_ToggleCommand$4"></a>
Toggles all chat messages being sent to /gc  
  
Permission: `ftc.guild`  
Aliases: `gct`, `gctoggle`  
## Usages
```yaml
/toggleguildchat
# Toggles all chat messages being sent to /gc

/toggleguildchat <player>
# Toggles guildChatToggled for a <player>
```

# /ignorelist <a name="net_forthecrown_commands_CommandIgnoreList"></a>
Displays all the ignored players  
  
Permission: `ftc.commands.ignore`  
Aliases: `blocked`, `blockedplayers`, `blockedlist`, `ignoring`, `ignored`, `ignores`, `ignoredlist`, `ignoredplayers`, `listignores`, `listignored`  
## Usages
```yaml
/ignorelist
# Shows your ignored players

/ignorelist <player>
# Shows a <player>'s ignored players
```

# /tpatoggle <a name="net_forthecrown_commands_ToggleCommand"></a>
Toggles being able to tpa to people  
  
Permission: `ftc.commands.tpa`  
Aliases: `toggletpa`  
## Usages
```yaml
/tpatoggle
# Toggles being able to tpa to people

/tpatoggle <player>
# Toggles tpa for a <player>
```

# /crowntop <a name="net_forthecrown_commands_CommandLeaderboard$1"></a>
Shows you an objective's leaderboard on the side of your screen  
  
Permission: `ftc.default`  

# /wild <a name="net_forthecrown_commands_CommandWild"></a>
Puts you in the wild, only available in the Resource World  
  
Permission: `ftc.default`  
## Usages
```yaml
/wild
# Teleports you into the wilderness.
# This command only works at spawn or
# in the Resource World

/wild <entities> [<world>]
# Teleports a <player> into the wilderness
# in a [world]. If [world] is not set, then
# the <entities> is teleported in their own world
```
# Marriage <a name="net_forthecrown_commands_marriage"></a>
# /marry <a name="net_forthecrown_commands_marriage_CommandMarry"></a>
Marry a person  
  
Permission: `ftc.marry`  
## Usages
```yaml
/marry <player>
# Propose to a <player>
```

# /divorce <a name="net_forthecrown_commands_marriage_CommandDivorce"></a>
Divorces your spouse  
  
Permission: `ftc.marry`  
## Usages
```yaml
/divorce
# Divorces your spouse
```

# /marryaccept <a name="net_forthecrown_commands_marriage_CommandMarriageAccept"></a>
Accept a marriage proposal  
  
Permission: `ftc.marry`  
Aliases: `maccept`  
## Usages
```yaml
/marryaccept <user>
# Accepts a marriage proposal from a <user>
```

# /marrydeny <a name="net_forthecrown_commands_marriage_CommandMarriageDeny"></a>
Deny a person's marriage request  
  
Permission: `ftc.marry`  
Aliases: `mdeny`  
## Usages
```yaml
/marrydeny
# Deny a person's marriage request
```

# /marriagechat <a name="net_forthecrown_commands_marriage_CommandMarriageChat"></a>
Chat with your spouse privately  
  
Permission: `ftc.marry`  
Aliases: `marryc`, `marriagec`, `mc`, `mchat`  
## Usages
```yaml
/marriagechat <message>
# Chats with your spouse
```
# Usables <a name="net_forthecrown_commands_usables"></a>
# /warp <a name="net_forthecrown_commands_usables_UseCmdCommand$WarpCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.warp`  
## Usages
```yaml
/warp
# Lists all warps

/warp create <name>
# Creates a new warp

/warp <warp>
# Uses a <warp>

/warp <warp> <user>
# Makes a <user> use a <warp>

/warp <warp> remove
# Removes a <warp>

/warp <warp> edit destination
# Sets a <warp>'s destination to where you're standing

/warp <warp> edit destination [world=<world>] [pos=<x,y,z>] [yaw=<number>] [pitch=<pitch>]
# Sets the destination to the given options

/warp <warp> edit tests silent
# Shows if the Usage checks of warp will show fail messages

/warp <warp> edit tests silent <true | false>
# Sets if warp will show fail messages or not

/warp <warp> edit tests
# Lists all tests a warp has

/warp <warp> edit tests clear
# Clears all tests in a warp

/warp <warp> edit tests add <test type> [<test value>]
# Adds a <test type> to a warp
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/warp <warp> edit tests add -first <test type> [<test value>]
# Inserts a <test type> to a warp's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/warp <warp> edit tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a warp at an <index>

/warp <warp> edit tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```

# /kit <a name="net_forthecrown_commands_usables_UseCmdCommand$KitCommand"></a>
An FTC command (default description)  
  
Permission: `ftc.commands.kit`  
## Usages
```yaml
/kit
# Lists all kits

/kit create <name>
# Creates a new kit

/kit <kit>
# Uses a <kit>

/kit <kit> <user>
# Makes a <user> use a <kit>

/kit <kit> remove
# Removes a <kit>

/kit <kit> edit items
# Sets the items of a <kit> to the items in your inventory

/kit <kit> edit items list
# Lists all the items in a <kit>

/kit <kit> edit items add
# Adds the item you're holding to a <kit>

/kit <kit> edit items add <item> <amount: number(1..64)>
# Adds an <item> to a <kit>

/kit <kit> edit items remove <index: number(1..)>
# Removes an item at <index> from a <kit>

/kit <kit> edit tests silent
# Shows if the Usage checks of kit will show fail messages

/kit <kit> edit tests silent <true | false>
# Sets if kit will show fail messages or not

/kit <kit> edit tests
# Lists all tests a kit has

/kit <kit> edit tests clear
# Clears all tests in a kit

/kit <kit> edit tests add <test type> [<test value>]
# Adds a <test type> to a kit
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/kit <kit> edit tests add -first <test type> [<test value>]
# Inserts a <test type> to a kit's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/kit <kit> edit tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a kit at an <index>

/kit <kit> edit tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```

# /area_triggers <a name="net_forthecrown_commands_usables_TriggerNode"></a>
An FTC command (default description)  
  
Permission: `ftc.usables`  
Aliases: `usable_triggers`, `triggers`  
## Usages
```yaml
/area_triggers -create <name>
# Creates a trigger from your currently selected WorldEdit
# selection

/area_triggers -create <name> <pos1: x,y,z> <pos2: x,y,z>
# Creates a trigger from the area between <pos1> and <pos2>

/area_triggers <trigger name> type
# Shows a trigger's type

/area_triggers <trigger name> type <type>
# Sets a trigger's type to <type>

/area_triggers <trigger name> remove
# Removes the triggers

/area_triggers <trigger name> info
# Displays admin information about the triggers

/area_triggers <trigger name> data
# Displays the triggers data

/area_triggers <trigger name> data view [<path: nbt path>]
# Displays triggers data, if [path] is set, shows only
# data at that path

/area_triggers <trigger name> data insert <path: nbt path> <tag>
# Inserts a <tag> into triggers data at a <path>

/area_triggers <trigger name> data merge <tag>
# Merges a <tag> into triggers data

/area_triggers <trigger name> data set <tag>
# Completely overwrites the existing triggers data
# and sets it to <tag>

/area_triggers <trigger name> actions
# Lists all actions a triggers has

/area_triggers <trigger name> actions clear
# Clears all actions in a triggers

/area_triggers <trigger name> actions add <action type> [<action value>]
# Adds a <action type> to a triggers
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/area_triggers <trigger name> actions add -first <action type> [<action value>]
# Inserts a <action type> to a triggers's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/area_triggers <trigger name> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a triggers at an <index>

/area_triggers <trigger name> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/area_triggers <trigger name> tests silent
# Shows if the Usage checks of triggers will show fail messages

/area_triggers <trigger name> tests silent <true | false>
# Sets if triggers will show fail messages or not

/area_triggers <trigger name> tests
# Lists all tests a triggers has

/area_triggers <trigger name> tests clear
# Clears all tests in a triggers

/area_triggers <trigger name> tests add <test type> [<test value>]
# Adds a <test type> to a triggers
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/area_triggers <trigger name> tests add -first <test type> [<test value>]
# Inserts a <test type> to a triggers's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/area_triggers <trigger name> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a triggers at an <index>

/area_triggers <trigger name> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```

# /usable_block <a name="net_forthecrown_commands_usables_UsableBlockNode"></a>
An FTC command (default description)  
  
Permission: `ftc.usables`  
## Usages
```yaml
/usable_block -create <position: x,y,z>
# Creates a new usable

/usable_block <position: x,y,z> remove
# Removes the block

/usable_block <position: x,y,z> info
# Displays admin information about the block

/usable_block <position: x,y,z> data
# Displays the block data

/usable_block <position: x,y,z> data view [<path: nbt path>]
# Displays block data, if [path] is set, shows only
# data at that path

/usable_block <position: x,y,z> data insert <path: nbt path> <tag>
# Inserts a <tag> into block data at a <path>

/usable_block <position: x,y,z> data merge <tag>
# Merges a <tag> into block data

/usable_block <position: x,y,z> data set <tag>
# Completely overwrites the existing block data
# and sets it to <tag>

/usable_block <position: x,y,z> actions
# Lists all actions a block has

/usable_block <position: x,y,z> actions clear
# Clears all actions in a block

/usable_block <position: x,y,z> actions add <action type> [<action value>]
# Adds a <action type> to a block
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/usable_block <position: x,y,z> actions add -first <action type> [<action value>]
# Inserts a <action type> to a block's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/usable_block <position: x,y,z> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a block at an <index>

/usable_block <position: x,y,z> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/usable_block <position: x,y,z> tests silent
# Shows if the Usage checks of block will show fail messages

/usable_block <position: x,y,z> tests silent <true | false>
# Sets if block will show fail messages or not

/usable_block <position: x,y,z> tests
# Lists all tests a block has

/usable_block <position: x,y,z> tests clear
# Clears all tests in a block

/usable_block <position: x,y,z> tests add <test type> [<test value>]
# Adds a <test type> to a block
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/usable_block <position: x,y,z> tests add -first <test type> [<test value>]
# Inserts a <test type> to a block's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/usable_block <position: x,y,z> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a block at an <index>

/usable_block <position: x,y,z> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```

# /usable_entity <a name="net_forthecrown_commands_usables_UsableEntityNode"></a>
An FTC command (default description)  
  
Permission: `ftc.usables`  
## Usages
```yaml
/usable_entity -create <entity: selector>
# Creates a new usable

/usable_entity <entity: selector> remove
# Removes the entity

/usable_entity <entity: selector> info
# Displays admin information about the entity

/usable_entity <entity: selector> data
# Displays the entity data

/usable_entity <entity: selector> data view [<path: nbt path>]
# Displays entity data, if [path] is set, shows only
# data at that path

/usable_entity <entity: selector> data insert <path: nbt path> <tag>
# Inserts a <tag> into entity data at a <path>

/usable_entity <entity: selector> data merge <tag>
# Merges a <tag> into entity data

/usable_entity <entity: selector> data set <tag>
# Completely overwrites the existing entity data
# and sets it to <tag>

/usable_entity <entity: selector> actions
# Lists all actions a entity has

/usable_entity <entity: selector> actions clear
# Clears all actions in a entity

/usable_entity <entity: selector> actions add <action type> [<action value>]
# Adds a <action type> to a entity
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/usable_entity <entity: selector> actions add -first <action type> [<action value>]
# Inserts a <action type> to a entity's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/usable_entity <entity: selector> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a entity at an <index>

/usable_entity <entity: selector> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/usable_entity <entity: selector> tests silent
# Shows if the Usage checks of entity will show fail messages

/usable_entity <entity: selector> tests silent <true | false>
# Sets if entity will show fail messages or not

/usable_entity <entity: selector> tests
# Lists all tests a entity has

/usable_entity <entity: selector> tests clear
# Clears all tests in a entity

/usable_entity <entity: selector> tests add <test type> [<test value>]
# Adds a <test type> to a entity
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/usable_entity <entity: selector> tests add -first <test type> [<test value>]
# Inserts a <test type> to a entity's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/usable_entity <entity: selector> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a entity at an <index>

/usable_entity <entity: selector> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```

# /interactable <a name="net_forthecrown_commands_usables_InteractableCommands$CommandInteractable"></a>
An FTC command (default description)  
  
Permission: `ftc.admin`  
Aliases: `usable`  
## Usages
```yaml
/interactable triggers -create <name>
# Creates a trigger from your currently selected WorldEdit
# selection

/interactable triggers -create <name> <pos1: x,y,z> <pos2: x,y,z>
# Creates a trigger from the area between <pos1> and <pos2>

/interactable triggers <trigger name> type
# Shows a trigger's type

/interactable triggers <trigger name> type <type>
# Sets a trigger's type to <type>

/interactable triggers <trigger name> remove
# Removes the triggers

/interactable triggers <trigger name> info
# Displays admin information about the triggers

/interactable triggers <trigger name> data
# Displays the triggers data

/interactable triggers <trigger name> data view [<path: nbt path>]
# Displays triggers data, if [path] is set, shows only
# data at that path

/interactable triggers <trigger name> data insert <path: nbt path> <tag>
# Inserts a <tag> into triggers data at a <path>

/interactable triggers <trigger name> data merge <tag>
# Merges a <tag> into triggers data

/interactable triggers <trigger name> data set <tag>
# Completely overwrites the existing triggers data
# and sets it to <tag>

/interactable triggers <trigger name> actions
# Lists all actions a triggers has

/interactable triggers <trigger name> actions clear
# Clears all actions in a triggers

/interactable triggers <trigger name> actions add <action type> [<action value>]
# Adds a <action type> to a triggers
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable triggers <trigger name> actions add -first <action type> [<action value>]
# Inserts a <action type> to a triggers's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable triggers <trigger name> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a triggers at an <index>

/interactable triggers <trigger name> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/interactable triggers <trigger name> tests silent
# Shows if the Usage checks of triggers will show fail messages

/interactable triggers <trigger name> tests silent <true | false>
# Sets if triggers will show fail messages or not

/interactable triggers <trigger name> tests
# Lists all tests a triggers has

/interactable triggers <trigger name> tests clear
# Clears all tests in a triggers

/interactable triggers <trigger name> tests add <test type> [<test value>]
# Adds a <test type> to a triggers
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable triggers <trigger name> tests add -first <test type> [<test value>]
# Inserts a <test type> to a triggers's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable triggers <trigger name> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a triggers at an <index>

/interactable triggers <trigger name> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>

/interactable block -create <position: x,y,z>
# Creates a new usable

/interactable block <position: x,y,z> remove
# Removes the block

/interactable block <position: x,y,z> info
# Displays admin information about the block

/interactable block <position: x,y,z> data
# Displays the block data

/interactable block <position: x,y,z> data view [<path: nbt path>]
# Displays block data, if [path] is set, shows only
# data at that path

/interactable block <position: x,y,z> data insert <path: nbt path> <tag>
# Inserts a <tag> into block data at a <path>

/interactable block <position: x,y,z> data merge <tag>
# Merges a <tag> into block data

/interactable block <position: x,y,z> data set <tag>
# Completely overwrites the existing block data
# and sets it to <tag>

/interactable block <position: x,y,z> actions
# Lists all actions a block has

/interactable block <position: x,y,z> actions clear
# Clears all actions in a block

/interactable block <position: x,y,z> actions add <action type> [<action value>]
# Adds a <action type> to a block
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable block <position: x,y,z> actions add -first <action type> [<action value>]
# Inserts a <action type> to a block's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable block <position: x,y,z> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a block at an <index>

/interactable block <position: x,y,z> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/interactable block <position: x,y,z> tests silent
# Shows if the Usage checks of block will show fail messages

/interactable block <position: x,y,z> tests silent <true | false>
# Sets if block will show fail messages or not

/interactable block <position: x,y,z> tests
# Lists all tests a block has

/interactable block <position: x,y,z> tests clear
# Clears all tests in a block

/interactable block <position: x,y,z> tests add <test type> [<test value>]
# Adds a <test type> to a block
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable block <position: x,y,z> tests add -first <test type> [<test value>]
# Inserts a <test type> to a block's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable block <position: x,y,z> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a block at an <index>

/interactable block <position: x,y,z> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>

/interactable entity -create <entity: selector>
# Creates a new usable

/interactable entity <entity: selector> remove
# Removes the entity

/interactable entity <entity: selector> info
# Displays admin information about the entity

/interactable entity <entity: selector> data
# Displays the entity data

/interactable entity <entity: selector> data view [<path: nbt path>]
# Displays entity data, if [path] is set, shows only
# data at that path

/interactable entity <entity: selector> data insert <path: nbt path> <tag>
# Inserts a <tag> into entity data at a <path>

/interactable entity <entity: selector> data merge <tag>
# Merges a <tag> into entity data

/interactable entity <entity: selector> data set <tag>
# Completely overwrites the existing entity data
# and sets it to <tag>

/interactable entity <entity: selector> actions
# Lists all actions a entity has

/interactable entity <entity: selector> actions clear
# Clears all actions in a entity

/interactable entity <entity: selector> actions add <action type> [<action value>]
# Adds a <action type> to a entity
# <action value> allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable entity <entity: selector> actions add -first <action type> [<action value>]
# Inserts a <action type> to a entity's action list's first place
# [<action value>] allows you to specify data for the <action type>
# to use. The format of data required here, is determined
# by the <action type>

/interactable entity <entity: selector> actions remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a action value from a entity at an <index>

/interactable entity <entity: selector> actions remove -between <start index> <end index>
# Removes all action values between the <start index>
# and <end index>

/interactable entity <entity: selector> tests silent
# Shows if the Usage checks of entity will show fail messages

/interactable entity <entity: selector> tests silent <true | false>
# Sets if entity will show fail messages or not

/interactable entity <entity: selector> tests
# Lists all tests a entity has

/interactable entity <entity: selector> tests clear
# Clears all tests in a entity

/interactable entity <entity: selector> tests add <test type> [<test value>]
# Adds a <test type> to a entity
# <test value> allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable entity <entity: selector> tests add -first <test type> [<test value>]
# Inserts a <test type> to a entity's test list's first place
# [<test value>] allows you to specify data for the <test type>
# to use. The format of data required here, is determined
# by the <test type>

/interactable entity <entity: selector> tests remove <index: number(1..)> [-at <index: number(1..)>]
# Removes a test value from a entity at an <index>

/interactable entity <entity: selector> tests remove -between <start index> <end index>
# Removes all test values between the <start index>
# and <end index>
```
# Waypoint <a name="net_forthecrown_commands_waypoint"></a>
# /createwaypoint <a name="net_forthecrown_commands_waypoint_CommandCreateWaypoint"></a>
Creates a new waypoint  
  
Permission: `ftc.waypoints.admin`  
Aliases: `waypointcreate`  
## Usages
```yaml
/createwaypoint
# Creates a new waypoint

/createwaypoint
# Attempts to create a waypoint from the block
# you're looking at

/createwaypoint -admin
# Creates an invisible admin waypoint
# where you're standing

/createwaypoint -region_pole
# Creates a region pole waypoint from the block
# you're looking at
```

# /listwaypoints <a name="net_forthecrown_commands_waypoint_CommandListWaypoints"></a>
Lists named waypoints  
  
Permission: `ftc.waypoints`  
Aliases: `listregions`, `regions`, `regionlist`, `waypointlist`  
## Usages
```yaml
/listwaypoints
# Lists named waypoints

/listwaypoints <page: number(1..)> [<page size: number(5..20)>]
# Lists named waypoints on a specific <page>
```

# /invite <a name="net_forthecrown_commands_waypoint_CommandInvite"></a>
Invites users to your waypoint  
  
Permission: `ftc.waypoints`  
## Usages
```yaml
/invite <users>
# Invites users to your waypoint
```

# /homewaypoint <a name="net_forthecrown_commands_waypoint_CommandHomeWaypoint"></a>
Takes you to your home waypoint  
  
Permission: `ftc.waypoints`  
Aliases: `homepole`, `homepost`  
## Usages
```yaml
/homewaypoint
# Takes you to your home waypoint
```

# /waypoints <a name="net_forthecrown_commands_waypoint_CommandWaypoints"></a>
An FTC command (default description)  
  
Permission: `ftc.waypoints.admin`  
## Usages
```yaml
/waypoints <waypoint> move [<pos: x, y, z>]
# Moves a waypoint. If [pos] is not set, then
# the waypoint is moved to where you're standing

/waypoints <waypoint> data
# Shows a waypoint's region raw NBT data

/waypoints <waypoint> remove
# Deletes <waypoint>

/waypoints <waypoint> property <property name>
# Shows the <property name>'s value

/waypoints <waypoint> property <property name> <value>
# Sets the <property name>'s value to <value>

/waypoints <waypoint> property <property name> -clear
# Clears the <property name>'s value
```

# /movein <a name="net_forthecrown_commands_waypoint_CommandMoveIn"></a>
Sets your home waypoint  
  
Permission: `ftc.waypoints`  
Aliases: `sethomepole`, `sethomepost`  
## Usages
```yaml
/movein
# Sets your home waypoint
```

# /visit <a name="net_forthecrown_commands_waypoint_CommandVisit"></a>
Visits a teleport waypoint  
  
Permission: `ftc.waypoints`  
Aliases: `v`, `vr`, `visitregion`  
## Usages
```yaml
/visit <waypoint name>
# Visits a teleport <waypoint>
```
# Emotes <a name="net_forthecrown_commands_emotes"></a>
# /pog <a name="net_forthecrown_commands_emotes_EmotePog"></a>
An FTC command (default description)  
  
Permission: `ftc.emotes.pog`  
Aliases: `pgo`, `poggers`, `pogchamp`, `pogo`  

# /jingle <a name="net_forthecrown_commands_emotes_EmoteJingle"></a>
Plays a christmas song. :)  
  
Permission: `ftc.emotes.jingle`  
## Usages
```yaml
/jingle
# Emotes on yourself

/jingle <player>
# Emotes on a player
```

# /scare <a name="net_forthecrown_commands_emotes_EmoteScare"></a>
Scares another player.  
  
Permission: `ftc.emotes.scare`  
## Usages
```yaml
/scare
# Emotes on yourself

/scare <player>
# Emotes on a player
```

# /bonk <a name="net_forthecrown_commands_emotes_EmoteBonk"></a>
Bonks a player  
  
Permission: `ftc.emotes`  
## Usages
```yaml
/bonk
# Emotes on yourself

/bonk <player>
# Emotes on a player
```

# /hug <a name="net_forthecrown_commands_emotes_EmoteHug"></a>
Hugs a player  
  
Permission: `ftc.emotes.hug`  
## Usages
```yaml
/hug
# Emotes on yourself

/hug <player>
# Emotes on a player
```

# /pet <a name="net_forthecrown_commands_emotes_EmotePet"></a>
An FTC command (default description)  
  
Permission: `ftc.emotes`  
## Usages
```yaml
/pet
# Emotes on yourself

/pet <player>
# Emotes on a player
```

# /mwah <a name="net_forthecrown_commands_emotes_EmoteSmooch"></a>
Kisses another player.  
  
Permission: `ftc.emotes`  
Aliases: `smooch`, `kiss`  
## Usages
```yaml
/mwah
# Emotes on yourself

/mwah <player>
# Emotes on a player
```

# /poke <a name="net_forthecrown_commands_emotes_EmotePoke"></a>
Pokes a player  
  
Permission: `ftc.emotes`  
## Usages
```yaml
/poke
# Emotes on yourself

/poke <player>
# Emotes on a player
```
# Help <a name="net_forthecrown_commands_help"></a>
# /bank <a name="net_forthecrown_commands_help_HelpCommand$HelpBank"></a>
Shows some basic info about the Bank  
  
Permission: `ftc.commands.help`  
Aliases: `bankhelp`, `helpbank`  
## Usages
```yaml
/bank
# An FTC command
```

# /shophelp <a name="net_forthecrown_commands_help_HelpCommand$HelpShop"></a>
Shows info on creating shops  
  
Permission: `ftc.commands.help`  
Aliases: `helpshop`  
## Usages
```yaml
/shophelp
# An FTC command
```

# /findpost <a name="net_forthecrown_commands_help_HelpCommand$HelpFindPost"></a>
Shows you the nearest region pole.  
  
Permission: `ftc.commands.help`  
Aliases: `findpole`, `findwaypoint`  

# /rules <a name="net_forthecrown_commands_help_HelpCommand$HelpRules"></a>
Shows you the server's rules  
  
Permission: `ftc.commands.help`  
## Usages
```yaml
/rules
# An FTC command
```

# /discord <a name="net_forthecrown_commands_help_HelpCommand$HelpDiscord"></a>
Gives you the servers discord link.  
  
Permission: `ftc.commands.help`  

# /posthelp <a name="net_forthecrown_commands_help_HelpCommand$HelpPost"></a>
Displays info for region poles.  
  
Permission: `ftc.commands.help`  
Aliases: `polehelp`  
## Usages
```yaml
/posthelp
# An FTC command
```

# /ip <a name="net_forthecrown_commands_help_HelpCommand$HelpIp"></a>
Shows the server's IP  
  
Permission: `ftc.default`  
## Usages
```yaml
/ip
# An FTC command
```

# /map <a name="net_forthecrown_commands_help_HelpCommand$HelpMap"></a>
Shows the dynmap link  
  
Permission: `ftc.commands.help`  
Aliases: `worldmap`  
## Usages
```yaml
/map
# An FTC command
```

# /help <a name="net_forthecrown_commands_help_CommandHelp"></a>
Displays help information  
  
Permission: `ftc.commands.help`  
Aliases: `?`  
## Usages
```yaml
/help
# Displays all help info

/help <topic> [<page: number(1..)>] [<page size: number(5..20)>]
# Queries information for a specific topic.
# [page] optionally displays the specific page of information

/help all [<page: number(1..)>] [<page size: number(5..20)>]
# Displays a specific page of all help info.
```

# /spawn <a name="net_forthecrown_commands_help_HelpCommand$HelpSpawn"></a>
Shows info about spawn  
  
Permission: `ftc.commands.help`  

# Metadata
This is an auto-generated command documentation file generated by the FTC plugin.  
Date: `Sat Feb 11 03:19:54 EET 2023`  
Plugin version: `1.19.3-1680`  
Total commands: 219