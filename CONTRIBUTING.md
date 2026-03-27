# Contributing to TERACODEX Workforce Digital Twin

Thank you for your interest in contributing to TERACODEX! This document provides guidelines and information for contributors.

## 🚀 Getting Started

### Prerequisites
- Basic knowledge of HTML5, CSS3, and JavaScript
- Understanding of Canvas API for graphics programming
- Familiarity with pixel art and game development concepts (helpful but not required)

### Development Environment
```bash
# Clone the repository
git clone https://github.com/your-username/teracodex.git
cd teracodex

# Start local development server
python -m http.server 8002
# or use any static file server
npx serve .
```

## 📋 How to Contribute

### 1. Reporting Issues
- Use the [GitHub Issues](https://github.com/your-username/teracodex/issues) page
- Provide clear description of the problem
- Include steps to reproduce
- Add screenshots or GIFs if applicable
- Specify browser and operating system

### 2. Suggesting Features
- Open a feature request issue
- Describe the feature and its benefits
- Provide mockups or examples if possible
- Discuss implementation approach

### 3. Code Contributions

#### Fork and Branch
```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/your-username/teracodex.git
cd teracodex

# Create a feature branch
git checkout -b feature/your-feature-name
```

#### Make Changes
- Follow the existing code style
- Add comments for complex logic
- Test your changes thoroughly
- Ensure cross-browser compatibility

#### Submit Pull Request
```bash
# Commit your changes
git add .
git commit -m "Add: descriptive commit message"
git push origin feature/your-feature-name
```

Then create a Pull Request on GitHub.

## 🎨 Contribution Areas

### 1. Pixel Art Assets
- **Character Sprites**: New employee types, animations
- **Office Elements**: Furniture, decorations, equipment
- **UI Components**: Buttons, panels, icons
- **Backgrounds**: Floor tiles, wall textures

**Asset Guidelines:**
- Use 32x32 or 32x48 pixel dimensions for characters
- Maintain consistent color palette
- Provide multiple animation frames
- Include both light and dark variants

### 2. Behavioral Algorithms
- **Stress Models**: New stress calculation methods
- **Productivity Factors**: Additional productivity influences
- **Team Dynamics**: Inter-employee interactions
- **Workplace Events**: New event types and impacts

**Algorithm Guidelines:**
- Keep calculations performant (60fps target)
- Use realistic behavioral parameters
- Document mathematical models
- Provide configuration options

### 3. User Interface
- **Control Panels**: New interaction options
- **Metrics Display**: Enhanced data visualization
- **Responsive Design**: Mobile and tablet support
- **Accessibility**: Screen reader support, keyboard navigation

### 4. Features & Functionality
- **Scenario Templates**: Pre-built workplace scenarios
- **Data Export**: CSV, JSON export capabilities
- **Save/Load**: Simulation state persistence
- **Multi-language**: Internationalization support

## 📝 Code Style Guidelines

### JavaScript
```javascript
// Use camelCase for variables and functions
const employeeCount = 6;
function updateEmployeeMetrics() { }

// Use descriptive names
const isHighStress = employee.stress > 0.7;

// Add comments for complex logic
// Calculate productivity using focus and stress factors
const productivity = employee.focus * (1 - employee.stress * 0.5);

// Use const/let instead of var
const STRESS_THRESHOLD = 0.4;
let currentFrame = 0;
```

### HTML/CSS
```html
<!-- Use semantic HTML -->
<section class="metrics-panel">
  <h3>Workforce Metrics</h3>
  <div class="metric-item">
    <label>Productivity:</label>
    <span id="productivity-value">85%</span>
  </div>
</section>
```

```css
/* Use BEM naming convention */
.metrics-panel { }
.metrics-panel__item { }
.metrics-panel__item--highlighted { }

/* Use CSS custom properties */
:root {
  --primary-color: #00ff00;
  --background-color: #1a1a1a;
}
```

## 🧪 Testing Guidelines

### Manual Testing Checklist
- [ ] All controls work as expected
- [ ] Animations are smooth (60fps)
- [ ] Metrics update correctly
- [ ] No console errors
- [ ] Works in Chrome, Firefox, Safari, Edge
- [ ] Responsive on different screen sizes

### Performance Testing
- [ ] Simulation runs smoothly with 10+ employees
- [ ] Memory usage remains stable over time
- [ ] CPU usage is reasonable
- [ ] Assets load quickly

## 📚 Documentation

### Code Documentation
- Add JSDoc comments for functions
- Document complex algorithms
- Explain behavioral model parameters
- Include usage examples

### User Documentation
- Update README.md for new features
- Add screenshots for visual changes
- Create tutorials for complex features
- Update API documentation

## 🎯 Pull Request Guidelines

### Before Submitting
- [ ] Test thoroughly in multiple browsers
- [ ] Update documentation if needed
- [ ] Add comments to complex code
- [ ] Ensure no console errors
- [ ] Check for performance regressions

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring

## Testing
- [ ] Tested in Chrome
- [ ] Tested in Firefox
- [ ] Tested on mobile
- [ ] No performance regressions

## Screenshots
(If applicable)

## Additional Notes
Any additional context or considerations
```

## 🏆 Recognition

Contributors will be recognized in:
- README.md contributors section
- Release notes for significant contributions
- Special badges for major features
- Annual contributor highlights

## 📞 Getting Help

- **Discord**: [Join our community](https://discord.gg/teracodex)
- **Email**: dev@teracodex.com
- **GitHub Discussions**: For general questions
- **Issues**: For specific bugs or features

## 📋 Development Roadmap

### Short Term (Next Release)
- [ ] Mobile responsive design
- [ ] Save/load functionality
- [ ] Additional employee types
- [ ] Performance optimizations

### Medium Term
- [ ] Multi-language support
- [ ] Advanced analytics dashboard
- [ ] Team collaboration features
- [ ] Custom scenario builder

### Long Term
- [ ] 3D visualization option
- [ ] AI-powered insights
- [ ] Integration APIs
- [ ] Enterprise features

Thank you for contributing to TERACODEX! 🚀