# HTML Haven — How to Build & Share Games

HTML Haven is a browser-based HTML5 game studio and arcade. You can generate playable games with AI, remix community creations, and share your games using a single link.

---

## Part 1: How to Make a Game

HTML Haven uses a Bring Your Own Key (BYOK) setup. Your API keys stay strictly inside your browser's localStorage and are never uploaded anywhere.

### 1. Get a Free API Key
Grab a free key from any supported provider (no credit card required):
- Google AI Studio (starts with AQ. or AIza): https://google.com
- Groq (starts with gsk_): https://groq.com
- OpenRouter (starts with sk-or-): https://openrouter.ai
- Local Ollama (offline, no key needed): https://ollama.com

Tip: Paste multiple keys separated by commas (for example: AQ.xxx, gsk_xxx) to automatically rotate keys if one hits a rate limit.

### 2. Connect & Build
1. Paste your key(s) into the top API Keys bar and click Save Keys.
2. Click + New Game in the left sidebar.
3. Describe your game in the chat box and press Enter.

Example prompts:
- "Make a 3D lava parkour game with double jump, bouncy pads, and Web Audio sound effects."
- "Make a 2-player online tag game using PeerJS room codes so two players can join from different devices."

### 3. Polish & Export
- Iterate: Ask the AI to add powerups, high scores, or new levels.
- Roll Back: Click Prev in the top bar to undo any update that breaks your game.
- Offline Copy: Click Export .html to download your game as a standalone file that runs offline on any computer or Chromebook.

---

## Part 2: How to Share Your Game

No API key is required to play shared games—only to generate or remix them.

### 1. Mark as Ready to Play
1. Click ☆ Ready on your project card (or in the top toolbar) so it becomes ★ Ready.
2. Open the Ready to Play tab to test your game in Arcade mode.

### 2. Publish to the GameHub
1. Click Publish to GameHub (or Share Link).
2. Your game is compressed into a single #game= URL and copied to your clipboard.
3. Paste the post into the Discussions -> GameHub tab on GitHub.

### 3. Play & Remix
- Click any shared #game= link in Discussions to play immediately.
- Click Remix in Studio inside the player to copy the game into your own project list and edit it with AI.

---

## Community Rules
1. No NSFW, gore, or offensive content.
2. No malicious scripts, IP loggers, fake logins, or external redirects.
3. Test your game before sharing to make sure controls and restart buttons work.
4. Posts that violate these rules will be removed by moderators.