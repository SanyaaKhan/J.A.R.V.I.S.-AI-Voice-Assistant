# J.A.R.V.I.S. AI Voice Assistant

A voice assistant for Windows, written in Python. You say a command out loud, the program recognises it, and it answers by speaking back. It can read you short Wikipedia summaries, open websites, tell you the time, play a song, open a file and send an email.

This is a personal learning project. I followed [this YouTube tutorial](https://www.youtube.com/watch?v=Lp9Ftuq2sVI) to learn how to combine speech recognition, text-to-speech and a few Python libraries into one program.

## What it can do

When the program starts, it asks you to type `F` or `M` in the terminal and press Enter. It uses this to greet you with "Mam" or "Sir" depending on the time of day. After that it listens for voice commands in a loop.

| Say | What happens |
|-----|--------------|
| "Wikipedia" followed by a topic, for example "Wikipedia Alan Turing" | Reads out a two-sentence summary from Wikipedia |
| "Open YouTube" | Opens youtube.com in your browser |
| "Open Google" | Opens google.com in your browser |
| "Open Stack Overflow" | Opens stackoverflow.com in your browser |
| "Who are you" or "What is your name" | Introduces itself |
| "What's the time" | Reads out the current time |
| "Play music" | Plays a local MP3 file (see Setup) |
| "Open code" | Opens a local Python file (see Setup) |
| "Send email" | Asks you to type the recipient, then dictates the message and sends it through Gmail |
| "Stop this program" | Says goodbye and exits |

It repeats back what it heard before acting, so you can see if it understood you correctly.

## How it works

- **Listening:** the `SpeechRecognition` library records from the microphone, and Google's free speech recognition service turns the audio into text (set to English, India).
- **Speaking:** `pyttsx3` is a text-to-speech library. On Windows it uses the built-in SAPI5 voices.
- **Commands:** the recognised text is lowercased and matched against the phrases above with a chain of `if` and `elif` checks.
- **Wikipedia:** the `wikipedia` library fetches the summary.
- **Email:** Python's built-in `smtplib` sends the message through Gmail's SMTP server.

## Requirements

- Windows (the voice uses SAPI5 and the music and file commands use `os.startfile`, which only exist on Windows)
- Python 3
- A working microphone and an internet connection
- Python packages: `pyttsx3`, `SpeechRecognition`, `wikipedia` and `PyAudio` (PyAudio lets Python use the microphone)

## Setup

1. Download or clone this repository.
2. Install the packages:
   ```
   pip install pyttsx3 SpeechRecognition wikipedia PyAudio
   ```
3. Open the script `JARVIS (AI Assistant)` and change these two lines near the bottom to files on your own computer. They currently point to paths on my computer, so "play music" and "open code" will fail until you change them:
   ```python
   music_file = r'C:\Users\Sanya\PycharmProjects\firstprog\MP3\favorite song.mp3'
   code_path = r'C:\Users\Sanya\PycharmProjects\firstprog\exercise 6.py'
   ```
4. Only if you want to use the email command, set your Gmail address and a Gmail app password as environment variables. An app password is a separate 16-character password for one app. You can create it in your Google account once 2-step verification is on. In PowerShell:
   ```
   setx JARVIS_EMAIL "your.address@gmail.com"
   setx JARVIS_APP_PASSWORD "your-app-password"
   ```
   Close the terminal and open a new one so the values take effect. Never write these values into the code or commit them to GitHub.
5. Run the program from the repository folder:
   ```
   python "JARVIS (AI Assistant)"
   ```

## Limitations

- It only works on Windows.
- Speech recognition needs an internet connection, and so does Wikipedia.
- The voice is chosen by position in the list of voices installed on your computer (`voices[1]`). If your computer has only one voice, change that number to `0`.
- Commands are matched on exact phrases, so it does not understand free-form sentences.
- The email recipient has to be typed in the terminal, and the message is dictated by voice.

## Credits

Built by following [this tutorial](https://www.youtube.com/watch?v=Lp9Ftuq2sVI). Speech recognition and text-to-speech are provided by the `SpeechRecognition` and `pyttsx3` libraries.
