### 2024-06-25
Included two fixes, one by Piru to the file requester, and I spliced 8bitbubsy's fix for the 9xx command on samples larger than 64KB. 9XX will now work but it will still only let you go through the first 64KB of the sample. At least the samples will not be muted now and this should assure compatibility with tracks made on pt2clone.
  
  
  
  
  
**Legacy changelog**

_2014-05-06_ Fixed bug where scopes would crash if they hit a sample 0. Added folder re-scan function but crashes if you switch floppy disk! (no good!)

_2014-04-14_ Final build before Revision, which means we are now V1.0. Program now quits if no modules are found in the folder (used to crash)

STATIC SCROLLER ALERT!!!

Firstly massive thanks to Akira for all his hard work with ideas, testing, graphics, PR and generally everything else. It's been enough work getting the code done let alone managing everything else surrounding the release of this program.

Next up massive props to Tecon, the only man I know to exploit more bugs in the PT replay source than me! Your the reason it's so dam solid now, great bug hunting.

Lastly a big thank you to all the people who have shown an interest in this little program. When we started this project I never knew so many people wanted to dust off their Amiga's and hook them up to their mixers. I hope you all enjoy playing ProTracker mods in the mix with this tool. Now you can all stop harassing Akira for a release!!

_2013-03-21_ BPM re-arranged, now shows fine as larger digits and percentage diff Slip mode light changed Removed one line for file selecta Copper bug fixed in file selecta Added Chip Ram notification on startup Added F8 Kb file size in file selecta Added lovely splash screen Added some easter fun! Added A-Z 0-9 keys for finding file

_2013-03-05_ Added fine tune BPM, working well but needs UI changes Added Cue Point mover (CTRL + -)

_2013-02-28_ - Tecons test run! Added blank sample so empty samples play this instead otherwise junk gets played. Reset some variables in PT Replay on load so E6 command doesnt freak Fonts now supports Underscore char Implemented n_altperiod so ARPS and Vibrato now work with Re-Pitch Bug where ED command caused pitch change too early now fixed

_2014-02-26_ Implemented new pattern loop sprites Grid now above and below the track display Pattern cue slip now flashes when engaged Near end of track warning now flashes track bar Increased BPM range again with saftey Diabled VB Interrupt during loading as it could cause screen corruption Fixed bug where if number of tunes is less the screen, you could scroll past and fuck everything up! Implemented Shift + / - which moves the size of the loop

_2014-02-24_ Track bar now replaced with overall track display with pattern splits

_2014-02-14_ - Datastorm! Scopes now switch off when track is paused and when new track is loaded Fixed bug where loading new tune would show the pattern from the last tune Code split for fast mem not working, need to speak to someone about that

_2013-12-17_ - Code name UI! Added graphics from Akira and complete UI re-work Shaved loads of memory usage Ditched all old UI code Split code into fast mem if available

_2013-09-23_ Added fix for what looks like lame FT2 modules where the REPLEN isn't set BPM detection will now default to 125 if not found on first line of the mod Max tunes raised to 200 Fixed bug when max number of tunes is reached it wont load anything File selector over scroll fixed (when less than a screens worth of tunes) Added key repeat function on tempo and file selection Quit is now done by holding ESCAPE key in file selector only Added file sorting by name and BPM

_2013-09-04_ Added channel toggles on screen! Fixed $F00 bug (god was dividing by zero!) stopped tune from restarting after ending Temporary fix on loading error but still buggy Fix for VBR CIA (Again?)

_2013-09-02_ Fixed bug where ARP's and Vibrato wouldn't work however don't re-pitch chip tunes, they sound shit Added pattern move forward and back Counter remove from display, pointless Pattern Loop now shows start and end only when activated Pattern Lock removed from display Now resets all values when loading a tune TO DO - Song cue point store

_2013-05-17_ Pattern display added File selector supports more files File selector now shows BPM! (BPM Detection on based on first line of mod) Files no longer need to be called mod., file is now checked for M.K.

_2012-09-09_ Inital beater