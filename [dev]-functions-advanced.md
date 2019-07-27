Hey! You made it to this page! Great.

I made on update 1.3 some functions that should help you in chat designing and more, so let's get started.

how to:
paste this below at the absolute top of your code and you are almost done:

<pre>

--the functions below can help you while writing a text.
local _break = "<--[[ ]]br--[[ ]]>"
local linestrike = "<--[[ ]]hr--[[ ]]>"

function color(color, text) return "<font color="..color..">"..text.."</font>" end
function underlined(text) return "<u>"..text.."</u>" end
function bold(text) return "<strong>"..text.."</strong>" end
function small(text) return "<small>"..text.."</small>" end
function strikethrough(text) return "<del>"..text.."</del>" end
function italic(text) return "<i>"..text.."</i>" end
function big(text) return "<big>"..text.."</big>" end

</pre>

you can have a little example of every decoration here:

<pre>


	RegisterCommand("sendtestmsg", function(source, args, rawCommand)
		TriggerEvent("hb_notifications:display", "top-right", color('#2fe80e', underlined("author:")).." "..big("Peter ").."likes his "..bold("chocolate Ice")..",".._break.."but if he "..strikethrough("drinks ").."thinks to "..italic("long").." about it, it will "..small("melt"), "blue", 14000, true) --position, text, color, time(milliseconds), notifications sound
	end)

</pre

<hr>

<pre>
# Newline

value _break

you have a long text and don't want it all in one line?
allright, I show you on how you can do it:

"Peter likes his chocolate Ice, but if he thinks to long about it, it will melt"

if you have a text like this, simply make a cutt off and paste this in it:

"Peter likes his chocolate Ice, ".._break.."but if he thinks to long about it, it will melt"

if you have done everything done correctly, it will look like this:

'Peter likes his chocolate Ice, <br>but if he thinks to long about it, it will melt'

**important: this can be used like this, but it is probably easier, to use <br> in your string instead.**

<hr>
# color
you want some parts of your text in another color?
here is how it works:

function:
color("color", "text")

if you want to start with another color:
color('#200d8c', "your text here").." another text without color rule"

or if you want to use a color name:
color('red', "your text here").." another text without color rule"

or if you want a text in the middle with another color:
"another text without color rule "..color('#200d8c', "your text here").." another text without color rule"

or only at the end

"another text without color rule "..color('#200d8c', "your text here")

# underlined text

function:
underlined("text")

if you want your text to be underlined then simply do
"some text"..underlined("<u>read this lmao</u>").." more text"

this can also be combinated with the color function like this:

color('color', underlined("<u>your text here</u>"))

<hr>
# small

function:
small("text")

this function will make the text <small>smaller</small> then the usual one. 
Useful for side notes

<hr>
# strikethrough

function:
strikethrough("text")

strike through a <del>match</del> text

<hr>
# italic
function:
italic("text")

makes your text <i>italic</i>

<hr>
# bold
function:
bold("text")

makes your text <strong>strong</strong>

<hr>
# linestrike

value linestrike

separates one text part from another with a <hr> line that uses the entire line. (like you can see now)

how to use:

"your text is too long so you'll close it"..linestrike.."and here goes your text further"

<hr>
# big
function:
big(text)

the text will be <big>bigger</big> then usual.


that was everything! I hope this could help you! 

**the functions didn't are there because I say you have to use them, if you know how it goes without, do it! ;)**
</pre>