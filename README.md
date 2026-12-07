Discord Quest Manager

Built with AI. This entire project — the idea, the UI design, the C# code, the build pipeline and this README — was produced in collaboration with an AI agent. I described what I wanted, the AI wrote the code. I'm publishing it because it works and because I think that's an interesting thing to look at.

A small Windows desktop app that makes completing Discord Quests painless. Instead of digging through folders and launching games by hand, you get a clean dark UI with a searchable list of 246 games, one button per game to activate it, and a form to add anything that's missing.

Why this exists

Discord Quests usually ask you to "play game X for 30 minutes". The catch is that many of those games are free-to-play titles you have no interest in installing, or you already own them but don't feel like actually playing for half an hour.

The original version of this tool was a 578-line Windows batch script with a numbered text menu. It worked, but it was ugly and easy to break. This is the same idea rebuilt as a real .exe with a proper interface.

Features

- 246 games pre-loaded — no setup, no config files to edit.

- One button per game — hit Ativar and it's running. Hit Parar and it's gone.

- Duration picker — 15 min / 30 min / 1 h / 2 h / 4 h, so the process lives exactly as long as the quest needs.

- Live search — type part of a name and the list filters instantly.

- Multiple games at once — every card has its own button and its own state.

- Active counter + "Stop all" — see how many are running and kill everything with one click.

- Add your own games — name + executable, saved to a plain text file you can also edit by hand.

- Right-click to remove — custom entries can be deleted from the list.

- Dark theme — Discord-inspired palette, custom-drawn rounded controls, dark native title bar.

 Active state Add game dialog

How it works

There's no DLL injection, no memory patching, no driver, and nothing installed system-wide.

When you activate a game, the app copies its own executable into a temporary folder, renaming the copy to match the game's process name (e.g. 100orange.exe). It then launches that copy with a hidden --runner <hours> "<game name>" argument. The copy opens an invisible 1×1 window off-screen and just sits there until its timer expires.

Discord detects running processes by name, so as far as it's concerned the game is open. When you press Parar, the process is killed and the temp folder is deleted.

%TEMP%\discord_quest_mgr\active_games\<run-id>\<GameExecutable>.exe
                                              └── __game.txt   (maps folder → game name)

The __game.txt marker exists because several games share the same launcher binary (looking at you, Client-Win64-Shipping.exe). The marker lets the app tell which game a running process actually belongs to, so stopping one game doesn't kill another.

Process polling is throttled to every 2.5 seconds and only queries the executable names that are actually in the list, so it stays light.

Requirements

- Windows 10 or Windows 11 (x64 or x86)

- .NET Framework 4.8 — already installed on both by default, nothing to download

- No installer, no admin rights, no dependencies

Running it

- Download DiscordQuestManager.exe.

- Double-click it.

- If SmartScreen shows "Windows protected your PC", click More info → Run anyway. The binary isn't code-signed (certificates cost money), which is normal for hobby projects.

Using it

- Pick a duration in the top-right selector.

- Find the game — scroll or type in the search box.

- Click Ativar.

- Open Discord → Settings → Quests. The quest starts counting.

- Click Parar when you're done, or Parar todos to stop everything.

Adding games

Click + Adicionar jogo and fill in two fields:

 Field What goes there

 Nome do jogo Whatever you want displayed in the list

 Executável The game's .exe filename, with extension (e.g. MarvelRivals.exe)

The executable name is what Discord matches against, so it has to be the real process name. If you're unsure, open the game's install folder and look for the main .exe.

Custom entries are stored in meus_jogos_custom.txt next to the executable:

My Game|MyGame.exe
Another Game|AnotherGame.exe

You can edit that file directly. The 246 built-in games are baked into the binary and can't be removed — only your own entries can, via right-click → Remover da lista.

Building from source

The project is a single .NET Framework 4.8 WinForms application with no third-party runtime dependencies.

dotnet build src/QuestManager/QuestManager.csproj -c Release

Output lands in src/QuestManager/bin/Release/net48/DiscordQuestManager.exe.

It also cross-compiles fine on Linux using Microsoft.NETFramework.ReferenceAssemblies — that's actually how the released binary was built. The only external tool used was Wine, to verify the UI renders correctly.

Project layout

src/QuestManager/
├── Program.cs           entry point, --runner mode dispatch
├── MainForm.cs          main window, search, list, polling timer
├── GameCard.cs          owner-drawn game row (avatar, state, button)
├── Controls.cs          PillButton, SegmentedControl, StatusLabel
├── Theme.cs             palette, rounded-path helpers, dark title bar
├── AddGameDialog.cs     "add a game" modal
├── GameRepository.cs    list loading/merging, custom game persistence
├── GameData.cs          the 246 built-in games
├── Launcher.cs          self-copy, spawn, detect, stop
└── RunnerMode.cs        the invisible background process

Notes on the code

Everything visual is drawn by hand with GDI+ — GraphicsPath rounded rectangles, gradient avatar circles, custom status dots. There are no images or icon fonts in the UI, which is why the whole thing fits in a 120 KB executable. The one embedded resource is the app icon.

Limitations

- Windows only. WinForms + .NET Framework, so no Linux or macOS build.

- Name matching is literal. If the executable name is wrong, Discord won't see it. This is the single most common reason a quest doesn't start.

- Antivirus false positives are possible. A program that copies itself into %TEMP% and spawns renamed processes looks suspicious to heuristics. It's benign, but you may need to add an exclusion.

- No auto-update. The game list is static in the binary; new Discord quests for games not in the list need a manual add.

- Not affiliated with Discord. This is a personal project and using it may conflict with Discord's Terms of Service. Use at your own risk.

About the AI part

I want to be upfront about this rather than hide it.

I had a working but fragile batch script. I asked an AI agent to turn it into a real application with a graphical interface — specifically: show the games, give each one a button, and let me add new ones, and make it look good. Over the course of the session the AI:

- designed the dark UI and wrote every custom control from scratch

- ported the batch logic to C#

- set up a Linux → Windows .NET Framework 4.8 build pipeline

- debugged its own compile errors and runtime crashes

- ran the app under Wine and took screenshots to check its own work

- wrote an automated test that verified activate/detect/stop/add/remove end to end

I reviewed the result, tested it on my machine, and it does what I asked. The code is readable and I can follow it, but I did not type it.

If you're evaluating this repo as a code sample: treat it as an example of directing an AI to a finished product, not as hand-written engineering. If you're here to use the tool: it works, and that's what matters.

License

MIT — do whatever you want with it. No warranty, no support, no promises.
