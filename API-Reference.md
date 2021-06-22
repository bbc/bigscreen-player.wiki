### init(playbackElement, bigscreenPlayerData, newWindowType, enableSubtitles, callbacks)

Initialises Bigscreen Player - required to be called at the start of every playback session. 

`playbackElement: HTMLElement`

`bigscreenPlayerData: Object` 

```javascript

// minimal required data
{
  media: {
    mimeType: 'video/mp4',
    urls: [
      {
        url: 'https://www.cdn1url.com/reallygoodvideo',
        cdn: 'cdn1'
      }
    ]
  }
}

// full data model
{
  initialPlaybackTime: Number // Time (in seconds) to begin playback from
  media: {
    mimeType: String // Used by TAL Media Player
    bitrate: String, // Displayed by Debug Tool
    captionsUrl: String, // URL to captions file
    kind: MediaKind.VIDEO || MediaKind.AUDIO,
    urls: [ // Multiple urls offer the ability to fail-over to another CDN if required
      {
        url: String, // URL to the media file itself
        cdn: String // Displayed by Debug Tool
      }
    ],
    captions: {
      captionsUrl: String, // New API for subtitles (VOD & Live URL)
      // Live Urls need to contain $segment$ so they can be fetched similar to segmented media.
      segmentLength: Number // Required to calculate live subtitle segment to fetch & live subtitle URL.
    },
    subtitleCustomisation: {
      size: Number,
      lineHeight: Number,
      fontFamily: String,
      backgroundColour: String // (css colour, hex)
    },
    playerSettings: { // Pass through for dash.js player settings for our MSE strategy.
      debug: {...},
      streaming: {...}
    }
  }
}
```

`newWindowType: WindowType.STATIC || WindowType.GROWING || WindowType.SLIDING`

`enableSubtiles: Boolean`

`callbacks: Object` (optional)

```javascript
{
  onSuccess: Function, // called when bigscreen-player is initialised and playback begun.
  onError: Function    // called only if the manifest loading/parsing has been attempted by bigscreen-player and fails.
}
```


___

### tearDown()

Should be called at the end of all playback sessions. Resets state and clears any UI.

___

### registerForStateChanges(callback) : Function

Pass a function to call whenever the player transitions state (STOPPED, PAUSED, PLAYING, WAITING, ENDED, FATAL_ERROR).

`callback: Function`

___

### unRegisterForStateChanges(callback)

Unregisters a previously registered callback.

`callback: Function`

___

### registerForTimeUpdates(callback) : Function

Pass a function to call whenever the player issues a time update.

`callback: Function`

___

### unRegisterForTimeUpdates(callback)

Unregisters a previously registered callback.

`callback: Function`

___

### setCurrentTime(time)

Sets the current time of the media asset (in seconds).

`time: Number`

___

### getCurrentTime() : Number

Returns the media asset's current time (in seconds).

___

### setPlaybackRate(rate)

Sets the playback rate of the media asset (multiplier).

`time: Number`

___

### getCurrentTime() : Number

Returns the media asset's playback rate.

___

### getMediaKind() : MediaKinds (VIDEO || AUDIO)

Returns the current media kind.

___

### getWindowType() : WindowTypes (STATIC || GROWING || SLIDING)

Returns the current window type.

___

### getSeekableRange() : Object {start: Number, end: Number}

Returns an object including the current start and end times.

___

### isPlayingAtLiveEdge() : Boolean

Returns true if media is initialised and playing a live stream within a tolerance of the end of the seekable range (10 seconds).

___


### getDuration() : Number

Returns the duration (in seconds) of the curernt media asset.

___

### isPaused() : Boolean

Returns whether or not the current media asset is paused.

___

### isEnded() : Boolean

Returns whether or not the current media asset is ended.
___

### play()

Play the media assest from the current point in time.

___

### pause(opts)

Pause the media asset. Options

- userPause: whether the user or the device has triggered the pause.
- disableAutoResume: for live sliding windows, (complete this sentence!)

`opts : Object`

```javascript
{
  userPause: Boolean,
  disableAutoResume: Boolean
}
```

___

### setSubtitlesEnabled(enabled)

Set whether or not subtiles should be enabled.

`enabled: Boolean`

___

### isSubtitlesEnabled() : Boolean

Returns whether or no subtiles are currently enabled.

___

### isSubtitlesAvailable() : Boolean

Returns whether subtitles are available for this media asset.

___

### areSubtitlesCustomisable()

Returns !window.bigscreenPlayer.overrides.legacySubtitles. Customisation is only available for IMSC which is the default.

___

### customiseSubtitles(styleOpts)

Change subtitles styling. styleOpts

- size: Scale the current font size. 1 is the current size
- lineHeight: Scale the current line height. 1 is the current lineHeight
- fontFamily: font override. Multiple can be provided in the same string using commas to seperate.
- backgroundColour: (css color or hex)

`styleOpts : Object`

```javascript
{
  size: Number,
  lineHeight: Number,
  fontFamily: String,
  backgroundColour: String
}
```
___

### renderSubtitleExample(xmlString, styleOpts, safePosition)

Render an example of subtitle styling.

`xmlString : String`

`styleOpts : Object`

See customiseSubtitles function for options.

`safePosition : Object`

- top: How far from the top in %
- right: How far from the right in %
- bottom: How far from the bottom in %
- left: How far from the left in %

```javascript
{
  top: Number
  right: Number
  bottom: Number
  left: Number
}
```

___

### clearSubtitleExample()

Removes subtitle example

___

### setTransportControlsPosition(position)

An enum may be used to set the on-screen position of any transport controls (work in progress to remove this - UI concern).

`position : TransportControlsPosition` 

___

### canSeek() : Boolean

Returns whether the current media asset is seekable.

___

### canPause() : Boolean

Returns whether the current media asset is pausable.

___

### mock(), unmock(), mockJasmine()

These three functions provide a way to create a mock video for testing purposes. See [mocking docs file](path to be determined) for details.

___

### registerPlugin(plugin)

The Bigscreen Player has a plugin interface which can be used to respond to playback events.

`plugin : Function`

A plugin may implement one or more of the follow functions:

- onError
- onFatalError
- onErrorCleared
- onErrorHandled
- onBuffering
- onBufferingCleared
- onScreenCapabilityDetermined

See 'Example Usage' in the main README for further details.

___

### unregisterPlugin(plugin)

Unregister a previously registered plugin.

`plugin : Function`

___

### transitions() : Object

Returns an object with a number of functions related to the ability to transition state given the current state and the playback strategy in use.

- canBePaused
- canBeginSeek
- canBeStopped *(TAL strategy only)*
- canResume *(TAL strategy only)*

*Note: Future work hopes to remove this function from the API and keep these transitions internal*

___

### getPlayerElement() : HTMLElement

Returns the HTML div element being used to render the media

___

### convertVideoTimeSecondsToEpochMs() : Number

Returns an Number in milliseconds representing the current time of the video compared to the start of the UNIX epoch.