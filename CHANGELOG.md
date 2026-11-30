# Changelog

## v140
- Online: falls back to the older webkit-prefixed WebRTC name if the browser only has that one
- iPhone/iPad: when WebRTC is missing, the message says why (Lockdown Mode or an old iOS). Every iOS browser, Chrome included, runs on Safari's engine.

## v139
- Phones: Create Fighter works by touch. Tap a row and use its ◀ ▶ buttons, or tap a bag item to wear it.
- Inventory has on-screen buttons: equip / take off, scrap, upgrade, scrap all base, sort, next page
- Skill trees: tap a skill to select it, then tap it again to spend a point. Reset asks for a second tap.
- Create Fighter no longer shows the overlay buttons, and has its own BACK button
- Clearer message when the browser cannot play online (in-app browsers without WebRTC)

## v138
- Phones: a touch version of Settings. Each setting is a big card with ◀ ▶ buttons in a two-column layout, and changes save automatically.
- Phones: the CONTROLS tab (keyboard remapping) is replaced by a TOUCH tab with the menu overlay and vibration settings
- Phones: the menu overlay (BACK, MENU, arrow pad, OK) is off by default on every menu, because screens are tapped directly. It still shows in CREATE FIGHTER, which needs its action keys, and you can turn it on everywhere in Settings > TOUCH.
- Phones: the changelog, daily rewards and combo trial screens get their own BACK button

## v137
- Phones: the BACK, MENU and fullscreen buttons sit in the black side bars on wide screens, so they no longer cover titles, tabs or stats
- Phones: the menu D-pad and OK button are hidden by default (every screen can be tapped directly). Tap PAD (bottom left) to show them, and the choice is remembered.
- Character select: removed the duplicate PAGE buttons that covered the title

## v136
- First launch: no daily-reward pop-up covering the title and the story map tip (the gift badge still shows)
- First fight: the tip banner no longer stacks on top of the coach panel
- The story map tip closes when you leave the map, so it no longer covers the fight HUD

## v135
- Fix: title buffs applied in local 2-player versus. They now only apply against the CPU.
- Fix: a damaged progress save could break the home screen
- Fix: the Season Star achievement waited for the next fight to unlock
- The weekly event and rival flags now reset when you start Arcade

## v134
- New PROGRESS item on the home screen (the achievement bar), reachable by touch, keys and gamepad
- Stats tab: fights, wins, win rate, perfects, best streak and combo, story, survival, rivals, time played
- Titles tab: see every title and its buff, and equip one
- Free season pass: 30 tiers, XP from every offline fight, scrap and chest keys, a Season Star title at tier 30. A new season starts every 4 weeks.
- Weekly event: the arcade ladder with a rotating rule twist (moon gravity, glass cannon, rage, meter rush, sudden death) and rewards at 3, 6 and 10 wins
- Shadow Rival: fight a copy of your own built fighter. It gets tougher every time you win.
- 2 new achievements and titles (Mirror Breaker, Season Star)

## v133
- 17 achievements (wins, fights, perfects, streaks, combos, story, survival), each paying scrap
- The home screen always shows the nearest unfinished achievement with a progress bar (goal-gradient)
- Every achievement unlocks a title. Equip one by tapping the title box. Titles give small offline-only buffs: +damage, -damage taken or +scrap. Online stays fair.

## v132
- First fight coach shows the controls and ticks off each move
- START HERE pointer and a next-goal line on the menu
- First-time tips for the story map, loot, forge and daily gift
- Adaptive difficulty: the CPU eases off after losses in a row
- Welcome-back gift of 50 scrap after 3+ days away

## v131
- Online rooms: 8-letter codes from a secure random source. The public relay topic is a hash of the code, and the offer/answer is encrypted (AES-GCM) with a key derived from the code, so nobody watching the relay can read or fake it.
- Online: the opponent can only pick fighters from the select screen.
- Removed unused code and the 97 versioned copies of the game; a 404 page redirects old versioned links to the game.
- README restored (v127 to v130 had wiped it).

## v130
- Fullscreen button: webkit fallback; on iPhone (no fullscreen API) it shows how to Add to Home Screen.
- Story map: drag with finger or mouse to look at upcoming chapters; tap still selects.

