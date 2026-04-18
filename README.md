# VR Solar System

A simple VR-ready Solar System scene built with A-Frame.

The scene includes the Sun and all 8 major planets, each rendered as textured spheres against a starry sky.

## Current Features

- A-Frame scene rendered in the browser
- Star sky background using [planet_textures/nightsky.jpg](planet_textures/nightsky.jpg)
- Textured Sun and planets:
	- Mercury
	- Venus
	- Earth
	- Mars
	- Jupiter
	- Saturn
	- Uranus
	- Neptune
- Planet self-rotation animation on all bodies

## Project Structure

- [index.html](index.html): Main A-Frame scene
- [planet_textures](planet_textures): Planet and sky textures

## Run Locally

1. Open the project folder in VS Code.
2. Start a local static server in the project folder.
3. Open the served URL in your browser.

Quick option:

1. Install the Live Server extension in VS Code.
2. Right-click [index.html](index.html).
3. Select Open with Live Server.

## Notes

- This scene currently places planets at fixed positions from the Sun.
- Animations currently rotate each planet around its own axis.
- Orbital revolution paths are not implemented yet.

## Tutorial Attribution

- This project follows the Codédex tutorial Create a VR Solar System with A-Frame.
- Tutorial author: Tara Tran.
- Tutorial publish date: January 19, 2024.
- This repository is a tutorial-based implementation.

## Push To GitHub

Run in the project folder:

git init
git add .
git commit -m "Add VR Solar System project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main

If Git is already initialized, skip git init.

## Credits

- Framework: A-Frame
- Planet textures: Files in [planet_textures](planet_textures)
- Tutorial source: Codédex project tutorial by Tara Tran
