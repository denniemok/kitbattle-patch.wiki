### What is "Lag Machine"?

Abusers persistently abuse particles by generating hundreds of laggy arrows (with KitBattle trails) at spawn to crash the server. Very often, this is done skillfully as these arrows have to get stuck somewhere and not get cleaned up. Since arrows are no longer just bare arrows but entities with particles (heavier tracing and calculation), this exploit can easily destroy your server TPS and crash players with suboptimal PCs.

<img src="https://i.imgur.com/l11x7G1.png">

<hr>

### How to combat "Lag Machine"?

Although this bug is not covered by this patch, it can still be fixed easily without this plugin.

Consider using a scheduler to execute arrow removal periodically. If you have EssentialsX installed on your server, running `killall arrows {world}` every once in a while will completely eliminate this exploit. Setting `arrow-despawn-rate` to 300 or lower in `spigot.yml` also helps, but just not sufficient.

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).