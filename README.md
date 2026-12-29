# PlaySoundTester

Minecraft plugin for browsing and testing every available in-game sound through an interactive GUI.

![Java](https://img.shields.io/badge/Java-17%2B-orange) ![Platform](https://img.shields.io/badge/Platform-Spigot%20%7C%20Paper-blue)

## About

PlaySoundTester gives players and server administrators a simple way to preview any of Minecraft's built-in sounds without memorising sound IDs. Open the GUI with `/pst`, browse all sounds, click to play, and adjust volume and pitch on the fly. Handy for server builders, resource pack creators, and map makers.

## Features

- In-game GUI listing every Minecraft sound
- Click-to-play with configurable volume and pitch
- Alias `/pst` for quick access
- No database or external dependencies required

## Requirements

- Java 17+
- Spigot or Paper server (API version 1.13+)

## Setup

1. Build the JAR with Maven:
   ```bash
   git clone https://github.com/Firestone82/play-sound-tester.git
   cd play-sound-tester
   mvn clean package
   ```
2. Place `target/PlaySoundTester-1.0.jar` in your server's `plugins/` directory.
3. Restart the server.
4. Run `/playsoundtester` or `/pst` in-game to open the sound browser.

## License

[MIT](LICENSE)
