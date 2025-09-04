# 🧮 Pocket Calculator

A modern, responsive calculator built with vanilla HTML, CSS, and JavaScript. Features a sleek design with smooth animations and full keyboard support.

![Calculator Preview](https://img.shields.io/badge/Status-Active-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## ✨ Features

- 🎨 **Modern Glass-morphism Design** - Beautiful translucent interface with backdrop blur effects
- ⌨️ **Full Keyboard Support** - Use your keyboard for all calculator operations
- 📱 **Responsive Layout** - Works perfectly on desktop, tablet, and mobile devices
- 🎯 **Precise Calculations** - Handles decimal numbers and complex expressions
- 🌙 **Elegant Animations** - Smooth hover effects and button interactions
- 🔊 **Visual Feedback** - Clear button press animations and states
- ⚡ **Fast Performance** - Lightweight and optimized for speed

## 🚀 Demo

[Live Demo](https://avivelany.github.io/Pocket-Calculator/)

## 📋 Operations Supported

- ➕ Addition
- ➖ Subtraction  
- ✖️ Multiplication
- ➗ Division
- 📊 Percentage
- 🔢 Decimal numbers
- 🗑️ Clear (AC)
- ⬅️ Delete last character (DE)

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `0-9` | Number input |
| `+` `-` `*` `/` | Math operators |
| `Enter` or `=` | Calculate result |
| `Escape` | Clear all (AC) |
| `Backspace` | Delete last character |
| `.` | Decimal point |
| `%` | Percentage |

## 🛠️ Installation & Usage

### Option 1: Download and Run Locally

1. **Clone the repository:**
   \`\`\`bash
   git clone https://github.com/AvivElany/Pocket-Calculator.git
   cd Pocket-Calculator
   \`\`\`

2. **Open in browser:**
   - Simply open `index.html` in your web browser
   - Or use a local server:
   \`\`\`bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js http-server
   npx http-server
   \`\`\`

### Option 2: GitHub Pages

Visit the live demo at: [https://avivelany.github.io/Pocket-Calculator/](https://avivelany.github.io/Pocket-Calculator/)

## 📁 Project Structure

\`\`\`
Pocket-Calculator/
├── index.html          # Main HTML file
├── calculator.css      # Styling and animations
├── calculator.js       # Calculator logic and functionality
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
\`\`\`

## 🎨 Design Features

- **Glass-morphism Effect**: Modern translucent design with backdrop blur
- **Gradient Backgrounds**: Beautiful color transitions
- **Smooth Animations**: Hover effects and button interactions
- **Responsive Grid**: Perfect button layout on all screen sizes
- **Typography**: Clean, readable fonts optimized for numbers

## 🧩 Technical Details

### HTML5
- Semantic structure
- Accessibility features
- Meta tags for SEO

### CSS3
- Flexbox and Grid layouts
- CSS3 animations and transitions
- Custom properties (CSS variables)
- Media queries for responsiveness

### JavaScript (ES6+)
- Event delegation
- Error handling
- Keyboard event listeners
- Modern ES6+ syntax

## 🔧 Customization

### Colors
Edit the CSS custom properties in `calculator.css`:

\`\`\`css
:root {
  --primary-color: #667eea;
  --secondary-color: #764ba2;
  --accent-color: #ff6b6b;
  --text-color: #ffffff;
}
\`\`\`

### Animations
Modify transition durations and easing functions:

\`\`\`css
.btn {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
\`\`\`

## 🐛 Bug Reports & Feature Requests

If you encounter any bugs or have feature requests, please:

1. Check existing [Issues](https://github.com/AvivElany/Pocket-Calculator/issues)
2. Create a new issue with detailed description
3. Include browser information and steps to reproduce

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create a feature branch (\`git checkout -b feature/AmazingFeature\`)
3. Commit your changes (\`git commit -m 'Add some AmazingFeature'\`)
4. Push to the branch (\`git push origin feature/AmazingFeature\`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

**Aviv Elany**
- GitHub: [@AvivElany](https://github.com/AvivElany)
- LinkedIn: [Aviv Elany](https://linkedin.com/in/aviv-elany)

## 🙏 Acknowledgments

- Inspired by modern calculator designs
- Built with passion for clean, functional code
- Thanks to the open-source community

---

⭐ If you like this project, please give it a star on GitHub! ⭐
