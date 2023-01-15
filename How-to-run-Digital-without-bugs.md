First, download [Digital](https://github.com/hneemann/Digital).

### Windows

On Windows, running (double click) `Digital.exe` will work. You may want to read the below anyway, as it may prove convenient.

### macOS/Linux

These instructions assume that you're using `zsh` (Z shell), which is the default on macOS.

The following method of running Digital will allow you to bypass Digital's occasional file discovery glitches (Open menu may not show your `.dig` files) as well as macOS's security settings (stay safe!). You'll also be able to open Digital from anywhere and won't have to navigate to it.

You can start Digital from the terminal by running the `Digital.sh` shell script in the Digital folder. Start Digital with `./Digital.sh` (after you `cd` to your Digital folder). This command accepts a command line argument: the `.dig` file you want to open.

You don't want to have to `cd` to your Digital folder every time, so make the command shorter by aliasing it. Add the line `alias digital="<path-to-Digital-folder>/Digital.sh"` to your hidden zshrc file in your home directory (`~/`). Use `vim ~/.zshrc` to edit/create the file. For example, my zshrc has the line `alias digital="~/Documents/GitHub/COMP311-FA22/Digital/Digital.sh"`.

After doing the above, save the file, then restart your terminal.

You can open lab files directly using this alias, like in the below screenshot. If your Open menu is bugged (can't see `.dig` files), then you must open `.dig` files this way.

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/a8d71c20-bc54-4f4e-a9f3-7176d59942d6/image.png)

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/81729d96-53c6-43db-a929-2e816f1768c4/image.png)

This is also convenient for [MARS](https://courses.missouristate.edu/kenvollmar/mars/download.htm) (for coding in MIPS assembly later in the course) since it's also a Java application. However, `java -jar Mars4_5.jar` doesn't accept command line arguments, so files can't be opened from the command line. Regardless, I recommend setting up a similar alias for `Mars4_5.jar` now (use `java -jar Mars4_5.jar` since there isn't a shell script) since it'll allow you to start the application from anywhere.

Now you're done! The above commands are all you need to guarantee that you won't experience any Digital/MARS file discovery bugs throughout the semester. 

Below are some more tips for convenience, but they're not necessary.

### Optional

---

#### tmux

The only problem with the above approach is that when you run Digital or MARS from the shell, then that shell becomes unusable until the Java program terminates, as shown in the above screenshot. If you want to use the terminal, then you'd have to open another one, which is inconvenient.

We can resolve this by using [tmux](https://github.com/tmux/tmux/wiki). As you can see in the below screenshot, I'm able to use my terminal normally in the left pane while simultaneously having two Java programs running in additional windows (bottom left) and on the right pane. Click [this link](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) or read below to learn how to use tmux (super easy, 7 commands).

![image.png](https://campuspro-uploads.s3.us-west-2.amazonaws.com/ab3a46a7-7b42-43b8-84cb-efc83b6f15ae/f3372bf9-a016-4a9a-a283-1e7eb81d4074/image.png)

On macOS, use [Homebrew](https://brew.sh) to install tmux with `brew install tmux`. Run it with the `tmux` command.

#### tmux commands

`<C-b>` means control + b. This is the prefix of most tmux commands below.

* `<C-b> + c`
    * Create new window
* `<C-b> + n`
    * Switch to next window
* `<C-b> + p`
    * Switch to previous window
* `<C-b> + [0-9]`
    * Switch to a specific window
* `<C-d>`
    * Close current window
* `<C-b> + %`
    * Split current pane vertically (left and right pane)
* `<C-b> + "`
    * Split current pane horizontally (top and bottom pane)

#### Bonus macOS tips

These tips might come in handy as well.

`open .` opens the current working directory in Finder.

You can drag a folder from Finder into the terminal to paste its absolute path (e.g. so you can easily `cd` to it).
