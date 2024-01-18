### What is smuggling?

Smuggling (a.k.a. Teleport Bug) enables players to conveniently transport kit items between arenas upon teleportation, resulting in the possession of items or effects from multiple kits, thereby disrupting the game balance.

<hr>

### What are the variants?

There are multiple occasions in which smuggling can come into play, within which FFA⇔Challenges Smuggling: Kit-Lock Bypass Variant and FFA⇔Spawn Smuggling: Potion Variant are among the most abused ones.

In a Kit-Lock Bypass scenario, players illegally transport kit items from a normal free-for-all arena, where all kits are accessible, into a kit-locked challenge arena (e.g., 1v1, 2v2, 3v3, etc.).

In a Return-To-Spawn Transport scenario, players take advantage of the /kb spawn delay to illegally transport an item back and forth in the main arena. This variant, however, has been addressed in recent versions but may still exist in older iterations of KitBattle.

<hr>

### How to replicate the first variant?

To replicate this bug, follow these steps:

1. Join the challenge queue by utilizing the rod item.
2. While waiting for a match, select a kit and place some of the kit items in your 4-slot crafting inventory.
3. Use your cursor to hold the 5th item (if you have that many to transport).
4. When a match begins, you get teleported to the challenge arena, carrying over the items on your cursor and within your crafting inventory.
5. At this point, you just need to reorganize the items before the start-of-game countdown concludes.

As everyone else is using the default kit while you possess non-default kit items, you've successfully gained an unfair advantage.

<img src="https://proxy.spigotmc.org/62ea7bd2c1025e3d551a9eede71e11b89f827dbc?url=https%3A%2F%2Fi.imgur.com%2Fry7UFUD.gif">

<hr>

### How to replicate the second variant?

To replicate this bug, follow these steps:

1. Select a kit.
2. Use the command "/kb spawn".
3. While waiting for the teleport countdown, use your cursor to hold an item that you wish to transport, preferably a potion.
4. When the countdown ends, you get teleported to the spawn point, carrying over the item on your cursor.
5. At this point, you just need to reorganize the items in your inventory.

As everyone else is using items from 1 kit while you possess abilities from 2 kits, you've successfully gained an unfair advantage.

[![Youtube Video](https://img.youtube.com/vi/iv17V1AqA_8/0.jpg)](https://www.youtube.com/watch?v=iv17V1AqA_8)

One possible way to address this issue is just not to permit your players to use /kb spawn.

<hr>

### How does this patch address both exploits?

Our patch effectively resolves this issue by removing all items from your cursor and crafting inventory upon teleportation.

Once again, the fix is pretty straightforward but highly effective.

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).