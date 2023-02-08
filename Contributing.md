Devtoolbox is a linux app build with Python using the GTK4 toolkit with libadwaita. The only official supported packaging format is Flathub.

# Install from source code
To install the latest snapshot make sure you have the following dependencies on your system:
 - `org.gnome.Platform 43` (flatpak)
 - `org.gnome.Sdk 43` (flatpak)
 - `flatpak-builder` (system package manager)

Then use the following commands to build and install:
```
git clone https://github.com/aleiepure/devtoolbox.git
cd devtoolbox
flatpak-builder --repo=devtoolbox --force-clean --user build-dir me.iepure.devtoolbox.json
flatpak remote-add --user devtoolbox devtoolbox --no-gpg-verify
flatpak install --user devtoolbox me.iepure.devtoolbox
```
To run the app use
```
flatpak run me.iepure.devtoolbox
```

# Translations
To translate first fork the repo then copy and rename the `.po` template file found inside the `po/` folder in the root of the repository to the country code of the language you will be translating in (i.e `en_gb.po` or `sv.po`).\
Inside the file all the english strings used in the program have an empty translation to be filled in.\
Once done, commit and open a PR.\
Please respect the comments to ensure a correct meaning (i.e. verb vs noun) and stick to a grammatical convention.
You can test the translations in context by running the program as described [here](#install-from-source-code), making sure the system language is set to the one your translating in.

# Code contributions
When contributing to the source code use the same style and conventions used in the files already present in the repo. This project is [REUSE](https://reuse.software/) compliant and thus all the files must have a licese clearly stated at the beginning. Please refere to the [REUSE documentation](https://reuse.readthedocs.io/en/latest/readme.html) to learn how to download and use their tools.\
Along of the GTK4, libadwaita and GtkSourceView widgets, a number of custom ones are also used. Refer to the corresponding documentation to learn how to use them:
 -  [GTK4](https://docs.gtk.org/gtk4/index.html)
 -  [libadwaita](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/1.2/)
 -  [GtkSourceView](https://gnome.pages.gitlab.gnome.org/gtksourceview/gtksourceview5/)
 -  [[Custom widgets]]