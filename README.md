# ClassConnect — Chrome Extension

Independent, batch-isolated companion group chat for live **Masai LMS** lectures (`https://students.masaischool.com/lectures/*/zoom*`).

> **Zero interference with Zoom:** ClassConnect runs inside an isolated Shadow DOM panel at the bottom-right corner and does not touch Zoom controls, audio, video, or host settings.

---

## Installation (Chrome / Edge / Brave)

### Option A: Using the ZIP file (`ClassConnect-v0.1.0.zip`)
1. Download [`ClassConnect-v0.1.0.zip`](./ClassConnect-v0.1.0.zip) from this repository and **extract (unzip)** it to a permanent folder on your computer (for example: `Documents\ClassConnect-Extension`).  
   *Keep this folder on your computer—Chrome loads the extension directly from it.*
2. Open Chrome and navigate to:
   ```text
   chrome://extensions
   ```
3. Turn **Developer mode** **ON** (top-right toggle).
4. Click **Load unpacked** (top-left) and select the extracted folder containing `manifest.json`.

### Option B: Using `git clone`
```bash
git clone https://github.com/9A-Ayush/Classconnect-Share.git
```
Then open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the `ClassConnect-Extension` folder inside the cloned repository.

---

## Getting Started in Class

1. Open your Masai LMS live lecture page (`https://students.masaischool.com/lectures/*/zoom*`).
2. Click the **ClassConnect** pill in the bottom-right corner of the page.
3. Switch to **Create account**, enter your name, email, password, and the **Batch Invite Code** shared by your batch admin.
4. Click the confirmation link sent to your email, then return to Masai LMS and **Sign in** to join your batch chat.

---

## Features Included
- Batch-isolated real-time chat with `@mentions` and notifications
- Threaded message replies & live emoji reactions
- Inline & fenced code blocks with one-click **Copy**
- Built-in searchable emoji library (`😊`)
- Edit (within 5 minutes) & Delete with **Undo**
- In-chat search filter and `↓ New messages` jump button

---

## Updating to a Newer Version
When an update is released:
1. Pull the latest changes (`git pull`) or replace your extracted folder with the new files.
2. Open `chrome://extensions` and click the **Reload** (`↻`) button on **ClassConnect**.
3. Refresh your Masai LMS lecture tab.
