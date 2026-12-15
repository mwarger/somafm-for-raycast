# Developing SomaFM for Raycast

Clone the repository and use Node.js 24 with Raycast running on macOS. Run `npm ci` and `npm run dev` to load the development extension. Add the widgets using **Manage Widgets**.

## Project Structure

```
src/
├── browse-stations.tsx # Main browse command
├── menu-bar-player.tsx # Menu bar extension
├── widgets/            # Player and Favorites widgets
├── types/              # TypeScript interfaces
├── utils/              # API, player, and storage utilities
└── hooks/              # React hooks for state management
```

## To Contribute

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run `npm run lint` to ensure code quality
5. Run `npm test -- --run` and `npm run build -- -e dist`. Test the distribution build in Raycast.
6. Submit a pull request
