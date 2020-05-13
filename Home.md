# WIKI scénářů, repozitář kapitol a scénářů

**POZOR - toto je prototyp.** pro porovnání mezi GITHUB WIKI repozitářem a GITHUB repozitářem.
  * GITHUB WIKI - nadstavba nad existujícím repozitářem, dobré pro dokumentaci, přímo edituje WIKI (možno zvolit formát, Markdown, Creole wiki, MediaWiki, ...), renderování možno přímo v externí aplikaci viz https://bodylight.physiome.cz/Bodylight-Scenarios/#/scenarios 
  * GITHUB - zdrojové kódy, možno editovat Markdown, více svobody a zodpovědnosti, renderování v externí aplikaci může být omezeno politikou CORS (není otestováno)

Tato wiki funguje jako repozitář kapitol a scénářů virtuálního pacienta a využívá github wiki jako webový editor. 

## Pro editaci existující kapitoly:
  * vyberte v pravém seznamu kapitolu (např. GasExchange.cs)
  * stiskněte tlačítko `Edit`
  * editujte
  * po dokončení stiskněte tlačítko `Save Page`

## Pro vytvoření nové kapitoly:
  * editujte [Home.cs](Home.cs) (pro české) nebo [Home.en](Home.en) (pro anglické).
  * do existujícího seznamu přidejte odkaz na novou, ještě neexistující kapitolu jako nový řádek ve formě `[nazev kapitoly](nazev_souboru.cs)` např. `[Výměna plynů](GasExchange.cs)`. 
  * Příponu `.cs` používejte pro české texty. Příponu `en` pro anglické texty
  * tlačítkem `Save` uložte
  * klepnutím na odkaz nové kapitoly se otevře editační okno, editujte v syntaxy "Markdown". Další formy syntaxe budou zvažovány (Creole wiki, ...)

## Pro přidání obrázku, bjp aplikace
naklonovat wiki na svůj počítač
```
git clone https://github.com/creative-connections/Bodylight-Scenarios/wiki/
```
přidat soubor do repozitáře např. myobr.png
```
git add myobr.png
git commit -m "image added" 
```
A potvrdit, protlačit to do githubu
```
git push
```
## Po změně

Aplikace Bodylight scenarios bere obsah stránek (Home.cs) a (Home.en) podle nastaveného jazyka a renderuje ho přímo do textového okna, stačí reload pro obnovu
https://bodylight.physiome.cz/Bodylight-Scenarios/#/scenarios 

