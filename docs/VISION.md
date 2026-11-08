# Telv: Vision
Last updated: 2026-12-06 · Status: approved (2026-12-06)

## One sentence
A mobile deck-building roguelike where you flip a Turkish coffee cup, arrange the grounds' symbols into a reading, and build a run of combos for a line of customers. (README.md:3-5)

## Pillars (priority order; the higher one wins a conflict)
1. **The cup feels alive.** A dim table, steam, candlelight and coffee-grounds texture make every reading feel like a ritual, not a spreadsheet. "What will sell Telv is the atmosphere of the cup." `[firm]` (ROADMAP.md:44, :47; user 2026-12-06)
2. **One more hand.** Discovering how symbols combine in the reading order is the hook; a failed run should end with "one more try". `[flexible]` (ROADMAP.md:20; README.md:3; ideas/15-telv.tr.md:30-31, :52)
3. **Reading is storytelling, warm and funny.** Combos and the journal carry fortune-telling culture, so a good reading says something, not only scores; the tone is warm and humorous, never mystical kitsch. `[flexible]` (README.md:4; ideas/15-telv.tr.md:48; inferred as a pillar)
4. **Fair and calm.** Quick to learn, never pushy; nothing sold gives power, ads stay rare. `[flexible]` (store-listing.md:64; ROADMAP.md:87-88; inferred as a pillar)

## The finished game (1.0)
- Portrait mobile game for iOS and Android, released together. `[firm]` (ROADMAP.md:28, :113)
- Offline, no account, TR and EN. `[firm]` (store-listing.md:62, :107; ROADMAP.md:90, :92)
- Day loop: 8 customers then the Headman; losing the Headman ends the run. `[firm]` (04-economy.md:16, :19; 00-core-loop.md:54; user 2026-12-06)
- The Headman has a special mechanic at 1.0. `[flexible]` (04-economy.md:82-85; user 2026-12-06)
- MVP content: 24 symbols, 37 combos (31 pairs, 6 triples), 10 charms, 5 customer archetypes, 3 fortune-tellers. `[flexible]` (ROADMAP.md:14-15, :36, :59, :72)
- A run lasts 20-40 min on a loss; average session at least 15 min. `[test]` (ROADMAP.md:74, :102; simulation gave about 12.9 min)
- Art: flat gold linework, midnight blue and gold, vector folk art. `[firm]` (ROADMAP.md:47)
- Monetization: 2 rewarded-ad spots (LevelPlay), cosmetic-only IAP. `[firm]` (ROADMAP.md:87-88)
- 1.0 stays fully offline; the weekly seed with a leaderboard moves to v2, with seasonal deck packs and v2 bosses. `[flexible]` (ROADMAP.md:114-117; user 2026-12-06)

## Never
- Selling power; IAP is looks and variety only. (ROADMAP.md:87, :115)
- More than 2 ad spots. (ROADMAP.md:88)
- Growing the MVP scope for speed. (ROADMAP.md:127)
- Children's store categories. (store-listing.md:118-119)
- A "mystical kitsch" tone. `[flexible]` (ideas/15-telv.tr.md:48)
- Text baked into AI store art, or AI-made fake interfaces as screenshots. (store-visual-prompts.md:70-74, :94-95)

## Open questions
- Time pressure while dragging symbols? (00-core-loop.md:77-79; decided by: prototype)
- Fixed or variable symbol count per cup? (00-core-loop.md:80-82; decided by: prototype)
- Can unused symbols be left out of the reading? (00-core-loop.md:83-85; docs lean "no")
- Does unspent gold carry over? (04-economy.md:79-81; decided by: data)
- Rewarded-ad second chance economy (04-economy.md:86-88; decided by: user)
- Real human playtest result: is it fun? (ROADMAP.md:17, :20; decided by: prototype)
- A Steam version, premium at about $9.99, as the original idea planned? Decide after the mobile launch. (ideas/15-telv.tr.md:7, :11-12; decided by: user)
- Retention targets D1 35%, D7 12% and analytics without a backend (ROADMAP.md:91, :102; decided by: data)

## Change log
- 2026-12-06: first draft extracted from ROADMAP, design docs and store listing.
- 2026-12-06: approved by the user in one batch, with the recommended answers to the open questions.
