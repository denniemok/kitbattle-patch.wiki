### What is Iron First?

Undoubtedly the most long-lasting KitBattle exploit, Iron Fist (a.k.a Damage Bug), has gained notoriety for allowing sword damage from a previously selected kit to persist even after a player logs out and back in.

[![Youtube Video](https://img.youtube.com/vi/QfoNhzos6Ws/0.jpg)](https://www.youtube.com/watch?v=QfoNhzos6Ws)

<hr>

### How to replicate this exploit?

To reproduce this bug, follow these steps:
1. Choose a kit and hold the sword in slot 1.
2. Re-enter the server and join KitBattle.
3. Utilize your bare fist (without holding any items) to strike another player and observe the inflicted damage.

Surprisingly, your fist will inflict the same damage as the sword you used before relogging, hence the moniker "Iron Fist".

However, without selecting a kit, one has only a powerful fist but no armour. This may seem insignificant at first until another twist to this bug comes into play, which changes to whole story.

After rejoining the server, instead of immediately exploiting your bare fist, perform the following actions:

1. Relocate the kit selector item to a different hot bar slot.
To achieve this, press E, hover your cursor over a slot other than slot 1, and press 1.
2. The kit selector will have moved to the slot under your cursor.
3. Select a kit but avoid holding or clicking the sword in slot 1, to prevent damage from resetting.
4. Now, utilize your fist (enhanced by soup) to strike another player and witness the damage.

Now, the issue becomes evident: while holding soup, your fist delivers excessively high damage. This disproportionate damage, with no doubt, originates from the previous sword.

[![Youtube Video](https://img.youtube.com/vi/eZbX59p6Ksk/0.jpg)](https://www.youtube.com/watch?v=eZbX59p6Ksk)

There were instances where even the strength effect could be brought over, but this is more commonly seen on bungee networks. There also exists other slight variant versions of this exploit, but most just share similar mechanics in exploiting the defective damage register.

<hr>

### What does this exploit imply?

Imagine a scenario where your previous kit included a Sharpness V diamond sword but a subpar armour suit. Upon relogging, you select a different kit with a fully enchanted set of diamond armour but a suboptimal sword. This discrepancy seems not so problematic at first, not until you begin to exploit your iron fist which has the devastating damage brought over from the Sharpness V sword. And that becomes the very moment when the kit balance on your server is disrupted.

<hr>

### What are the solutions to this exploit?

To effectively mitigate this problem, consider switching the kit selector to a sword item (from the default chest item).

Given the exploit relies on NOT clicking or holding the sword to inherit the previous damage, we enforce the use of a sword to select a kit to decisively eliminate the bug.

To implement this safeguard, navigate to KitBattle's config.yml and modify the kit selector item as illustrated below:

Hotbar-Items:<br>
  Kit-Selector:<br>
    item: 'DIAMOND_SWORD : name:&7Kit Selector (&aRight click!&7)'

Other viable sword options include WOODEN_SWORD, STONE_SWORD, IRON_SWORD, and GOLD_SWORD.

Very unfortunately, this is still not sufficient to completely rule out this exploit. Please refer to the next section "Our Exclusive Solution" for a complete fix.

<hr>

### How does this patch address this exploit?

Apart from changing the kit selector, we do offer an alternative solution to mitigate this exploit.

Our patch effectively prevents any items in the inventory from being moved when the kit selector item is present. Consequently, players are compelled to exclusively click on the kit selector in slot 1 to select a kit, thereby eliminating the bug.

However, this is still not the end of the story.

Abusers who are very used to exploiting this bug can actually bypass the kit selector conveniently with the /kb selectkit command. Worst still, this command appears to be exploitable as it is not only made accessible to all players but there is no permission node available to negate its usage.

This is where this patch steps in to offer a quick fix!

Enabling the "block-kb-selectkit" option entirely disables this command and all its associated aliases. It is advised to always have this option enabled as this command is largely unnecessary, given that the kit selector can efficiently fulfil its role most of the time.

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).
