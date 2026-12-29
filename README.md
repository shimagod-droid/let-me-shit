# 💨 Let Me Shit — Doodle Fart Flyer

A single-file, hand-drawn doodle-style HTML5 Canvas arcade flyer game! Blast through 7 dynamic regions, eat burgers and tacos to fuel your Gas & Shit meters, hit floating fast-food drive-thrus (**KFC, Jollibee, McDoodle, Taco Volcano, Donut King**) for insane boosts & coins, prank unsuspecting pedestrians below with the **Mega Splat Jet**, and climb the Top 5 leaderboard.

---

## 🎮 Play Now

Open `index.html` directly in any modern browser, or enable **GitHub Pages** in your repository settings to play online instantly (no build step required!).

---

## ✨ Features

* **Core Controls & Abilities**
  * **Fly Up / Thrust:** `Space` / `W` / `↑` / Click or Hold Touch
  * **Turbo Super Fart Burst:** `Shift` / `E` (or on-screen button)
  * **Diarrhea Split / Mega Splat Jet:** `Q` / `S` / `↓` (or on-screen button)
  * **Pause:** `P` / `Esc` (or top-right pause button)
* **Meters & Relief Mechanic**
  * **Gas Meter** (fuel for flying) & **Shit Meter** (ammo for the Splat Jet)
  * Emptying a big Splat Jet blast triggers the **"AH, REFRESHING!"** relief sparkle aura, chime, and voice line
* **7 Dynamic Regions** (auto-cycle every 200m)
  * 🏡 Suburbs · 🏙️ Big City · 🍔 Fast Food Blvd · 🏖️ Tropical Beach · 🗼 Neon Tokyo · 🌌 Outer Space *(low gravity)* · 🌋 Volcano Sky
* **Floating Fast-Food Shops**
  * `KFC`, `JOLLIBEE`, `McDOODLE`, `TACO VOLCANO`, and `DONUT KING` refill Gas & Shit, trigger Turbo invulnerability, and award **+25 Coins**
* **Pickups, Power-Ups & Hazards**
  * Burgers, Sandwiches, Spicy Tacos & Burritos, Golden Beans, Chili Pepper Mega Boost, Bubble Shield, Food Magnet, Soda Can Burp Shockwaves, Coins
  * Storm Clouds, Air Balloons (bounce on top!), Poop-Dropping Seagulls, Zippy Paper Airplanes & Drones with warning arrows, Bouncy Trampolines
* **Animated Passerby NPCs**
  * Pedestrians with coffee cups, umbrellas, and dogs panic with expressive faces and comic speech bubbles when splatted, increasing your **Pranks Counter**
* **Progression & Audio**
  * Player Name & Top 5 Leaderboard saved in `localStorage`
  * 4 Unlockable Flyer Skins & 6 Shit Colors (buyable with Coins)
  * Synthesized Web Audio API sound effects + Web Speech API voice reactions

---

## 🛠️ Tech Stack

* **HTML5 Canvas** (responsive DPR scaling & clamped `dt` game loop)
* **Tailwind CSS** (CDN) & Google Fonts (`Fredoka`, `Patrick Hand`)
* **Web Audio API** & **Web Speech API** (zero external audio files needed)
* **localStorage** (persistent coins, skins, colors, and leaderboard)

---

## 🚀 Deploy to GitHub Pages

1. Push these files to your GitHub repository (`main` branch).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
4. Your game will be live at `https://<your-username>.github.io/<repo-name>/` in a minute or two.

---

## 📁 Repository Structure

```text
.
├── index.html          # Complete single-file game (renamed from let_me_shit (1).html)
├── README.md           # Project overview, features, and deployment guide
├── LICENSE             # MIT License
├── .gitignore          # Standard OS/editor ignores
└── .nojekyll           # Ensures GitHub Pages serves files directly
```

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
