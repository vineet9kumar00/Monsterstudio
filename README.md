# Welcome to Your Miaoda Project
Miaoda Application Link URL
    URL:https://medo.dev/projects/app-8bac9fhubbb5

# Monster King - AI Creation Platform

## Overview

Monster King is an all-in-one free AI creation platform that integrates multiple AI models, providing creative tools such as text-to-video, text-to-image, image-to-video, and text-to-speech generation, supporting high-resolution output and various export formats.

## Features

### 🎬 Text-to-Video Generator
- Generate video content directly from text prompts
- **AI Model Options**: 
  - **Kling AI**: v1, v1.5, v1.6, v2.0, v2.1 (Standard & Pro), v2.5 Turbo, v2.6
  - **Hailuo AI (MiniMax)**: Video-01, Hailuo 02 (Standard & Pro), Hailuo 2.3 (Quality & Fast)
  - **Runway AI**: Gen-2, Gen-3, Gen-3 Alpha, Gen-4, Gen-4 Turbo
- Multiple style options: cinematic, anime, realistic, watercolor, cyberpunk, and more
- Resolution options: 1080p / 4K / 8K
- FPS options: 25 / 30 / 60 / 90 FPS
- Video duration: 5s or 10s
- Export formats: MP4, WebM, MOV

### 🖼️ Text-to-Image Generator
- Create high-quality images from text prompts
- **AI Model Options**: Stable Diffusion XL, Midjourney v6, DALL-E 3, Hailuo AI, Runway Image
- Multiple preset styles available
- Resolution options: 1080p / 4K / 8K
- Image preview with zoom and full-screen view
- Export formats: PNG, JPEG

### 🎥 Image-to-Video Generator
- Convert static images into animated videos
- **AI Model Options**: 
  - **Kling AI**: v1, v1.5, v1.6, v2.0, v2.1 (Standard & Pro), v2.5 Turbo, v2.6
  - **Hailuo AI (MiniMax)**: Video-01, Hailuo 02 (Standard & Pro), Hailuo 2.3 (Quality & Fast)
  - **Runway AI**: Gen-2, Gen-3, Gen-3 Alpha, Gen-4, Gen-4 Turbo
- Upload images (JPG/PNG, max 10MB)
- Motion style selection: pan, zoom, cinematic, parallax
- Resolution and FPS customization
- Video length selector
- Export formats: MP4, WebM

### 🎤 Text-to-Speech Generator
- Convert text into realistic, human-like speech
- **AI Model Options**: OpenAI TTS-1/TTS-1 HD, ElevenLabs v1, Google WaveNet, Azure Neural Voice
- 50+ AI voice options (male and female)
- Multiple accents and languages
- Speed and pitch control
- Emotion/tone presets
- Export formats: MP3, WAV

## Platform Highlights

- ✨ **100% Free** - All features completely free to use
- 🤖 **Multiple AI Models** - Choose from 25+ AI models including Kling (8 versions), Hailuo AI (5 versions), Runway (5 versions), and more
- 🌐 **Cloud-Based** - No installation required, works on any device with a browser
- 📱 **Responsive Design** - Works seamlessly on mobile and desktop
- 🎨 **Modern UI** - Dark theme with purple and cyan gradients

## Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: shadcn/ui + Tailwind CSS
- **Routing**: React Router v6
- **State Management**: React Hooks
- **Video Player**: video-react
- **Icons**: Lucide React

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── generation/      # Shared generation components
│   │   ├── layouts/         # Layout components (Header)
│   │   └── ui/              # shadcn/ui components
│   ├── pages/               # Page components
│   │   ├── Home.tsx
│   │   ├── TextToVideo.tsx
│   │   ├── TextToImage.tsx
│   │   ├── ImageToVideo.tsx
│   │   └── TextToSpeech.tsx
│   ├── services/            # API service layer
│   │   └── api.ts
│   ├── types/               # TypeScript type definitions
│   ├── hooks/               # Custom React hooks
│   ├── routes.tsx           # Route configuration
│   ├── App.tsx              # Main app component
│   └── index.css            # Global styles & design tokens
```

## Development

### Prerequisites

- Node.js ≥ 20
- npm ≥ 10

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Run linter
npm run lint
```

### Environment Setup

The application uses API integrations for AI generation. All API endpoints are pre-configured in `src/services/api.ts`.

## Design System

The application uses a custom dark theme with purple and cyan gradients:

- **Primary Color**: Purple (270° 80% 65%)
- **Secondary Color**: Cyan (180° 75% 55%)
- **Border Radius**: 8-12px (medium rounded corners)
- **Layout**: Card-based with soft shadows
- **Typography**: Clear hierarchy with gradient text for headings

## API Integration

The platform integrates with multiple AI APIs:

1. **Text-to-Video**: Kling AI models for video generation
2. **Image-to-Video**: Kling AI models for image animation
3. **Text-to-Image**: Nano Banana Image Generation API
4. **Text-to-Speech**: OpenAI-compatible speech synthesis

All APIs use asynchronous polling for long-running tasks (up to 10 minutes).

## Usage

1. **Navigate** to the desired tool from the home page or top navigation
2. **Configure** your generation parameters (prompt, style, resolution, etc.)
3. **Generate** by clicking the generate button
4. **Wait** for the AI to process your request (may take several minutes)
5. **Preview** the result in the preview panel
6. **Download** your generated content

## Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers

## License

© 2025 Monster King. All rights reserved.

## Learn More

For more information about the development platform, visit the [Miaoda Documentation](https://intl.cloud.baidu.com/en/doc/MIAODA/s/download-and-building-the-app-en).
