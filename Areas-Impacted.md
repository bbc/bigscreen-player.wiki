This page lists the areas that are to be considered for testing bigscreen player changes on TAP and CATAL 
# On Demand 
* Subtitles
* CDN Failover
* Autoplay
* Continuous play
* End of playback 
* Seeking 
* Playback Overlay - Spinner , dimmer
* Thumbnails seeking
* Audio On demand
* ABR

# Live Playback 
Different types of live playback capability should be considered - **Playable , Restartable , Seekable**

### Sliding Windows - Video Simulcast , Audio Simulcast , Audio Webcast
1. Live Restart Curtain 
2. Manifest Parsing 
* Watch form Live
* Live restart
* Watch from the starting of the window
* Auto resume at the start of the window (only for TAL)
* Seeking 



### Growing Windows - Video Webcast
1. Live Restart Curtain 
2. Manifest Parsing 
* Watch form Live
* Live restart
* Seeking 
3. End of stream (Ended Event)

## Stats
1. Playback quality stats 
2. AV Stats
3. Rdot Stats
4. Youview Stats
5. BARB Stats