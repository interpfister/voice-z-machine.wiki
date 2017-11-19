Ideas:

* Could disable logging if we find we're getting significant traffic.
* Could try an upgraded dyno to see if makes run even faster
* See if can make voice interface faster - cut down on wait time? Not sure if this is possible since it's run by Google Assistant
* Try letting Heroku go to sleep and see if it wakes up in time. Could add messaging in DialogFlow like "usually I'm asleep on Heroku - if I fail the first time, try again!"
* Maybe have a common reducer to press enter on any blank string returned at any time? Do if get more freezes.
* If for some reason we need to use now or another host that controls where files are written - can change file saving to write to /tmp by just updating the save file path.
* Could offer premium games with text read by voice actors. Example script: http://i7-dungeon.sourceforge.net/source_0.html -- would need to make an easy way for the voice actor to read and record all the snippets.
