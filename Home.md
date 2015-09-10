The concepts listed below each have their own wiki page found in the list on the right. A full list of commands and permissions can also be found there.

## Concepts
* The `ScoreboardService` provides access for plugins to control the information that is displayed to players. This service contains methods for adding and removing scores from a player's scoreboard and controlling each scoreboard's visibility. The default implementation included with ViewIt provides a separate scoreboard for each player.
* `ScoreboardElements` contain text to show at a position on the scoreboard. An element's position on a scoreboard will be controlled by the `priority` it is given. Scoreboard titles are also controlled by these elements and are determined by the same priority system. Elements can be used to ensure multiple lines of text remain grouped together on a scoreboard.
* A `FrameSupply` is a method of providing text to a `ScoreboardElement`. The implementation `AnimatedFrameSupply` exists to aid in creation of animated text.
* Implementations of the `Replacer` class provide an easy means of replacing placeholder text with variables.