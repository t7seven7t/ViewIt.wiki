FrameSupplies are a method of providing text. Their greatest utility probably comes in the form of `AnimatedFrameSupply` which provides a number of frames that animate as the scoreboard updates.

## Obtaining a FrameSupply
It is quite simple to obtain a FrameSupply. Typically the `Supply` class is used as it has a number of convenience methods for creating FrameSupplies.  
* `Supply.of("&4Frame 1", "&6Frame 2", "&2Frame 3")` will produce an AnimatedFrameSupply that changes each update to the next text element supplied and then restarts from the beginning of the collection.  
* `Supply.of("Welcome to the server!")` produces a SingularFrameSupply that only contains a single frame of the text that was provided. This supply will still be updated with placeholder replacements.

Since FrameSupply is a FunctionalInterface, a FrameSupply can also be created by the lambda expression: `(p) -> "Hey " + p.getName() + "!"`

A FrameSupply can also be created normally by calling its constructor.

## Using a FrameSupply
Though probably unlikely to use a FrameSupply out of their role in ScoreboardElement implementations, you can get their contents simply by invoking `frameSupply.getCurrentFrame(player)`. The FrameSupply will apply any values it needs to calculate using the player object provided.