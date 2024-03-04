Welcome to the world of command and control with Grumbo'z Big Ben 'The Master Control File'.

alot of the rust pve plugins have internal timers running to start the next event or to end the current event / what if you could eliminate all those extra timers and use 1 timer that does it all for you..?

what if you could synchronize all your pve plugins so they dont overlap anymore ...? what if you could tune the starting and ending of all your pve plugins so you have a constant rolling pve where 1 event ends and another begins ...?

Well then you might be interested in this lil gem. When this Clock rings her bell, it will be heard throughout ALL your Oxide Pluginz \o/. 
this little thing will create and fire custom event hooks, that you can subscribe your methods to inside your pve plugin.
This does require basic dev knowledge to modify each of your pve plugins to bypass/disable its internal timers and subscribe to the new custom event hooks. 
basically this eliminates the need for all those timers running when just 1 timer can run everything !
 