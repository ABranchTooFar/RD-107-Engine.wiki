## View

Controls the screen scrolling, loading/unloading objects, and updating the background nametables and attribute tables.

## Agents

Agents are game elements that are part of the foreground and move or interact with the environment. They are made up of attributes in zero-page and group of tiles in the PPU.

e.g. Goombas in Super Mario Bros.

## Objects

Objects are game elements that have minimal interactions with the environment and are part of the background. They primarily move only when the screen scrolls. They may have collision attributes in zero-page and the tiles are defined in the background layer in the PPU.

e.g. Bricks in Super Mario Bros. (Although they do switch to an agent object when hit!)
