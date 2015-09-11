## Options  
* `track-players-on-join`  
>description: If true ViewIt will automatically take control over a player's scoreboard when they login. Otherwise adding players to the scoreboard service needs to be handled by another plugin.  
default: true  

* `scoreboard-tick-interval`
>description: The number of ticks between scoreboard updates. If your server is experiencing lag try increasing this number. Plugin will require a full reload or restart in order for this change to take effect.  
default: 1

## Scoreboard Elements
`scoreboard-elements`  
The scoreboard elements category is where server owners may define their own default values for their scoreboard. Text can use any of the inbuilt Replacers or placeholders provided by PlaceholderAPI if it is installed. Each element must have a unique name and can contain the following sections:  
* `priority`  
>The priority of where to show the element. Higher values take precedence over lower values on the scoreboard. Negative values indicate the element should be displayed as a scoreboard title. A priority must be specified. You should try to pick a priority based around following [these guidelines](https://github.com/t7seven7t/ViewIt/wiki/Scoreboards#priorities).

* `text`  
>The text to display. The text section must be present for a element to be valid. A single line of text can be specified as either a string:  
    `'This is a String'`  
or as a list:  
    `- 'First animation frame'`  
    `- 'Second animation frame'`  
To specify additional lines in the element inner sections should be used within the text section. For example:  
`Line1: 'This is line 1'`  
`Line2: 'This is line2'`  
Color formatting codes can be used in these strings by using the `&` character.  
Lines will not exceed 30 characters on the scoreboard. This limit includes color characters (2 for each color)

* `delay`
> Specifies how many ticks should occur between each animation update. If not specified it will use the implementation's default.