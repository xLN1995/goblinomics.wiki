Most crafting calculators tell you what a craft *would* cost if you bought every reagent right now. That's useful before you craft. Workshop answers the question afterwards: what did this craft actually cost me, and what did I make when it sold?

### What a craft remembers

Every time you craft, Workshop writes down the recipe, the quality you got, how many items came out, and each reagent that went in, with its cost at that moment. The cost of a reagent is worked out like this:

- **Bought reagents** cost what you paid. When you buy herbs on the auction house or thread from a vendor, the Ledger reports the purchase and Workshop keeps it as a purchase lot. Crafts use the oldest lots first, across all your characters. Purchases older than 14 days no longer count, because by then the items may have been mailed around, sold or destroyed.
- **Intermediates you crafted yourself** count at their own craft cost. If you make your own ingots and then use them in a sword, the sword costs you what the ingots cost you to make, not the ingots' market price.
- **Everything else** (farmed stuff, old stock) counts at the market price at the time of the craft. If there's no market price, the disenchant or milling value, then the vendor price.

Without the [[Ledger]] module there are no purchase lots and everything counts at market price.

If CraftSim is installed, Workshop also stores its cost estimate for the craft and uses it as a fallback when none of the reagents has a price of its own.

### Multicraft, resourcefulness, concentration

**Multicraft** simply means more items came out of the same reagents, so the cost per item goes down. Nothing to configure.

**Resourcefulness** returns count as saved cost at their full value. The recipe page shows how much resourcefulness saved you per craft on average.

**Concentration** gets its own number: what one point of concentration is worth to you. For each concentrated craft, Workshop takes the value of the quality you reached, subtracts the value of the quality below, and divides by the concentration you spent. Per profession it averages that over the last 30 days (adjustable). The summary shows your best recipes by gold per concentration point, which is a handy way to decide where your concentration should go this week.

### Profit

Crafted items become lots too. When you sell one on the auction house, the sale is matched against your oldest crafted lot of the same item, and the difference between the net sale price and the craft cost is your realized profit. Items you bought and resold don't show up here; only things you crafted.

The Workshop tab has a list on the left: Summary, Orders, Salvage, then your recipes sorted by realized profit. Click the `+` next to a recipe to split it by quality. A recipe page shows profit, number of crafts and sales, average cost, average revenue, margin, the cost breakdown per reagent (including which share you bought), and a history of crafts and sales. Filters on top narrow it down by period, profession and character.

Unsold crafted items are your **open stock**, shown on the summary with their cost and their current market value. After 90 days an unsold item leaves the open stock, but if it sells later, the sale still counts.

Realized profit needs the Ledger, because the Ledger is what reports auction house sales.

### Crafting orders

Fulfilled orders are counted separately. Profit is the commission (tip minus the consortium's cut) plus any reward items from NPC orders at market value, minus the reagents *you* put in. Reagents the customer provided are left out, whatever quality they sent.

If an order shows an own cost that shouldn't be there (you used reagents that were effectively free to you, say), right-click it and count it without own cost.

### Salvage

Milling, prospecting, crushing and the like are tracked per salvaged item: how many operations, what went in, what it cost. The profit is counted on a cash basis. What the yield brought in (sold on the AH, or used in your own crafts at its cost share) minus everything it cost. That means a fresh batch of milling shows a loss until you actually sell or use the pigments. The value of the unsold yield at market price is shown next to it so you don't panic.

### Retention

Settings > Workshop has three numbers:

- **Keep craft details (days)**, 90 by default. Older crafts and sales are folded into totals per recipe, so the all-time numbers stay correct.
- **Open stock for (days)**, 90 by default.
- **Concentration value over (days)**, 30 by default.
