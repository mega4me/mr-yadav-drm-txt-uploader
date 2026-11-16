<h1 align="center">
  🇮🇳 ᴛᴜsʜᴀʀ ᴅʀᴍ ᴛxᴛ ᴜᴘʟᴏᴀᴅᴇʀ 🇮🇳
</h1>

![Typing SVG](https://readme-typing-svg.herokuapp.com/?lines=Welcome+To+Txt+Uploader+Bot+!)

## 😎 Credit

🥳 Credit Goes To [Tushar](https://t.me/Tushar0125)

  
## 🔥 Commands

- **`/start`**: ⚡ check bot is alive.
- **`/tushar`**:  📁 upload txt file.
- **`/stop`**: 🛑 stop ongoing process.
- **`/restart`**: 🔮 restart the bot.
- **`/sudo add`**: 🎊 add user or group or channel (owner).
- **`/sudo remove`**: ❌ remove user or group or channel (owner).
- **`/userlist`**: 📜 list of sudo user/group/channel.
- **`/help`**: 🎉 for help.


## ✅ Pw,Cp & Appx Without Purchase Txt Extractor Bot

🥳 Pw,Cp & Appx Without Purchase Txt Extractor Bot [Click Here](https://t.me/RealTxtExtractorRoBot)
 

## Guide For Heroku Deployment 

Firstly fill the value of api id,api hash,bot token in vars.py file. After it connect heroku from GitHub and then connect this repo. After it , go to in heroku setting,again fill the api id, api hash,bot token and then deploy. After deployment of this repo,again go to this deployment repo setting and add buildpack and again deploy.

Buildpack : 

https://github.com/amivin/aria2-heroku.git

heroku/python

https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest.git



सर्वप्रथम vars.py file में api id , api hash ,bot token Fill करें।
उसके बाद heroku में github को connect करके इस repo को conneect कर ले ।
इसके बाद heroku setting में जाकर फिर से api id , api hash,bot token डालें। और फिर deploy कर दे।
deploy करने के बाद उसी deploy वाली repo के setting में जाकर buildpack add करके again Deploy करें।
 
Buildpack - https://github.com/amivin/aria2-heroku.git
https://github.com/amivin/aria2-heroku.git
https://github.com/jonathanong/heroku-buildpack-ffmpeg-latest.git

## Add all (3) Buildpack in heroku.

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/mr-vermaji/DRM-TXT-UPLOADER)


## Deploy To Koyeb

[![Deploy to Koyeb](https://www.koyeb.com/static/images/deploy/button.svg)](https://app.koyeb.com/deploy?name=advance-txt-uploader&repository=Tushar557845%2FADVANCE-TXT-UPLOADER&branch=main&builder=dockerfile&instance_type=free&instances_min=0&autoscaling_sleep_idle_delay=300&ports=8080%3Bhttp%3B%2F&hc_protocol%5B8080%5D=tcp&hc_grace_period%5B8080%5D=5&hc_interval%5B8080%5D=30&hc_restart_limit%5B8080%5D=3&hc_timeout%5B8080%5D=5&hc_path%5B8080%5D=%2F&hc_method%5B8080%5D=get)

## Deploy To Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Tushar557845/ADVANCE-TXT-UPLOADER)


---

## WSL / Linux Setup

1. Open Ubuntu/WSL terminal.
2. Enter the project directory: `cd ~/mr-yadav-drm-txt-uploader-copy`.
3. Activate your virtual environment: `source .venv/bin/activate` (use the actual environment path on your system).
4. Configure `API_ID`, `API_HASH`, and `BOT_TOKEN` in `config.py`.
5. Keep credentials private. Never commit `config.py` to GitHub.
6. Check Flask syntax: `python -m py_compile app.py`.
7. Start the Flask health server: `python app.py`.
8. Check `http://127.0.0.1:5000/health` in your browser.
