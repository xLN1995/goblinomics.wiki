Open the settings with a right-click on the minimap button, from the Settings tab at the bottom of the main window's sidebar, or through Esc > Options > AddOns > Goblinomics (that one just has a button that opens the real settings). Every option has a short explanation right under it, so this page only covers the ones people ask about.

The sections are listed on the left. When you switch off a module, its section disappears.

### General

- **Show minimap button.**
- **Language.** Automatic follows your game client. You can also force English, or any other language that has translations. It takes effect after a UI reload.
- **Window scale**, from 80 % to 150 %.
- **Sound channel** for all Goblinomics sounds (Master, SFX, Music, Ambience, Dialog). If the level-up sound is too loud, put it on a channel you keep quieter.
- **Mark speculative items in bags and bank.** On by default. Only there with TSM, see below.
- **Modules.** One switch per module and connector. Switching one off takes effect immediately: it stops tracking and vanishes from the window, the dashboard and the settings. Its data stays, so switching it back on picks up where it left off (minus whatever happened in between).
- **Setup wizard**: runs the first-time setup again.
- **Print core events to chat.** A debugging aid. It's noisy. You'll only want this if I ask you for it.

### Prices

- **Preferred market source**, TSM or Auctionator, if you have both. The other one fills in items the first doesn't know.
- **TSM price sources** for three things: the market value (`DBMarket` by default), the destroy value (`Destroy`), and the sale rate (`DBRegionSaleRate`). Any TSM price source name or custom price string works. Goblinomics checks it with TSM before saving.
- **Speculative below sale rate**, 5 % by default. Items that sell less often than that are counted as speculative. This needs TSM's sale rate, so without TSM the option is hidden.
- **Speculative from (gold per item)**, 1000 by default. Cheaper items are never speculative, no matter how rarely they sell, so the list doesn't fill up with junk. Also hidden without TSM.
- **Price sources** lists what's connected. If TSM is installed but the desktop app hasn't delivered auction data, you'll see a warning here.

### Vault

- **Show the Jealousmeter window** and **Lock the Jealousmeter window**: Gallywix in his own little window next to the main window.
- **Sound on level-up.**
- **Fresh for (hours)**, 6 by default, and **Aging up to (days)**, 3 by default. See [[Vault and Jealousmeter|Vault-and-Jealousmeter]] for what that means.

### Ledger

- **Mail rules**: give matching mail its own category and tag, matched on subject or sender.
- **Remembered trade partners**: the players whose trades get a pre-filled category. Remove them here.

### Gatherer

- **Notify about loot from value (gold)**, 2,500 by default, 0 turns it off. Farms can override it.
- **Highlight sound** and **Sound for mounts and legendary items**.
- **Auto-pause after (minutes without loot)**, off by default.
- **Lock the HUD.**
- **Watchlist**: add an item by ID or link, the same item again removes it. You can export and import the list as a string here too.

### Workshop

- **Keep craft details (days)**, **Open stock for (days)**, **Concentration value over (days)**. 90, 90 and 30 by default. See [[Workshop]].
- **Notify at concentration**, 1000 by default. A notice comes when a character reaches it.
- **Toast while playing**, **Chat line at login**, **Line in the minimap tooltip**, all on by default.
- **Characters**: switch one off and it's left out of concentration and cooldowns.
- **Market**: **Warn at a price drop of (%)**, 15 by default, plus **Toast on a price drop** and **Price drops in chat at login**, both on. See [[Workshop]].

### Import and Account link

These two load only when you click them. See [[Importing history|Importing-history]] and [[Linking accounts|Linking-accounts]]. They can't be loaded in combat, so open them afterwards.
