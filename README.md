# 🐍 Browser-Snake-Game
A modern, visually stunning Snake game built with HTML5 Canvas and JavaScript featuring beautiful animations, multiple difficulty levels, and theme switching.


<img width="1707" height="1071" alt="Screenshot 2025-12-09 at 4 01 43 PM" src="https://github.com/user-attachments/assets/8b3d5796-45bd-4a44-884b-b1903f5f4642" />
<img width="1705" height="1068" alt="Screenshot 2025-12-09 at 4 02 52 PM" src="https://github.com/user-attachments/assets/587f3088-f0a7-4be4-ab2b-ba3cef4ce1c0" />


## ✨ Features

- 🎨 **Dual Themes**: Toggle between light mode (with floating shapes) and dark mode (with animated stars and galaxy effects)
- ⚡ **Three Difficulty Levels**: 
  - 🐢 Low Speed: Starts slow, gradually increases
  - 🏃 Medium Speed: Balanced challenge
  - 🚀 High Speed: Expert mode for pros!
- 🍎 **Three Food Types**:
  - Apple (+1 length, +10 points)
  - Orange (+2 length, +25 points)
  - Grape (+3 length, +50 points)
- 📊 **High Score Tracking**: Saves your best score, longest time, and most foods eaten
- 🎮 **Progressive Difficulty**: Speed increases automatically over time
- 💫 **Stunning Visual Effects**: Glowing snake, animated backgrounds, smooth gradients
- 📱 **Responsive Design**: Works on various screen sizes

## 🎮 How to Play

1. Open `index.html` in any modern web browser
2. Select your preferred speed level
3. Click "PLAY" to start
4. Use arrow keys to control the snake:
   - ⬆️ Up Arrow
   - ⬇️ Down Arrow
   - ⬅️ Left Arrow
   - ➡️ Right Arrow
5. Eat food to grow and earn points
6. Avoid hitting walls or yourself!

## 🚀 Live Demo

[Play the game here](https://SrichaPandey.github.io/browser-snake-game/)

## 🛠️ Technologies Used

### Frontend
- ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
- ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
- ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

### Core Technologies
- **HTML5 Canvas API** - 2D game rendering
- **Vanilla JavaScript (ES6+)** - Game logic and interactivity
- **CSS3 Animations** - Visual effects and theme transitions
- **LocalStorage API** - Persistent high score tracking

### Advanced Features
- **CSS Gradients** (Linear & Radial) - Dynamic backgrounds
- **CSS Keyframes** - Star animations, shooting stars, floating shapes
- **Glassmorphism** - Modern UI with backdrop-filter
- **Shadow Effects** - Glowing elements
- **Event Listeners** - Keyboard input handling
- **Canvas 2D Context** - Shape drawing and rendering
- **SetInterval API** - Game loop and timing

### Design Patterns
- Game Loop Pattern
- State Management
- Collision Detection Algorithm
- Progressive Difficulty System
- Theme Toggle System

### Performance
- 60 FPS capable rendering
- Efficient canvas operations
- Minimal DOM manipulation
- Memory-optimized intervals

### Browser APIs Used
- Canvas API
- LocalStorage API
- Keyboard Event API
- DOM API
- Timing API (setInterval/clearInterval)

## 📊 Technical Specifications

| Feature | Specification |
|---------|--------------|
| Canvas Size | 800x800 pixels |
| Grid Resolution | 40x40 (20px boxes) |
| Game Speed Range | 25ms - 150ms per frame |
| Food Types | 3 (Apple, Orange, Grape) |
| Difficulty Levels | 3 (Low, Medium, High) |
| Themes | 2 (Light, Dark) |
| Animated Elements | 200+ stars + 15 shapes |

## 🌐 Browser Support

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

**Requirements:**
- HTML5 Canvas support
- ES6 JavaScript support
- LocalStorage enabled

## 📥 Installation

1. Clone this repository:
```bash
   git clone https://github.com/SrichaPandey/browser-snake-game.git
```

2. Navigate to the project folder:
```bash
   cd browser-snake-game
```

3. Open `index.html` in your browser:
```bash
   # On Windows
   start index.html
   
   # On Mac
   open index.html
   
   # On Linux
   xdg-open index.html
```

## 🎯 Game Mechanics

- **Speed System**: The game speed increases every 10-15 seconds (depending on difficulty)
- **Scoring**: Different foods give different points and growth
- **Collision Detection**: Game ends when hitting walls or self
- **Theme Toggle**: Switch between light and dark modes anytime


Give a ⭐️ if you enjoyed this project!

---

Made with ❤️ and JavaScript
