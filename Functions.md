
## Main functions

- [waifu](#waifu--neko) | [neko](#waifu--neko)
- [VOICEVOX](#voicevox)
- [login](#music)
- [music](#music)




## waifu | neko

- Downloads image from API server and opens it
- neko - as title says, it will return cat-themed images
- waifu - returns image on theme which is configured in config file
  - If image is gif then program converts it to video and opens it

---

## VOICEVOX

- Ability to choose from conda environments or classic interpreter
- Downloads repository [VOICEVOX](https://github.com/GrenManSK/VOICEVOX), installs pip requirements, downloads engine [VOICEVOX_engine](https://github.com/VOICEVOX/voicevox_engine/releases/tag/0.14.4) (986mb) and run VOICEVOX
- First time install will also download medium.en and base.en model from [whisper](https://github.com/openai/whisper#available-models-and-languages) (Around 1.5gb)
- From microphone gets an input, AI process the audio file, get text from it, convert it to AI voice, play it through VB-Audio Virtual Cable as input device and current output device

---

## login

- From encrypted file check if user inputed username and password are correct
- if yes then proceed to login
- else print error message and retry

---

## Music

### Config file

- `basic info => music` - change to `enable` to enable music
- `basic info => musiclist` - From YouTube converts to mp3 file
- `basic info => musicnumber` - Define index of which music file to play

### Function

- Can select from existing music list which is configured in `basic info => musiclist`
- Else can download music through `spot-dl`
- Also updates `basic info => musiclist` in config

---

## Manga_translator

- Choose from conda environments or classic interpreter
- Using [manga-image-translator](https://github.com/zyddnys/manga-image-translator) for this function
- Translate manga images

---

## Motivational

- Returns quote from anime

---

## KayoPy

- Downloads repository [KayoPy](https://github.com/GrenManSK/KayoPy), installs pip requirements and run KayoPy
- Parser of [kayoanime](https://kayoanime.com/) site for anime download

---

## cbzPrintable

- Downloads repository [cbzPrintable](https://github.com/GrenManSK/cbzPrintable), installs pip requirements and run KayoPy
- From cbz files return pdf of multiple cbz files with some formatting so it could be printed like a book (Duplex printing)

---

## PlayVideo

- Searches for video on YouTube and downloads it, then plays it

---

## Anime_search

- Upload image or input an url to search for episode which image is from
- Works on trace.moe API
