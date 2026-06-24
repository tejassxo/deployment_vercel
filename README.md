# SURAKSHA - Heal Space - A Digital Sanctuary for Students

![Heal Space Banner](https://placehold.co/1200x300/6d28d9/ffffff?text=Heal+Space+-+Student+Wellness+Platform)

## 📌 Overview
Heal Space is a dedicated digital platform built to support student mental health and well-being. It provides a secure, anonymous environment where students can access professional telehealth services, join peer-led solution circles, interact with an AI wellness companion, and decompress using interactive digital tools. 

## 🚀 Key Features

* **✨ AI Companion ('Saathi')**: Integrates the Google Gemini API to provide real-time, empathetic reflections and grounding exercises for students feeling overwhelmed.
* **🤝 Peer Solution Circles**: Features an AI-driven matchmaking system that connects students to relevant, moderated audio-based support groups.
* **🩺 Professional Telehealth**: Includes a simulated booking system and end-to-end encrypted video call UI for professional counseling sessions.
* **🎮 Stress Release Zone (Calm Canvas)**: A custom-built HTML5 Canvas particle game designed to help users relax through satisfying visual and interactive feedback.
* **💼 Opportunity Portal**: A built-in system for students to apply as peer moderators and professionals to view job openings.

## 🛠️ Tech Stack

* **Markup & Styling**: HTML5, Tailwind CSS (via CDN for rapid prototyping)
* **Typography**: Google Fonts (Inter)
* **Scripting**: Vanilla JavaScript (ES6+)
* **AI Integration**: Google Gemini API (`gemini-2.5-flash-preview`)
* **Graphics/Animation**: HTML5 Canvas API

## ⚙️ Setup and Installation

Follow these steps to run the project locally.

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/yourusername/heal-space.git](https://github.com/yourusername/heal-space.git)
    cd heal-space
    ```

2.  **Configure the API Key**
    To enable the 'Saathi' AI Companion, you need a Google Gemini API key.
    * Get an API key from [Google AI Studio](https://aistudio.google.com/).
    * Open `index.html` in your code editor.
    * Locate the script section at the bottom of the file.
    * Insert your API key into the `API_KEY` constant:
        ```javascript
        const API_KEY = "YOUR_ACTUAL_API_KEY_HERE"; 
        ```
    > **Security Note:** In a production environment, never expose your API keys in the client-side code. Route API calls through a secure backend server.

3.  **Run the Application**
    Since this is a static HTML/JS file, you can simply open `index.html` in your web browser. 
    Alternatively, use a local server like Live Server in VS Code for hot-reloading:
    ```bash
    # If using npm and http-server
    npx http-server .
    ```

## 📂 Project Structure

```text
heal-space/
├── index.html       # Main HTML file containing structure, Tailwind styling, and logic
├── README.md        # Project documentation
