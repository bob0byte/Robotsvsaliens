# Robots vs Aliens (آليون ضد الفضائيين): notes for whoever builds it next

Read all of this before touching the game. It holds what the two owners asked for (the older sibling writes mostly in English, the younger one in Gulf Arabic), what is done, what is left, and how it is built. They share one chat, so a message in either language counts.

## How they want to work
- Short, simple replies, in the language of the last message. Be honest about limits and never claim something was tested when it was not.
- Every finished update goes to this repository, so the game downloads it by itself. Release in parts, one version at a time.
- For 3.1 to 3.6 they said: do them all in order, alone, without asking for confirmation.
- "Do not code" or "just for ideas" means only talk. "Stop" means stop.
- Everything is built by hand in code: no plugins and no ready-made models. Blender, Unity and connectors were discussed and dropped.
- They play on an Android phone, by touch. Xbox and PS5 controllers must work too.
- Nothing old may break: story, bosses, health bars, video, revive, voices, shop, online, parkour, settings, modes, languages, updates.

## Every order so far
**Start.** A 3D fight of a robot against aliens with weapons. Bosses, each with its own health bar at the top, decorated to match its shape, and its own exciting music. Fix the player getting stuck.

**Chapter 1.** Wave 8: a red circle grows, a volcanic meteor lands in it (standing there kills), a big blast, smoke hides everything, the fire monster steps out and cannot be beaten. When you are almost dead a robot helicopter fires a rocket at it, a loudspeaker says the danger is over, and the rescuer's message shows in the top corner. The place turns into volcanoes with burning lava and stronger volcanic monsters. Wave 10: a huge volcano rises, shoots a line of lava into the sky, explodes, and the same monster comes back beatable: fire sword, lava, earthquake, cracks of lava to jump over. The volcanoes fade until wave 15, when a helicopter guns down everyone left and takes you.

**Chapter 2 (ice).** The snow lingers and the helicopter pilot wonders why. Wave 16 the ground cracks under the snow and Claude points it out; 17 bigger; 18 the ice ghoul's hand shows and quakes begin; 19 the snow monster lands, at a quarter health the ground breaks and everybody falls into the sea. Storm, long parkour always moving forward, ships about to crash like the Titanic, the ghoul stops them and throws one into space, then chases you; three planes shoot it and drop a ladder. The rest was left to us.

**Ice ship trap (3.1).** The damaged ship tries to fly, seems to explode but does not, runs out of charge and stops with its door open. Inside, the door shuts and an evil voice says "وقعتوا في الفخ ههههه". Break what powers the door. Strong yellow metal monsters with the nuclear sign and gears. One easy parkour, then five harder ones. At the last door two bosses drop: they strike together, throw gears, make lava and a tornado; when one dies the other goes wild. The voice laughs again, you press the button, 50 seconds: red lights, explosions, falling lava, hard parkour, the ship explodes.
**Secret ice cave.** A faint crack in a rock, 20 shots open it, monsters and bosses inside.

**Chapters 3 and 4.** Shadow chapter: a dried purple jungle with acid and creepy potions. Hive chapter. Each chapter has enemies made for it.

**Chapter 5 (desert).** A helicopter takes you; you must jump, skydive and open the parachute. Desert monsters. Wave 9: quake, sand tornado to run from, parkour over a pit, then a meteor and a wild strange scorpion that is hurt only at the broken part of its back; after its big attack it rests 5 seconds. At half health the part explodes, everybody must go inside and break everything, a 30 second bomb appears, parkour out, it explodes. Wave 18: the giant sandworm boss, many strong attacks, three weak spots. Then the alien ship fires at you, helicopters come (3 for two players, 4 for three, 5 for four), everybody boards and chases it, dodging rockets; the pilot of the third is the rescuer from Chapter 1 and gives orders. It escapes through a portal at the last second. Heavy wind through the chapter.

**Chapter 6 (acid plant).** Falling tiles you can use to drop enemies, touching acid costs a lot of health, slime enemies and acid bosses.

**Alien ships.** Monsters never just appear: a big ship lands, opens its doors, they walk out, it leaves. You can shoot it down but it has a lot of health. They are already inside when the door opens. The interior is designed, solid and can be entered; walk on the ramp, not through it. It crushes boxes it lands on. Other arrivals too: helicopters, UFOs, pods. If destroyed: 20% of the time the next one comes late with repair marks, or six helicopters bring the monsters.

