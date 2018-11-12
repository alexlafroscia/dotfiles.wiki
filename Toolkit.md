# System Utilities

- [Alfred](https://www.alfredapp.com/)

  Alfred is an excellent alternative to the built-in Spotlight search tool. It can be configured with programmable workflows that make the possibilities truly endless.

  I use it mostly for quickly launching applications by searching for them by name, navigating the file system and choosing which application to open files with, and searching the web, all from one tool.

- [iStat Menus](https://bjango.com/mac/istatmenus/)

  iStat Menus can give you great insight into your system at a glance. I disable most of the widgets, but leave one "combination" one available that shows me CPU and RAM usage in the menu bar and gives me more information when I dig into the menu.

- [Bartender](https://www.macbartender.com/)

  With a lot of utilities installed, the menu bar can get really crowded. Bartender gives you back control and lets you choose which menu bar items you never want to see, and which you want to show only when expanded.

- [Choosy](https://www.choosyosx.com/)

  I prefer using Safari for most of my browsing, but Chrome for work-related things. Choosy makes this easy, letting me pick which links are opened in each browser.

- [Karabiner Elements](https://pqrs.org/osx/karabiner/)

  Karabiner Elements allows you to re-bind your keys, truly customizing your computer to fit your workflow.

  I use it primarily to remap `CAPSLOCK` to `ESC` on tap and `CTL` on hold, making that prime keyboard location much more useful.

# Applications

- [1Password](https://1password.com/)

  I trust 1Password with all of my passwords and other sensitive information. The ability to sync all of this information securely between devices (macOS, iOS and Windows, for me) without thinking about it too much is work the subscription price.

- [Things](https://culturedcode.com/things/)

  After checking out many of the different "To Do" applications abailable, I ultimately came back to Things. This year's release of Things 3 intriqued me and I haven't gone back to anything else.

  You do miss out on some power-user features that other applications have mastered, but I'm comfortable with that trade-off.

  [Omnifocus](https://www.omnigroup.com/omnifocus/) is excellent but can be very complex. I miss it's "Review" feature, however, and the ability to see what's coming up in the "Week" view.

  [Todoist](https://todoist.com) is also great (and free). To me, it's the best solution for shared tasks, but I've found that I don't need that feature very often and I prefer the somewhat more thoughtful UX of Things.

- Apple Mail

  I've tried _so many_ mail clients but always keep coming back to Apple's default. It's stable, simply and consistent across my devices. I appreciate that it won't disappear after coming up with a comfortable workflow like Mailbox and Google Inbox did.

  You _do_ miss out on the ability to snooze emails, which I like, but I have taken to forwarding emails with an action item to Things for scheduling rather than keeping tasks in both Inbox and Things.

## macOS

- [Fantastical](https://flexibits.com/fantastical)

  I rely heavily on my calendar to keep track of what's going on. Fantastical's macOS application is gorgeous and makes keeping on top of my schedule easy.

# Services

- iCloud Drive

  There's something about the simplicity of a tool that's already there for you that I really love. iCloud Drive is already present on all of my devices and tied to my Apple account, which I already use heavily. Moving to a new laptop recently was almost no work at all due to the fact that all of my files already lived here -- I just signed into the new machine with my iCloud account and all of my files were exactly where I left them. Everything is accessible on my iPhone and iPad, and in the browser if I need them from another computer

- [Notion](https://www.notion.so/)

  Notion has become the home for many of my notes and documents. I like the ability to organize little personal databases of information for myself. It's one of the newer tools in my kit, but I'm finding myself using it to organize everything from information about my pets to vacation plans to minutes from meetings at work.

# Development Tools

- [Tower](https://www.git-tower.com/mac)

  It's important to understand how to use Git from the command line, but there are many tasks that I just find easier in a GUI. Tower is simply the best.

- [Kaleidoscope](https://www.kaleidoscopeapp.com/)

  This is an excellent tool for diffing files and resolving merge conflicts in Git. I use it somewhat less since switching to VSCode, which has some nice built-in features for performing merges, but Kaleidoscope is still an essential part of my toolkit.

- [Visual Studio Code](https://code.visualstudio.com/)

  For a long time, I was resistant to using anything besides VIM within a terminal window. However, after trying out VSCode, the world-class JavaScript and TypeScript support sold me on it.

# Command-Line Utilities

- [`fzf`](https://github.com/junegunn/fzf)

  `fzf` is an excellent utility for finding files on the command line. I used it heavily with the VIM plugin to open files without leaving my editor, but these days no longer have that need due to switching to VSCode.

  Definitely explore the included shell integration that allow it to take over the `CTL-R` command; these days I use it mostly for searching through recent commands to run something again.

- [`thefuck`](https://github.com/nvbn/thefuck)

  I can sometimes be pretty sloppy (or lazy) when typing. `thefuck` is there for me when I can't get it right. I often let it fix a `git push` without setting a branch name, as it knows just what I was trying to do without making me type it all out.

- [`ripgrep`](https://github.com/BurntSushi/ripgrep)

  If `fzf` is for locating files by name, `ripgrep` is for locating them by contents. It's simply the fastest tool tool for the job. If that isn't cool enough for you, it's written in Rust and is under the hood of the code search in VSCode.

- [`hub`](https://hub.github.com/)

  If you work a lot with Github, `hub` is an essential. It wraps your existing `git` executable, giving you additional commands and making some of the built-in ones work "magically" with Github's service. I have `hub` alased to `git`, so I'm always using `hub` without even thinking about it.

  All of the commands you're familiar with still work, but you can do some clever things like

  ```bash
  git clone alexlafroscia/dotfiles
  ```

  instead of using the whole remote URL, as well as using utilities like

  ```bash
  git browse
  ```

  to open a repository's web page in your browser.
