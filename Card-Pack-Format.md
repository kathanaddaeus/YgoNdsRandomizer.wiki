The card packs are located in `card_pack.bin` inside of `bin2.pac`. The structure is quite straightforward. Every 4 bytes is one card. The entire file made up of nothing but cards, no header or anything.<br>
Every 8 bytes are encoded as [Primary Rarity][Secondary Rarity][Primary Pack][Secondary Pack].<br>
The card `0300 0000 0500 2300` for example would primarily be found in the fifth pack ("Soul of the Duelist") as a Super Rare (Rarity 3). However, you could also pull it from the 35th pack (0x23 -> "Revival of the Fableds"), but as a common (Rarity 0).<br>
The file is made up of 34448 bytes, which means 4306 cards. Thats a good 100 more than there are Yugioh cards in the game, those are all tokens and similar unobtainable cards.<br>

The cards are in the same order they appear in all the card name files, which means every n'th entry in card_pack is the n'th card in the card list. Like in the card list, the cards are grouped as follows: All turbo duel related cards, then all tokens, and afterwards the regular cards.<br>
Card packs are divided into 2 different categories, regular packs and side packs. Regular packs encompass the packs 1 - 31 and the Speed Spell packs. Side packs are all the ones in between. The side packs are basically all side sets the OCG had (Duel Terminal, Import sets and Tournament Packs).<br>

These categories determine which sets are allowed to be a [Secondary Pack] in card_pack. Every card can have its main appearance in any pack, however its secondary pack may only be a side pack. If a regular pack is set in the [Secondary Pack] bytes, the game crashes, when trying to buy a pack with those cards.<br>

The bytes for rarity have no such limitation. They map the rarities Common - Rare - Super Rare - Ultra Rare fairly intuitively, skipping 0x01 however. (0 -> Common, 2 -> Rare, 3 -> Super, ...).<br>

A pack has no upper limit on how many cards it can contain, but the game will crash if less than 5 common cards are in a set. A pack also doesn't need to have any rarirty above common, when a rarity is pulled, that is not present in the set, a blank cardback will be displayed. Tokens can be put into packs too.<br>

Most card's packs range from 0x01 to the last pack (0x59 in case of WC2011). The next bigger pack id crashes the game, next few bigger ones after that will work however. Those pack IDs belong to the structure decks and are used for the card list to list their origin as that Structure Deck.