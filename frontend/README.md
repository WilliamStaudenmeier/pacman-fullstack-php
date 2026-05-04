# Frontend

JavaScript-based Pacman game frontend using Parcel bundler.

## Setup

### Requirements
- Node.js 14+
- npm or yarn

### Installation

```bash
npm install
```

### Development

```bash
npm start
```

The development server will open at `http://localhost:1234` (or another port if 1234 is busy).

### Build for Production

```bash
npm run build
```

Output files will be in the `dist/` directory.

## Configuration

Create a `.env` file to customize the API base URL:

```
PARCEL_API_BASE=http://localhost:8000/backend
```

Default: `http://localhost:8000/backend`

## Game Assets

Audio files should be placed in the `sounds/` directory:
- `munch.wav` - Dot collection sound
- `pill.wav` - Power pill collection sound
- `game_start.wav` - Game start sound
- `death.wav` - Game over sound
- `eat_ghost.wav` - Ghost eaten sound

### Creating Sample Sounds

If you don't have sound files, you can create simple ones using command-line tools:

```bash
# Create a 0.2s beep sound (munch)
ffmpeg -f lavfi -i "sine=f=800:d=0.2" sounds/munch.wav

# Create a 0.3s beep (pill)
ffmpeg -f lavfi -i "sine=f=1000:d=0.3" sounds/pill.wav

# Create a 0.5s beep (game_start)
ffmpeg -f lavfi -i "sine=f=1200:d=0.5" sounds/game_start.wav

# Create a 0.4s low beep (death)
ffmpeg -f lavfi -i "sine=f=200:d=0.4" sounds/death.wav

# Create a 0.3s high beep (eat_ghost)
ffmpeg -f lavfi -i "sine=f=1500:d=0.3" sounds/eat_ghost.wav
```

## Asset Attribution

- `background.jpg` - Add your own background image to the root directory
