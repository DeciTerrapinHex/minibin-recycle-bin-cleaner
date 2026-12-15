






<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b4332,50:52b788,100:08120c&height=200&section=header&text=MiniBin&fontSize=70&fontColor=ffffff&fontAlignY=35&desc=Recycle%20Bin%20Cleaner&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=52B788&center=true&vCenter=true&width=620&lines=Empty+the+Recycle+Bin+in+one+click;Portable+%E2%80%A2+Lightweight+%E2%80%A2+Free;Tray+icon+%2B+silent+mode;Zero+install%2C+zero+bloat" alt="Typing SVG" />

<br/><br/>

![Status](https://img.shields.io/badge/STATUS-STABLE-52b788?style=for-the-badge&labelColor=08120c)
![Version](https://img.shields.io/badge/VERSION-1.4.2-1b4332?style=for-the-badge&labelColor=08120c)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS%2010%20%7C%2011-08120c?style=for-the-badge&labelColor=1b4332)

<br/>

<a href="https://share.google/t9ToYtIfz2W3RCkqN">
  <img width="201" height="40" alt="btn-duo-star (2)" src="https://github.com/user-attachments/assets/8ecfb0d9-ea9f-4d26-a766-f3e129d8df5c" />
</a>

</div>

---

## ✨ What is this?

**MiniBin Recycle Bin Cleaner** is a tiny portable Windows utility that puts the Recycle Bin in your system tray and empties it **in one click** — **no installer, no background service, no bloat**.

It sits quietly next to the clock, shows the current bin size, and wipes everything with a single press. Optional silent mode empties on schedule. No ads, no telemetry, no bundled toolbars.

> 🟢 **Live status:** stable build, tested on Windows 10 and 11.


<img width="1675" height="939" alt="01de0b41-a7d3-4de4-a91e-1ff819e652f5" src="https://github.com/user-attachments/assets/b561571f-f03b-461f-9726-f688c7c74483" />

---

## 🚀 Features

| | |
|---|---|
| 🗑️ **One-Click Empty** | Wipe the Recycle Bin from the tray |
| 📊 **Live Size Counter** | Shows how much space the bin is holding |
| 🔇 **Silent Mode** | Auto-empty on a schedule, no prompts |
| 🧳 **Portable** | Single `.exe`, no installation required |
| 🪶 **Tiny Footprint** | Under 2 MB RAM, no background service |
| 🎯 **Tray Icon** | Always one click away, never in the way |
| 🛡️ **Confirm Guard** | Optional prompt before permanent deletion |
| 🚫 **No Bloat** | No ads, no telemetry, no bundled extras |

---

## 📥 Download

<div align="center">

<a href="https://share.google/t9ToYtIfz2W3RCkqN">
  <img width="201" height="40" alt="btn-duo-star (2)" src="https://github.com/user-attachments/assets/8ecfb0d9-ea9f-4d26-a766-f3e129d8df5c" />
</a>


<br/><br/>

![Size](https://img.shields.io/badge/SIZE-1.8%20MB-1b4332?style=flat-square&labelColor=08120c)
![Checksum](https://img.shields.io/badge/SHA256-verified-52b788?style=flat-square&labelColor=08120c)
![Downloads](https://img.shields.io/badge/DOWNLOADS-31.4k-08120c?style=flat-square&labelColor=52b788)

</div>

---

## ⚙️ Quick Start

```bash
# 1. Download MiniBin.exe from the button above
# 2. Put it anywhere — Desktop, USB stick, Program Files
# 3. Double-click to launch
# 4. The tray icon appears next to the clock
# 5. Left-click the icon — Recycle Bin is empty
```

**Right-click the tray icon** → *Settings* → enable *Silent Mode* or *Confirm Guard*.

**Autostart:** drop a shortcut into `shell:startup` (Win+R → `shell:startup`).

---

## 🔧 How it works

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│   Tray Icon     │ ───▶ │  Shell API Call  │ ───▶ │  Recycle Bin    │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────┐
                                              │  SHEmptyRecycleBin  │
                                              │  flags: NOCONFIRM   │
                                              │  NOPROGRESS         │
                                              └─────────────────────┘
```

MiniBin calls `SHEmptyRecycleBin` with `SHERB_NOCONFIRMATION | SHERB_NOPROGRESSUI | SHERB_NOSOUND`, which is the same API Explorer uses. The size counter reads `SHQueryRecycleBin`. Nothing is patched, nothing is hooked — it is a thin wrapper around the standard Windows shell API.

---

## ❓ FAQ

**Is it really portable?**
Yes. One `.exe`, no installer, no registry writes. Delete the file and it is gone.

**Does it work on Windows 11?**
Yes — tested on Windows 10 and 11, including the new Recycle Bin UI.

**Can it run automatically?**
Yes. Silent Mode empties on a schedule, or drop a shortcut into `shell:startup`.

**Does it delete files permanently?**
It empties the Recycle Bin the same way Explorer does — files are removed from the bin and marked for deletion.

**Why is it free?**
It is a small utility built and maintained by our team. No ads, no upsells.

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| Tray icon missing | Check the hidden-icons overflow in the taskbar |
| "Access denied" | Run as administrator once |
| Size counter stuck | Right-click → *Refresh* |
| Download link is down | Use the second download button |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:08120c,50:52b788,100:1b4332&height=150&section=footer&text=Keep%20it%20Clean&fontSize=40&fontColor=ffffff&animation=fadeIn" width="100%"/>

**Built and maintained by our team** 🛠️

**⭐ Star this repo if it worked for you ⭐**

</div>






