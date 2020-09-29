Welcome to the OctoFarm wiki!

## OctoPrint 1.4.1+ 

Currently there are issues with using the Global API Key to connect to these instances of OctoPrint. Please use the first user you setup on OctoPrint and a generated Application / User API key from this user to connect. I will be updating OctoFarm to work better with all permission sets eventually but for now this will allow a connection to be established. 

### Platform
Confirmed working on: Linux (Ubuntu, Debian), RaspberryPi (Ubuntu 64, see Rasbian Note), Windows 10. Should also work on but not tested: MacOS, anything else nodejs will run on.

Note: Raspberry Pi's Raspbian OS doesn't officially support running MongoDB yet (MongoDB requires a 64bit kernel, whereas Raspbian's is 32bit), so in that case, you'll need an external database running on some other machine or VM.

### Supported Browsers
Currently OctoFarm only support Chrome, Chromium and Firefox. No other browsers have been tested and may produce bugs. Use one of the supported browsers for the best experience. 
 - Firefox currently has a bug where you can't add printers. This is down to firefox not handling editable html fields properly and you will need to use Chrome to input printers. 


### Prerequisites
- [MongoDB](https://www.mongodb.com/) - v3.6+
- [NodeJS](https://nodejs.org/) - v12.18.4 (Currently only supporting LTS version of nodejs)
- [NPM](https://www.npmjs.com/) - v6+ (comes with LTS version of nodejs)
- [OctoPrint](https://octoprint.org) - v1.3.9+

On your OctoPrint instance

- Settings -> API
- Copy the API Key someplace easy to get to
- Enabled the "Allow Cross Origin Resource Sharing (CORS)
- Restart OctoPrint
- Repeat for all OctoPrints that will be added to the Farm

Due to me been a one man band the majority of the work here has been donated by the wonderful members in my discord! 

You can thank them for all of these instructions. It gives me plenty of time to focus on development and making this platform stable with great features. Big thanks to everyone mentioned here, and on the discord who continue to support the work, not just with Patreon/Donations but with helping users out who struggle with the installation steps. 

Click the image below to go to the very details installation instructions made by Brother Chris! Many thanks man! 

You can also check out the donated text instructions made by other users. 

[![Chris Riley Installation Video](http://i3.ytimg.com/vi/9U-QTOmx49c/maxresdefault.jpg)](https://www.youtube.com/watch?v=9U-QTOmx49c&lc=UgzdyVdzuEwtsUNt1994AaABAg.97CJNJcJV9997EteaZmOwu)