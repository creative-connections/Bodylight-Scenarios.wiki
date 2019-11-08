# Bodylight-Editor a repozitář kapitol a scénářů

Tato wiki funguje jako repozitář kapitol a scénářů virtuálního pacienta a využívá github wiki jako webový editor. 

Pro editaci existující kapitoly:
  * vyberte v pravém seznamu kapitolu (např. GasExchange.cs)
  * stiskněte tlačítko `Edit`
  * editujte
  * po dokončení stiskněte tlačítko `Save Page`

Pro vytvoření nové kapitoly:
  * editujte [Home.cs](Home.cs) (pro české) nebo [Home.en](Home.en) (pro anglické).
  * do existujícího seznamu přidejte odkaz na novou, ještě neexistující kapitolu jako nový řádek ve formě `[nazev kapitoly](nazev_souboru.cs)` např. `[Výměna plynů](GasExchange.cs)`. 
  * Příponu `.cs` používejte pro české texty. Příponu `en` pro anglické texty
  * tlačítkem `Save` uložte
  * klepnutím na odkaz nové kapitoly se otevře editační okno, editujte v syntaxy "Markdown". Další formy syntaxe budou zvažovány (Creole wiki, ...)

Aplikace Bodylight scenarios bere obsah stránek (Home.cs) a (Home.en) podle nastaveného jazyka a renderuje ho přímo do textového okna 
https://bodylight.physiome.cz/Bodylight-Scenarios/#/scenarios 

