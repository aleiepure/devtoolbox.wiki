Devtoolbox is a Linux app built with Python using the GTK4 toolkit with libadwaita. The only officially supported packaging format is Flatpak.

# Install from source code
To install the latest snapshot make sure you have the following dependencies on your system:
 - `org.gnome.Platform 43` (flatpak)
 - `org.gnome.Sdk 43` (flatpak)
 - `flatpak-builder` (system package manager)

Then use the following commands to build and install after creating the `repo` and `build` directories (they can have any name):
```
git clone https://github.com/aleiepure/devtoolbox.git
cd devtoolbox
flatpak-builder --repo=</path/to/repo/dir/> --force-clean --user </path/to/build/dir/> me.iepure.devtoolbox.json
flatpak remote-add --user devtoolbox devtoolbox --no-gpg-verify
flatpak install --user devtoolbox me.iepure.devtoolbox
```
To run the app use
```
flatpak run me.iepure.devtoolbox
```
Remember to uninstall any source-build versions before downloading the latest stable one from Flathub.

# Translations
For the moment translations are handled manually with `.po` files.  
To translate to a new language you are going to first fork the repo. After that, you will be working in the `po/` directory. 
1. Add your language's two-letter code in the `LINGUAS` file (i.e `it.po`, country-specific variations are supported by specifying the country code like `en_us.po`). 
2. Next, copy the file `devtoolbox.pot` in the same folder and rename it to the same two-letter code used in the previous step.
3. Inside the new file, all the English strings used in the program have an empty translation to be filled in. I recommend a program like Poedit or similar to help with the translation work and to check if everything is valid.\
Make sure to look at comments and contexts to ensure a correct meaning (i.e. verb vs noun). Respect capitalizations, don't translate interpolated variable names (names inside `{}`) and stick to a convention (i.e. don't mix clicked and pressed referring to the action of interacting with a button). Don't forget to replace the `translator-credits` string with your name.
4. To see the translated version of the app you can install it locally using a [bundle](#bundle-creation) or, after opening a PR, you can install the build artifact, making sure the system language is set to the one you're translating in.

Once everything is done and working, feel free to open a PR. Remember that this project is [REUSE](https://reuse.software/) compliant and **must have your copyright information and an `SPDX-License-Identifier` clearly stated** in the top comments. See the [REUSE section](#reuse) below to learn more about syntax and how to use REUSE tools.

### Bundle creation and installation
Assuming an x86_64 architecture, run inside the working directory the following commands after creating the `repo` and `build` directories (they can have any name):
```
flatpak-builder --repo=</path/to/repo/dir/> --force-clean --user </path/to/build/dir/> me.iepure.devtoolbox.json
flatpak build-export --arch=x86_64 </path/to/repo/dir/> </path/to/build/dir/>
flatpak build-bundle --arch=x86_64 </path/to/repo/dir/> output.flatpak me.iepure.devtoolbox
flatpak install output.flatpak
```

# Code contributions
When contributing to the source code, use the same style and conventions present in the files already in the repo.
Along with GTK4, libadwaita and GtkSourceView widgets, several custom ones are also used. Refer to the corresponding documentation to learn how to use them:
 -  [GTK4](https://docs.gtk.org/gtk4/index.html)
 -  [libadwaita](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/)
 -  [GtkSourceView](https://gnome.pages.gitlab.gnome.org/gtksourceview/gtksourceview5/)
 -  [[Custom widgets]]

 # REUSE
 This project is [REUSE](https://reuse.software/) compliant and thus <u>**all**</u> files must have a license clearly stated at the beginning using this format:
```python
# Copyright (C) <year> <author name>
# SPDX-Licence-Identifier: <SPDX licence (i.e. GPL-3.0-or-later)>
```
using the appropriate comment syntax. If the file is in binary form or doesn't accept comments (i.e. JSON files) use the file `.reuse/dep5` to list files and/or folders with the same information as above using the following syntax
```
Files: <relative path to file>, <relative path to file>, ...
Copyright: <year> <author name>
License: <SPDX licence (i.e. GPL-3.0-or-later)>
```
Files without extensions must be separated into their own section.

Please refer to the [REUSE documentation](https://reuse.readthedocs.io/en/latest/readme.html) to learn how to download and use their tools for compliance checks before opening a PR.