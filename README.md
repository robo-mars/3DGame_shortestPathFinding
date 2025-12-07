# 3D Pathfinding Simulator

An interactive 3D pathfinding visualization tool that demonstrates A* and Dijkstra's algorithms with a robot navigating through obstacles in an immersive game environment.

## Features

- **Pathfinding Algorithms**: A* Search and Dijkstra's algorithm visualization
- **Interactive Grid**: Click to place start, goal, and obstacle positions
- **3D Environment**: Mountains, snowfall, trees, fences, and farm animals
- **Robot Animation**: Watch the robot navigate the computed path
- **Customizable Settings**: Adjust grid size, animation speed, and obstacle patterns

## Prerequisites

- Node.js (version 16 or higher)
- npm (comes with Node.js)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd pathfinding_simulator
```

2. Install dependencies:
```bash
npm install
```

## Running the Application

Start the development server:
```bash
npm start
```

The application will open automatically in your default browser at `http://localhost:3000`.

## Usage

### Controls

| Action | Description |
|--------|-------------|
| Left Click | Interact with grid (based on current mode) |
| Right Click + Drag | Rotate camera |
| Scroll Wheel | Zoom in/out |

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| S | Switch to Start mode |
| G | Switch to Goal mode |
| W | Switch to Wall mode |
| C | Switch to Clear mode |

### Edit Modes

- **Start**: Click a cell to set the robot's starting position
- **Goal**: Click a cell to set the goal (coin) position
- **Wall**: Click cells to toggle obstacles
- **Clear**: Click cells to remove obstacles

### Presets

- **Empty**: Clear all obstacles
- **Maze**: Checkerboard pattern
- **Random**: Random obstacle distribution (30%)
- **Spiral**: Spiral-shaped obstacles

## Project Structure

```
pathfinding_simulator/
├── src/
│   └── PathfindingSimulator.jsx   # Main React component
├── public/
├── package.json                    # Dependencies and scripts
├── requirements.txt                # Python dependencies (if using Flask backend)
├── Project_Report.txt              # Detailed project documentation
├── .gitignore
└── README.md
```

## Technologies Used

- **React** 19.2.1 - Frontend framework
- **Three.js** 0.181.2 - 3D graphics library
- **React Scripts** 5.0.1 - Build tooling

## Building for Production

Create an optimized production build:
```bash
npm run build
```

The build output will be in the `build/` directory.

## Troubleshooting

### Application not starting
- Ensure Node.js is installed: `node --version`
- Delete `node_modules` and reinstall: `rm -rf node_modules && npm install`

### 3D scene not rendering
- Check browser console for WebGL errors
- Ensure your browser supports WebGL

### Click interactions not working
- Refresh the page
- Check that the correct edit mode is selected

## License

This project is for educational purposes.
