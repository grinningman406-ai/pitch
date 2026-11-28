# PitchIQ – Premier League prediction engine (free)

Total cost: $0. No coding needed, only copy-paste. Takes about 30 minutes.

## Step 1: Test how good it is (on your computer)
1. Install Python from python.org (tick "Add Python to PATH" on Windows).
2. Unzip this folder. Open a terminal/Command Prompt inside it, then run:
       pip install -r requirements.txt
       cd src
       python backtest.py --test-from 2025-08-01 --tune --save
3. It downloads 6 seasons, replays the last season week by week without peeking, tests settings,
   compares against bookmaker odds, and saves the best settings to config.json.
4. COPY THE WHOLE OUTPUT and send it to Claude to read and improve the model.
   (If a download fails, check the season links on https://www.football-data.co.uk/englandm.php)

## Step 2: Put it online (free)
1. Make a free account at github.com, click New repository, name it pitchiq (Public).
2. Click "uploading an existing file", drag in EVERYTHING in this folder (including config.json
   and the hidden .github folder), and Commit.
3. Settings > Pages > Branch: main, Folder: /docs > Save. Your site link appears there.
4. Actions tab > "daily-predictions" > Run workflow. It then updates itself every day at 06:00 UTC.
   (Settings > Actions > General > Workflow permissions > Read and write, if the run fails to save.)

## What the model uses
- Team attack/defence strengths, home advantage, recent games weighted more
- Shot-based xG proxy (from shots and shots on target in the same data, no extra source needed)
- Optional blend with bookmaker probabilities (weight chosen by the backtest)
- HT/FT, over/under, BTTS and correct score come from the model alone

## Rules to stay credible
- Never edit ledger.json. It is your proof.
- Say "better than X" only after 300+ settled live matches show a lower Final Brier than competitors/bookmakers.
- Add responsible-gambling notices; check your local gambling advertising laws before affiliate links.
