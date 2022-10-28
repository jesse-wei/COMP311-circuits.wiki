First, download [Digital](https://github.com/hneemann/Digital).

On Windows, just opening `Digital.exe` should suffice. You may want to read the below anyway, as it may prove convenient.

For macOS/Linux, follow these instructions. These instructions assume that you are using `zsh` (Z shell), which is the default on macOS.

---

The following method of running Digital will allow you to bypass Digital's occasional file discovery glitches as well as macOS's security settings if you're on macOS. You'll also be able to open Digital from anywhere instead of having to navigate to it.

You can run Digital in the terminal with `java -jar Digital.jar`, which bypasses Mac's security settings (stay safe!). This command accepts a command line argument: the `.dig` file you want to open.

Let's make the command shorter by aliasing it. Put the line `alias digital="java -jar <absolute-path-to-your-digital-file.jar>"` into your hidden `~/.zshrc` file (you can use `vim ~/.zshrc` to edit/create it). Save and type `source ~/.zshrc` or restart the terminal.

For example, my `~/.zshrc` has `alias digital="java -jar ~/Desktop/School/old/22S/COMP311/Digital/Digital.jar"`

You can open lab files directly using that alias as long as zsh (Mac's default) is your shell.

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/a8d71c20-bc54-4f4e-a9f3-7176d59942d6/image.png)

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/81729d96-53c6-43db-a929-2e816f1768c4/image.png)

As an aside, this is also convenient for MARS (for MIPS later in the course) since it's also a Java application, but a command like the one above doesn't seem to be able to open files directly.

#### Bonus
---
Since we're already on the topic, these pro tips might come in handy as well.

`open .` opens the current directory in Finder.

You can drag a folder from Finder into the terminal to paste its absolute path (e.g. so you can easily `cd` to it).