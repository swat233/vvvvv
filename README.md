# 💕 Valentine's Day Interactive Card

A playful, interactive Valentine's Day card where the "No" button runs away and the "Yes" button grows bigger! Perfect for asking someone special to be your Valentine.

![Valentine Card Preview](https://img.shields.io/badge/Valentine-2025-ff1744?style=for-the-badge&logo=heart)

## ✨ Features

- 🎯 **Interactive Buttons** - The "No" button dodges your cursor/finger
- 📈 **Growing Yes Button** - Gets bigger every time "No" escapes
- 🎊 **Confetti Celebration** - Spectacular confetti animation when they say yes
- 🎨 **Beautiful Design** - Modern gradient background with floating hearts
- 📱 **Fully Responsive** - Works perfectly on mobile, tablet, and desktop
- ♿ **Accessible** - ARIA labels, keyboard navigation, and reduced motion support
- 🎭 **Animated SVG Character** - Cute animated character with blinking eyes and wiggling ears

## 🚀 Quick Start

1. **Download** the `valentine.html` file
2. **Open** it in any web browser
3. **Customize** the name in the HTML (line 250)
4. **Share** with your Valentine!

## 🎨 Customization

### Change the Name

Find this line in the HTML and replace "Morgan" with your Valentine's name:

```html
<h1>Morgan, will you be my Valentine?</h1>
```

### Customize Colors

All colors are defined as CSS variables at the top of the file. Change these to match your preferred color scheme:

```css
:root {
  --bg-primary: #ffb3d9;
  --bg-secondary: #ffe6f7;
  --yes-primary: #ff1744;
  /* ... more colors */
}
```

### Adjust Button Behavior

Modify these constants in the JavaScript section:

```javascript
const MAX_YES_SCALE = 2.4;          // How big the Yes button can grow
const YES_SCALE_INCREMENT = 0.12;   // How much it grows each time
const NO_ESCAPE_RADIUS = 150;       // Distance at which No button starts running
const NO_PUSH_DISTANCE = 160;       // How far No button jumps away
```

## 🛠️ Technical Details

### Technologies Used

- **Pure HTML/CSS/JavaScript** - No frameworks required
- **Canvas Confetti** - For celebration effects
- **Google Fonts** - Righteous & Quicksand
- **SVG Animations** - For the animated character

### Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### No Build Process Required

This is a single HTML file with everything embedded - no installation, no build steps, no dependencies to manage!

## 📱 Mobile Optimization

- Touch-friendly button sizes
- Responsive layout using CSS clamp()
- Optimized animations for mobile performance
- Viewport-fit for notched devices

## ♿ Accessibility Features

- Semantic HTML structure
- ARIA labels and live regions
- Keyboard navigation support
- Focus indicators for keyboard users
- Reduced motion support for users with vestibular disorders
- High contrast text for readability

## 🎭 How It Works

1. **The Chase**: When you hover near or touch the "No" button, it calculates the distance and "runs away" in the opposite direction
2. **Yes Growth**: Each time the "No" button escapes, the "Yes" button grows slightly larger
3. **Celebration**: When "Yes" is clicked, the interface transforms to show a success message with confetti

## 📄 License

MIT License - Feel free to use this for your Valentine's Day proposal!

## 💝 Perfect For

- Valentine's Day proposals
- Anniversary surprises
- Cute relationship prompts
- Wedding proposals (just customize the text!)
- Just telling someone you like them

## 🤝 Contributing

Feel free to fork this project and make it your own! Some ideas:

- Add sound effects
- Create different themes (dark mode, different holidays)
- Add more animation effects
- Create different character designs
- Multi-language support

## 💌 Credits

Created with ❤️ for those brave enough to ask someone special to be their Valentine!

---

**Made with love by someone who believes in romantic gestures** 💕

⭐ If this helped you win someone's heart, consider giving it a star!
