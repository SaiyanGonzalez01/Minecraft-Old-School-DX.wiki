# Compiling

Compiling the project is really simple! Just follow the steps and you'll be good to go! Note that Github Codespaces is recommended.

(These files are located in the /web folder)

### app.js & app.js.map

* First, type `gradle generatejavascript` in the terminal.
* Next, just wait! The terminal will compile the code for you.
* Finally, it will say BUILD COMPLETE. This means you can download the files that contain the code for the project!
* You'll notice that the files have a little "M" next to it. This means that it's been Modified. It also overrides the previous version of those same files. This means that if you edit the code, and follow the exact same steps stated above, and make sure you didn't break anything (happens to the best of us), you can edit whole game's code to create new things!

### resources.mc

* First, type `chmod +x CompileEPK.sh` in the terminal.
* You'll notice that the CompileEPK.sh file has a little "M" to it. This means it's been Modified. It also unlocks the file for you to use in the next step.
* Next, type `./CompileEPK.sh` in terminal. Now you should have the file ready to download that contains the textures and assets of the project!
* You'll notice that the file has a little "M" next to it. This means that it's been Modified. It also overrides the previous version of the same file. This means that if you edit the textures, and follow the exact same steps stated above, and make sure you didn't misname (such as Terrain.png or terrain(1).png instead of terrain.png) or place the texture in the wrong place, you can change the textures of the game!
