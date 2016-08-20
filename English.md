# Installation
**This document has been created for Linux-based systems. If you are not using linux or you want ALWAYS online bot you may use server. You can get a server from digitalocean, Its so easy. If you register from my refferal URL you get $5. You can buy a month server with it.**

**My refferal digitalocean link: https://m.do.co/c/079639130fc5**

First install requires. LOLAsistan working with python2. LOLAsistan using sleekxmpp for connect chat client. You may download it from: http://sleekxmpp.com/index.html .

If you have installed **pip** use 'pip install sleekxmpp'

Bot now ready for working. But need some configurations.

# Configuration
Open config_en.py file and put your username and password. (You can use new account. But first log-in lol and set your username in in-game!) Add your main account's username to admins list!

You may change other configurations but not need. All of this! Now change config_en.py file's name to config.py. You are ready for use bot!

# Start Bot and Commands
'python lolasistan.py' for start bot. If you didn't see any error Its mean bot is online and accepting every friend requests.

## Add Command
Just need command prefix. Default: '!'
how to use:

`!command Respond to this command.`

example:

`!hi Hello, Im a bot and I want help you.`

If you send a message to bot like be **hi** you get **Im a bot and I want help you.** reply.

## Delete  Command
Use `!del commandName` for delete command. 
If you use '!del hi' **hi** commans now unavaible. If you write **hi** now bot cant answer ;)

Its okey. Dont forgot use this commands on game chat. Set yourself admin!