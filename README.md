# Pokémon Versão Preta (Português, unofficial)

**Unofficial.** This is a conversion of **Pokémon Versão Preta 1.0**, the Portuguese translation of Pokémon Black by
**Elite dos Quatro Traduções**, into an [eidos](https://github.com/Project-Holon/eidos) mod. Elite dos Quatro made the
translation. They did not make this conversion and do not support it. Please do not ask them for help with it.

*Português: conversão não oficial da tradução Pokémon Versão Preta 1.0, da Elite dos Quatro Traduções, para um mod do
eidos. Problemas com o mod devem ser relatados aqui, não à equipe da tradução.*

For Pokémon White, use [OukilIl/versao-branca](https://github.com/OukilIl/versao-branca).

## Credits

- **Translation:** Elite dos Quatro Traduções,
  [Pokémon Versão Preta](https://e4t.com.br/downloads/arquivo/19-pokemon-versao-preta/)
  - Translators: Shokai, Gui96, Darkra, Kamikaze, JoeMeira
  - Reviewers: Hareon, FiLLiP, Jubs, Hentai-san
  - Graphics: Kosmus
  - Project lead: Shokai
- **Conversion to an eidos mod:** lucasliet, on the model of
  [versao-branca](https://github.com/OukilIl/versao-branca)
- **eidos's own interface in Portuguese:** the interface words by lucasliet, from
  [pokemon-bw-ptbr](https://github.com/lucasliet/pokemon-bw-ptbr) (`ui_text.txt` here). Elite dos Quatro did not make them.

## What the mod changes

- The game's text and the pictures that contain text, in Portuguese. This is Elite dos Quatro's translation.
- eidos's own interface, in Portuguese: the menus it draws itself, the hints, the Settings pages, the battle buttons, the
  style choice and the multiplayer screens. This is the other translation.

## Changes from the original

- The translation is a patch for the ROM. Here it is only the 869 game files that the patch changes, taken unchanged
  from the patched game.
- `dwc/utility.bin` is left out: the patch changes one byte of it and it holds no translation.
- The patch also changes 96 bytes of the DS program (`arm9`) and the ROM's icon and title. A mod cannot carry them. The
  code, going by the decompiled game's names, turns off the cartridge's anti-piracy checks (the sealed checks of overlay
  230 and the card's ID check); it holds no text. All the text and the pictures of the translation are in the files above.
- The interface words are pokemon-bw-ptbr's, with a few lines changed for this mod. The battle button says `BATALHAR`, as
  the game's own battle menu does (it said `LUTAR`). The party screen's button says `SAIR` (it said `SAÍDA`). `Clear saved
  data` is `Apagar dados salvos`. The region's map is `Mapa da Região`, the host of a game is always `anfitrião`, and a
  few other words were corrected. One label of eidos 0.3.0 was added.

## Needs

- eidos and Pokémon Black. On Pokémon White the mod is not for that game and is not loaded.
- Tested with the English version of Pokémon Black, on eidos 0.3.0 for Linux, with the mod folder copied into the
  profile: the first start (the style choice, the battle assets), the title menu, the start of a new game, the field
  menu, the party, the summary, a wild battle, the bag, every Settings page and the multiplayer name screen. The whole story was
  not played, the mod was not installed through the game's mod manager, and no other platform was tried.

## Known limits

- In eidos 0.3.0 the Settings row "Clear saved data" stays in English. Its label begins with spaces, and a mod's
  interface words cannot match such a label: `engine/ui/ui_lang.c` trims a line's key when it loads it and compares the
  whole label when it looks it up.
- In eidos 0.3.0 the summary's EV page ends with `Esquerda 508`. The interface has one label, "Left", for the direction
  and for the EVs left, and the direction's word is the one the Settings page needs. The same page shows `TOT` in English:
  eidos draws it without the translation.
- In eidos 0.3.0 the Bag's tabs have a fixed width, and the game's own word `MEDICAMENTOS` runs a little past its tab.
- The translation was written with the male player in mind, as its authors say on
  [their project's page](https://e4t.com.br/projetos/projeto-preto-branco/informacoes-projeto-pokemon-preto-branco/).

## License

- The translation (the game files under `mod/a/`) is under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt_BR),
  as its authors state in the file that comes with it, and so is this conversion of it ([LICENSE](LICENSE)).
- The interface words (`mod/ui_text.txt`) are by lucasliet, under the MIT License ([LICENSE.ui_text](LICENSE.ui_text)).

Neither covers the game.
Pokémon is a trademark of Nintendo, Creatures Inc. and GAME FREAK inc.; this project is not affiliated with or endorsed
by them.
