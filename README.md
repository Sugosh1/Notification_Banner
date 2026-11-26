# Notification Badge

A recreation of a phone chat notification (profile picture, sender, message preview, action buttons and timestamp), built with plain HTML and CSS as a beginner practice project.

![Screenshot](screenshot.png)

## Live Demo
[View the live site](PASTE-YOUR-PAGES-LINK-HERE)

## Features
- Rounded, semi-transparent dark banner
- Circular profile picture
- Bold sender name with message preview
- Action text: Reply, Mark as read, Mute
- Timestamp ("Now") on the right

## Tech Used
- HTML5
- CSS3 (absolute positioning, border-radius, rgba colours)

## How to Run
1. Clone the repo
   ```bash
   git clone https://github.com/Sugosh1/Notification_Banner.git
   ```
2. Open `index.html` in your browser.

## What I Learned
I recreated this from a notification I saw on my phone, using only what I knew at the time: absolute positioning and pixel margins. I hadn't learned Flexbox or media queries yet, so the layout is hardcoded with a lot of magic numbers. I plan to rebuild it properly once I do.

## Heads Up (Beginner Project)
This is a beginner HTML/CSS project, so there are probably mistakes in the code.

Known limitations:
- Not responsive. Positions are hardcoded in pixels, so it looks off on small screens and the timestamp can go off-screen on narrower windows
- Reply, Mark as read and Mute are just styled text with no functionality (no JavaScript)
- Sender, message and time are hardcoded
- Not an exact copy of the original notification


## Disclaimer
Made for learning only. Not affiliated with WhatsApp, Meta, or the creators of the show the image is from. All trademarks and media belong to their respective owners.