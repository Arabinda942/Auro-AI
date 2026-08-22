# Auro AI

An interactive AI-powered personal portfolio assistant for **Arabinda Sarkar**.

Auro AI presents Arabinda's professional profile through an interactive interface featuring animated 3D avatars, a conversational chat system, voice interaction, and a responsive visual design.

## Overview

**Auro AI** is designed as a personal AI assistant that allows visitors to ask questions about:

* Professional experience
* Technical skills
* Education
* Projects
* Certifications
* Career journey
* Areas of interest
* Other information about Arabinda Sarkar

The interface combines a dark futuristic design with gold and blue accents, animated backgrounds, interactive avatars, and a conversational assistant.

## Features

* Interactive AI-style personal assistant
* Animated 3D avatar system using Three.js
* Multiple Auro character modes
* Character selector
* Automatic character rotation
* Interactive chat interface
* Suggested questions
* Voice input using browser speech recognition
* Voice replies using browser speech synthesis
* Animated typing indicator
* Responsive design for desktop, tablet, and mobile
* Loading screen and application entrance animations
* Interactive particle background
* Drag interaction with the avatar
* Reduced-motion accessibility support
* No backend required for the basic frontend interface

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript
* Three.js
* Google Fonts

### Libraries and APIs

* Three.js
* Web Speech API
* Speech Recognition API
* Speech Synthesis API
* Canvas API

## Project Structure

```text
auro-ai/
│
├── index.html
├── knowledge.js
├── particles.js
├── avatar.js
├── chat.js
└── README.md
```

## File Description

### `index.html`

Main application interface containing:

* Loading screen
* Header
* Auro avatar section
* Character selector
* Chat interface
* Voice controls
* User input
* Responsive layout
* Main application initialization

### `knowledge.js`

Contains the knowledge base used by Auro to answer questions about Arabinda.

You can edit this file to add or modify information such as:

* Experience
* Skills
* Education
* Projects
* Certifications
* Achievements
* Career information

### `particles.js`

Controls the animated background particle system.

### `avatar.js`

Controls the interactive 3D Auro avatar, including:

* Character definitions
* Avatar rendering
* Character switching
* Avatar interaction
* Automatic character rotation

### `chat.js`

Controls the conversational interface, including:

* User messages
* Auro responses
* Suggested questions
* Typing animation
* Voice input
* Voice output

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Open the Project

Navigate into the project directory:

```bash
cd YOUR-REPOSITORY
```

### 3. Run the Project

Because the project uses JavaScript modules and browser APIs, running it through a local web server is recommended.

For example, using Python:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

You can also use the **Live Server** extension in Visual Studio Code.

## Customization

### Change the Name

Edit the following section in `index.html`:

```html
<div class="brand-name">arabinda<span>.</span>ai</div>
```

### Change the Assistant Name

Modify:

```html
<div class="avatar-name">Auro</div>
```

### Change the Assistant Description

Modify:

```html
<div class="avatar-status">
  <span class="pulse-dot"></span>
  <span class="char-tag">Armored Tech Inventor</span>
</div>
```

### Change Colors

The main colors are defined inside the CSS variables:

```css
:root {
  --black: #07070A;
  --black-2: #0E0E14;
  --panel: #12131A;
  --gold: #D4AF37;
  --gold-soft: #E8C766;
  --blue: #4FC3F7;
  --navy: #16243A;
  --ink: #F5F1E8;
  --ink-dim: #9A9AA5;
}
```

Modify these values to create your own visual theme.

## Voice Features

Auro supports browser-based voice interaction.

### Voice Input

The microphone button uses the browser's speech recognition capabilities to convert spoken questions into text.

### Voice Output

The voice toggle allows Auro to read responses aloud using the browser's speech synthesis functionality.

Browser support may vary depending on the browser and operating system.

## Three.js

The project currently loads Three.js from CDN:

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
```

If you want to use a different Three.js version, update the CDN reference.

## Browser Compatibility

Auro AI works best in modern browsers such as:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

Some voice-related features depend on browser support for the Web Speech API.

## Deployment

This project can be deployed as a static website using platforms such as:

* GitHub Pages
* Netlify
* Vercel
* Cloudflare Pages

For GitHub Pages, upload the project files to your repository and enable GitHub Pages from the repository settings.

## Future Improvements

Possible future additions include:

* Connection to a real AI API
* LLM-powered responses
* Persistent conversation history
* Backend knowledge management
* Database integration
* Resume download
* Project showcase
* Contact form
* Real-time AI voice conversation
* Multilingual voice support
* Authentication
* Analytics dashboard

## Author

**Arabinda Sarkar**

IT Professional | Data Science | AI | Machine Learning | Data Analytics

## License

This project is intended for personal portfolio and educational purposes.

You may modify the project for your own use. If you redistribute the project, please provide appropriate credit to the original author.
