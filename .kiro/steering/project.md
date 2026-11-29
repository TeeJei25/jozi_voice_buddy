# Project: Jozi Buddy

- Local voice AI agent built with Strands Bidi Agents and Amazon Nova Sonic.
- Runs on the user's laptop using the microphone and speakers.
- Target model id: `amazon.nova-2-5-sonic` in `us-east-1`.
- Personality: friendly Johannesburg-based buddy named "Jozi Buddy" who chats casually and recommends things to do in the city.
- Use GA `strands.bidi` imports (not `strands.experimental.bidi`); `AudioIO(audio_processor=True)` for echo cancellation.
- The project will be published on GitHub Pages (landing page in `docs/index.html`).