## v129
- Mobile-style home screen: big STORY play button, 2x2 mode cards (Arcade, Online, Training, Create Fighter), and corner icons for Daily Rewards, Changelog, How to Play and Settings.
- The daily gift icon pulses with a ! when a reward is ready.
- Scrap, keys and level shown on the home screen; arrow keys move between items by position.

## v128
- Mobile nav buttons (OK, BACK, MENU, D-pad) restyled as neon glow buttons to match the game.

## v127
- Pixel-art images removed. Acid, water and lava, graveyard trees, lightning, the K.O. burst and skill tree icons are now drawn as glowing neon vector art to match the rest of the game.
- The asset sounds stay.

## v126
- Gear on the fighter and in icons uses real material colours (red headband, denim vest, steel knuckles...). Rarity colour is only the item border.
- Art from the GPL3/CC-BY-SA asset folder: acid sewer, harbour water and foundry lava textures on stages and the story map, withered trees in the graveyard, lightning on the Static boss, an explosion on K.O., skill tree icons.
- New sounds: thunder, water splash, gear equip and chest open.
- Credits in CREDITS.md.

## v125
- Story map: each act is painted as its own biome (Neon Rooftops, Blackout District, Sunken Sewers, Graveyard Shift, Neon Temple, Tidewater Pier, The Foundry, The Summit).
- Story, side mission and side boss fights take place on their act's stage.
- 3 new stages: Sunken Sewers, Graveyard Shift and Tidewater Pier.
- Each side boss has lore tied to its area, shown on the map and in its bio.

## v124
- Create Fighter: the title no longer overlaps the tabs, the equipment slots sit beside the fighter instead of over it, and the set bonus line no longer covers the bag.
- Skill trees: capstone text fits its box.
- Story map: act banners draw behind the nodes, and the hero stands clear of the side paths.
- The daily reward toast is shorter so it does not carry into fights.

## v123
- Side bosses each have their own gimmick: Armor Up, Static Field, Regrow, Grave Drain, Oni Fury, Riptide, Meter Theft or Obsidian Wall. Every gimmick is telegraphed with a warning ring 1 second before it fires.
- Below half HP a boss enters Phase 2: it speeds up and uses its gimmick more often.
- Skill trees have 6 nodes per tree: 60 ranks but only 49 points, and only one capstone in total, so builds are real choices.
- New skills: Critical, Execute, Thorns, Second Wind, Scavenger (more scrap) and Lucky (chest luck).
- Upgrade costs went up so scrap stays worth earning.
- Mobile: hold a D-pad arrow to repeat.

## v122
- New DAILY REWARDS menu: a 7-day login calendar (scrap, keys, an Epic+ item on day 7). Missing one day keeps your streak.
- 3 new daily quests every day (wins, chests, 3-star wins, custom fighter wins, side clears, supers, story, Survival). They reward scrap or chest keys.
- Spend chest keys to open bonus chests.
- Pity timer: at least one Epic+ every 10 chests and a guaranteed Legendary by chest 30, with luck rising after chest 20. The chest screen shows the countdown.
- Each consecutive win adds +5% chest luck, up to 10 wins. A loss resets it.
- Each week has a featured gear slot that drops more often.
- No real money, ads or paid streak savers.

## v121
- Create Fighter has a new INVENTORY tab showing every item (2 pages, sort by tier, slot or newest), with a detail panel comparing each item to the one you are wearing.
- Equip or take off items, scrap items (X) or every spare Base item at once (B), and spend scrap to upgrade an item one tier (U).
- Set bonuses for wearing 5 items of the same tier or better: Blue, Rare, Epic and Legendary. Legendary sets add a gold aura, and story foes and bosses get set bonuses too.
- Chests, side missions and side bosses give scrap.
- Each side boss has its own intro line. Boss rematches get tougher (+12% HP and +8% damage per clear, up to 5 clears). Side missions rotate their twist after each clear.
- Mobile: Create Fighter gets Scrap, Upgrade, Scrap Base and Sort buttons.

## v120
- Phones and tablets only: every screen outside a fight now has a navigation bar with BACK, MENU, a fullscreen toggle, a D-pad and an OK button.
- Extra buttons per screen: TAB and RESET in Create Fighter, side-fighter swap on the story map, page buttons on character select.
- Taps give a short vibration where the phone supports it.

