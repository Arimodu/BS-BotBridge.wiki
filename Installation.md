### Beat Saber
1. Open releases and download the latest `userpack.zip`. This contains libraries required by a standard user. 

   You can also download the `StreamerSuite_userpack.zip`.   
   The only difference is that the streamersuite already contains some base modules like Chat and Requests. More info on the streamersuite wiki page.

2. Copy the insides of the Beat Saber directory to your Beat Saber installation, with that, the Beat Saber side of things is done. 

### Streamer.Bot
1. Extract the Streamer.bot folder somewhere on your system. 

2. Copy `BSBBLib.dll` into the folder with your Streamer.bot installation.

3. Import the `Core.txt` (or `Suite.txt` in case of the StreamerSuite variant) into Streamer.bot.

   In case of the streamersuite variant you will also need to hook up all events required by the modules. 

After doing that, you are done. Do note that you should open Streamer.bot before you open Beat Saber, but it doesn't really matter. You will just need to click the reconnect button either inside settings or as a part of the chat module.