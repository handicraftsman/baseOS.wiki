You can use winUtils.createWin(), but in this tutorial i'll use winUtils.prepareWin().

# Creating window
First, let's create blank window: 

    winUtils.prepareWin()
Next, let's set background color:

    winUtils.updateWinPart("Window", colors.lightGray, "", colors.black)
Update top panel and write "hello world":

    winUtils.updateWinPart("TopPanel", colors.cyan, "hello world", colors.white)
Update bottom panel and write "updated":

    winUtils.updateWinPart("BottomPanel", colors.green, "updated", colors.black)

Final code:

    winUtils.prepareWin()
    winUtils.updateWinPart("Window", colors.lightGray, "", colors.black)
    winUtils.updateWinPart("TopPanel", colors.cyan, "hello world", colors.white)
    winUtils.updateWinPart("BottomPanel", colors.green, "updated", colors.black)

> Done!
> Next part: buttons.