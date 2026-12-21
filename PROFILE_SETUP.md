# GitHub Profile Setup Checklist (`indrak31`)

## 1. Create the Profile Repo
1. Go to https://github.com/new
2. Repository name: **`indrak31`** (must match your username exactly!)
3. Set visibility to **Public** (leave README unchecked — we already built it!)
4. Click **Create repository**, then run inside `c:\indrak31-profile`:
   ```powershell
   git init -b main
   git remote add origin https://github.com/indrak31/indrak31.git
   git add -A
   git commit -m "Add illustrated GitHub profile README matching portfolio"
   git push -u origin main
   ```
5. Go to **Actions → Generate contribution snake → Run workflow** once to generate your yellow `#ffda55` contribution snake!

## 2. Update Left Sidebar (`Edit profile`)
- **Profile picture:** Upload `c:\indrak31-profile\avatar.png`
- **Name:** `Indra Kurkute`
- **Bio:** `Full-stack & AI dev in Pune · Building Untangled, Moncraft & Vanta · Top 10/800+ Frontend Arena '26 · Monad Community`
- **Location:** `Pune, India`
- **Website:** `https://indrakurkute.vercel.app/`
- **Social accounts:**
  - `https://www.linkedin.com/in/indra-kurkute/`
  - `mailto:indrakurkute57@gmail.com`

## 3. Customize Your 6 Pinned Repos
Click **Customize your pins** and select:
1. `VANTA` — *AI customer intelligence platform · Top 10 / 800+ Frontend Arena '26*
2. `UNTANGLED-NEW` — *Offline P&ID digitization & audit engine · 92.4% accuracy*
3. `MONCRAFT` — *40-agent on-chain 3D voxel world · Monad Blitz Pune V3*
4. `MONAD-AI` *(verify repo slug)* — *FastAPI + WebSocket AI trading dashboard & Solidity KillSwitch*
5. `ZENITH` — *Identity & access attack-path graph explorer*
6. `portfolio` — *Interactive illustrated developer portfolio (Website: https://indrakurkute.vercel.app/)*
