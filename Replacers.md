Replacers allow the value of text lines to be calculated at the time that they are displayed. Replacers supports PlaceholderAPI and will use the replacements for those values if the plugin is installed.  

The default Replacers supplied with ViewIt are:  
* `%name%` - username  
* `%ping%` - the player's ping

## Creating
A `Replacer` can be created by extending its class and implementing the getResult() method. Alternatively, a series of convenience functions are provided that accept lambda functions.  

Examples:  
`Replacer.of("name", Player::getName);`  
`Replacer.of("myVar", p -> "I always return this text literal");`  
`Replacer.of("killed", (p1, p2) -> p1.getName + " killed " + p2.getName());`  

Replacers - once created - must be registered with ViewIt and can be done so by:  
    `Replacers.registerReplacer(replacer);`  

There currently exists no way of unregistering replacers.  
