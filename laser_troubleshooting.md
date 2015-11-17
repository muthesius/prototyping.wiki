#Laser Cutting: Troubleshooting

####I try to import my Illustrator file into the LaserCut software, but nothing happens.
* Save your file as Illustrator 8.0 and come back.

####I try to import my Illustrator file into the LaserCut software, but get 'invalid file' error.
* You are using a mac and when you look closely, yourLaserData.ai looks like **._**yourLaserData.ai? This is not your file. Like many others before you, **you copied useless crap** to your usb stick. Read about [._Files]

(http://apple.stackexchange.com/questions/14980/why-are-dot-underscore-files-created-and-how-can-i-avoid-them)


####I try to import my _Illustrator 8.0_ file into the LaserCut software, but get "wrong version" error.
* This is a strange behavior in the standard procedure. You may continue.

####I want to download my geometry to the laser, but it will send an "Soft-Dog" error and fail.
* Try again. Just try again until it works. We don't know the reason for this behavior.

####I uploaded my file to the laser, but when i hit "Test", the machine returns a "soft-dog" and will not move.
* Before a move is made, the machine checks if the new position is inside the workspace limits. If any of the targets is outside, the machine will send an error istead of trying and stupidly crashing into it's frame. Clever, huh? Please check your file for geometry that is not inside the laser's boundaries.

####I put a piece of unknown plastic under the laser and now it starts to discolour and smell horribly!!!
* Hit the "Stop" button (not "Emergency Stop"), open all windows, leave cover shut and fume extraction running for at least 5 min. Then, open cover (try no to breathe in) and remove material, mark it as "NOT FOR LASER" and take it out of our lab. Ask the responsibles whether or not you may use the laser again.

####The laser moves, but it doesn't burn anything.
* Turn on the Watercooling.

####The laser moves and burns, but the cutting result seems blurred and it won't cut through the material
* You _did set the laser focus_ according to your material thickness, didn't you?

***
[back to lasers](laser)