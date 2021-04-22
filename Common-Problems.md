Taken from [here.](https://docs.google.com/document/d/1kddBhfcHoj5WEBn_VRozmMjUFZzFphTPmkyo6ellWiY/edit)

Common Problems:

Always check the command prompt for errors. It shows the line of missing brackets, commas, etc.

(NOT ACTUALLY ACCURATE) Outdated Message - To remove the outdated message just go to TitleState.hx and change line 290 to call a different function ‘MainMenuState()’ instead of ‘OldMenuState()’. Example:![](https://lh6.googleusercontent.com/ri-M0MOTZQF-ucMQsxn4gr7820dgF8g0CSsllXe6Uh6JRkA-yU5Sy3hReN4Nd6rG7UzNhRP3EXzmbkBHgFOm97dqQWDCk0Yb6Lyx2c-CTM7-MsdZIeMMwxuj2IwcywadCirtQ_jt)

(NOT ACUTUALLY ACCURATE) Character is floating/sinking - Go to Playstate.hx and in line 540 you will find the enemy’s character's camera position and overall position. 

Go to the character position you want to change and modify the dad.y value if the character is the enemy. The same can be done to change the x axis if you want.

To change the boyfriend placement press ctrl+f, search boyfriend.x or .y and change those values depending on the stage. The same can be applied for gf.

Adding to the number will make the character go lower and subtracting from it will make the character go higher.![](https://lh5.googleusercontent.com/GMBoi0TlFFJAzXHvfHPIQvYy5yyiUeVeJopVVRlqjMYlauO6xQV_xcqoGboRf8-PdiyxzMBmryFDPxxhGgxkdug9uF7HxB96tGExEnOu8QPf-PYC1XhgmBLPevfUTPmewFQTgbLV)

(maker note - not sure if the file works or not) Freeplay doesn’t work - Replace NGio.hx with [this file](https://gist.githubusercontent.com/jbmagination/caf9eb6a7ae8b415e8acd02962f851e1/raw/d76486854a7676a0ce16907dfa82bf804b155388/NGio.hx)
(engine maker note - yes you need to replace the NGio.hx file yeah thats what you have to do or freeplay will crash)

