Although I tried to keep the balance the same, I did change the balance in the following ways. Throughout this discussion "metagame" means anything a proxy could help you with, such as [interhack](http://nethackwiki.com/wiki/Interhack). Many of these changes were inspired by [AceHack](http://nethackwiki.com/wiki/AceHack).

 * Amnesia now affects the character, not the player. Instead of losing 1 spell and some metagame knowledge (like maps and item identities), you loose TBD amount of spells and skills. This makes amnesia actually matter for AI players and anyone else using a 3rd party tool to record all the maps and '\' info. Strictly speaking this makes amnesia worse, but I bet most players would prefer this change.
 * Stormbringer is no longer bloodthirsty, but rather confers the aggravate monster extrinsic. The bloodthirsty concept is strictly a metagame annoyance, so it was removed.
 * The map now distinguishes between a dark/unexplored space and a rock wall. The farlook "`;`" command used to tell you that the walls of a corridor are "dark part of a room", which is pretty much just a lie. If you're not blind, none of the spaces adjacent to you can be the dark part of a room. Corridor walls are really "rock wall" as mentioned in digging messages: "You hit the rock with all your might.".
   * This makes exploration easier, because it's now obvious to see that an unexplored hallway ends in darkness rather than a rock wall.
   * This makes a significant difference in the Plane of Earth, in which magic mapping would previously tell you nothing at all. All spaces in the Plane of Earth are either rock wall or the dark part of a room, which were previously indistinguishable. Now magic mapping will tell you where the pockets of air are.
 * The map now distinguishes between a pool and a moat. The player could probably have been able to tell these apart by the level they appear on. If a pool or moat is frozen, it will still just be called ice.
 * For every space you can see that is lit by any means, you always know whether it's lit temporarily (lantern, etc.), permanently (scroll of light, etc.), or both.
   * You can now probably tell when a yellow light is about to come around a dark, distant corner that you've already explored.
   * Walking into a room that your pet carried a lit lantern into will tell you whether the room will still be lit when the lantern goes out.
 * You can now always see what weapons/armor/accessories monsters have equipped. Previously, you'd need to notice messages like "The gnome wields a bow.", but now you can just see that the gnome is wielding a bow. You'll still only notice cursed wields if you see the wielding happen: "The bow welds itself to the gnome's hand!". You won't be able to see non-equipped items, like potions and gold.
 * You can now call a gray stone you see "load stone" without picking it up.
   * More generally, you can name any item type whether you've seen it or not; you can name all "magenta potions" without ever having seen them.
   * Also, all ambiguously described items are given randomized unique descriptions:
     * gray stone: jagged gray stone, porous gray stone, smooth gray stone, pale gray stone.
     * conical hat: blue conical hat, green conical hat.
     * runed broadsword: rune-inscribed broadsword, rune-etched broadsword.
     * bag: patchwork bag, dirty bag, drawstring bag, handled bag.
     * candle: thick candle, tall candle.
     * lamp: handled lamp, pointy lamp.
     * whistle: narrow whistle, notched whistle.
     * flute: polished flute, short flute.
     * horn: curly horn, straight horn, smooth horn, awkward horn.
     * harp: oak harp, ebony harp.
     * drum: tall drum, short drum.
     * green gem, etc.: sparkling green gem, glistening green gem, glittering green gem, swirly green gem, opaque green gem.
 * Monks now start with cursed fortune cookies. This might be useful for herding pets or something.
 * Eating one of a stack of fortune cookies (while not blind) might reveal the rest of the stack's BUC status. Uncursed and blessed are hard to tell apart, but cursed will be obvious.
 * When a steed is galloping, it gets a speed boost on every movement, not just the "running" type movements ('9h', 'H', 'gh', '_', etc.). This makes galloping steeds faster around corners and maneuvering around monsters, etc. This change was made so that '5h' and 'hhhhh' are equivalent, i.e. the '5' part is implemented in the client.
 * Blind players can decide whether they want to feel the ground after they observe what happens when they move.
   * In the original game: Non-blind characters can look at the ground with ':' for free; you can do it repeatedly, and it never takes any time. If you're blind, using ':' takes a turn to feel the ground. However, if you move to a new space, you automatically check the ground as though you'd pressed ':', and it doesn't cost a turn. Then if you use ':' again, it would cost a turn. It's possible to move without checking the ground with 'mh'. After doing this, if you want to feel the ground, you'd press ':', and it would cost a turn.
   * In this fork, blind players get to move first, and then if their next action is ':', it's free. This makes the rules nearly identical and much simpler, but there is the slight difference: you get to observe the changes from your move before you decide to check the ground. This change was made to remove the distinction between 'mh' and 'h' into a space you think is unoccupied.
 * More things will be visible with the `;` "farlook" command that were previously only available with the `:` "herelook" command.
   * From a distance, the original game would show somewhat unique display colors for potions, wands, rings, and amulets. However, the original game wouldn't tell you the text description until you used herelook. This fork will give you the text description (such as "magenta potion") for these items even with the farlook command.
   * Farlook in the original game wouldn't tell you the BUC status of an item even if you knew it. In this fork, that information is communicated if you know it.
   * Monsters, dungeon features (such as stairs), and items occupy different layers in the UI that can't hide each other. Farlook can see each layer independently. Now you can't hide stairs or alters by dropping items on them. (Spiders have a special hiding ability which will not be changed.)
   * Farlooking at a pile of multiple items in the original game will report it as just being the top item by itself. In this fork, still only the top item is visible from a distance, but you will know if there are any more items below it. Once you herelook the pile, you remember what you saw there, just like you remember the writing on scrolls and spellbooks. When you re-examine a pile later, it will tell you the differences between what you remember and what's there now.
   * Unchanged from the original game:
     * A stack of multiple of the same item is identified from a distance as being more than one, but how many is not specified. "potions of booze" rather than "3 potions of booze".
     * The writing on a scroll or spellbook can only be seen with herelook, and then is remembered. "a scroll" rather than "a scroll labeled README".
     * A priest character can only tell the BUC status of an item with herelook. "a blindfold" rather than "an uncursed blindfold".
 * Uncursed items are called "uncursed" for Priest characters the same as for every other character. This reveals slightly more information by distinguishing between items with unknown BUC status and items that are known to be uncursed. Consider this scenario: There are two blindfolds on the ground in a room, and you herelook one of them and find it to be uncursed but don't check the other. Then you go blind, and your pet moves both of them around. Then you can see again, and watch your pet moving the blindfolds around some more.
   * In the original game, you would get the message "your kitten picks up a blindfold" for both of them. (farlook actually doesn't tell you the BUC status.)
   * In this fork, they would be identified as "an uncursed blindfold" or "a blindfold", which would distinguish them.

In general, much of the metagame has been changed, such as additional confirmation prompts and an unlockable intrinsic tracker. These are all changes that don't matter if you're an expert and paying close enough attention, which an AI player would be. I argue that the metagame changes don't affect the balance of the core game. I am a programmer, and I say any amount of client-side programming you do is fair game (such as [interhack](http://nethackwiki.com/wiki/Interhack)). With that in mind, let's build some of those metagame enhancements into the game itself.

I'm a fan of discovering information on your own, and also a fan of not giving the player too much to take in right at the beginning, which is why many of the new metagane enhancements are unlocked as you learn about the game.