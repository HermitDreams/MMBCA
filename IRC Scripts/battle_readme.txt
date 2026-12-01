To use the battle script, first paste the "battle" file's contents into mIRC's aliases tab and save it.

If you are not also using BNCTBet, chip_select, and enemy_deck, you can manually populate the p1.txt and p2.txt files.

The first line of p1 and p2 will be your NaviChip. Virus Chips work too.
The next two lines will be your top and bottom first selected chips
The next three lines are top, middle, and then bottom in the center column
The next four lines are the top corner, top middle, bottom middle, and bottom corner chips in the final column
The next two lines are Slot L and Slot R
Finally, the last two lines are the threshold at which Slot L and Slot R will attempt to activate

Once those two files are populated, you can type "/battle" into mIRC and it will simulate a battle between those two decks.

If you are using the above additional scripts, you can randomly generate two decks by including a library file with "/battle", e.g. "/battle BNCT Full"

Known Bugs:
- Panic and PanicCloud may heal the opponent if you have more selected chips than your opponent but are missing at least one
- The Gauge can go above 100% when boosted
- A self-deleting box chip does not immediately empty its slot name
- If StoneBod is deleted by a Piercing attack, it will deal 10 damage to the Navi too
- Roll does not have a separate healing method from CanDevil and WoodEnrg
- A few effects may still occur even if totally blocked (e.g. Dodge Down)
- Timpani blocks Melee instead of preventing it entirely
- GrabBack does not reset dodge penalty to 0
- GrabBack does not adjust for dodge increase (e.g. Wind)
- NavRcycl will not activate if the Navi's turn was not an attack (e.g. HeatShdw, Handies)

Maybe Bugs:
- GaiaSwrd does not gain power from Boost chips after it
- GaiaSwrd does not gain power from the currently queued chip if Slotted In
- Balloons do not benefit from Boosts
- 0-damage attacks (GrabRvng, Panic, etc) do 10 damage to StoneBod

Intentional Changes:
- Two New Field Types: Beta Sand and Star Force Ice
 - Beta Sand: Inverted elemental priority (Nulls go first) and boost to Wind Chips
 - Star Force Ice: Aqua Navis gain a damage boost to Breaking Chips
 - There is currently no chip that sets Beta Sand
- At 50% gauge, if you select a completely dead line, you will spend your gauge to reroll
