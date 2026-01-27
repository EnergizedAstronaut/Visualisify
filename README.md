# Visualisify - Spotify Data Visualizer

A beautiful, privacy-focused web application to visualize your Spotify listening history.

![Spotify Visualizer](https://img.shields.io/badge/React-18.2.0-blue)
![Vite](https://img.shields.io/badge/Vite-5.0.8-purple)
![Recharts](https://img.shields.io/badge/Recharts-2.5.0-green)

## Features

- 🎵 **Privacy First**: All data processing happens locally in your browser
- 📊 **Comprehensive Stats**: Total listening time, streams, unique artists & tracks
- 🏆 **Top Lists**: Your most played artists and tracks
- 📈 **Interactive Charts**: Visualize listening patterns by hour and over time
- 🎨 **Beautiful Design**: Dark theme with Spotify green accents and smooth animations
- 📱 **Responsive**: Works perfectly on desktop, tablet, and mobile

## How to Use

1. Request your data from [Spotify's Privacy Settings](https://www.spotify.com/account/privacy/)
2. Wait for Spotify to email you (usually takes a few days)
3. Download and extract the ZIP file
4. Upload all JSON files from your data folder to the app
5. Explore your listening insights!

## Installation

```bash
# Clone the repository
git clone <your-repo-url>

# Navigate to project directory
cd spotify-visualizer

# Install dependencies
npm install

# Start development server
npm run dev
```

## Building for Production

```bash
# Create production build
npm run build

# Preview production build
npm run preview
```

## Tech Stack

- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Recharts** - Chart library for data visualization
- **CSS3** - Styling with custom properties and animations

## Project Structure

```
spotify-visualizer/
├── src/
│   ├── components/
│   │   ├── Charts.jsx          # Chart visualizations
│   │   ├── FileUpload.jsx      # File upload interface
│   │   ├── Instructions.jsx    # Usage instructions
│   │   ├── StatsGrid.jsx       # Statistics cards
│   │   └── TopLists.jsx        # Top artists/tracks lists
│   ├── App.jsx                 # Main application component
│   ├── App.css                 # App-specific styles
│   ├── index.css               # Global styles and animations
│   └── main.jsx                # Application entry point
├── index.html                  # HTML template
├── package.json                # Dependencies and scripts
└── vite.config.js              # Vite configuration
```

## Data Processing

The app processes Spotify's JSON export files, specifically looking for:
- `StreamingHistory*.json` files
- `endsong*.json` files

It extracts and calculates:
- Total listening time and stream count
- Unique artists and tracks
- Most played artists and tracks (by time)
- Listening patterns by hour of day
- Listening trends over months

## Design Philosophy

The design features:
- **Bold Typography**: Bebas Neue for headers, Work Sans for body
- **Spotify-Inspired Colors**: Green (#1DB954) as primary accent
- **Smooth Animations**: Staggered reveals, hover effects, floating elements
- **Dark Theme**: Easy on the eyes for extended use
- **Modern Layout**: CSS Grid and Flexbox for responsive design

## Privacy & Security

- ✅ All processing happens in your browser
- ✅ No data is sent to any server
- ✅ No tracking or analytics
- ✅ Your data stays on your device

## Browser Compatibility

Works on all modern browsers that support:
- ES6+ JavaScript
- CSS Grid and Flexbox
- FileReader API

## License

MIT License - feel free to use this project however you'd like!

## Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## Acknowledgments

- Inspired by the original [spotify-data-visualiser](https://github.com/JonaWe/spotify-data-visualiser) by JonaWe
- Built with love for Spotify users 💚
