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

more deeper informations can be found on the next page.

this was everything about the basics.
