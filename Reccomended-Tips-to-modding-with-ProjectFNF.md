When using ProjectFNF, there are a few tips and tricks that you can use to make modding easier.

1) When testing your mod, make sure to add `-debug` to `lime test windows`. This can go further in detail in crash reasons and you can press F2 to open the haxeflixel debug menu which can help with a lot of things. If it doesn't work, try running `lime test windows -clean` or `lime test windows -clean -debug` to fix the issue.
2) If you use Visual Studio Code, there are extensions that make reading Haxe and Lime files much easier.  There are also extensions that make finding errors much easier. Visual Studio Code also has a built in terminal, making compiling the game easier.
3) With Visual Studio Code, you can right click while in File Explorer inside the ProjectFNF directory and then click **Open with Code** and then have access to all the files at once without needing to go back and opening more files.
4) Unless you understand .xml files, its best to be careful with changing values in one manually. Programs like Adobe Animate can automatically generate a sprite sheet that works.
5) If you don't understand something, you can always join our [Discord](https://discord.gg/fmxuXhRqMU) or create a [Issue](https://github.com/aflacc/ProjectFNF/issues/new/choose) or even create a [Discussion](https://github.com/aflacc/ProjectFNF/discussions/new) topic. Don't be afraid to ask questions, since ProjectFNF is designed to be easy to learn and is a great place to start modding Friday Night Funkin'
6) Watch out for stuff in the Wiki saying its in a future update or was Deprecated. Features that say this will *not* work in the latest version of the Engine. Feel free to ask why something is Deprecated as well. Its usually because something doesn't work with another thing.
7) The config isn't needed but its designed to make the engine easier to modify without needing to understand where the config options are being used.
8) Do not edit the metadata in `project.xml` that contains the projectfnf version. This is so if you need help coding, I will be able to see what version your using and if I have fixed the issue.
9) .xmls do **not** define where something goes. This is done through code.
10) ProjectFNF is constantly being updated and beta tests are frequently released. You can check them out in the Discord! 
***
