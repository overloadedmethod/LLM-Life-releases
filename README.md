# LLM-Life

A mod for S.T.A.L.K.E.R. Anomaly 1.5.3 (GAMMA works too) where every stalker talks, remembers, and does his own thing.

Forget being the center of the world, like in most AI mods. Here you're one more guy at the fire. Someone's shooting over the hill, the vodka's going round, the PDA just pinged with news, and the stalkers talk about all of it, out loud, in their own voices. Sometimes about you, mostly not.

You never have to open a dialog window either. Want a job? Ask for it. Want to sell your junk, hire a partner, get patched up, or have a guide take you somewhere? Just say it, with your mic or the chat box, and the game does it.

Overheard at a Cordon campfire, real lines from real play:

> "Хабар под ногами не валяется, а за ним и пострелять могут." *(Loot doesn't just lie around, and people will shoot you over it.)*
>
> "Вдвоём оно веселее, чем в одиночку помирать." *(Beats dying alone.)*
>
> "Тихо, начальник. Хуже, когда весело." *(It's quiet, boss. Worse when it gets lively.)*

**[Discord](https://discord.gg/yTfVgx99EM)** for help and feedback · **[YouTube](https://www.youtube.com/@fpvova7189)** for gameplay · **[Boosty](https://boosty.to/llm_life)** and **[Ko-fi](https://ko-fi.com/fpvova)** to support it

[The idea](#the-idea) · [What it does](#what-it-does) · [Install](#install) · [FAQ](#faq) · [Troubleshooting](#troubleshooting) · [Plans](#plans)

## The idea

A-Life is the best thing about S.T.A.L.K.E.R. Squads wander the Zone on their own business, camps fill up and empty out, people fight, die and trade whether you're watching or not. It just never had a voice.

So now it has one. And that voice is wired back into A-Life, so what a stalker says and what he does are the same thing. He's not a talking head that makes stuff up with no idea what's actually going on around him. He's part of the world, and he talks about it.

That means stalkers react to whatever's going on around them. A shootout nearby, an emission, a buddy who didn't come back, gossip on the PDA. You're just one of the things that happens to them. Don't worry, you won't feel ignored, and you won't be stuck staring at a bot while it thinks. It all blends in so naturally you mostly won't even notice. And they answer fast, usually within a couple of seconds.

Nothing is faked on top of the game. When a stalker offers you a job, it's a real job from the game. When his squad says they're heading to the Elevator, they actually walk there. When he joins you, he actually follows you. And they're not pushovers or know-it-alls either: a stalker won't agree to everything, won't argue for the sake of it, and won't make up stuff that contradicts the lore. He's got his own money problems and his own idea of what's worth the risk.

## What it does

**Story quests by talking.** Tell a quest giver you're in, ask where to go, haggle, report back. The quest moves on as if you'd clicked through the menu, and the menus still work if you want them.

**Mic or keyboard.** Hold a key and talk, or type in a little chat box. Whoever's close enough joins in, and voices fade with distance and get muffled behind walls.

**They do stuff.** Walk with you, join your squad, head off somewhere with their own squad, trade, fix your gear, share vodka or a stash, give you a job, or punch you if you're rude. They talk among themselves too, as much as the Quiet / Balanced / Chatty setting lets them.

**They sound like people, not bots.** This was the hardest part. No stock phrases on repeat, no getting stuck on one topic, no two stalkers sounding the same. Each one gets his own manner, borrowed from a classic book or film character, and keeps it every time you meet him. Every faction talks its own way and has its opinion of the others.

**They know what's going on.** Time of day, weather, who's sitting at the fire playing the harmonica, what came over the PDA an hour ago, which faction is at war with whom. They know your open PDA tasks, so you can ask where to find the guy you're after. They remember what they saw and heard, and loading an older save rolls their memory back with it.

**They treat you the way you treat them.** Every stalker quietly notes how each thing you say lands on him, and it works both ways. Be decent with a man and he's decent back, and after a while he may share what he has. Keep needling him and he stops arguing: he walks up to you, then pulls a gun, then hits you, and past that he may shoot.

**Disguises.** Put on another faction's gear and nobody knows your real name. The more suspicious they get, the more they talk about the stranger, until you're "the impostor".

**Real stalker voices.** Cloned on your PC from the game's own voice files. Most of the time it's good enough that you catch yourself wondering whether that line was generated or recorded by the original cast.

## Requirements

| | |
|---|---|
| Game | Anomaly 1.5.3 or a modpack on it (GAMMA too), plain install or through Mod Organizer 2 / JSGME |
| Settings | The MCM addon |
| Dialogue | An [OpenRouter](https://openrouter.ai/keys) account with a few dollars of credit (about 5 to 10 cents an hour of play) |
| Voices | An Nvidia graphics card with 1 to 2 GB of free video memory (AMD cards and CPU-only are untested) |
| Speech recognition | Runs on your processor, so your graphics card stays free for the game |
| Disk | About 1.3 GB |
| Mic | Optional, you can type instead |

## Install

One launcher does all of it. No command line.

1. Download `llm-life-launcher-<version>.exe` from the release page and run it.
2. In the **Setup** tab, pick your game folder, or your Mod Organizer folder if that's what starts the game.
3. Paste your OpenRouter key and press **Set key**. No key yet? The **Assistant** tab walks you through getting one.
4. Press **Download models** to fetch the voices and speech recognition (about 1.3 GB).
5. Press **Install**. It puts the mod into the game, sets up the server and builds the voices from your game files, which takes a few minutes.
6. Press **Play**. It starts the server and the game; leave the server window open while you play.

The big button says Install the first time, Update when a new version is out, and Play the rest of the time. Don't feel like doing it yourself? Ask the Assistant tab and it'll set things up.

## Playing

| Action | Default key |
|---|---|
| Talk (hold, or toggle in MCM) | Numpad `.` |
| Chat box (press again to send) | Numpad Enter |

In VR, the left hand controller triggers work as push-to-talk.

Everything else is in the game's **MCM** menu under LLM-Life: voice volume, how far voices carry, left/right and front/back flipping, mic mode, subtitles, on-screen hints, the server address, and shortcuts to the launcher and the logs folder.

Got a second PC? Run the server there and put its address in MCM. Play uses it when it's up.

## Make it yours

Pretty much all of it is text you can edit while the game runs:

- **Settings** in the launcher: how chatty they are, how close someone has to be to join in, what kinds of events they react to and how fast.
- **Prompts**: every word the stalkers are given. Six files are yours to edit (`head_instructions`, `final_instructions`, `how_others_see_you`, `when_ambient`, `when_proximity`, `when_reply`) and survive updates. Use `how_others_see_you` to write your own reputation.
- **Assistant**: an AI helper on your own OpenRouter key. It can change prompts and settings, read the logs and rebuild voices, but can't touch the program, your screen or your saves.

Modders can feed facts into the prompts or add new actions; the guides ship with the launcher.

## FAQ

**Is it free?**
The mod is. You pay for the AI model through OpenRouter, about 5 to 10 cents an hour on the default one, so $5 lasts 50 hours or more.

**What is OpenRouter, and is my key safe?**
It's a site that sells access to lots of AI models from one account. You put a few dollars in and it charges as you go. Your key stays on your PC.

**Can I add it to a playthrough I already started?**
Yes. Install it and keep going. Stalkers start remembering from that point on.

**How fast are the replies?**
About a second and a half after you hit enter, about two after you stop talking. He starts speaking before he's finished thinking up the rest.

**Can I play in English?**
Yes. Stalkers speak your game menu's language, and if you want a different one, ask the Assistant to switch it.

**Will it hurt my FPS?**
Barely. The in-game scripts take about 0.3 ms a frame. The voices need 1 to 2 GB of video memory, and if that's tight you can run the server on another PC.

**The first start takes a while. Is that normal?**
Yep. The first install builds the voices from your game files, which takes a few minutes. After that it's quick.

**Do the voices sound robotic, or the same for everyone?**
No. They're cloned from the game's own voice files, so different stalkers sound different, and a lot of lines pass for the original voice acting. You'll hear the odd glitch now and then. Don't like someone's voice? Ask the Assistant to change it.

**Can I use a local AI model?**
In theory, but it isn't supported. Every request is a big prompt, and a model small enough to share your graphics card with the game would be slower and less sharp. The default cloud model is already cheap.

**What happens to their memory when I load an older save?**
It rolls back with the save, so nobody remembers what never happened. Saves made before you installed the mod simply start with a clean memory.

**What leaves my PC?**
The conversation text and what's happening around the stalkers go to OpenRouter and the model you chose. Your voice is turned into text on your own PC and never leaves it (unless you run the server on another PC of yours). The voice models download once, and update checks go to GitHub.

**Do they swear?**
Yep. They're armed men in a lawless Zone and talk like it. It's a game for adults, and the tone is a prompt file you can change.

## Troubleshooting

- **Nobody answers.** Make sure the server window is open and the server address in MCM matches it, then check your OpenRouter key and credit; a 401 or a rate-limit message in the logs means the key or the balance.
- **Voices are missing or wrong.** Use **Rebuild voices** in Setup.
- **Sound comes from the wrong side.** Flip left/right or front/back in MCM.
- **They talk too much or too little.** Switch the preset in Preferences.
- **A server on another PC isn't found.** Check the address and let the server through that PC's firewall.
- **Logs.** The server logs to `server\logs`, the game to `appdata\logs` (the newest `xray_*.log` after a crash). The Assistant can read them for you, and MCM has a shortcut to the logs folder.
- **Still stuck?** Ask on [Discord](https://discord.gg/yTfVgx99EM) and attach the logs.

The launcher tells you when a new version is out; press **Update**. Your files in `stalker_anomaly\` stay, with a backup of anything an update replaces. To uninstall, use the launcher; your settings and the stalkers' memory stay in the server folder.

## Plans

Ideas for later, with no dates and no promises:

- **Quests made up on the fly**, alongside the ones the game ships with.
- **Faction warfare driven by the AI**, with squads and factions fighting over the Zone.
- **Co-op**: the mod already runs as a server the game talks to, so several players could share one Zone and the same stalkers, each with his own voice in the talk.
- **Other games**: the same split between game-side scripts and a server means it could move elsewhere.

## Credits

Uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [omnivoice.cpp](https://github.com/ServeurpersoCom/omnivoice.cpp), GigaAM, FFmpeg, OpenAL Soft and pollnet. Licenses are in `THIRD_PARTY_NOTICES.md`, shipped with the launcher.
