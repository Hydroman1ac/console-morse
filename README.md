# Requirements

- Python 3.13 or newer
- Python AppData Scripts folder is in PATH
- For certain gamemodes, you must be connected to the internet

# Installation Guide

1. After downloading the `.whl` file, open command prompt, go to the directory in which you downloaded it with `cd C:\Users\...`
2. Run `pip install [file_name]`
3. Run the app by typing `nerdhub` anywhere in the command prompt
4. If for some reason you get a playwright error, just type `playwright install` in the command prompt, or `python -m playwright install`
5. If you get an error related to windows-curses library, it's probably because you have a Python version that is too new
