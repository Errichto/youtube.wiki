For competitive programming, I use Ubuntu (Linux) dual booted alongside Windows. My favorite IDE is Geany and it's perfect for short codes in CP, but I don't recommend it for work and big projects. Here's setup instruction.

1. Download Ubuntu from https://ubuntu.com/download.
2. Create a bootable USB with https://rufus.ie or any other software.
3. Install the Ubuntu from your USB, preferably alongside the current OS (like Windows).
4. Run updates:  
  `sudo apt-get update`
5. (optional) Install Guake:  
  `sudo apt-get install Guake`
6. Install Geany:  
  `sudo apt-get install geany`
7. Configure Geany preferences:  
  7.1. Open preferences with ctrl+alt+P.  
  7.2. In Keybindings tab, change `Switch to Editor` to F1 and `Switch to VTE` to F2. Confirm overriding for both. VTE is built-in terminal.  
  7.3. In Terminal tab, mark `Follow path of the current file`.  
  7.4. (optional) In Editor tab, remove `Comment toggle marker` or change it to a single space.
8. Open any C++ file in Geany, go to `Build` > `Set Build Commands` and copy my flags.  
  Compile (F8): `g++ -std=c++17 -Wshadow -Wall -o "%e" "%f" -O2 -Wno-unused-result`  
  Build (F9): `g++ -std=c++17 -Wshadow -Wall -o "%e" "%f" -g -fsanitize=address -fsanitize=undefined -D_GLIBCXX_DEBUG`
9. (optional) Hide Toolbar and Sidebar by unmarking them in `View`.

More info and details below.

* Guake allows you to summon a fullscreen terminal by clicking the F12 button, which is more comfortable than a new window that you can open with ctrl+alt+T.
* You can install stuff by using Software Center or typing in terminal a command like `sudo apt-get install superprogramname`. I usually google `ubuntu how to install superprogramname from terminal` and follow the instructions.
* `Comment toggle marker` refers to a special character added to comments created with shortcut ctrl+E. The default `~ ` means that commented lines will look like `//~ int a = 2 + 2;`. It's ok to get rid of the ~ character.
* In Preferences > Interface, you can switch the position of terminal (and message window) between bottom and right.