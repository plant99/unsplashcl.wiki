# Welcome to the unsplashcl wiki!

UnsplashCL during development would be separated into three parts

## [unsplash-interactor](https://github.com/plant99/unsplashcl/wiki/unsplash-interactor)

This module would be used to interact with [https://unsplash.com](https://unsplash.com), manage local data(downloads, uploads, lists), manage online data on source website to manage account data, likes etc.

## [desktop-interactor](https://github.com/plant99/unsplashcl/wiki/desktop-interactor)

This module would be used to interact with desktop i.e different OSes like Linux, Windows, OSX, and desktop-managers like Gnome, KDE, Unity etc., to change wallpapers, and live-wallpapers when extended. This library can be separated later as a python-module.

## [unsplash-entry](https://github.com/plant99/unsplashcl/wiki/unsplash-entry)

This module would have the user-interface of `unsplashcl` app. The Argparse/Click command-line interface's code would interact with `unsplash-interactor` and `desktop-interactor` and only be used for I/O purposes.