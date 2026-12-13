# Vinyl Player for Spotify

A web-based retro vinyl record player interface for your Spotify playback. 

<!-- live-links -->
**Live:** [gitguy268.github.io/vinyl-player-for-spotify](https://gitguy268.github.io/vinyl-player-for-spotify/) · [vinyl-player-for-spotify.vercel.app](https://vinyl-player-for-spotify.vercel.app)
<!-- /live-links -->

<!-- run-steps:start -->
## Run it locally, step by step

1. **Get the code:**

   ```sh
   git clone https://github.com/Gitguy268/vinyl-player-for-spotify.git
   cd vinyl-player-for-spotify
   ```

2. **Start a local web server** (Python 3 comes with macOS and most Linux systems):

   ```sh
   python3 -m http.server 8000
   ```

3. **Open <http://localhost:8000/>** in your browser. Press `Ctrl+C` in the terminal to stop.
<!-- run-steps:end -->

## Features
* **Visual Vinyl Player**: Enjoy a classic vinyl aesthetic while listening to your favorite Spotify tracks.
* **Web-Based**: Built with standard web technologies.
* **Spotify Integration**: Connects with your Spotify account to display and control playback.

## Getting Started

### Prerequisites
* A modern web browser.
* A Spotify Premium account (required for Web Playback API features).
* Spotify Developer Application credentials (Client ID) if hosting your own instance.

### Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/Gitguy268/vinyl-player-for-spotify.git
   ```
2. Navigate to the project directory.
3. Add your Spotify Client ID to the configuration (if applicable).
4. Serve the directory using a local web server (e.g., Live Server in VS Code, or `python -m http.server`) and open `index.html` in your browser.

## Usage
1. Click to authenticate with your Spotify account.
2. Start playing music and watch the vinyl spin!

## Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## License
This project is open-source and available under the [Apache 2.0 License](LICENSE).

## Offline tag repair

New local imports use the compact [Tag-rep-0.2B](https://github.com/Gitguy268/Tag-rep-0.2B) model.
Before importing, press **Alt+Shift+M** (Option+Shift+M on Mac) and choose
[tag-rep.tr4](https://huggingface.co/Lucasgitguy-co/Tag-rep-0.2B/resolve/main/tag-rep.tr4)
to use the full model for this tab. The player reads the file locally. It never writes
to the source audio. Existing cached entries are unchanged. Ambiguous text can be
misread. Tag-rep code and weights are covered by [Apache 2.0](LICENSE-Tag-rep.txt).
