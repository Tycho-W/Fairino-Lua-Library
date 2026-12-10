**NEDERLANDS**
# FAIRINO Lua Library

Een Lua-bibliotheek voor FAIRINO-robotcontrollers, ontworpen om het programmeren in Visual Studio Code eenvoudiger en efficiënter te maken.

**Doel:**

Deze bibliotheek bevat functiedefinities en documentatie voor FAIRINO-robotcommando's. Hierdoor kun je Lua-programma's schrijven met ondersteuning voor IntelliSense, automatische aanvullingen, parameterinformatie en documentatie bij functies.

Het doel is om het programmeren van FAIRINO-robots eenvoudiger te maken en fouten bij het gebruik van robotfuncties te verminderen.

**Functies:**
- Functiedefinities voor FAIRINO-robotcommando's.
- IntelliSense en automatische codeaanvulling.
- Parameterinformatie tijdens het schrijven van functieaanroepen.
- Documentatie bij functies door er met de muis overheen te bewegen (hover).
- Beschrijvingen van parameters en programmeervoorbeelden.

**Projectstructuur:**

Bewaar je robotprogramma's in de map *Fairino Code*.

```text
Project/
├── library/
│   └── FAIRINO functiedefinities
├── Fairino Code/
│   └── Jouw cobotprogramma's
└── .vscode/
    └── settings.json
```

- `library/` bevat de functiedefinities die Visual Studio Code gebruikt voor codeaanvulling en documentatie.
- `Fairino Code/` is de map waarin je jouw FAIRINO Lua-programma's maakt en beheert.
- `.vscode/settings.json` bevat de benodigde editorinstellingen voor het gebruik van de bibliotheek.

**Gebruik:**
- Clone of download deze repository.
- Open de volledige projectmap in Visual Studio Code.
- Maak je FAIRINO Lua-programma's aan in de map `Fairino Code/`.
- Gebruik automatische codeaanvulling en parameterinformatie tijdens het programmeren.
- Beweeg met je muis over ondersteunde functies om de bijbehorende documentatie te bekijken.

**Belangrijk:**

Deze bibliotheek biedt uitsluitend ondersteuning tijdens het programmeren in de editor. Het is geen vervanging voor de officiële FAIRINO-controllerdocumentatie.

Controleer je programma's altijd en test ze zorgvuldig voordat je deze op een fysieke robot uitvoert.

**Compatibiliteit:**

Ontworpen voor gebruik met FAIRINO-robotcontrollers en Visual Studio Code in combinatie met de extensie Lua Language Server.

Extensie: https://marketplace.visualstudio.com/items?itemName=sumneko.lua

**Bijdragen:**

Suggesties, correcties en aanvullende functiedefinities zijn welkom. Bijdragen helpen om de bibliotheek verder uit te breiden en de documentatie te verbeteren.




**ENGLISH**
# FAIRINO Lua Library                

A Lua library for FAIRINO robot controllers, designed to improve code development in Visual Studio Code.

**Purpose:**                                 
This library provides function definitions and documentation for FAIRINO robot commands. It helps you write Lua programs with IntelliSense, autocomplete, parameter hints, and hover documentation.
The goal is to make FAIRINO Lua programming easier and reduce errors when using robot functions.

**Features:**                        
- Function definitions for FAIRINO robot commands.
- IntelliSense and autocomplete.
- Parameter hints while writing function calls.
- Hover documentation with parameter descriptions and examples.

**Project Structure:**                    
Keep your robot programs in the `Fairino Code` folder.

```text
Project/                            
├── library/                                                            
│   └── FAIRINO function definitions                                
├── Fairino Code/                                                
│   └── > Your cobot programs                                    
└── .vscode/                                    
    └── settings.json                                
```

- `library/` contains the function definitions used by Visual Studio Code for code completion and documentation.
- `Fairino Code/` is where you create and maintain your FAIRINO Lua programs.
- `.vscode/settings.json` contains the editor settings required for the library.

**Usage:**                                
- Clone or download this repository.
- Open the project folder in Visual Studio Code.
- Create your FAIRINO Lua programs inside the `Fairino Code/` folder.
- Use autocomplete and parameter hints when writing robot commands.
- Hover over supported functions to view their documentation.

**Important:**                    
This library provides editor support only. It does not replace the official FAIRINO controller documentation.
Always verify your programs and test them before running them on a real robot.

**Compatibility:**                    
Designed for use with FAIRINO robot controllers and Visual Studio Code with the Lua Language Server extension. ( https://marketplace.visualstudio.com/items?itemName=sumneko.lua )

**Contributions:**                
Suggestions, corrections, and additional function definitions are welcome. Contributions can help expand the library and improve its documentation.
