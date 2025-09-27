# Version 2.0
 
 * Renamed the player to "Super Video Player" cause it's not really "Simple" anymore
 * UI rework
	 * Switched Icons to [Font Awesome](https://fontawesome.com/)
	 * Made it more streamlined
	 * Replaced checkboxes with toggle buttons
 * Added user loading list
	 * Click on the loading indicator at the bottom
 * Added Playback Engine setting
	 * Shows current engine
	 * Can force engine
		 * May not work depending on video
 * Added small video spawning
	 * Spawns a small video
	 * No 3D support
	 * Has dynamic variables so it works in receivers (Like Audio linking stuff)
	 * Get deleted once the player gets deleted
 * Added Audio Boost (local)
   * Creates new audio sources to further boost volume

# Version 1.0

* Added User override for the stream toggle on the VideoTexture
* Start and end time can be clicked to skip 10 seconds back and forth
* Added some more Addon support
	* Overlay for the scrobbler (for SponsorBlock as an example)
* Added resync flux (pauses and upauses video for everyone to trigger resync)
	* Can be triggered via Dynamic Impulse `Resync`
# Version 0.9

* Now using platform colors for UI (except the custom color)
* Added asset loading indicator
* Added video title
* Added local audio channel selection
* Added support for multiple local subtitles
* Added support for my subtitle importer mod
* Added loop video toggle by user request
* Removed auto play on URL change (was triggered accidentally too often)
# Version 0.8

* fixed times not displaying correctly
* added video player interface, now you can favourite the player