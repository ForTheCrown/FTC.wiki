# Syntax
The notation format used to write these command documentations
is similar to [vanilla Minecraft syntax](https://minecraft.fandom.com/wiki/Commands#:~:text=Command%20guide-,Syntax,-In%20Java%20Edition).  
  
We chose to use a slightly different format to provide extra information, 
however. The following command documentation will use this syntax:

| Syntax | Meaning |
|--|--|
| plain text | Requires the literal text to be entered |
| \<argumentName: type> | A required argument, with the set type |
| [entry] | A literal value may optionally be given |
| [entry: type] | An argument value may optionally be given |
| \<first \| second> | (Required) Choose 1 of the literal values |
| [first \| second] | (Optional) Choose 1 of the literal values |
  
For example, the `/pay` command in this notation would look like this:
```
/pay <targets: players> <amount: number> [message: text]
```
- `/pay` is the command's literal text label
- `<targets: players>` are the user(s) who will receive money from the command,
  this can be either a user's name or a target selector like `@a` (all players) 
  or `@r` (random player)
- `<amount: number>` The number of rhines being given to each target player.
- `[message: text]` An optional argument that allows you to append a message 
  onto the 'pay received' message for all the target users

# Documentation entries
Documentation entries will use the following template as a basis:

## `/balance`
### Metadata
Permission: `permissions.name.here`  
Aliases: `alias` `command` `list`  
Description: `Command description`
### Arguments
**`/foo <bar: type>`**:  
> Documentation notes about the above argument  
> More documentation

**`/foo bar`**:
> Yes yes, this is a very cool command  