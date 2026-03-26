# 🚀 Google Drive to YouTube Automation

Automatically bulk upload videos from Google Drive to YouTube — with crash recovery, duplicate detection, and daily limit handling. Runs entirely in Google Colab, no local setup needed.

## What it does

- Scans all folders and subfolders in a specified Google Drive folder
- Downloads each video temporarily to Colab
- Uploads videos to YouTube as **private** videos
- Adds every video to a YouTube playlist automatically
- Copies documents and files to a new Drive location (preserving folder structure)
- Updates each video description with the matching Drive folder link

## Features

| Feature | Description |
|---|---|
| ✅ Duplicate detection | Checks YouTube playlist before uploading — skips videos already there |
| ✅ Crash recovery | Saves progress to JSON — just re-run if Colab disconnects |
| ✅ Daily limit handling | Pauses gracefully when YouTube upload limit is hit — resume next day |
| ✅ Auto retry | Retries failed uploads automatically |
| ✅ Temp file cleanup | Deletes downloaded video after each upload to save Colab storage |
| ✅ Recursive folders | Processes all subfolders automatically |

## Quick Start

### 1. Set up Google Cloud credentials

1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project (or use an existing one)
3. Enable these APIs:
   - **Google Drive API**
   - **YouTube Data API v3**
4. Go to **APIs & Services → Credentials → Create OAuth 2.0 Client ID**
5. Application type: **Desktop App**
6. Download the JSON file — this is your `client_secret.json`

### 2. Open the notebook in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DishaniD/youtube-drive-uploader/blob/main/Drive_to_YouTube_Automation.ipynb)

Or manually: go to [colab.research.google.com](https://colab.research.google.com) → File → Open notebook → GitHub → paste this repo URL

### 3. Fill in your configuration

In **Step 2** of the notebook, fill in:

```python
SOURCE_FOLDER_ID = "YOUR_SOURCE_FOLDER_ID_HERE"      # Google Drive folder with your videos
DEST_FOLDER_ID   = "YOUR_DESTINATION_FOLDER_ID_HERE" # Where documents will be copied
PLAYLIST_NAME    = "Your Playlist Name Here"          # YouTube playlist name
```

**How to find your Google Drive folder ID:**
Open the folder in Google Drive → look at the URL:
```
https://drive.google.com/drive/folders/THIS_IS_YOUR_FOLDER_ID
```

### 4. Run the cells one by one

Click the ▶️ play button on each cell in order.

## If it stops mid-way

No problem — progress is saved automatically. Just:
1. Re-run **Step 3** (upload client_secret)
2. Re-run **Step 4** (authenticate)
3. Re-run **Step 5** (automation) — it will skip already uploaded videos

## YouTube daily upload limits

YouTube limits how many videos you can upload per day. If the script hits the limit it will pause and tell you to run again tomorrow. Your progress is saved so it picks up exactly where it left off.

## Tech stack

- Python 3
- Google Colab
- Google Drive API v3
- YouTube Data API v3
- `google-api-python-client`
- `google-auth-oauthlib`

## Project structure

```
youtube-drive-uploader/
├── Drive_to_YouTube_Automation.ipynb   # Main notebook
├── .gitignore                          # Keeps secrets out of git
└── README.md                           # This file
```

## ⚠️ Important notes

- Never commit your `client_secret.json` or `token.pickle` to GitHub — they give access to your Google account
- The `.gitignore` in this repo already excludes these files
- Uploaded videos are set to **private** by default — you can change this in the notebook

## Author

Built by [Dishani Dilrukshi](https://github.com/DishaniD)