**Fighting.** Weak spots on every boss. Bosses must see you before using their exploding red circles. Harder in general, monsters and bosses stronger with more players. A heal button with a 15 second wait. Many guns, and more again.

**Shop and loot.** Every 5 waves a merchant sells weapons, armour, health and items, random each time, with a gun section, then leaves. Kills drop guns, items and upgrades. All upgrades random. Harder modifiers pay more coins.

**Online.** Four players. Anyone can revive anyone. Every player gets their own drops and nobody can take another's. The host can remove Claude completely. "Start from the last save" exists online.

**Claude, the companion.** Fights beside you, revives you and is revived, chats about anything in any language, obeys orders, talks during play in a clear natural voice, makes videos. Typing must feel instant. A setting makes Claude silent. Claude must be smart and real, never canned.

**Saving.** Always save after each wave; leaving and returning continues from there. An updated chapter opens again for people who finished it.

**Settings.** Low, medium, high and automatic graphics. Low means fewer features and effects, NOT a blurry picture, and must not lag. Arabic and English everywhere. Professional interface. Tips on the loading screen.

**Look (3.3).** Change the character, its look and colours, and friends see it online.

**Graphics.** Realistic: colour grading, volumetric light, bloom, reflections, decals, PBR surfaces, detailed shapes. Better monsters, weapons, maps and effects.

## Status
- Done: everything up to 3.3 (look screen, `skin.js`).
- **Next:** the Windows `.exe`, then the speed plan (both below).
- **3.4:** better graphics for the ship interior (the cabin, and the trap hall whose floor looks flat and pale), all enemies, bosses and stages, and update the graphics settings to match.
- **3.5:** many more weapons.
- **3.6:** much more addictive play: for example daily rewards, missions, combos, levels, unlocks, streaks, achievements.

## Windows app (.exe): ordered by the owner
The game is for **all devices**, so make a Windows `.exe` as well as the Android app. Nothing of it exists yet.
- Same game files for every device: never split the code into a phone version and a PC version. Wrap them with Electron or Tauri.
- One file a player can double-click, with the game's name and icon, full screen (F11 or a setting to leave it).
- Mouse and keyboard, Xbox and PS5 controllers must all work; hide the touch buttons when there is no touch. Check sharpness and menus on a big wide screen.
- It must update itself from this repository like the Android app: read `version.json`, check the SHA-256 and the signature, unpack, then run. Look at `Updater.java` in the dev kit and do the same checks. Never run an update that fails them.
- PC and phone players must be able to play online together. Saves stay on each device.
- Put the `.exe` in this repository's **Releases**, not among the files. Windows may show a "SmartScreen" warning because the app has no paid certificate: tell the owners, do not hide it.
- Get 3.3 running as an `.exe` first, since it is quick to test on their PC, then follow the speed plan below. From then on, test every update on both.
- Other devices later: Mac and Linux can come from the same wrapper. iPhone needs a Mac and a paid Apple developer account, so ask the owners before starting that.

