# mmpkg has a decent event system that you can use to extend functionality and create/share your own plugins.

### Events and their use:

You can create functions that are automatically fired based on certain things happening. The easiest way is to simply create a new script in the mudlet editor UI, give it a unique name, and inside it, where it says "Add User Event Handler" type in the event you wish the script to run on, then click the + sign. if you want more than one, that is possible as well. Events are case-sensitive!

The "script" way to do it is to use Mudlet's registerAnonymousEventHandler from within your script.

`registerAnonymousEventHandler("mmpkg.Event", "MyFunction")`

This will register your MyFunction() to the mmpkg.Event. Keep in mind that if you run it multiple times, it will create multiple copies of itself. You can solve this by naming the event handler, like so:

`myeventhandler = registerAnonymousEventHandler("mmpkg.Event", "MyFunction")`

Ideally, you also want to check for, and killAnonymousEventHandler(myeventhandler) before creating it. like so:

    if myeventhandler then
      killAnonymousEventHandler(myeventhandler)
    end
    registerAnonymousEventHandler("mmpkg.Event", "MyFunction")


You can register ANY Mudlet event this way, not just mmpkg-specific ones, but we will be discussing only mmpkg ones. See the Mudlet wiki for info on other events.

## mmpkg Events and their descriptions

**mmpkg.OnLogin** Fires after you've connected, logged in, and ENTERED THE GAME. It will NOT fire at the Game Menu.

**mmpkg.onNewRoom** Fires for every time you enter a new room. It will NOT fire if you just send look. Only as you enter a room.

**mmpkg.onNewZone** Fires whenever you change zones/areas. The above onNewRoom will also still fire, as you are in a new room as well.

**mmpkg.OnQuestTimer** Fires whenever your known quest timer is up, and you can quest again.

**mmpkg.OnDeath** Fires when you die. Pretty self-explanatory.

**mmpkg.OnAlive** You just came back to life. Yay!

In addition to these events, as stated above, are numerous other mudlet events. Far beyond the scope of this wiki. Mudlet has an excellent wiki of its own. There are also quasi-events that can be watched for just like this. gmcp is one such event. You can hook a script into, say gmcp.char.vitals, to run a script whenever your stats (hp,sp,st) change.

## Useful mmpkg-specific variables your scripts/triggers/aliases can take advantage of:

**mmpkg.previousRoom** is a table that returns some useful info about the room you just left. ID is the room#, Area is, well, the area it was in, and Exits are the known exits for that room.

**mmpkg.currentRoom** is a table similar to the above, but for the CURRENT room. However, both of these are ONLY changed when you change rooms, so you can't expect them to always be right. Especially if you're using them in an event-driven function. The event may fire BEFORE these variables are set!

They can be useful, however, if you want to do something in a room, but only if you just left another room, like if you're walking from, say east to west.. but you DONT want to do it if you enter the room from the other direction.

**mmpkg.outsideZones** a table of zones known to be considered "outside" by the game.

**mmpkg.pkgname** returns the name and version of the current package, so if your script needs a function added in a specific version, you can get this info easily.

Hope this helps you!