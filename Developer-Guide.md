# Developer Guide

## Development Setup

### Prerequisites
- Node.js (latest LTS version)
- Git
- Chrome/Firefox browser
- Code editor (VS Code recommended)

### Getting Started
1. Clone the repository:
```bash
git clone https://github.com/MarvinAmine/NoYouTubeVideo.git
cd NoYouTubeVideo
```

2. Install dependencies:
```bash
npm install
```

### Project Structure
```
NoYouTubeVideo/
├── src/                  # Source files
├── dist/                 # Distribution files
├── firefox_extension/    # Firefox-specific files
├── docs/                # Documentation
└── tests/               # Test files
```

## Development Workflow

### Building the Extension
1. For Chrome:
```bash
npm run build:chrome
```

2. For Firefox:
```bash
npm run build:firefox
```

### Testing
1. Run unit tests:
```bash
npm test
```

2. Manual testing checklist:
   - YouTube video blocking
   - YouTube Music accessibility
   - Redirect functionality
   - Browser compatibility

### Creating Pull Requests
1. Create a new branch:
```bash
git checkout -b feature/your-feature-name
```

2. Make your changes
3. Test thoroughly
4. Submit PR with:
   - Clear description
   - Screenshots if applicable
   - Test results

## Code Style Guide
- Use 2 spaces for indentation
- Follow existing patterns
- Comment complex logic
- Keep functions focused

_Last updated: 2025-03-19 00:42:58 UTC by @MarvinAmine_