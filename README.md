# 🔗 Link List - Chrome Extension

A lightweight Chrome extension to save, manage, and revisit important links and notes, without cluttering your bookmarks.

---

## 🚀 What It Does

Ever come across a link you *know* you'll need later, but bookmarking it feels like overkill? Leads Tracker is built for exactly that.

- **Save any URL manually** - type or paste a link and hit **Save Input**
- **Capture the current tab instantly** - one click on **Save Tab** grabs whatever you're browsing
- **Clear everything** - double-click **Delete All** to wipe the slate clean
- **Persistent storage** - your saved leads survive browser restarts via `localStorage`

---

## 🛠️ Tech Stack

- **Vanilla JavaScript** - no frameworks, no dependencies
- **Chrome Extensions Manifest V3**
- **HTML & CSS** - minimal, clean UI
- **Chrome Tabs API** - to capture the active tab's URL
- **localStorage** - for persistent data storage

---

## 📦 Installation (Load Unpacked)

1. Clone or download this repository
2. Open Chrome and navigate to `chrome://extensions/`
3. Enable **Developer Mode** (toggle in the top right)
4. Click **Load unpacked** and select the project folder
5. The extension icon will appear in your Chrome toolbar - click it to start saving!

---

## 💡 How to Use

| Action | How |
|---|---|
| Save a link or note | Type in the input field → click **SAVE INPUT** |
| Save the current tab | Click **SAVE TAB** |
| Delete all saved leads | Double-click **DELETE ALL** |

All saved leads are displayed as clickable links that open in a new tab.

---

## 📁 Project Structure

```
├── index.html       # Extension popup UI
├── index.js         # Core logic (save, render, delete)
├── index.css        # Styles
├── manifest.json    # Chrome Extension configuration (Manifest V3)
└── icon.png         # Extension icon
```

---

## 🔧 Permissions

This extension only requests the `tabs` permission - used solely to read the URL of the currently active tab when you click **Save Tab**. No data is sent anywhere; everything stays local in your browser.

---

## 🌱 Possible Future Improvements

- Edit or delete individual leads
- Add labels/tags to categorize links
- Export leads as a `.txt` or `.csv` file
- Sync leads across devices using Chrome's `sync` storage
- Search/filter through saved leads

---

## Built With ❤️ Sushyam Nagallapati

---
## 📄 License

MIT - free to use, modify, and share.
