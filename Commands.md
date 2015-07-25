Command Documentation

*   Voice - Usage: !voice <add|del|list> [user] - Module: Commands

    Adds or removes a user to/from the list of voices. Voices are a rank above subscribers and regulars but below mods, useful to let non-mods do actions such as adding quotes. Will also give the users immunity to command cooldown, once it's implimented
    List simply lists off all voices
*   Addcom - Usage: !addcom <rank: r/s/v/m/b/a> <command name> <text to display> - Module: CustomCommands

    Adds a command to the bot. When the added command is called the bot will spit out the text, after replacing certain keys, allowing for a level of dynamic output. The ranks are **R**egular, **S**ubscriber, **V**oice, **M**od, **B**roadcaster, and **A**dmin. Admins can be set in the preferences file with they key "admins" followed by the list of names, and admins can be global or tied to specific rooms. This command doubles as being able to edit commands, just use the same command name. Do note an exclamation point is not automatically included into the command trigger, so "!addcom r test HI!" will make the bot respond "HI!" whenever someone starts a message with "test".
    All keys for the text are indicated by brackets {} and most can have modifiers by adding them before a colon in the key, for example {L:user}, where L is the modifier and user is the descriptor of what should be replaced.
    The current modifiers are L, which will make the replaced text lowercase and U, which will make it uppercase.
    *   {user} will be replaced by the username of the person calling the command.
    *   {arg#} will be replaced by the nth word after the command (space seperated) For example, {arg1} would be the word directly after the command, {arg2} would be the one after that, etc.
    *   {args} will be all of the text after the command.
    *   {chan} will be the name of the channel.
    *   {:api} is a special key. No modifiers can be added to it, and the colon is not optional. This is a more advanced key. The text to the left of the colon should be the link to an api that the bot will query. 
*   Delcom - Usage: !delcom <command name> - Module: Custom Commands

    Deletes a command created by addcom.
*   Eval - Usage: !eval <javascript code to execute> - Module: Eval

    Eval is only for global admins of the bot, determined by the "admins" key in the preferences file, under the global channel. Eval will simply run the code that is passed in. 
*   Status - Usage: !status [new status] - Module: Status-Game

    Shows the current status/title of the channel. If any arguments are used, and the user is at least mod rank, it will try to change the status of the channel (requires authentication, read the readme for details).
*   Game - Usage: !game [new game] - Module: Status-Game

    Same as status except it is used to show/change the game. Capitalization is important for the game to show up in the right category.
*   addquote - Usage: !addquote <quote> - Module: quotes

    Adds a quote to the bot. Quotes will have the date and game automatically added if those options are enabled. addquote is for users of voice rank and higher.
*   delquote - Usage: !delquote <index> - Module: quotes

    Deletes the quote at the given index. A quotes index will be said when it is added, and can be searched for using the !quote command
*   quote - Usage: !quote [search term|index] - Module: quotes

    If used with no arguments, will state a random quote. If given an index, will state the quote at that index. If given anything else, it will search through the quotes for the given text, ignoring case.
*   quotegame - Usage: !quotegame <on/off> - Module: quotes

    Will enable/disable automatic adding of games to quotes.
*   quotedate - Usage: !quotedate <on/off> - Module: quotes

    Will enable/disable automatic adding of the date to quotes.