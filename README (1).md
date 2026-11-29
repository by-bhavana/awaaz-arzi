# Awaaz Arzi (Speak, get a letter written for you)

8 letter types, each written differently. Formal: pension, electricity bill, bank complaint, police complaint, ration card or scholarship request, leave letter. Personal: letter to a friend (casual), letter to family or elders (respectful).

Voice-first web app for people in India who can explain a problem aloud but cannot write a formal application (pension stopped, wrong electricity bill, bank error).

## The flow
Pick language -> pick a letter type -> answer 3-4 spoken questions (different for each type) -> app repeats each answer back for confirmation -> formal letter is generated -> letter is read aloud -> user confirms or adds a line by voice -> share on WhatsApp or save as PDF.

## Voice control
The whole journey can be run by voice: say a language, a letter type, answers, "yes", "repeat", "back", "change language", "WhatsApp" or "PDF". Every step also has on-screen buttons and typing as a fallback. Speech recognition and read-aloud use the browser's Web Speech API, so support depends on the browser and phone (Chrome on Android works best). Languages: English, Hindi, Marathi, Tamil, Telugu.

## Translation
User speaks in their own language and chooses the language of the letter (English, Hindi, Marathi or Tamil). They can switch the letter language after it is written. Translation uses free online services (Google Translate public endpoint, MyMemory as fallback). No API keys are stored in the code. Spoken text is sent to these services to translate it.

## Offline use
After the first visit the app loads without internet (service worker, `sw.js`). Letter templates work offline. Without internet the letter is written with the user's own words (Hindi or English template) and can be translated later when internet returns. Voice input offline works only if the phone has offline speech recognition installed for that language; otherwise users can type. Fully on-device speech and translation models are the planned next step.

## Languages
Hindi, Marathi, Tamil, English. Bhojpuri and Hinglish users can choose Hindi.

## Handling noise, accents and misheard input
- Every answer is read back with "Correct / Speak again" buttons. Nothing is accepted silently.
- If recognition confidence is below 75%, the app warns "I am not sure I heard that right".
- Clear messages for noise, silence, blocked microphone and network errors.
- "Type instead" is always available.

## Run with Docker (one command)
```
docker compose up --build
```
Then open http://localhost:8080 in Chrome. No keys or setup needed. Without compose: `docker build -t awaaz-arzi . && docker run -p 8080:80 awaaz-arzi`.

## Run it
No install, no API keys, no secrets. Open `index.html` in Chrome (Android or desktop), or host it free on GitHub Pages. Use https so the microphone works.

## Tech
Single HTML file. Browser Web Speech API for speech-to-text, browser speechSynthesis for read-back, template-based letter generation (pension, electricity bill, bank complaint).

## Known limits (prototype)
- Speech accuracy depends on the phone's Google speech service and the dialect.
- Letters are generated from templates in Hindi or English. The spoken problem is placed in the letter as heard. A production version would use an LLM to translate and polish it.
- Marathi and Tamil read-back voices depend on the voices installed on the phone.
