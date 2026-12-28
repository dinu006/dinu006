<!-- TOP NEON WAVE -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:003B00,100:00FF41&height=130&section=header&text=DINESH%20MAHATO&fontSize=42&fontColor=00FF41&fontAlignY=38&desc=CODE%20CAN'T%20LIE%20//%20INNOVATION%20TAKES%20TIME&descAlignY=62&descSize=16&animation=fadeIn" alt="Header Wave" />

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&duration=2500&pause=1000&color=00FF41&center=true&vCenter=true&width=700&lines=root%40dinesh%3A~%24+.%2Finit_profile.sh;%3E+ACCESS+GRANTED+%E2%80%94+WELCOME+TO+THE+MAINFRAME;%3E+ANDROID+DEV+%26+DATA+SCIENCE+%40+IIT+MADRAS;%3E+BUILDING+DISXCITY+%7C+SHIPPING+PLAY+STORE+APPS" alt="Terminal Header" />
</div>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=YOUR_GITHUB_USERNAME&label=INTRUSIONS+DETECTED&color=00FF41&style=flat-square" alt="Profile Views" />
  <img src="https://img.shields.io/badge/STATUS-ONLINE-00FF41?style=flat-square&logo=statuspage&logoColor=000000" alt="Status" />
  <img src="https://img.shields.io/badge/INSTITUTE-IIT_MADRAS-0D1117?style=flat-square&logo=academia&logoColor=00FF41&labelColor=0D1117" alt="IIT Madras" />
  <img src="https://img.shields.io/badge/PLATFORM-GOOGLE_PLAY_STORE-0D1117?style=flat-square&logo=googleplay&logoColor=00FF41&labelColor=0D1117" alt="Play Store" />
</p>

---

### `> whoami --verbose`

```bash
dinesh@disxcity:~$ neofetch --profile

        ██████╗ ███╗   ███╗        dinesh@iit-madras
        ██╔══██╗████╗ ████║        -----------------
        ██║  ██║██╔████╔██║        OS:       Android & Linux Enthusiast
        ██║  ██║██║╚██╔╝██║        Degree:   BS Data Science & Application (IITM '29)
        ██████╔╝██║ ╚═╝ ██║        Role:     Android Dev // Software Specialist
        ╚═════╝ ╚═╝     ╚═╝        Mission:  Building Disxcity (PYQ & NCERT Engine)
                                   Stack:    Kotlin • Python • Firebase • Figma
                                   Loc:      Jamtara, Jharkhand, India
                                   Motto:    "Code Can't Lie"



name: Generate Snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    steps:
      - name: Generate github-contribution-grid-snake.svg
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=00ff41
      - name: Push to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}