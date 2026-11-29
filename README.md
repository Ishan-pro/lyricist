# Dependencies

playerctl should be installed, it uses that to find out the metadata of currently playing songs.

# Demo

[![Demo Working](https://youtube.com)](https://www.youtube.com/watch?v=dHk0G_Au1f4)

# Working

Uses playerctl to check what songs are playing to capture the song name and artist name. 
It then searches through the lrclib.net public api for if timed lyrics are available for that song.
It then caches that .lrc file inside a localLyrics folder in case that song starts playing again, it doesn't have to make another request to lrclib.net. 

It parses the .lrc file to a Binary Tree Map and checks the first timestamp that the current playing duration (available through the "playerctl duration" command) is greater than.
After that it simply delays the main thread by the difference of the second and first line's time position ensuring that the upcoming lyrics land in sync with the song.

It doesn't use any tui library, it simply clears the screen each time a lyric lands through an escape code.

# Known Bugs to fix

1. Script can't recognize if the user has changed the song position manually during it is running
2. Apple Music and Spotify use different separators for featuring artists and in case multiple artists are on the same song. This leads to duplicate requests which can be avoided
3. User should be able to specify a different folder for saving Cached Lyrics, in case he manually wants to download .lrc files for songs he plays. 
