# TabSwap

A tiny Mac utility that swaps **Cmd+Tab** and **Ctrl+Tab**, so switching browser tabs is as easy as switching apps.

**[Download TabSwap.dmg](https://github.com/arnavpodichetty/tabswap/releases/latest/download/TabSwap.dmg)**

| You press | You get |
|---|---|
| Cmd+Tab | Next tab (Ctrl+Tab) |
| Cmd+Shift+Tab | Previous tab (Ctrl+Shift+Tab) |
| Ctrl+Tab | App switcher (Cmd+Tab) |
| Ctrl+Shift+Tab | App switcher, backwards |

Both switchers work like the real thing: keep holding the key and tap Tab to move through
the list, then let go to pick. In browsers that order tabs by most recently used (Arc, or
Zen and Firefox with that option on), hold Cmd, tap Tab to go further back, and release Cmd
to jump to that tab.

**Zen and other Firefox-based browsers** (Firefox, Floorp, LibreWolf, Waterfox) only pick a
tab when Control is let go, so in those browsers TabSwap holds a stand-in Ctrl key from your
first Cmd+Tab until you release Cmd. Until you let go, Cmd shortcuts in that browser act as
Ctrl shortcuts (for example, Cmd+W sends Ctrl+W).
