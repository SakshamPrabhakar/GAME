# 🐱🐭 Cat & Mouse Hunt

A fast-paced, arcade-style browser game where you control a cat hunting mice in a dynamic grid-based arena. Built with vanilla HTML, CSS, and JavaScript for maximum compatibility and performance.

## 🎮 Game Overview

**Cat & Mouse Hunt** is an engaging browser game that challenges players to catch as many mice as possible within a 60-second time limit. The game features smooth animations, responsive controls, and an intuitive touch interface that works seamlessly on both desktop and mobile devices.

## ✨ Features

- **Fast-paced gameplay** - 60-second time limit for intense action
- **Responsive design** - Works perfectly on desktop, tablet, and mobile
- **Touch controls** - Intuitive swipe and directional pad for mobile devices
- **Keyboard support** - Arrow keys and spacebar for desktop players
- **Dynamic mouse spawning** - Mice appear from all four edges of the arena
- **Smooth animations** - Cat movement and attack animations
- **Score tracking** - Real-time score display
- **Auto-resize** - Automatically adjusts to different screen sizes
- **Cross-platform** - No installation required, runs in any modern browser

## 🎯 How to Play

### Objective
Catch as many mice as possible before time runs out!

### Controls

#### Desktop (Keyboard)
- **Arrow Keys** - Move the cat in four directions
- **Spacebar** - Attack/Swipe to catch mice
- **R** - Reset the game

#### Mobile/Touch
- **Directional Pad** - Four arrow buttons for movement
- **Swipe Button** - Large button for attacking/catching mice

### Game Mechanics

1. **Movement**: The cat can move in four directions (up, down, left, right)
2. **Hunting**: Use the attack button to catch mice that are adjacent to your cat
3. **Scoring**: Each mouse caught adds 1 point to your score
4. **Time Pressure**: You have exactly 60 seconds to achieve the highest score
5. **Mouse Behavior**: Mice spawn from the edges and move randomly around the arena

### Game Board
- **Grid Size**: 12 columns × 8 rows
- **Tile Size**: Automatically adjusts based on screen size (34px - 64px)
- **Maximum Width**: 820px for optimal gameplay experience

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software or installations required

### Installation & Running
1. **Download** the project files
2. **Open** `index.html` in your web browser
3. **Start playing** immediately!

### Alternative Methods
- **Local Server**: Run a local HTTP server for development
- **Web Hosting**: Upload to any web hosting service
- **GitHub Pages**: Deploy directly from a GitHub repository

## 🛠️ Technical Details

### Technology Stack
- **Frontend**: Pure HTML5, CSS3, and JavaScript (ES5+)
- **Graphics**: SVG-based sprites for crisp, scalable graphics
- **Styling**: Modern CSS with flexbox and grid layouts
- **Responsiveness**: CSS media queries and dynamic sizing

### Browser Compatibility
- **Modern Browsers**: Chrome 60+, Firefox 55+, Safari 12+, Edge 79+
- **Mobile Browsers**: iOS Safari, Chrome Mobile, Samsung Internet
- **Legacy Support**: Works on older browsers with basic functionality

### Performance Features
- **Optimized Rendering**: Efficient DOM manipulation and CSS transitions
- **Touch Optimization**: Passive event listeners and touch-action CSS properties
- **Memory Management**: Proper cleanup of game objects and intervals
- **Responsive Design**: Dynamic tile sizing based on viewport dimensions

## 📱 Mobile Experience

The game is specifically optimized for mobile devices:

- **Touch Controls**: Intuitive directional pad and large action button
- **Responsive Layout**: Automatically adjusts to different screen orientations
- **Performance**: Optimized for mobile processors and touch interactions
- **Accessibility**: Large touch targets and clear visual feedback

## 🎨 Customization

### Modifying Game Parameters
You can easily customize various game aspects by editing the JavaScript code:

```javascript
// Game configuration
var COLS = 12,           // Number of columns
    ROWS = 8,            // Number of rows
    TILE = 60,           // Base tile size
    MW = 720;            // Mouse walk interval (ms)

// Game timing
var time = 60;           // Game duration in seconds
```

### Visual Customization
- **Colors**: Modify CSS variables for different color schemes
- **Sprites**: Replace SVG symbols with custom graphics
- **Animations**: Adjust CSS keyframes for different effects
- **Layout**: Modify CSS grid and flexbox properties

## 🔧 Development

### Project Structure
```
CatMouseHunt/
├── index.html          # Main game file (HTML, CSS, JS combined)
└── README.md           # This documentation file
```

### Code Organization
The game code is organized into logical sections:
- **Game State Management**: Score, time, and game loop
- **Entity Management**: Cat and mouse creation, positioning, and movement
- **Input Handling**: Keyboard and touch event processing
- **Rendering**: Dynamic positioning and visual updates
- **Utility Functions**: Helper functions for common operations

### Adding Features
The modular code structure makes it easy to add new features:
- **Power-ups**: Add special abilities or temporary effects
- **Levels**: Implement progressive difficulty increases
- **Sound Effects**: Add audio feedback for actions
- **Multiplayer**: Extend for local or online multiplayer

## 🐛 Troubleshooting

### Common Issues

**Game not loading**
- Ensure JavaScript is enabled in your browser
- Check browser console for error messages
- Verify file integrity and permissions

**Controls not responding**
- Check if the game board has focus (click on it)
- Ensure no other applications are capturing keyboard input
- On mobile, verify touch events are working

**Performance issues**
- Close other browser tabs and applications
- Update to the latest browser version
- Check if hardware acceleration is enabled

### Browser-Specific Notes

- **Safari**: May require user interaction before audio/video works
- **Firefox**: Touch events work best with recent versions
- **Chrome**: Optimal performance and feature support
- **Edge**: Full compatibility with modern versions

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Here are some ways you can help:

1. **Bug Reports**: Report issues and unexpected behavior
2. **Feature Requests**: Suggest new gameplay mechanics or improvements
3. **Code Improvements**: Submit pull requests for optimizations
4. **Documentation**: Help improve this README or add code comments
5. **Testing**: Test on different devices and browsers

## 🙏 Acknowledgments

- **Game Design**: Inspired by classic arcade hunting games
- **Graphics**: Custom SVG sprites for crisp, scalable visuals
- **Mobile Optimization**: Touch-first design principles
- **Performance**: Optimized for smooth gameplay across devices

## 📞 Support

If you encounter any issues or have questions:

1. Check this README for troubleshooting steps
2. Review the browser console for error messages
3. Test in different browsers to isolate issues
4. Create an issue report with detailed information

---

**Enjoy hunting mice with your cat!** 🐱🎯

*Last updated: December 2024*
