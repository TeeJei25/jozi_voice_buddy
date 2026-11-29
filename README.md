# Jozi Buddy

A real-time voice AI agent you can talk to, built with Strands Bidi Agents and Amazon Nova Sonic.

## What it does

Jozi Buddy listens through your microphone and talks back through your speakers in near real time. It is a friendly Johannesburg-based companion for casual chat and city tips, and you can interrupt it mid-sentence.

## How it works

- **Strands `BidiAgent`** manages the two-way audio conversation.
- **Amazon Nova Sonic** (via Amazon Bedrock) is the speech-to-speech model.
- **`AudioIO(audio_processor=True)`** handles mic and speaker I/O with echo cancellation.

## Prerequisites

- Python 3.11 or 3.12
- A microphone and speakers (or headphones)
- An AWS account with Amazon Bedrock in `us-east-1`
- git

## Setup

```bash
git clone https://github.com/TeeJei25/jozi-voice-buddy.git
cd jozi-voice-buddy

python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
aws configure   # region: us-east-1
```

Then enable **Amazon Nova Sonic** under Bedrock → Model access in `us-east-1`.

## Run it

```bash
python voice_agent.py
```

Say hi. Press **Ctrl+C** to end the chat.

## Make it your own

Edit `SYSTEM_PROMPT` in `voice_agent.py` to change the personality, and pass `voice="tiffany"` (or another voice ID) to `BedrockNovaSonicModel` to change the voice. Keep replies short: this is a voice conversation.

## Note

Nova Sonic does not yet support isiZulu, isiXhosa, Afrikaans or other South African languages, so local words are pronounced like a US English speaker would.
