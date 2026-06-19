# youtube-to-gdrive

Download YouTube videos (including live stream recordings) and automatically save them to a Google Drive folder via **Google Drive for Desktop**, using `yt-dlp` + `ffmpeg`. Runs entirely locally — no Google Colab or OAuth setup required.

## Prerequisites

- Python 3.9+
- [Google Drive for Desktop](https://www.google.com/drive/download/) installed, signed in, with the target folder already created in your Drive
- [ffmpeg](https://www.gyan.dev/ffmpeg/builds/) (on Windows, install via `winget install Gyan.FFmpeg`)

## Installation

```bash
pip install -r requirements.txt
```

## Usage

1. Open `download_youtube_to_drive.ipynb` with Jupyter:
   ```bash
   jupyter notebook download_youtube_to_drive.ipynb
   ```
2. Run the **Step 1** cell — this detects the Google Drive sync folder on your computer.
3. In the **Step 2** cell, set:
   - `daftar_url_video` — the list of YouTube URLs to download.
   - `nama_folder_drive` — the destination folder name in My Drive. Can be a subfolder, e.g. `os.path.join('Parent', 'Sub')`.
4. Run that cell. Videos are downloaded into the local sync folder, then automatically uploaded to the cloud by Google Drive for Desktop.

## Notes

- Output filenames include the video ID (`%(id)s`) so videos with identical titles don't overwrite each other.
- If the drive hosting the Google Drive for Desktop cache (usually `C:`) is nearly full, syncing can fail with a "No space left on device" error. Make sure there's enough free space before downloading large videos.
