## UIApplicationBackgroundTask

A minimized project that demonstrates how use `UIApplicationBackgroundTask` and explores the time limits provided by iOS for this type of background task (appears to be 180 seconds).
- run the project from xcode on an iOS device
- you will see this screen:

<img src="http://www.stonehill.edu/compsci/bdugan/UIApplicationBackgroundTaskExample/screenshot.png" height=500/>

- put the application in the background (e.g. press the home button on the ios device)
- observe the xcode console output:

<pre>
2015-11-04 12:50:23.613 UIApplicationBackgroundTaskExample[1101:255316] -[AppDelegate application:didFinishLaunchingWithOptions:]
2015-11-04 12:50:23.641 UIApplicationBackgroundTaskExample[1101:255316] -[AppDelegate applicationDidBecomeActive:]
2015-11-04 12:50:28.695 UIApplicationBackgroundTaskExample[1101:255316] -[AppDelegate applicationWillResignActive:]
2015-11-04 12:50:29.317 UIApplicationBackgroundTaskExample[1101:255316] -[AppDelegate applicationDidEnterBackground:]
2015-11-04 12:50:29.338 UIApplicationBackgroundTaskExample[1101:255376] __45-[AppDelegate applicationDidEnterBackground:]_block_invoke14: background task is starting.
2015-11-04 12:50:29.347 UIApplicationBackgroundTaskExample[1101:255376] State: Background, BackgroundTimeRemaining: 179.991798
..........................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................................

... many dots later ...

......................................................................................................................2015-11-04 12:53:25.029 UIApplicationBackgroundTaskExample[1101:255316] __45-[AppDelegate applicationDidEnterBackground:]_block_invoke: background task is expiring.
</pre>
