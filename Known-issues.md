The table below shows all the known issues and potential workarounds. If you encounter a bug not listed, look in the [issues](https://github.com/aleiepure/devtoolbox/issues) and open a new one if not already present.

Description | Workaround | Notes
------------|------------|-------
GZip compressor tool makes the app unstable when processing files larger than a few Mb. | - | -
Regex tester takes a while to show matches on large texts. | - | -
Certificate parser relies on `Gcr` with returns some strings in the user's locale. If the app is not translated into it, the layout will be unideal (long list instead of separated sections). | - | Please consider [adding a translation](https://hosted.weblate.org/engage/devtoolbox/) to your language.