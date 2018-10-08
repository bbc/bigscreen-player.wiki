As part of the configuraton of Bigscreen Player, a 'playback strategy' should be provided.

There are three options for this strategy:
* msestrategy
* talstrategy
* hybridstrategy

Your app should write this globally to the window before initialising Bigscreen Player. This enables only the required media player code to be loaded. For example, if MSE playback is not needed, the *dashjs* library does not have to be loaded.

```javascript
window.bigscreenPayer.playbackStrategy = 'msestrategy' // OR 'talstrategy' OR 'hybridstrategy')
```

The player will require in the correct strategy file at runtime.

## MSE Strategy

The MSE strategy utilises the open source [*dashjs*](https://github.com/Dash-Industry-Forum/dash.js/wiki) library. Dashjs handles much of the playback, and the strategy interacts with this to provide a consistent interface. No other dependencies are requried.

## TAL Strategy

The TAL strategy utilises the media player from the BBC's open source TV Application Layer ([TAL](http://bbc.github.io/tal/)). In order to use this strategy, you will need to add TAL as a dependency of your project.

## Hybrid Strategy

In some circumstances, you may wish to use both the MSE and TAL strategies. For example, using MSE for Video on Demand and TAL for Live Video. In our experience, we have found this helpful for targeting certain devices that are unable to play growing or static window type content using MSE.

When using hybrid, the strategy is chosen at the point of playback. It defaults to the *msestrategy* and will switch to *talstrategy* if an exception is configured.

### Configuring Exceptions

The TAL strategy can be reverted to on a hybrid device by adding exceptions based on the media's window type (STATIC, SLIDING, GROWING) and whether the content is UHD.

The following example would use MSE playback for STATIC and GROWING window types, and TAL playback for UHD and SLIDING window content.

```javascript
window.bigscreenPlayer.playbackStrategy = 'hybridstrategy';
window.bigscreenPlayer.mseExceptions = ['uhd', 'slidingWindow'];
```