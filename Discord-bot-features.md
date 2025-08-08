## 1. Slash commands

### 1.1 /deck <sharing_code> [options]
View cards from deck sharing code.

- sharing_code: Deck sharing code. The sharing code can get from the game/hoyolab.
> If you have shared your HoYoLAB account with the bot, this command can fetch the decks saved in your game.
> <img width="697" height="606" alt="image" src="https://github.com/user-attachments/assets/af2319d3-51c6-4b23-a8ee-a45b2f951f78" />

options:
- type: Decode deck code type. Default: `ImageGameBackground`.
  - img-game-background
  - img-simplest
  - img-genshincards
  - text
- validation_rule: Validation rule. Default: `Playable`.
  - Decodable
  - Playable
- lang: Language. Default: `en-us`.

## HoYoLAB


