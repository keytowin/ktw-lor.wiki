# Screen IDs (version 0.9)
Each screen has a way it can be identified. Here are sources where it can be identified:
## Game Log File
Located at %LocalAppData%\Riot Games\Legends of Runeterra\Logs; lines that contains the screen identifier are typically similar to `[NavigationProtocolHandler] Opening URI BaconURI [bacon://MainMenu/home]: Screen = mainmenu, Segments = {home}, Arguments = {} with LoadSceneMode Single`
## Positions Endpoint
While running, a web server is up that will provide game data formatted in JSON. Going to `http://localhost:21337/positional-rectangles` the "GameState" variable will either be set to:
* InProgress - if a game is running and the gameplay screen is the current screen
* Menus - if a game is not running
`"GameState":"InProgress"`
## Menus
* Home
  * Set your player icon
  * Quests
  * Weekly Vault
* Play
  * vs Player
    * Deck Details
      * Loadout
        * Select your board
        * Select your guardian
  * vs AI
    * Deck Details
      * Loadout
        * Select your board
        * Select your guardian
  * Expeditions
    * ??
  * Tutorials
    * Tutorial Details
      * Splash Screen (has Play Now button)
* Collection
  * Decks
    * New deck > Edit Deck
    * Import deck from clipboard
    * Deck import failed: invalid deck code
    * Manage deck
      * Share deck
      * Delete this deck?
      * Edit Deck
        * Cost ramp
        * Region flyout
        * Filter flyout
        * Card details
          * Card art
  * Cards
    * New deck
    * Regions flyout
    * Filter flyout
    * Card details
      * Card art
  * Boards
    * Board details
  * Guardians
    * Guardian details
* Rewards
  * Change Region - Select Your Region

## Gameplay
* Gameplay Screen
  * Card Details
    * Base Stats
    * Card Art
* Post Game Rewards Screen