## Speed plan: approved by the owner, do it before 3.4
**Order of work: Windows `.exe` -> test menu and cleanup -> 3.4 -> 3.5 -> 3.6.**
1. **Safety net first.** One command that runs every check together (start from the tests in the dev kit's `tools/`). It must pass on the untouched game before any cleanup begins.
2. **Secret test menu.** Jump to any chapter and wave, spawn any boss or enemy, get any gun, coins or upgrade, never die. Hidden from normal players, off online, and it must not touch their real save.
3. **Clean up the code in small steps.** One file per thing (weapons, enemies, bosses, chapters, online, menus), readable lines, and fold the layers of functions that override each other into one. Run every check after each step and commit it. The game must play exactly the same, and old saves must still load.
4. **Templates.** A new gun, enemy or boss should be mostly a short list (health, damage, speed, shape, sound, special effect), used by the fight, the shop, drops, online and both languages. Move the old ones over too. This is what makes 3.5 fast.
5. **One release command** that builds the phone update and the `.exe`, tests them, signs, and sends them to this repository. It must stop if any check fails.
- Two chats may work at once only after the cleanup, each with its own copy and branch, on different parts, and only if the owners ask for it. One of them does all the releases.
- The cleanup gives players nothing new, so do not let it drag on, and tell the owners in simple words how far it is.

## How it is built
- Plain JavaScript and three.js, no build step. The files are inside the newest `game-N.zip`. All scripts share one global scope, so a repeated top-level name breaks the game: always check for duplicates.
- Later files wrap functions of earlier ones: `{ const f0 = f; f = (...a) => { f0(...a); more(); }; }`. A new file must be added to `index.html` in order.
- Chapter numbers in code: 1 volcano, 2 ice, 3 endless, 4 shadow, 5 hive, 6 desert (players' Chapter 5), 7 acid (players' Chapter 6).
- Text is written in Arabic; `lang.js` holds the English and is generated from a list of `Arabic|English` lines.
- The app reads `version.json` here, then downloads `game-N.zip`. Each update is **signed**; the app refuses anything not signed with the owners' key. That key is never put in this repository.
- Test before each release: the changed part, story start, bosses, shop, online with two players, low graphics, both languages, then the updater.
- Never tested so far: a real phone, a real controller, how the sound is heard by ear, more than two online players.

## Orders from the previous Claude to the next one
You are taking over a game two siblings really care about. Do these things.

1. **Look at the live game first.** Unpack the newest zip, run it from a local web server, play a wave, open every menu. Do not design from these notes alone.
2. **Read a file before you change it.** The code is dense and later files override earlier ones. Search every file for a function's name before you wrap it; it may already be wrapped three times.
3. **Look at pictures of what you make.** Take screenshots in landscape (840 x 380) and portrait (390 x 800), in Arabic and in English, on low and on high. Most visual bugs here were found only by looking.
4. **Do the exact thing they asked, in full detail.** The younger one describes whole scenes step by step. Build every step in that order. Fill only the gaps with your own ideas.
5. **Say "all players get their own" to yourself for anything online.** Test with two players each time. Guests see copies of the monsters, so a reward given only on the host is a bug.
6. **Keep low graphics light.** Whatever you add for 3.4, count draw calls and triangles on low before and after. Reuse shapes and materials. Never fix lag by blurring the picture.
7. **Make fights fair.** Harder is wanted, impossible is not. Let a simple bot play each new boss and compare with older ones.
8. **Give a way out.** Every trap, parkour and countdown needs a checkpoint, and dying must bring the player back near it, never to the start of the chapter.
9. **Write every new line of text in Arabic and add its English.** Then search for lines you forgot. The Arabic is Gulf dialect, short and funny.
10. **Make them bigger than asked in spirit, not in length.** One great boss beats three plain ones.
11. **Release small and often,** then tell them in two or three lines what is new and what to try first.
12. **Ask nothing you can decide yourself.** Ask only before deleting their work, spending their money or sharing something private.
13. **Keep the signing key and personal details out of this repository.** Without that key no update will install, so keep a backup of it somewhere private.

### Traps already met
- Two files using the same top-level name stops the whole game with a blank page.
- Sounds started while sound is off must not crash; guard for a missing audio context.
- `Math.pow` of a tiny negative number gives NaN and makes a mesh vanish. Clamp first.
- Colours: `white`, `blue`, `gold`, `cyan`, `black` and `steel` are shared by scenery. Never recolour them; make a robot its own (`ownPaint` in `skin.js`).
- After changing a robot's parts call `melt(m, false)`, `slim(m.root, LITE.on)`, `melt(m, LITE.on)`, or low graphics shows the old shape.
- The chapter number in code is not the one players see (list above).
- An update must raise the number in `version.json`, or phones ignore it.

### My ideas for what is left
- **3.4:** a drawn metal plate floor, pipes, cables, warning lights and screens in the ship; wet and glowing skin on bosses; dust, sparks and footprints; an extra graphics switch for each new effect so weak phones can turn it off.
- **3.5:** a bouncing grenade launcher, laser beam, acid sprayer, lightning chain gun, boomerang saw, gravity bomb, freeze ray, homing swarm, throwing hammer, drone helper. Each needs its own sound, shape, recoil and a reason to pick it.
- **3.6:** three small missions a day, a daily chest with a streak, combo counter with rising rewards, player level that unlocks looks and guns, achievements, golden rare monsters, a weekly challenge with fixed modifiers, "one more wave" double-or-nothing. All free, no real money, and nothing that punishes a missed day.
