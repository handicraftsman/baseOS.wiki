# Note
You can use winUtils.createWin(), but in this tutorial i'll use winUtils.prepareWin().

I am using winUtils to render windows. This api is included into the baseOS.

# Creating window
First, let's create blank window: 
````lua
winUtils.prepareWin()
````
Next, let's set background color:
````lua
winUtils.updateWinPart("Window", colors.lightGray, "", colors.black)
````
Update top panel and write "hello world":
````lua
winUtils.updateWinPart("TopPanel", colors.cyan, "hello world", colors.white)
````
Update bottom panel and write "updated":
````lua
winUtils.updateWinPart("BottomPanel", colors.green, "updated", colors.black)
````
Final code:
````lua
winUtils.prepareWin()
winUtils.updateWinPart("Window", colors.lightGray, "", colors.black)
winUtils.updateWinPart("TopPanel", colors.cyan, "hello world", colors.white)
winUtils.updateWinPart("BottomPanel", colors.green, "updated", colors.black)
````
> Done!
> Next part: buttons.