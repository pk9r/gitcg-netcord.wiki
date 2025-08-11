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

## 2. Card code discord channel

You can use the bot in a Discord channel to decode card codes. Simply send a message with the card code, and the bot will respond with the decoded card information.
> <img width="868" height="642" alt="image" src="https://github.com/user-attachments/assets/b7015f16-ac20-4413-b25a-a0f7614da039" />

## 3. HoYoLAB

The bot can also interact with HoYoLAB to fetch user data and game information. You can link your HoYoLAB account to the bot for a more personalized experience.
