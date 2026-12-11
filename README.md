# LLM-Life

A mod for S.T.A.L.K.E.R. Anomaly 1.5.3 and any modpack on it, GAMMA and Anthology included, where every stalker talks, remembers, and does his own thing.

Forget being the center of the world, like in most AI mods. Here you're one more guy at the fire. Someone's shooting over the hill, the vodka's going round, the PDA just pinged with news, and the stalkers talk about all of it in their own voices. Sometimes about you, mostly not.

Overheard at a Cordon campfire, real lines from real play:

> "Хабар под ногами не валяется, а за ним и пострелять могут." *(Loot doesn't just lie around, and people will shoot you over it.)*
>
> "Вдвоём оно веселее, чем в одиночку помирать." *(Beats dying alone.)*
>
> "Тихо, начальник. Хуже, когда весело." *(It's quiet, boss. Worse when it gets lively.)*

**[Discord](https://discord.gg/yTfVgx99EM)** and **[Telegram](https://t.me/+L9rOn_NPSpE4MWI0)** for help and feedback · **[YouTube](https://www.youtube.com/@fpvova7189)** for gameplay · **[ModDB](https://www.moddb.com/mods/stalker-anomaly/addons/llm-life-the-most-alive-natural-ai-npcs-you-can-get-right-now)** to rate and comment

[The idea](#the-idea) · [What it does](#what-it-does) · [Install](#install) · [FAQ](#faq) · [Troubleshooting](#troubleshooting) · [Plans](#plans)

## The idea

A-Life is the best thing about S.T.A.L.K.E.R. Squads wander the Zone on their own business, camps fill up and empty out, people fight, die and trade whether you're watching or not. It just never had a voice.

Now it has one, and the voice is wired back into A-Life: what a stalker says and what he does are the same thing. When he offers you a job, it's a real job from the game. When his squad says they're heading to the Elevator, they walk there. When he agrees to join you, he follows you.

He isn't a yes-man either. He has his own money problems and his own idea of what's worth the risk, and he won't make up stuff that contradicts the lore.

## What it does

**No dialog windows needed.** Hold a key and talk, or type in a little chat box. Ask for a job, sell your junk, hire a partner, get patched up, or have a guide take you somewhere, and the game does it. Story quests work the same way: tell the quest giver you're in, haggle, report back. The menus are still there if you want them.

**They do stuff.** Walk with you, join your squad, head off with their own squad, trade, fix your gear, share vodka or a stash, or punch you if you're rude.

**The Zone talks without you.** People near you react to you and to whatever happens: a shootout, an emission, a buddy who didn't come back. Further off, groups keep their own conversations going whether you come over or not. Voices fade with distance and get muffled behind walls.

**No two sound alike.** This was the hardest part. No stock phrases on repeat, no getting stuck on one topic. Each stalker gets his own manner, borrowed from a classic book or film character, and keeps it every time you meet him. Every faction talks its own way and has its opinion of the others. The voices are cloned on your PC from the game's own voice files, and plenty of lines pass for the original cast.

**They know what's going on.** Time of day, weather, who's playing the harmonica at the fire, what came over the PDA an hour ago, which faction is at war with whom, and your open PDA tasks, so you can ask where to find the guy you're after. They remember what they saw and heard.

**They treat you the way you treat them.** Be decent with a man and he's decent back, and after a while he may share what he has. Keep needling him and he stops arguing: he walks up to you, then pulls a gun, then hits you, and past that he may shoot.

**Disguises.** Put on another faction's gear and nobody knows your real name. The more suspicious they get, the more they talk about the stranger, until you're "the impostor".

## Requirements

| | |
|---|---|
| Game | Anomaly 1.5.3 or a modpack on it, plain install or through Mod Organizer 2 / JSGME |
| Settings | The MCM addon |
| Dialogue | An [OpenRouter](https://openrouter.ai/keys) account with a few dollars on it (about 5 to 10 cents an hour of play). Other services and models on your own PC work too, see the [FAQ](#faq) |
| Voices | Any graphics card (NVIDIA, AMD, Intel) with 1 to 2 GB of free video memory. The processor works too, but slowly |
| Speech recognition | Runs on your processor, so the graphics card stays free for the game. You can move it to the card in Preferences |
| Disk | About 1 GB |
| Mic | Optional, you can type instead |

## Install

One launcher does all of it. No command line.

1. Download `llm-life-launcher-<version>.exe` from the release page and run it.
2. In the **Setup** tab, pick your game folder, or your Mod Organizer folder if that's what starts the game.
3. Paste your OpenRouter key and press **Set key**. No key yet? The **Assistant** tab walks you through getting one. Another service? Pick it in the **AI service** box first.
4. Press **Download models** to fetch the voices and speech recognition (about 1 GB).
5. Press **Install**. It puts the mod into the game, sets up the server and builds the voices from your game files. That takes a few minutes, once.
6. Press **Play**. It starts the server and the game; leave the server window open while you play.

From then on the big button says Update when a new version is out and Play the rest of the time. Rather not do it yourself? Ask the Assistant and it'll set things up.

## Playing

| Action | Default key |
|---|---|
| Talk (hold, or toggle in MCM) | Numpad `.` |
| Chat box (press again to send) | Numpad Enter |

In VR, the left controller's triggers work as push-to-talk.

Everything else is in the game's **MCM** menu under LLM-Life: voice volume, how far voices carry, left/right and front/back flipping, mic mode, subtitles, on-screen hints, the server address, and shortcuts to the launcher and the logs folder.

Got a second PC? Run the server there and put its address in MCM.

## Make it yours

All of it can be changed without restarting the game:

- **Preferences** and **Events** in the launcher: who reacts to you and how far you hear the Zone, how often they talk, what they react to and how fast.
- **Prompts**: every word the stalkers are given. Six files are yours to edit and survive updates (`head_instructions`, `final_instructions`, `how_others_see_you`, `when_ambient`, `when_proximity`, `when_reply`). Use `how_others_see_you` to write your own reputation.
- **Assistant**: an AI helper on your own key. It can change prompts and settings, read the logs and rebuild voices, but can't touch the program, your screen or your saves.

Modders can feed facts into the prompts or add new actions; the guides ship with the launcher.

## FAQ

**Is it free?**
The mod is. The AI model costs about 5 to 10 cents an hour on OpenRouter's default, so $5 lasts 50 hours or more. A model on your own PC costs nothing.

**What is OpenRouter, and is my key safe?**
A site that sells access to lots of AI models from one account. You put a few dollars in and it charges as you go. Your key stays on your PC and goes only to the service you set it for.

**Can I use another AI service, or a model on my PC?**
Yes. VseGPT (vsegpt.ru, paid in rubles) is in the **AI service** box in Setup next to OpenRouter. For anything else that speaks the OpenAI chat API, type its address there (`https://api.example.com/v1`, `http://127.0.0.1:8080`) and name the model. A model on your PC or home network needs no key.
A heads-up on local models: every request is a big prompt, and a model small enough to share your graphics card with the game will be slower and dumber than the default cloud one, which already costs pennies.

**Can I add it to a playthrough I already started?**
Yes. Install it and keep going. Stalkers start remembering from that point on.

**What happens to their memory when I load an older save?**
It rolls back with the save, so nobody remembers what never happened.

**How fast are the replies?**
About a second and a half after you hit enter, about two after you stop talking. He starts speaking before he's finished thinking up the rest.

**Can I play in English?**
Yes. Stalkers speak your game menu's language. Want a different one? Ask the Assistant to switch it.

**Will it hurt my FPS?**
Barely. The in-game scripts take about 0.3 ms a frame. The voices need 1 to 2 GB of video memory; if that's tight, run the server on another PC.

**Do the voices glitch?**
Now and then. Don't like someone's voice? Ask the Assistant to change it.

**What leaves my PC?**
The conversation text and what's happening around the stalkers go to your AI service. Your voice is turned into text on your own PC and never leaves it (unless you run the server on another PC of yours). The voice models download once, and update checks go to GitHub.

**Do they swear?**
Yep. They're armed men in a lawless Zone and talk like it. It's a game for adults, and the tone is a prompt file you can change.

## Troubleshooting

- **Nobody answers.** Make sure the server window is open and the server address in MCM matches it, then check your key and credit with your AI service; a 401 or a rate-limit message in the logs means the key or the balance.
- **Voices are missing or wrong.** Use **Rebuild voices** in Setup.
- **Sound comes from the wrong side.** Flip left/right or front/back in MCM.
- **They talk too much or too little.** Adjust the sliders in Preferences.
- **A server on another PC isn't found.** Check the address and let the server through that PC's firewall.
- **Logs.** The server logs to `server\logs`, the game to `appdata\logs` (the newest `xray_*.log` after a crash). The Assistant can read them for you, and MCM has a shortcut to the logs folder.
- **Still stuck?** Ask on [Discord](https://discord.gg/yTfVgx99EM) or [Telegram](https://t.me/+L9rOn_NPSpE4MWI0) and attach the logs.

Updates keep your files in `stalker_anomaly\` and back up anything they replace. To uninstall, use the launcher; your settings and the stalkers' memory stay in the server folder.

## Plans

Ideas for later, with no dates and no promises:

- **Quests made up on the fly**, alongside the ones the game ships with.
- **Faction warfare driven by the AI**, with squads and factions fighting over the Zone.
- **Co-op**: the mod already runs as a server the game talks to, so several players could share one Zone and the same stalkers.
- **Other games**: the game-side scripts and the server are separate, so it could move elsewhere.

## Credits

Uses [whisper.cpp](https://github.com/ggml-org/whisper.cpp), [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) (GigaAM, Parakeet), [omnivoice.cpp](https://github.com/ServeurpersoCom/omnivoice.cpp), FFmpeg, OpenAL Soft and pollnet. Licenses are in `THIRD_PARTY_NOTICES.md`, shipped with the launcher.
