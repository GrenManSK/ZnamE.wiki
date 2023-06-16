
## Main functions

- [waifu](#waifu--neko) | [neko](#waifu--neko)
- [quitwaifu](#quitwaifu--quitneko) | [quitneko](#quitwaifu--quitneko)
- [anotherwaifu](#anotherwaifu--anotherneko) | [anotherneko](#anotherwaifu--anotherneko)
- [save](#save)
- [VOICEVOX](#voicevox)
- [music](#music)
- [quitmusic](#quitmusic)
- [translate](#translate)
- [database](#database)
- [manga_translator](#manga_translator)
- [anime_search](#anime_search)
- [playvideo](#playvideo)
- [settings](#settings--setup) | [setup](#settings--setup)
- [kayopy](#kayopy)
- [animewatch](#animewatch)
- [game](#game--offlinegame) | [offlinegame](#game--offlinegame)
- [history](#history)
- [help](#help--help--h--h---help-----)
- [advanced help](#ah--advanced-help---ah---advanced-help)
- [login](#login)
- [logout](#logout)
- [clear](#clear--cls) | [cls](#clear--cls)
- [quit](#quit)



## waifu | neko

- Downloads an image from the API server and opens it
- neko - as the name suggests, returns cat-themed images
   - can define the server from which the image will be downloaded (config)
- waifu - returns the image on the theme that is configured in the configuration file
   - If the image is a gif, the program will convert it to a video and open it

---

## quitwaifu | quitneko

- Closes and deletes open media

---

## anotherwaifu | anotherneko

- Joining quitwaifu and waifu or quitneko and neko

---

## save

- Saves the currently displayed media if present (waifu | Neko)

---

## VOICEVOX

- Downloads the VOICEVOX repository, installs the pip requirements, downloads the VOICEVOX engine (986MB) and runs it
- The medium.en and base.en model from Whisper AI will also be downloaded during the first installation (approx. 1.5 gb)
  
---

- Option to choose from conda environment if installed or classic interpreter
- Receive input from microphone, AI process audio file, get text from it, convert it to AI voice, play it through VB-Audio Virtual Cable as input device and current output device
- First you will be asked for the index of the input device
- When the program tells you Press to talk, by holding the `t` key the user can speak

---

## Music

### Through the Config file

- `basic info => music` - change to `enable` to enable music
- `basic info => musiclist` - Converts YouTube to mp3 file
- `basic info => musicnumber` - Define the index of which music file to play

### Via function

- Can choose from an existing music list configured in `basic info => musiclist`
- It can download music via `spot-dl', it will download music to the Downloads folder and the program will process it itself
- Also updates `basic info => musiclist` in config

---

## quitmusic

- Stops the current music

---

## Translate

- If Textracor is not present, the program will download and unzip it
- The result of this function is the translation of anything that is printed in the program (except the texts in the user input)
- Can define target language either in config or function

---

## database

- It will ask for database name, database username and password
- Retrieve information from the database and print it
- Option to log in as user or administrator
- Use the `:` key to switch between modes

---

- `q` for end
- `r` to return to the previous frame
- `help` for help (tab/shift-tab, move options, enter to select)
- `login` - for login (name, password)
- `register` - for registration (name, password)
- `show_anime` - to display the anime that the given user has in the watchlist
- `add_anime` - for adding to the anime wacthlist (anime name, status)

---

- `search_char` - to search for anime characters (anime name)
- `search_staff` - to search for anime direction (anime name)
- The last three functions support automatic completion of anime name / status

---

## manga_translator

- Downloads the `manga-image-translator` repository if it is not present, downloads pip requests and starts a test run
- In the user-defined folder, the images will be translated from Japanese to the language chosen by the user

---

## Anime_search

- Upload an image or enter a URL to search for the episode the image is from
- Works on trace.moe API

---

## play video

- Downloads a video from youtube and plays it
- Ability to use sponsorblock to a certain extent

---

## settings | setup

- Possibility to change the config file using the function

---

## kayops

- Analyzer for `kayoanime.com`
- Possibility of downloading from Google Drive to `Anime` folder
- the `grec` page will select recommendations and give you a choice of them
- `q` for end
- Anything else is taken as an anime name, so the program will search for input

---

## animewatch

- From the ``Anime'' folder, it starts the video via VLC Media Player

---

## game | offlinegame

- Easy to use typing game
- The faster you enter the more points you get
- You play against the AI
- AI performance can be changed in configuration
- offlinegame can be used to play without having the main program open
- `offlinegame` must be started at least once for `game` to work

---

- `start` - for start
- `quit` - for end
- When you are already in the game, `-q` turns off the fight, `-n` to generate another word

---

## history

- Prints the history from the config file

---

## help | help | h| -h | -help | ? | -?

- Prints a help message

---

## ah | advanced help | -ah | -advanced help

- Prints `help.txt`

---

## login

- Asks the user for a name and password and logs in when it is correct

---

## log out

- Logs the user out

---

## clear | cls

- Resets the screen

---

## quit

- Turns off the program