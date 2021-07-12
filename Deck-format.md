`deck.pac` holds all the decks used in the game in .ydc format. The decks are those for all AI opponents in both the main game and World Championship mode, but also all the sample recipes. The decks starting with "sd" are the Structure Decks recipes of the ones you can buy. When buying a structure deck from the shop, you essentially get one copy of every card in the recipe. If I randomize the cards in the recipes, I also randomize the SD's content in the shop.

I didn't fully decipher the meaning of everything, but enough to work with the cards.

In essence, every deck, regardless of where in the games is used has some sort of header. I didn't understand what it's used for, however the first 4 bytes are always the same '01 CC CC CC' followed by another 4 bytes. Some SDs share these 4 bytes, but I didn't recognize any pattern.

After that header, the next 2 bytes determine the deck size. Like everything else in the game, in little endian. Afterwards follow that many cards, all encoded as 2 bytes, to make up the main deck.<br>
Then right after, another 2 bytes, this time for the extra deck. Extra deck cards following there after again.<br>
I'd assume the side deck would be next, however I haven't found a deck with one yet.

***

For example the recipe for "5D's Starter Deck":<br>
```01 CC CC CC 7F 21 77 41 28 00 04 1E 05 1E 46 16 EF 16 F4 16 9D 22 9E 22 11 14 19 14 C6 14 B8 16 15 1E 44 1F 46 1F DB 1F 39 19 07 1E 08 1E 0A 1E 58 20 9F 22 D0 14 D2 14 A2 15 81 15 F2 17 45 18 46 1E 57 1B 0B 1E 9B 22 7C 13 E4 12 FE 12 A8 15 F4 15 D4 1D 4A 1E 4B 1E 0E 1E 03 00 9C 22 10 1E 11 1E 00 00```

I took those bytes apart like this:<br>
<table>
<tr>
<td>01 CC CC CC</td>
<td>Always present</td>
</tr>

<tr>
<td>7F 21 77 41</td>
<td>Some indicator. No clue</td>
</tr>

<tr>
<td>28 00</td>
<td>This is the Main Deck size. 28 00 = 0x0028 = 40</td>
</tr>

<tr>
<td>04 1E 05 1E 46 16 EF 16 F4 16 9D 22 9E 22 11 14 19 14 C6 14 B8 16 15 1E 44 1F 46 1F DB 1F 39 19 07 1E 08 1E 0A 1E 58 20 9F 22 D0 14 D2 14 A2 15 81 15 F2 17 45 18 46 1E 57 1B 0B 1E 9B 22 7C 13 E4 12 FE 12 A8 15 F4 15 D4 1D 4A 1E 4B 1E 0E 1E</td>
<td>These are the Main Deck by card indices. Every two bytes are one card. 80 bytes <=> 40 cards</td>
</tr>

<tr>
<td>03 00</td>
<td>This is the Extra Deck size. 03 00 = 0x0003 = 3</td>
</tr>

<tr>
<td>9C 22 10 1E 11 1E 00 00</td>
<td>Same as the extra deck, but only 3 cards this time with some empty space trailing behind</td>
</tr>


</table>