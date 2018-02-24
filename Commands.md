# Commands
Commands can be invoked using either `!` or `L!` as a prefix. `L!` is only necessary if another bot on your server uses a command with the same name.

Each command below lists a usage. The format is described here:
* `[]` refers to words that _must_ be used as-is.
* `|` refers to different options. For example `L!lang [add|remove]` means you can either type "add" or "remove" after `lang`.
* `<>` refers to words you must specify. For example, `L!lookup <query>` means you must add a query after `lookup`.
* `*` means a field is optional. For example, `L!roll *<size>` means you can either enter a size for yourself or use the default one.
## Roles / Member Information
### Lang
**Usage:** `L!lang [add|remove] [fluent|conversational|learning] <language name|ISO639 code>`

Adds or removes your role for the given language and proficiency. If the role doesn't already exist on the server, Lingo will create a new one. For more information on language roles, please see [Language Roles](https://github.com/Pyroan/Lingo/wiki#language-roles)
### Langs
**Usage:** `L!langs *<user>`

Prints languages the given user has added to their roles. If no user is specified, prints languages of the user who invoked the command.
### Nationality
**Usage:** `L!nationality <country>`

Assigns your nationality role
### Lookup
### List
## Just For Fun
### Roll
**Usage:** `L!roll *<size>`

Rolls an `size`-sided die, or a d20 if `size` isn't specified.
## Moderator-Only Commands
These commands are only usable by server members with the "Moderator" role.
### Update
### Warn