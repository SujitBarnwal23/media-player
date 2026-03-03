# 🎬 Movie Player

A modern HTML5 video player with advanced skip functionality that works locally and on GitHub Pages.

## ✨ Features

- 🎥 **Video Playback**: Full HTML5 video player with controls
- ⏯️ **Skip Controls**: 
  - ⏪ Skip Back 5 seconds
  - ⏩ Skip Forward 5 seconds  
  - ⏮️ Skip Back 10 seconds
  - ⏭️ Skip Forward 10 seconds
- ⌨️ **Keyboard Shortcuts**:
  - `Space` - Play/Pause
  - `←/→` - Skip 5 seconds
  - `↑/↓` - Volume control
- 🎨 **Modern UI**: Beautiful gradient design with responsive layout
- 🔄 **Visual Feedback**: Buttons highlight when skip is successful

## 🚀 How to Use

1. Open the player in your browser (`index.html` or `dragon_player.html`)
2. Click **Choose Video File**
3. Select any supported video file from your computer
4. Use buttons or keyboard shortcuts for playback and skip controls

## 🌐 Deploy on GitHub Pages

1. Push this folder to a GitHub repository
2. In GitHub, open **Settings → Pages**
3. Under **Build and deployment**, set:
  - **Source**: Deploy from a branch
  - **Branch**: `main` (root)
4. Save and wait for deployment
5. Open: `https://<your-username>.github.io/<your-repo>/`

Notes:
- `index.html` is the GitHub Pages entry point and redirects to `dragon_player.html`
- Due to browser security, hosted pages cannot auto-load videos from your local disk; select a file each time

## 📁 Project Structure

```
chrome_players/
├── index.html                 # GitHub Pages entry point
├── dragon_player.html          # Main video player
└── .gitignore                 # Excludes large video files
```

## 🎯 Perfect for

- Watching long movies with precise seeking
- Educational content review
- Any video where you need quick 5-second jumps
- Personal/local video playback with precise seeking

## 🔧 Technical Details

- **Pure HTML5/CSS/JavaScript** - No external dependencies
- **Cross-browser compatible** - Works in Chrome, Firefox, Edge
- **Responsive design** - Adapts to different screen sizes
- **Browser-friendly** - Works offline and can be hosted on GitHub Pages

---

**Made with ❤️ for the perfect movie watching experience!**
