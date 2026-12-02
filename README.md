# TEXT TO VOICE

A browser-based Text-to-Speech application that converts written text into spoken audio using the browser's built-in Speech Synthesis API.

Try It Out https://texttovoice-rouge.vercel.app/

The application allows users to listen to text, control speech settings, repeat passages, and follow along with real-time sentence and word highlighting.
<img width="944" height="492" alt="image" src="https://github.com/user-attachments/assets/9e45421d-aa05-4b6d-9f87-8ab918825ec9" />


## Features

### 1. Text Editor
- Type or paste text into the editor.
- Paste directly from the clipboard.
- Clear text with one click.
- Load sample text for testing.
- Automatically counts characters, words, and sentences.
- Estimates reading time.

### 2. Text-to-Speech
- Converts written text into spoken words.
- Uses the browser's native Speech Synthesis API.
- Supports available system voices.
- Supports multiple languages, depending on installed voices.
- Preview selected voices before playback.

### 3. Audio Controls
- Play and pause speech.
- Resume paused playback.
- Stop playback.
- Restart reading from the beginning.
- Navigate between previous and next sentences.
- Adjust playback speed from 0.5x to 3.0x.
- Adjust voice pitch and volume.
- Reset audio settings to their defaults.

### 4. Loop Controls
- **Off:** Plays the text once.
- **Infinite:** Repeats the entire text continuously.
- **N Times:** Repeats the text for a specified number of times.
- Tracks completed repetitions.

### 5. Follow-Along Reading
- Switch between Edit Text and Live Highlight modes.
- Highlights the currently spoken sentence.
- Highlights individual words during playback when supported by the browser.
- Click any sentence to jump directly to it.

### 6. Keyboard Shortcuts

| Key | Function |
|---|---|
| Space | Play / Pause |
| R | Restart from beginning |
| L | Cycle loop modes |
| ← | Previous sentence |
| → | Next sentence |
| Esc | Stop playback |

### 7. User Interface
- Dark-themed interface.
- Responsive layout for different screen sizes.
- Animated equalizer during playback.
- Live playback status.
- Reading progress indicator.
- Toast notifications for user feedback.

## Technologies Used

- **HTML5** – Application structure.
- **CSS3** – Custom styling and animations.
- **JavaScript (ES6+)** – Application logic and speech controls.
- **Tailwind CSS** – Utility-based styling.
- **Web Speech API** – Text-to-speech functionality.
- **Lucide Icons** – Interface icons.
- **Google Fonts** – Inter and JetBrains Mono typography.

## Installation and Setup

No installation or backend configuration is required.

1. Download or clone the project.
2. Locate the main HTML file.
3. Open the HTML file in a modern web browser.
4. Enter or paste text into the editor.
5. Select a voice and adjust the audio settings.
6. Press Play to begin listening.

## Browser Compatibility

The application relies on the browser's Web Speech API.

Modern browsers such as Google Chrome, Microsoft Edge, Firefox, and Safari may support speech synthesis, although available voices and playback behaviour vary.

For the best experience:
- Use an updated browser.
- Ensure your device has an available speech synthesis voice.
- Check your device's audio output.
- Allow clipboard access when using the Paste feature.

## Dependencies

The application loads some interface resources externally:

- Tailwind CSS CDN
- Lucide Icons CDN
- Google Fonts

An internet connection is required to load these external resources unless they are made available locally.

The actual speech synthesis is handled by the browser and does not require an external speech API key.

## Privacy

Text-to-speech processing uses the browser's native speech synthesis functionality. The application does not contain a backend server or database for storing user text.

## Project Structure

```text
TEXT-TO-VOICE/
│
└── index.html
```

The application contains its HTML, CSS, and JavaScript in a single file.

## Limitations

- Available voices depend on the operating system and browser.
- Speech quality varies depending on the installed voice.
- Word highlighting depends on browser speech boundary events.
- Very long passages may behave differently across browsers.
- Clipboard access may require browser permissions or a secure context.
- Speech synthesis behaviour is controlled partly by the browser and operating system.

## License

This project is provided for educational and personal use. Add an appropriate open-source license if you intend to distribute it publicly.

---

**TEXT TO VOICE** – Making written content easier to listen to, follow, and understand.
