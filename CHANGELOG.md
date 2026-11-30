# SomaFM for Raycast Changelog

## [Playback Controls] - {PR_MERGE_DATE}

### Added
- Menu bar shows the playing station and current song, with a Stop button (⌘S)
- Stop Somafm Playback command, which you can bind to a hotkey
- Stop Playback action (⌘⇧S) in Browse Stations

### Fixed
- Playing a station now stops the one already playing, instead of stacking up hidden VLC players

## [Initial Version] - {PR_MERGE_DATE}

### Added
- Browse 40+ SomaFM radio stations in Grid or List view
- Smart media player detection (IINA, VLC, Music.app)
- Real-time search across station names, genres, and descriptions
- Favorites system with persistent storage
- Recently played tracking (last 5 stations)
- Now playing information with 30-second auto-refresh
- Menu bar extension for instant access to favorites
- Genre grouping with support for pipe-separated genres
- Sort by name or listener count
- Keyboard shortcuts (1-9 for quick play, ⌘+D for favorites)
- PLS playlist file parsing for direct stream URLs
- View toggle between Grid and List modes
- Clear recently played history option