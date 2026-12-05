# WinterSnow for macOS

WinterSnow is a customizable falling snow screen saver for macOS, featuring 24 procedurally generated snowflake designs, realistic layered snowfall, subtle drifting motion, and sparkling ice-crystal effects, drawn over a customizable gradient color background. Snowflakes vary in size, depth, speed, rotation, and movement, producing a natural sense of depth as they fall across the screen.

## Installation

Download WinterSnow.zip, unzip, double-click on WinterSnow.screensaver and choose to install.

## Features

* 24 Snowflake Designs: A varied collection of procedurally generated crystal patterns, including classic dendrites, stellar plates, feathered plumes, lace starbursts, geometric crystals, broad-sector plates, filigree rosettes, and more.
* Adjustable Snowflake Size: Customize crystal sizes from 16 to 84 points.
* Adjustable Fall Speed: Control snowfall speed from 0.25× to 2.5×.
* Adjustable Snowflake Count: Display between 30 and 400 snowflakes simultaneously.
* Sparkle & Glint Effects: Animated specular highlights create occasional flashes of light across foreground snowflakes. Adjust sparkle intensity or turn it off entirely.
* Five Background Presets: Midnight Obsidian, Deep Arctic Navy, Winter Pine Slate, Twilight Plum, and Charcoal Hearth.
* Custom Background Color: Choose your own background color with the built-in macOS color picker.
* Layered Snowfall: Snowflakes use varying sizes, opacity, depth, and falling speeds to create a dimensional effect.
* Natural Movement: Individual flakes have randomized drifting, rotation, and subtle horizontal movement.
* Soft Bokeh Effects: Smaller, softly illuminated particles add depth to the snowfall.
* Live Customization: Changes to settings are applied immediately.
* Persistent Preferences: Your customization settings are retained between sessions.
* Reset Defaults: Easily restore the original settings.

## Graphics & Animation

WinterSnow generates its snowflake artwork programmatically using Core Graphics and renders the animated snowfall with Core Animation layers. Snowflake textures and sparkle effects are generated at high resolution, eliminating the need for external image assets.

The screen saver uses a 60 FPS animation target and adjusts movement using elapsed frame time for smooth animation.

## Technology

* Swift
* macOS ScreenSaver framework
* Cocoa / AppKit
* Core Graphics
* Core Animation / QuartzCore
* Procedural graphics generation
* No external dependencies or network access required

## Customization

Open the screen saver settings to adjust snowflake size, fall speed, snowflake count, and sparkle intensity. Choose from five winter-themed background palettes or select a custom color.

WinterSnow is designed for macOS and uses native Apple frameworks throughout.
