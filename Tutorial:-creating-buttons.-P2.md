First, let's declare local ClickX and ClickY variables.
````lua
local ClickX = nil
local ClickY = nil
````
Next: create infinite loop to create dynamic menu support.
````lua
while true do
--We will write code here.
end
````
Render first button:
````lua
--"foo" button
paintutils.drawLine(1, 2, 3, 2, colors.cyan)
term.setCursorPos(1, 2)
term.setTextColor(colors.white)
term.write("foo")
````
Wait for click.
````lua
--Wait for mouse click.
stdio.waitForClick()
ClickX = stdio.ioReturn("ClickX")
ClickY = stdio.ioReturn("ClickY")
````
Create buttons.
````lua
if ((ClickX >= 1) and (ClickX <= 3) and (ClickY == 2)) then
print("bar")
end
````
Also you can use other coordinate checking expression.

Use elseif to check coordinates for other buttons:
````lua
--Without elseif
if foo then
--Some code here
else if bar then
--Some code here
end end
--With elseif
if foo then
--Some code here
elseif bar then
--Some code here
end
````

>Next part: combining with windows!