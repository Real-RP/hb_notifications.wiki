*last updated 27.07.2019*

if you are a developer you are at the right place, if not you should probably not be here, or look at the basics of lua before starting to try out something here...

**Syntax**

The message system has a syntax, 
the syntax explains how to use the TriggerEvent and TriggerClientEvent correctly. 

on client side:

**TriggerEvent("hb_notifications:display", "position", "text", "color", time, sound)**

--------------

the **position** explains where the message should pop up.
a list of all positions can be found here: https://justpaste.it/7m3pq

--------------

the **text** explains what text should be display like this: "don't forget to watch out for snails!"
!important these belong into quotations!

--------------

the **color** explains in which color the text should be displayed.
possible options: red, green, blue, yellow etc., rgb(), rgba(), #12345, hsl(), hsla()
if you want more predefined colors, then you can go to [this](https://www.w3schools.com/colors/colors_names.asp) page.

--------------

the **time** explains how long the message stays, this one needs to be setted without quotations and needs to be given in milliseconds.

--------------

the **sound** explains if there should be a sound played or not. If you leave this not filled out, it will not play.
options are: true / false

--------------

on server side:
the syntax is almost the same! I'll explain a little bit:

**TriggerClientEvent("hb_notifications:display", source, "position", "text", "color", time, sound)**

as you can see, the syntax is almost the same. Everything that has changed is TriggerEvent to TriggerClientEvent, and the fact that we got a new value, called:

the **source**, this value explain who get's the message. If you want that the person that Triggers the server Event get's the message, then you can leave it exactly like this and you will have not to worry about this value. But with this value you can do something important, if you replace 'source' with '-1' it will send the message to everyone on your server.
Might be something that some of you want to use.

everything else is the same as on client side.
more deeper informations can be found on the next page.

this was everything about the basics.
