# make-ubuntu-great-ultimately

## What is it for

Ubuntu is a great Linux distribution being used on servers and desktops. Unfortunately, there are are some flaws that make Ubuntu usage uncomfortable. I want to gather known issues and solutions here. Most of the flaws relate to desktop usage. Original goal is a tiny notebook for myself, but you are encouraged to send PRs with precious problems/solutions.

## Open Issues

### Middle mouse button

This is the key issue preventing Ubuntu from becoming best-desktop-os-in-the-world. For decades, middle button click closed a tab in GUI application or opened a link in web browser. But not in Ubuntu. Middle button works here, but the number of clicks required is random. There are tons of papers about "the nature of the phenomenon", but there is no fix for this ugly bug.

## Resolved Issues

#### Uncertain login screen keyboard layout

Every time you lock your Gnome session, you get to password prompt with keyboard layout being used before locking. This is annoying. Even Windows has an adjusting registry key since the beginning of the century.

**Solution**

[gnome-keyboard-reset](https://github.com/galets/gnome-keyboard-reset) is the only thing that helps.