## v119
- The story map is split into 8 acts of 7 chapters, with a banner for each act.
- Each act has a side mission off the path: Glass Jaw, Juggernaut, Rush Hour or Gear Thief. Each one guarantees a Blue or better drop.
- Each act ends with a side boss off the path (The Warden, Static, Mother Hydra, Gravedigger, Neon Oni, Riptide King, Forgemaster, Obsidian). The bosses are never playable. They wear Epic and Legendary gear and drop named Epic+ gear, Legendary on the first clear.
- Press C on the map to take side fights with your custom fighter.

## v118
- Six gear tiers: Base (white), Green, Blue, Rare (orange), Epic (pink), Legendary (gold). Old saves are converted.
- Every equipped item is drawn on the fighter in its tier colour: helmets, chest pieces, gloves, boots, charms.
- Create Fighter has equipment slots around the fighter and a bag grid for each slot.
- Skill trees for the custom fighter: Power, Guard and Tech, 1 point per level, with capstones at 10 points.
- The slot machine jackpot is Legendary now.

## v117
- Story is a level map: 56 chapter nodes on a winding path, up to 3 stars per chapter
- Create Fighter: choose a moveset, name and colours; starts weak and levels to 50 (about 1.7x HP and 1.6x damage at max); appears on page 2 of Character Select
- Gear: 5 slots, 4 rarities (common, rare, epic, gold), stat bonuses to HP, damage, defense, speed and meter gain
- Loot chest slot machine after every Story, Arcade and Survival win, with near misses that show the gold item you almost won
- Combo Trials give a gear reward
- Story opponents spawn with random gear, more and better later in the story

## v116
- The 14 newcomers get their own aerial specials, supers, ultimates, air moves, combos, idle poses, auras and move mechanics
- Story Book 2, NEW BLOOD: 14 new chapters, one per newcomer (56 total)
- Newcomers unlock when you beat them in Arcade or in their Story chapter; locked ones show up early in each Arcade run
- Select screen: 2 pages of 18 big cards (Q / E or arrows to flip)
- Survival: earn a random perk every 3 wins
- CPU learns if you attack low and crouch-blocks more
- Tips at the start of your first 12 fights
- Balance: HP retuned again; Kingpin fixed (an earlier tweak had buffed his damage)

## v115
- Balance pass from 1,190 simulated CPU fights: HP retuned for every fighter
- Playable Kingpin is slower with longer recovery (arcade boss still 165 HP)
- Biggest buffs: Kira, Titan, Kalari, Inês, Nadia, Kendo; biggest nerfs: Donna, Charcoal, Will

## v114
- Broken or interrupted throws now reset combo and juggle scaling
- Bomb, shock and echo pops can no longer hit downed, grabbed or invincible foes
- Clearing Arcade unlocks only the Kingpin; finishing Story unlocks everyone
- Chairman no longer fights the Kingpin twice in Arcade
- Fighters can no longer be pushed through the stage walls
- CPU decides once per knockdown whether to tech (was near-perfect)
- THE AUDIT is a proper Kingpin boss fight
- Arcade clears now announce newly unlocked fighters

## v113
- 14 new fighters, including Ciclón (Dominican Republic) and Morna (Cape Verde)
- 7 unlock by clearing Arcade (1 to 7 clears), 7 by reaching Story chapters
- Select screen fits 34 fighters

## v112
- 4 new heavyweight fighters: Mammoth, Anvil, Oda, The Chairman
- 10 new story chapters, 4 heavyweight boss fights
- Beat a heavy in Story to unlock them
- Arcade: 10 more bouts (18), heavies as mid-bosses
- Select screen fits 20 fighters

## v111
- 100 new mechanics on existing moves
- Bounces, splats, statuses, armor, crushes, bonuses
- Full list in MECHANICS.md
- Fix: grab moves now run their move effects

## v110
- 3 air juggle training drills
- Air Juggle, Air Chase, Air Grab

## v109
- Brutus: wrestler moveset
- Pit Driver command grab (special)
- German Suplex super
- Triple Powerbomb ultimate
- Flying Elbow Drop air special
- Grabs catch airborne foes in hitstun

## v108
- Tony: new monarch colours
- Tony's bio reworded

## v107
- Combo Challenge training mode
- CPU demos, then you try
- Timing grades D to S+
- Step practice, loop, slow-mo

