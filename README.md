🎮 Voice Game Master -- D&D Style Adventure (Day 8)
==================================================

This project is part of the **Murf AI Voice Agents Challenge**.\
Day 8 introduces a fully voice-driven **Dungeons & Dragons--style adventure game**, where the agent acts as a **Game Master (GM)** and guides the player through an interactive story using only voice.

The experience is powered by:

-   **Murf Falcon (TTS)**

-   **Deepgram Nova-3 (STT)**

-   **Google Gemini 2.5 Flash (LLM)**

-   **LiveKit Agents SDK**

-   **Turn Detection + VAD**

* * * * *

✨ Features
----------

### 🎭 Game Master Persona

The GM uses a cinematic, fantasy-themed personality and:

-   Asks for the player's **name** before starting.

-   Remembers the name and uses it throughout the game.

-   Maintains continuity purely from conversation history.

-   Always ends each narration with: **"What do you do?"**

* * * * *

### 🎬 Dynamic Storytelling

The adventure begins in a magical forest and evolves based on the player's choices.

The GM:

-   Provides **three action choices** each turn.

-   Ensures choices are relevant, varied, and meaningful:

    1.  Bold / Direct

    2.  Cautious / Defensive

    3.  Creative / Alternative

-   Escalates tension and leads toward a **combat encounter around turn 4--5**.

* * * * *

### 🔄 Restart Logic

A restart option is automatically added **after turn 4**:

-   The player may choose: **"Restart the story."**

-   The GM resets the world and asks again:\
    **"Your journey begins anew. What is your name?"**

This allows replayability without refreshing the UI.

* * * * *

### 🎤 Fully Voice-Driven Experience

-   Player speaks; Deepgram transcribes in real-time.

-   Gemini generates the next scene.

-   Murf Falcon delivers lightning-fast speech output.

-   LiveKit handles streaming, VAD, and turn detection.

* * * * *

🛠️ Tech Stack
--------------

| Component | Technology |
| --- | --- |
| Speech-to-Text | Deepgram Nova-3 |
| Text-to-Speech | Murf Falcon |
| LLM | Google Gemini 2.5 Flash |
| Agent Runtime | LiveKit Agents |
| Turn Detection | MultilingualModel |
| Voice UI | Browser frontend |

* * * * *

📁 Project Structure
--------------------

`backend/
 └── src/
      └── agent.py       # Main Game Master agent
frontend/
 └── index.html          # Voice UI
 └── app.js              # Client logic
.env.local               # Credentials
README.md                # This file`

* * * * *

▶️ How to Run
-------------

### Install dependencies

`uv sync`

### Run the Game Master agent

`cd backend
uv run python src/agent.py dev`

### Start your frontend

Open your browser pointing to the LiveKit room you're using for the challenge.

* * * * *

🎥 Gameplay Flow (Sample)
-------------------------

### GM:

"Greetings, adventurer. What is your name?"

### Player:

"My name is Kartik."

### GM:

"Kartik... a worthy name.\
You awaken in a misty ancient forest...

1.  Inspect the satchel

2.  Look around

3.  Walk along the path\
    What do you do?"

### Player:

"Option 2."

### GM:

"You scan the area... a distant branch snaps...

1.  Investigate the sound

2.  Stay alert and defensive

3.  Restart the story (after turn 4)\
    What do you do?"

* * * * *

📹 Demo Video
-------------

(A placeholder where you will add your demo link or upload)

* * * * *

🏆 Challenge Info
-----------------

This project was created as part of:

**Murf AI Voice Agents Challenge -- Day 8: Voice Game Master (D&D-Style Adventure)**



* * * * *

📜 License
----------

MIT License -- free to use, modify, and share.

* * * * *

💬 Feedback & Contributions
---------------------------

Feel free to create issues, submit PRs, or suggest improvements!
