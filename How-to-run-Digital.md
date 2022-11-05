First, download [Digital](https://github.com/hneemann/Digital).

### Windows

On Windows, running (double click) `Digital.exe` will work. You may want to read the below anyway, as it may prove convenient.

### macOS/Linux

These instructions assume that you are using `zsh` (Z shell), which is the default on macOS.

The following method of running Digital will allow you to bypass Digital's occasional file discovery glitches as well as macOS's security settings if you're on macOS. You'll also be able to open Digital from anywhere instead of having to navigate to it.

You can run Digital in the terminal with `java -jar Digital.jar`, which bypasses Mac's security settings (stay safe!). This command accepts a command line argument: the `.dig` file you want to open.

Let's make the command shorter by aliasing it. Put the line `alias digital="java -jar <absolute-path-to-your-digital-file.jar>"` into your hidden `~/.zshrc` file (you can use `vim ~/.zshrc` to edit/create it). Save and type `source ~/.zshrc` or restart the terminal.

For example, my `~/.zshrc` has `alias digital="java -jar ~/Desktop/School/old/22S/COMP311/Digital/Digital.jar"`

You can open lab files directly using that alias as long as zsh (Mac's default) is your shell.

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/a8d71c20-bc54-4f4e-a9f3-7176d59942d6/image.png)

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/81729d96-53c6-43db-a929-2e816f1768c4/image.png)

As an aside, this is also convenient for MARS (for MIPS later in the course) since it's also a Java application, but a command like the one above doesn't open files directly.

### tmux

The only problem with the above approach is that when you run Digital or MARS from the shell, then that shell becomes unusable until the Java program terminates, as shown in the above screenshots. If you still want to use the terminal, then you'd have to open another one, which is inconvenient.

We can resolve this by using a terminal multiplexer such as [tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/). As you can see in the below screenshot, I'm able to use my terminal normally in the left pane while simultaneously having two Java programs running in additional windows (bottom left) and on the right pane. Click the above to see how to use tmux (super easy, only 4 commands).

<img width="648" alt="image" src="https://user-images.githubusercontent.com/69875698/200117173-fc01bf93-bc24-481d-996a-a062b830b07c.png">

On macOS, use [Homebrew](https://brew.sh) to install tmux with `brew install tmux`.

### Bonus

Since we're already on the topic, these pro tips might come in handy as well.

`open .` opens the current directory in Finder.

You can drag a folder from Finder into the terminal to paste its absolute path (e.g. so you can easily `cd` to it).
