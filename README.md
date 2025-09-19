
# GuardianCam iPhone Lock Screen Notification

A React + TypeScript project featuring iPhone lock screen simulation with baby monitoring capabilities and AI-powered growth analytics.

This project is based on the original Figma design available at https://www.figma.com/design/y7LVAoUw0vV5qtATIUQjd1/iPhone-Lock-Screen-Notification--Copy-.

## Features

- 🍼 **Baby Monitor App**: Complete baby monitoring interface
- 🔒 **iPhone Lock Screen**: Realistic iOS lock screen simulation  
- 🔔 **Smart Notifications**: Intelligent notification system
- 🧠 **Growth Analytics**: AI-powered baby development insights using OpenAI GPT-4

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` file and add your OpenAI Azure API credentials:
   ```env
   VITE_OPENAI_ENDPOINT=your-azure-openai-endpoint
   VITE_OPENAI_API_KEY=your-api-key
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

## Growth Analytics Feature

The Growth Analytics feature uses OpenAI GPT-4 to analyze:
- 🍼 Feeding patterns and nutrition
- 😴 Sleep quality and duration  
- 🌱 Developmental milestones

### API Configuration

To use the Growth Analytics feature, you need:
- Azure OpenAI resource
- GPT-4 deployment
- Valid API key

## Security Note

**Important**: Never commit your `.env` file to version control. The `.gitignore` file is configured to exclude environment files containing sensitive API keys.

## Tech Stack

- React 18
- TypeScript
- Vite
- Radix UI Components
- Lucide React Icons
- OpenAI GPT-4 (Azure)  