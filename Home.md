Welcome to the Tilda wiki! Feel free to edit and update this wiki with tips or documentation on how to use Tilda.

# Updates
There have been a bunch of new features and option in Tilda recently so I will document a few changes here:

 * There is a new feature that focuses the Tilda window when the hotkey is pressed and the window is currently not focused. So instead of hiding it, the window just gains focus. Of course that means that if you want to hide the window you must press the hotkey twice if the window is not focused. As this is a break with the behavior of the previous version an option was added. Starting with commit [f498909fd2e21cd553212c487f20e617bb2494a6](https://github.com/lanoxx/tilda/commit/f498909fd2e21cd553212c487f20e617bb2494a6) you can choose between the behavior pressing the hotkey and Tilda is not focused to either focus or hide the window.

 * Tilda now inherits its working directory from the previous tab when a new tab is opened. Before it would always open the shell in the default directory. As this is also a break with previous behavior there exists a configuration option named: `inherit_working_dir` which you can set to false in the configuration file should you desire the old behavior.

 * There is now a new option to hide the tab bar and border when multiple tabs are open. The option can be found as a new entry in the tab position drop down.
 * Another noteworthy change is that its now possible to enable unlimited scroll back. This feature has already been supported by other terminals for a while and now its also available in Tilda.
 * Some notes for other developers:
  * I am now compiling the UI file directly into the Tilda binary, this should make it easier to build and test tilda without installing it somewhere: [0b1944b731ca7f5218b50915c1fa110595352a86](https://github.com/lanoxx/tilda/commit/0b1944b731ca7f5218b50915c1fa110595352a86)
  * I have also made some improvements to the build system and it is now possible to make an out of tree build. This should help keeping the source directory clean: [d26e99c6185c476e251d05895e60dc656f50930c](https://github.com/lanoxx/tilda/commit/d26e99c6185c476e251d05895e60dc656f50930c)

## Contributions

I would like to thank everyone for contributing the numerous patches, pull-requests, suggestions and for reporting bugs in the issue list.

# Releases

## 2015-06-28 Tilda 1.2.4 released
**Tilda 1.2.4** was released on June 28, 2015 and fixed a regression introduced in the last release, that caused the copy/paste hotkeys to stop working after a tab was moved.

## 2015-06-20 Tilda 1.2.3 released
**Tilda 1.2.3** was released on June 20, 2015 and fixed several issues:

* Fix a transparency issue on GNOME Shell
* Fixed some memory and pointer issues
* Fix move-tab key-binding behavior
* The wizard window will now in front of the terminal and now behind it
* An invalid custom command no longer makes tilda hang
* Fix an issue with the scrollback limit, infinit scrollback now works correctly
* Increase the default scrollback length to 5000 lines
* Fix an issue with copy and paste when the scrollbar was configured to appear on the left
* Fixed an issue with config file being trunkated when tilda was closed or the process killed
  forcibly and tilda did not have enough time to write the whole config file to disk.

## 2014-10-28 Tilda 1.2.2 released
**Tilda 1.2.2** was released on October 28, 2014 and fixed a bug where Tilda would incorrectly exit if stale lock files were present.

## 2014-10-16 Tilda 1.2.1 released
**Tilda 1.2.1** was released on October 16, 2014 and had a few fixes to translations and packaging.

## 2014-10-15 Tilda 1.2.0 released
**Tilda 1.2.0** was released on October 15, 2014 with many changes. For a complete list please look into the changelog.

## 2014-09-22 Tilda 1.1.13 released
**Tilda 1.1.13** was released on September 22, 2014. This will most likely be the last release of the tilda 1.1 series. The next release will be **Tilda 1.2** which I plan to release before the Debian testing freeze in a few weeks. If you have any urgent wishes or pull requests then please create an issue soon.

# Known issues
Tilda requires the window manager to enable workarounds you can do this by opening the `dconf-editor` and deactivating the `disable-workarounds` flag under `org.gnome.desktop.preferences`.

## Border Issues
Several users have reported issues with the border if there is more than one tab open. Other users have reported that they cannot distinguish the active tab from the other tabs. These issues are related to the theme that is used for GTK+ and the environment in which tilda is executed. For example if Gnome's Adwaita theme is used then these issues do not exist.

It is not possible to define a setting in tilda which overrides the notebook border or tab style, because it will have different effects depending on which theme is in use. To solve any theme related issues there are two options, either use the Gnome default theme, or place a `style.css` file in `~/.config/tilda/style.css` and overwrite any style you like.

Here are some examples:

To adjust the padding of the tabs (GtkNotebook) use this:

    .notebook {
        padding: 0px;
    }

A more thorough example is this one:

    GtkWindow#Main {
        #background-color: rgba(0, 0, 0, 0);
        background-color: #000000;
    }

    GtkWindow#Main .notebook {
        padding: 0px;
    }

    GtkWindow#Main .notebook tab GtkLabel {
        padding-left: 15px;
        padding-right: 15px;
        color: #505050;
    }
 
    GtkWindow#Main .notebook tab {
        background-color: #101010;
    }
 
    GtkWindow#Main .notebook tab:active {
        #background-color: rgba(0, 0, 0, 0.85);
        background-color: #181818;
    }

# Dynamically updated tab titles
Tilda can dynamically update the title of the current tab if this option is set in the `Dynamically-set title` option. This option relies on the shell (e.g. bash, zsh, etc.) sending the title to the terminal via special control sequences. So whether or not a tab title updates itself does not only depend on how Tilda is configured, but also on whether your shell is sending the correct update commands.

For example if you want your shell to update the title with the current directory whenever you change the current directory you must have this configured in your shell.

For bash you can put the following into your `.bashrc`:

    PROMPT_COMMAND='echo -ne "\033]2;${PWD/#${HOME}/\~}\007"'
