Taken from [here.](https://docs.google.com/document/d/1kddBhfcHoj5WEBn_VRozmMjUFZzFphTPmkyo6ellWiY/edit)

Custom Characters:
    Add the png and xml files of your character in ‘assets/shared/images’ before this will work. (You can put them inside a folder if you want) OR you need to create a new week folder ‘assets’ and add the png and xml files.

    Go to characterList.txt in ‘assets/preload/data’ and add your new characters name (lowercase).
![](https://lh6.googleusercontent.com/LJw4Bo2m87O-VSvHmcXCJVWa_amLfawodtthrgLDWI23SYVKRSkTwHZGlQo4Nn-bePPVSyoBAfHBnPx3g9qhLKIjJmx3TBqQ_qYCQww8rg9Yi-x9yCiCoW3igvPLBig7QPtwrtAw)

    Open source/Character.hx  and copy a character's case statement, change it to your new character's name and change the location to your sprite sheet and xml file name. Example:
![](https://lh4.googleusercontent.com/LFp1efJFBRdK5pbC3O-uZLV2Z_6BuZm5Kc9TG8uNoTnTSniLYyZpkx3k03VvRD3_yC_7yATRZ-WX2djeAlgqvAmdnoQxyAX6H1MFKHuhMBzq4O46JeU9DSHDT7cLzE_l2MAx9Xqx)

Change the animation names accordingly to your xml file. The animation's name is the one in the second space inside the brackets like “Dad idle dance”. Or vice versa and make the xml animations names the same as the ones in Character.hx.
![](https://lh3.googleusercontent.com/xjHt4UxAvA_FzJF241FBfoZffZm35QeMaqrqiE-QGKEKOOWirCOy8V7nLehGa1u9Q6Gvq9sMK4KAkdHzFy98SyyO6TujXWCXVBeUiijA-dy91wAVY6STmlyniQRQufYls7CZC1EY)


Change the offset if your character is jiggling around the first values is the x axis and the second is the y axis.
![](https://lh3.googleusercontent.com/zglzFvTelZov2XTPMnrenbPR0t2U2m8LXXjyH2J0431LL2LMn_AOU56ZsTfJESkfXjLx1AwugNgFnVGuj5T5r_2tq_lK8ph_cxj5qnoq53R4W9Q9VJyBzvx_ULtlxOOjy4jjIPsU)

Go to HealthIcon.hx and add a new line for your new character. Example:
![](https://lh4.googleusercontent.com/c-ePirZyAWMZglt5zDGPI-4G459CAK_VzXCWvr8-v_Y4ovt7wkcONDwEd9nWKL4YRRSZjGn_qsskVrCTsuXczsvQBNuPs1a8N7dSpo0J)

 (‘monster-christmas’, <- that's the name of the character. (lowercase)
 ‘[19,20 ]’, <- that's the location of the icon in ‘assets/preload/images/iconGrid.png’ the icons are ordered by starting at 0 and going from left to right. To add a new icon in iconGrid just draw one aligned to the other ones 

OR use adobe animate, export the character's head and copy it into the iconGrid.
The rest of the line of code leave it like how you copied it.

Now compile the game and open the song and press ‘7’ and go to the ‘Song’ tab and change the character you want to your new character. Press ‘Save’ to save the changes in the json file and replace the old json in your songs folder in ‘assets/data’ with the new one you saved.![](https://lh3.googleusercontent.com/_8w4169O2xgJ4RN7mUlrGoGAsng2RjXcxVmImE6rokHmyqYToGQrEtF9Wkds_WiDZvZxxvq1fNmGDuN8bmZtV2bvKdWR-PSlGCmlmIltKAV3ZJUoLBi5jOZp0mzgVImYAn3UOSJ0)
