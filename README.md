# BG3 Character (Sub-)Class Creator + Mod Builder <sub><sup>(BG3CCSCCMB<sub><sup>(???)</sup></sub>)</sup></sub>

\~Un.official\~ \~\~\~fan\~\~\~ tool. xd \~:>\~ <br>
<sup> <sub> (I.e., not affiliated with Larian Studios, etc., etc.) </sup> </sub>

A local toolkit for:
- Building Baldur's Gate 3 (BG3) classes and subclasses, based on BG3's own data (e.g., your game compy's available spells, passives, boosts, selection lists)
- Exporting it as a 'mod folder'.
  - This can then e.g., be: <br>
    &#8618; Packed into a '.pak' file with the [Baldur's Gate 3 Modder's Multitool](https://gitlab.com/ShinyHobo/bg3-modders-multitool/-/releases), <br>
    or: <br>
    &#8618; Edited further in the official [Baldur's Gate 3 Toolkit](https://steamdb.info/app/2934770/info/).

## Tool's Functionality / Implementation(s)

- A PowerShell server:
  - Serves the UI,
  - _Reads_ (+ does **not** _modify_) your local present BG3 game files.
    - E.g, i.e., the tool ships _**no**_ game data (everything should be read at runtime from your own installation). 

### Origin / Acquisition of the available Data (e.g., subclasses, spells, abilities, etc., from BG3's Updates, DLCs, Patches …)

- On startup, the tool reads the installed BG3 game's data files.
  - The BG3 game files are oganized as Data Layers (sequenced + overwriting 'lower' layers respectively / according to the(ir) sequence):
    - 'Shared': Base Game (Klassen, Level 1–5, Grundzauber)
    - 'SharedDev'	Ergänzungen, u. a. Level 6–12 und weitere Klassen-Daten
    - 'Gustav' / 'GustavDev'	Hauptspiel: weitere Zauber/Passive und Änderungen
    - 'GustavX':	Patch 8: 12 neue Subklassen (u. a. Hexblade, Bladesinging, Death Domain, Swashbuckler)

(Currently not loaded: 'Honour' / 'HonourX' (ändern nur Werte im Ehrenmodus) und die Hotfix-Archive (enthalten nur Story/Oberfläche, keine Klassendaten). Welche Schicht einen Eintrag liefert, steht in der Bibliothek unter „Quelle“. Ein geklonter Entwurf ist eine Momentaufnahme: ändert ein späterer Patch die Original-Klasse, übernimmt sich das nicht in deinen Klon.




Layers are applied in the game's own order; later layers override earlier ones:
`Shared → SharedDev → Gustav → GustavDev → GustavX`. Honour-mode layers and hotfix archives are intentionally not loaded.
Names and descriptions come from the game's English localization.
