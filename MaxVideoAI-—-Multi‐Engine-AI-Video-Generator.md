# MaxVideoAI — Multi-Engine AI Video Generation Platform

MaxVideoAI lets creators, developers, and businesses generate high-quality videos using multiple state-of-the-art AI engines in one unified interface. Instead of switching between different tools, MaxVideoAI centralizes Sora-style, Veo-style, Pika-style, Luma-style, KLING-style, Wan-style, and other Fal.ai-powered engines into a single experience.

## 🌐 Live App
👉 https://maxvideoai.com  

## Key Features
- Text-to-Video and Image-to-Video generation  
- Multi-engine orchestration (OpenAI, Google DeepMind, Pika Labs, Luma, Wan, KLING, and more)  
- 1080p and 4K video generation depending on model capabilities  
- Built with Next.js 14 + App Router  
- Deployed on Vercel with Fal.ai inference routing  
- Pay-as-you-go wallet, credit system, and job orchestration  
- Engine-aware UI capabilities (aspect ratio, FPS, additives, upscaling, audio, etc.)

## Technical Overview
MaxVideoAI runs a unified spec-driven architecture that syncs engine capabilities, supported formats, and pricing logic directly into the frontend.  
It integrates:

- **Next.js 14** for UI and routing  
- **Supabase Auth** for session and user management  
- **Neon Postgres** for persistence  
- **Fal.ai** for inference  
- **Vercel Edge Runtime** for API orchestration  

## Documentation
- Engine definitions and model descriptions  
- Prompt Lab and best-practice guides  
- Pricing logic (preflight computation)  
- Engine comparison tables  
- Model capability matrix (fps, AR, duration, resolution limits)

## Licensing
MaxVideoAI is dual-licensed:  
- Public mirror available for evaluation  
- Commercial license available for production usage, enterprise integrations, and backend access  

For licensing inquiries, please contact:  
**support@maxvideo.ai**
