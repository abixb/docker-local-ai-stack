# docker-local-ai-stack
This repo uses Docker to construct ("build") and run a multi-container environment of Ollama + WebUI for local AI inference.

I had been running local models on my machine with a direct install of Ollama or Llama.cpp running on terminal, which I thought was cool, but still wasn't aestheticaly pleasing or comfortable enough for daily use. So, I started looking into web-based interfaces that I could host locally that tied-in well with CPU-based local inference solutions like Ollama and Llama.cpp.

I've always been a fan of Docker, but since installing WSL, I've been able to experiment with Docker a lot more on my Windows-based workstation.

This repo is an attempt to craft "readymade" templates for use in local AI hosting.

## Technologies used:

- Docker & Docker Compose (needs WSL 2.0 for optimal performance; Hyper-V works fine, but WSL 2.0 better)
- Ollama
- Open WebUI
- Qwen3 / Gemma (or whichever model you choose -- it's your personal preference)

## How to run:

1. Clone this repository into your local development environment
2. >cd into the folder of the repo on your local machine
3. Run `docker-compose up -d`
4. Access the Open WebUI at http://localhost:3000 (or a different port if you set a custom port)
5. Enjoy!

-- Balaji Abishek

## Key Learnings

I've been familiar with the power of Docker containers, but to see the ability to fuse two super srparate technologies -- Ollama inferencing at the CPU level and Open WebUI at the Layer 7 level -- work together under a single "tent" in Docker was just mind-blowing. The power of standardization, application+dependencies packaging and cross-platform compatibility makes Docker among the best developments in the history of modern computing. 