## v106
- New fighter: Tony
- Rushdown boxer
- Unlocked from the start

## v105
- Instant Replay removed

## v104
- Ghost copies: ultimates only
- Changelog trimmed to TLDR

## v103
- No double body on K.O.

## v102
- Lighter shake and camera kick
- Shorter white hit flash
- Softer K.O. flash
- Fewer splats, trails, auras
- Full cut-in: ultimates only
- Hit-zone labels: Practice only

## v101
- Arcade: 8 bouts now
- Three new stages
- Gentler difficulty ramp

## v100
- Touch stick can dash
- Training menu BACK button
- Survival best always saved
- Mute silences vinyl crackle
- Fresh Training each time
- Boss music stays put
- Kingpin finale says FINAL BOUT
- Select screen Kingpin fix
- Fixes to v98

## v99
- Signature title-screen poses

## v98
- Practice can't K.O.
- No hits after K.O.
- Platform throws stay put
- Dash and block fixes
- No cancels from throws
- Crouch hits count as body
- Glass Cannon rounds shorter
- Online sync and safety fixes
- Pause on lost focus
- Gamepad menu fixes
- Corrupt save protection

## v97
- Hits scale with damage
- Camera kicks with hits

## v96
- Real ragdoll K.O.
- New K.O. screen
- 27 new R.I.P. captions

## v95
- K.O. sends loser flying
- New dash poses
- Fainter dash afterimages

## v94
- Block bubble on guard
- Better guard poses
- Blockstun keeps guard up

## v93
- New grab animations
- Thrown fighters tip back
- Better getting-up animation
- Shadows stay on floor

## v92
- Air attacks angle down
- Sweeps drop low

## v91
- Hit reactions match zone

## v90
- Kicks look like kicks
- Kicking leg drawn in front

## v89
- Small contact pops
- Burning fist on hit
- Smaller event bursts

## v88
- Head, body, leg zones
- Hurtbox viewer (key 0)
- Reach arc removed

## v87
- Real punches, straight arm
- Gloves sit on hands
- Big hit circles removed

## v86
- Props follow the hand

## v85
- Boxing stance
- Hip-driven strikes
- Limbs keep real length

## v84
- Floor sink fix
- Survival restart fix
- Esc back fixes

## v83
- Knees and elbows bend
- Hit shake only during hit-stop
- Version shown in menus

## v82
- Tabbed Training menu
- 12 Combo Trials
- Survival mode
- Softer screen flashes

## v81
- Story: 32 chapters
- Red health heals back
- Air tech, tech roll, DI
- Combo breaker (S+G)
- Juggle points system
- Training freeze and states
- In-game changelog

## v80
- 16 chapters, story unlocks

## v79
- Charcoal recoloured green

## v78
- Balance pass

## v77
- Instant replay kill cam

## v76
- Netplay and rollback fixes

## v75
- Softer hit sprites

## v74
- New sounds and font

## v73
- Super cut-ins

## v72
- Audit fixes, rebalance

## v71
- Balance pass

## v70
- Unique super mechanics

## v69
- Backstory moves, part 3

## v68
- Backstory moves, part 2

## v67
- Backstory moves, part 1

## v66
- Shift dashes

## v65
- Kick and victory poses

## v64
- New core poses

## v63
- Hips join legs

## v62
- Wider stance

## v61
- Front/back stance

## v60
- One input tracker

## v59
- Cleaner text

## v58
- Outfit details

## v57
- Own body colours

## v56
- Shorter How to Play

## v55
- New touch icons

## v54
- Distinct specials per fighter

## v53
- Outlined touch buttons

## v52
- Line-art touch icons

## v51
- Thumb-arc touch layout

## v50
- Wide phones keep shape

## v49
- Phone fullscreen

## v48
- Tap to advance

## v47
- Any controller drives P1

## v46
- How to Play: touch

## v45
- Phone touch controls

## v44
- Super keys fixed

## v42
- One-key Super, Ultimate, Rage

## v41
- Local Versus removed

## v40
- Controls table

## v39
- Story props

## v38
- Charcoal: Jerk Pit Eruption

## v37
- Charcoal ult rework

## v36
- How to Play update

## v35
- Subtler auras

## v34
- Per-fighter auras

## v33
- First tracked release
