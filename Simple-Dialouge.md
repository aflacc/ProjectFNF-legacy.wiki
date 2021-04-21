Taken from [here.](https://docs.google.com/document/d/1kddBhfcHoj5WEBn_VRozmMjUFZzFphTPmkyo6ellWiY/edit)

Custom Weeks:
Open source folder

Open StoryMenuState.hx

Add a new line to weekData with the songs you want and don't forget to put a comma after last week line if you added the week after it because only the last line shouldnt have a comma. Example:
![](https://lh3.googleusercontent.com/AtY3shiWI3Mg7R1dXUB7giP0PBAEqiAC3C9uaXY7Fsw29625XsxuqhBugja2s0iaPz1P91akL3XeXzXgNw68lAtT4HMcJe_unT-2ZQE)
    
Add another true to weekUnlocked and don't forget the comma again.


Add the character on the left, right, middle respectively and again don't forget the comma. (You must have created your character first before adding it to the week if you’re using a custom character and all the names lowercase).


Add a week description that appears in story mode in the top right corner in weekNames. The comma again.
![](https://lh5.googleusercontent.com/P5CZqWhOly_Z4iHL8Y2qtXIcNLLMSOlu2rWQ7wYQDxZtl_FgYP6xMaUKKBIVqc2MH4h8764wWWmbvFDMsYnYH1wzU1RvXwiQsUPSpDNHghqz3haUE8EXz0aYmAUs8AhDP0cm9QsR)
    

Go to “assets\preload\images\storymenu” and add your png for your week with the week's order name. Example:
![](https://lh6.googleusercontent.com/go7xE2CFQAOR3Zf_-gg5_88SzpPuO32oR_Z3luyLFGSrI-gSg8CutarCHhX0cwxRHuClV1hB3Uuugup9biUKzuWGEMfTEWdsxY5XefuTDyqztRd6UkBW8Gu99maJTsRTnDTa97w9)


Go to MenuCharacter.hx and add a line for your character’s black line animation in the story mode menu screen. The name of your character is the first part, the name of the black line animation is the second and the frames is the third. To create new black lines animations go to ‘art/flashFiles’ folder and open ‘campain_menu_UI_assets’. From there you can create the new animation and export it as a sprite sheet along with all the other character animations needed and done. You could also draw on the already made sprite sheet and add lines to the xml file by hand.
![](https://lh5.googleusercontent.com/rwmFaJDtYDjw8lPEysI5Q8Fn9ym-OXPt4ahtSbZtvMpBH4XjBvXeatackMOKnBAb2DPF-nFGE0jXkDZgeltyDv2J22mpvr3tQn4fiR_bsa9nTWMwO787p8wuULlZWy--TH4j0s9d)
Then replace the new sprite sheet and xml to ‘assets\preload\images’
