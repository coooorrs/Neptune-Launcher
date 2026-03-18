# Neptune Launcher | First python-based launcher.
![Version](https://img.shields.io/badge/version-7.0.0--PRO--DESIGN-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)
![UI](https://img.shields.io/badge/UI-CustomTkinter-orange)

**Neptune Launcher** is a high-performance Minecraft launcher built with Python. It features a sleek "Modern Apple/Slate" inspired interface, multi-profile management, and a dedicated Modpack manager with Forge/Fabric support.

---

## ✨ Features

* **Premium UI/UX:** A clean, responsive dashboard built with `CustomTkinter` featuring animated hover effects and a professional slate color palette.
* **Vanilla Profile Manager:** Create, edit, and delete clean Minecraft installations with independent RAM allocation and version selection.
* **Modpack Manager:** Fully isolated environments for modded gameplay. Supports Forge and Fabric loaders with dedicated folder management.
* **Live News Feed:** Real-time official Minecraft news fetched directly from Mojang's servers.
* **Account System:** Support for "SP" (Offline) accounts with automatic avatar/skin fetching via the Minotar API.
* **Real-time Console:** Integrated log viewer to monitor the game's launch process and debug crashes.
* **Smart Automation:** Automatically handles Java executable paths and directory structures.

---

## 🛠 Tech Stack

* **Core:** `minecraft-launcher-lib` (Game installation and command generation).
* **GUI:** `CustomTkinter` (Modern UI components).
* **Image Handling:** `Pillow (PIL)` (For rendering news and avatars).
* **Networking:** `requests` (For API interaction and asset downloading).
* **Backend:** `json` & `uuid` (For data persistence and profile indexing).

---

## 🚀 Getting Started
