There are two main classes for interfacing with scoreboards; the `ScoreboardService`, and `ScoreboardElement`.

## ScoreboardService
The scoreboard service is an interface that is intended to allow better scoreboard interoperability between plugins. The implementation of this service sorts elements on the scoreboard by their priority.

### Obtaining a ScoreboardService
There are two primary ways of obtaining a ScoreboardService. ViewIt provides a default implementation with a Service priority of Normal.

`ScoreboardService.getInstance()`  
`Bukkit.getServicesManager().getRegistration(ScoreboardService.class).getProvider()`

### Usage
See [ScoreboardService.class](https://github.com/t7seven7t/ViewIt/blob/master/ViewItPlugin/src/main/java/net/t7seven7t/viewit/scoreboard/ScoreboardService.java)

## ScoreboardElement
**NOTE:** The default implementation of ScoreboardElement makes a copy of AnimatedFrameSupplies for each player.

### Creation
Default implementations of the ScoreboardElement can be created by using the `of()` methods specified in the  `ScoreboardElement` interface. Specifically:  
* `of(plugin, priority, updateDelay, contents)`, and
* `of(plugin, priority, contents)`

The `plugin` provided should be the plugin that is creating the ScoreboardElement so that the ScoreboardService knows to remove the element if the plugin unloads for some unexpected reason.  
`priority` can be any integer that specifies how important the element is. Higher values indicate higher importance. Negative values indicate the element should be displayed as a scoreboard title.  
An `updateDelay` if specified is the number of ticks between updates to animations for this element only. If unspecified or a negative value it will default to 10 seconds.  
The `contents` parameter can be either a list or array of [FrameSupplies](https://github.com/t7seven7t/ViewIt/wiki/FrameSupplies) that provide text for the element to show.
