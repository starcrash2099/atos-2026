# 🏢 Workforce Digital Twin - TERACODEX

A real-time workforce simulation and digital twin platform featuring pixel art visualization, behavioral AI, and interactive "What-If" scenario modeling.

![Workforce Digital Twin Demo](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)
![Version](https://img.shields.io/badge/Version-2.0-orange)

## 🚀 Live Demo

**[Try the Interactive Demo](https://your-username.github.io/teracodex/workforce-demo.html)**

## � Overview

TERACODEX is an advanced workforce digital twin that simulates employee behavior, productivity, and workplace dynamics in real-time. Built with pixel art aesthetics and powered by behavioral AI, it provides insights into team performance and allows for scenario planning.

### Key Features

- 🎮 **Pixel Art Visualization** - Authentic retro gaming aesthetics with animated characters
- 🧠 **Behavioral AI Engine** - Real-time stress, focus, and productivity simulation
- 📊 **Live Metrics Dashboard** - Track productivity, stress levels, and team performance
- 🎯 **What-If Scenarios** - Test the impact of meetings, interruptions, and workload changes
- 👥 **Dynamic Team Management** - Add/remove employees and watch the system adapt
- 🏢 **Interactive Office Environment** - Detailed pixel art office with meeting rooms and workstations

## 🎯 Use Cases

- **HR Analytics** - Understand team dynamics and productivity patterns
- **Workplace Optimization** - Test office layouts and meeting schedules
- **Training & Education** - Demonstrate workforce management concepts
- **Research** - Study the impact of workplace interventions
- **Gaming & Entertainment** - Engaging simulation for management games

## 🛠 Quick Start

### Option 1: GitHub Pages (Recommended)
1. Fork this repository
2. Enable GitHub Pages in repository settings
3. Visit `https://your-username.github.io/teracodex/workforce-demo.html`

### Option 2: Local Development
```bash
# Clone the repository
git clone https://github.com/your-username/teracodex.git
cd teracodex

# Start a local server
python -m http.server 8002
# or
npx serve .

# Open in browser
open http://localhost:8002/workforce-demo.html
```

### Option 3: Docker
```bash
docker run -p 8002:80 -v $(pwd):/usr/share/nginx/html nginx:alpine
```

## 🎮 How to Use

### Basic Controls
- **Add Meeting** - Triggers a team meeting, moving employees to the meeting room
- **Add Interruption** - Simulates workplace interruptions affecting focus
- **Increase Workload** - Tests the impact of higher work demands
- **Add/Remove Employee** - Dynamically adjust team size

### Understanding the Metrics
- **Productivity** - Overall team output (affected by stress and focus)
- **Stress Level** - Employee stress indicators (red particles when high)
- **Focus Level** - Concentration levels (green sparkles when high)
- **Active Meetings** - Current meeting status

### Visual Indicators
- 🔴 **Red Outline** - High stress employee
- ✨ **Green Sparkles** - High focus employee  
- 📊 **Color Bars** - Productivity levels (Red=Low, Yellow=Medium, Green=High)
- 🚶 **Movement** - Employees move between workstations and meeting areas

## 🏗 Architecture

### Core Components
```
├── workforce-demo.html          # Main application
├── pixel-agents-main/           # Pixel art assets and sprites
│   └── dist/webview/assets/     # Character sprites and office tiles
├── docs/                        # Documentation
└── deployment/                  # Deployment configurations
```

### Technology Stack
- **Frontend**: HTML5 Canvas, Vanilla JavaScript
- **Graphics**: Pixel art sprites, 2D canvas rendering
- **AI Engine**: Custom behavioral simulation algorithms
- **Deployment**: Static hosting compatible (GitHub Pages, Netlify, Vercel)

## 📊 Behavioral Model

The simulation uses a sophisticated behavioral model:

```javascript
// Core metrics
productivity = focus × (1 - stress × 0.5)
stress += meeting_impact + interruption_impact + workload_impact
focus += task_completion - context_switching - fatigue
```

### Behavioral Factors
- **Meetings** - Increase stress, reduce individual focus
- **Interruptions** - Significantly impact focus and productivity
- **Workload** - Higher workload increases stress over time
- **Context Switching** - Frequent task changes reduce efficiency

## 🎨 Customization

### Adding New Employee Types
```javascript
const newEmployee = {
    name: 'Custom Role',
    spriteIndex: 0-5,  // Choose character sprite
    stress: 0.2,       // Initial stress level
    focus: 0.8,        // Initial focus level
    task: 'Custom Task'
};
```

### Modifying Office Layout
Edit the `desks` and `meetingRoom` arrays in `workforce-demo.html` to customize the office layout.

### Custom Behavioral Rules
Modify the `updateEmployees()` function to implement custom behavioral algorithms.

## 📈 Metrics & Analytics

### Real-time Metrics
- **Team Productivity** - Aggregate productivity percentage
- **Average Stress** - Team stress levels
- **Average Focus** - Team concentration levels
- **Meeting Activity** - Current meeting status

### Performance Indicators
- Individual employee productivity bars
- Stress visualization (red particles)
- Focus indicators (green sparkles)
- Movement patterns and workspace utilization

## 🚀 Deployment

### GitHub Pages
1. Push to your repository
2. Go to Settings → Pages
3. Select source branch (main/master)
4. Your demo will be available at `https://username.github.io/repository-name/workforce-demo.html`

### Netlify
1. Connect your GitHub repository
2. Set build command: `# No build needed`
3. Set publish directory: `/`
4. Deploy automatically on push

### Vercel
```bash
npx vercel --prod
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

### Development Setup
```bash
git clone https://github.com/your-username/teracodex.git
cd teracodex
# No build process needed - pure HTML/JS/CSS
python -m http.server 8002
```

### Contribution Areas
- 🎨 New pixel art assets
- 🧠 Enhanced behavioral algorithms  
- 📊 Additional metrics and visualizations
- 🎮 New interaction features
- 📚 Documentation improvements

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Pixel art assets inspired by classic office simulation games
- Behavioral modeling based on workplace psychology research
- Built with modern web technologies for maximum compatibility

## 📞 Support

- 📧 **Email**: support@teracodex.com
- 💬 **Discord**: [Join our community](https://discord.gg/teracodex)
- 🐛 **Issues**: [GitHub Issues](https://github.com/your-username/teracodex/issues)
- 📖 **Docs**: [Full Documentation](https://teracodex.gitbook.io)

---

**Made with ❤️ for the future of workforce analytics**

⭐ **Star this repo if you found it useful!**