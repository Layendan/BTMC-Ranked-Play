# BTMC Ranked Play  
  
- Won’t be talking about features already planned like leagues/tiers, higher elo rebalancing, user tagging, group matches, spectating…  
- Will be mostly talking in the context of standard. Not having mania/taiko/ctb in mind  
- Points will be in order of my perceived immediate importance  
  
—————————————————————————————————————————————  
  
# New player experience issues  
- When first playing the mode, your environment changes way too much way too quickly  
    - Prevents the system of having a good grasp of player skill until they play a lot of games  
    - Players are disoriented and have unfun games  
    - Players feel as if they’re not given a fair chance to prove their skill  
  
## Placement matches  
* Sigma is too high for new players  
    * Early games have extremely wide elo swings  
* pp =/= elo, hence current conversion is not enough  
* Playfield changes too much compared to inspirations  
    * As if pieces got added/removed from chess  
    * Playfield got wider/narrower in tetris  
  
### Placements breakdown  
* Solo  
* 3 card hand  
* Win/lose against map  
* Unpicked cards are not discarded  
* New card uses new elo  
  
### Benefits of placements  
* Reduces sigma without wildly varying playfield  
* Quick experience so players can queue up quickly  
* Creates expectations and teaches new players about the mode  
* Rounds > hand size forces testing on adj elo  
  
—————————————————————————————————————————————  
  
# Balancing  
- Two methods of balancing  
    1. Encouraging player’s choices  
    2. Restricting player choice  
  
## Score scales differently between different skillsets  
* Encourages playing different skillsets/maps  
* Aim tends to score very close  
    * Picking aim does not deal as much damage as it should  
* Speed/Reading tend to score very far apart  
    * Picking speed or reading more damage than it should  
* A player 2x better than their opponent deals less damage than an opponent that is 2x better at speed  
    * Aims to deal damage based on actual difference of player’s skills at a each skillset rather than how score calculates the difference  
  
### Per-map multipliers breakdown  
* Use stddev of last 50 scores to standardize damage  
* If 100k damage expected per round  
    * <100k stddev = buff map multiplier  
    * >100k stddev = nerf map multiplier  
  
### Benefits of per-map multipliers  
* Standardizes damage across different skillsets  
    * If a player is 2x as good as their opponent at aim/speed deal 100k damage  
* Objective to current player base skill level  
* Could be used to also buff long maps/nerf shorter maps  
* Damage fits closer to player expectations  
  
### Limitations of per-map multipliers  
* Works best with dmr for a consistent 550k score baseline  
* Must be shown on card before picked so that players are aware  
##   
  
## Pool Issues at low elos  
* Many low quality maps/unfun maps due to “filler” spread diffs  
    * Not necessarily low ar  
* Player expectations are different  
    * Less competitive  
    * Shorter maps  
    * Closer to multi lobbies  
* Subjective: ~5*+ maps are generally higher quality (pre-sr_adj)  
    * 5*+ maps represent 40% of the pool (5965/14937) (as of 7/27 and 5/2)  
    * 1450 elo has a non-zero possibility of getting bad quality maps, but overall fine (1450 elo = 5.2* pre-dmr)  
        * 1450 elo is top 24% (28637/118486) (as of 7/27)  
    * 1600+ elo is where pools are mostly good quality maps (1600 elo = 6* pre-dmr)  
        * 1600 elo is top 11.5% (13598/118486) (as of 7/27)  
    * ~75% of players are playing on maps of generally “lower” quality  
    * 1382 adj_elo avg map density (map elo with dmr) (as of 5/2)  
### ![Pasted Graphic.png](Attachments/46C45198-5EF5-4AF6-9AEB-1D7BD37BFB6B.png)  
```
as of 7/27/2026 (all FA ranked maps, also includes maps 5+ min and -1 min)

```
![image.png](Attachments/832FCDB3-AB8F-4899-80A9-893EAF7C9214.png)  
```
as of 5/2/2026

```
![sbdghrtzerth.png](Attachments/05198583-ADF3-4447-B49F-64A39D512BE0.png)  
```
as of 5/2/2026
System takes a band on the y axis (horizontal band) to generate pools, x axis represents original sr
Points on the left of the red line = lower sr maps buffed by dmr
Points on the right of the red line = higher sr maps nerfed by dmr

```
![warjhnwan.png](Attachments/E260CC97-39C9-4B0C-A1A0-6169B18F36E1.png)  
```
as of 5/2/2026 (original sr to adjusted sr comparison)

```
  
### Separate Pools Breakdown  
* Elos 1600+ currently have good pools (keep as is with competitiveness in mind)  
* Elos -1600 should have different scaling than current (improve player enjoyment)  
* **Restricting player choice **(filter out low quality maps / reduce their impact on player experience):  
    * Removing longer maps (3:30+ min)  
        * RFC since shorter maps have more “filler” spreads  
        * Single diff 3* maps are good quality (must be 5+ min)  
    * Boosting appearance rate of high click-per-impression (CPI) maps  
    * Widening range of beatmaps to include higher elo maps  
        * Similar to your proposal for higher elos also including lower sr maps  
    * Deck building (next point)  
  
### Benefits of separate pools  
* Similar to other games where top 10% focuses on competitiveness and stays a fun game for the less competitive players  
* Removes/decreases those two big bars on player distribution  
    * Players quitting after losing one map  
  
  
## Deck building  
* Only meant for lower elos < 1400-1600  
  
### Deck building breakdown  
* Each player creates a deck of up to 10 cards before queueing  
* Those 10 cards are then added to the total pool of 50 cards (increasing up to 70)  
    * Average of a bit below 1.5 of your card seen per game  
  
### Benefits of deck building  
* Increase playfield consistency which is lacking for lower skilled players  
  
—————————————————————————————————————————————  
  
# Strategy  
- Currently there is very little strategy  
    - Min-maxing damage with multiplier  
    - Discarding bad maps / keeping good maps  
- Allows for players to improve by studying without playing  
    - Ranked play lacks this aspect that every other competitive game has  
        - Chess, tetris, fighting games…  
    - Learn outside of the game  
    - Apply what you learned concepts when playing  
- Adds another dimension of skill to the gamemode  
- Incentivizes video content to teach players  
  
- Important to keep ideas simple to understand  
- Strategy should be give and take  
    - Reward for a cost, limitations…  
  
- I will not talk about action cards since smoogi has mentioned that you were moving away from them  
    - (Though I feel if done right could be good for health of the game)  
  
## Hand discard  
* Currently you accrue currency in the form of damage multipliers  
* Spend that currency to gain an advantage  
  
### Discard breakdown  
* Spend currency  
    * Unavailable first two rounds  
    * Lose 1x damage multiplier rounds 3-4  
    * Lose 2x damage multiplier rounds 5+  
* Discard your hand and draw 5 new cards  
* You get to play one of the cards right after drawing them  
  
### Benefits of hand discard  
* Comeback mechanic that relies on luck (getting the card you need at the end)  
* Penalizes players that are not well rounded (lower overall damage multiplier)  
* Rewards well rounded players (higher damage multiplier than opponent or has more currency to find kill card)  
* Helps with minimizing problems with “bad maps” at lower elos  
  
### Alternate costs  
* Skipping a turn instead of spending multipliers (doesn’t scale well endgame)  
* Spending health to discard (almost guaranteed loss / too high of cost)  
