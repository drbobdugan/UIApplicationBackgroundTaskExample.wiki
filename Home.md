## UIApplicationBackgroundTaskExample

A minimized project that demonstrates how use `UIApplicationBackgroundTask` and explores the time limits provided by iOS for this type of background task (appears to be 180 seconds with the expiration handler called at ~4 seconds).
- run the project from xcode on an iOS device
- you will see this screen:

<img src="http://www.stonehill.edu/compsci/bdugan/UIApplicationBackgroundTaskExample/screenshot.png" height=500/>

- put the application in the background (e.g. press the home button on the iOS device)
- observe the xcode console output:

<pre>
    2015-11-04 13:04:11.435 UIApplicationBackgroundTaskExample[1146:257819] -[AppDelegate application:didFinishLaunchingWithOptions:]
    2015-11-04 13:04:11.469 UIApplicationBackgroundTaskExample[1146:257819] -[AppDelegate applicationDidBecomeActive:]
    2015-11-04 13:04:14.201 UIApplicationBackgroundTaskExample[1146:257819] -[AppDelegate applicationWillResignActive:]
    2015-11-04 13:04:14.815 UIApplicationBackgroundTaskExample[1146:257819] -[AppDelegate applicationDidEnterBackground:]
    2015-11-04 13:04:14.823 UIApplicationBackgroundTaskExample[1146:257880] __45-[AppDelegate applicationDidEnterBackground:]_block_invoke14: background task is starting.
    2015-11-04 13:04:14.841 UIApplicationBackgroundTaskExample[1146:257880] State: Background, BackgroundTimeRemaining: 179.988317
    ....................................................................................................................................................................................................................................

    ... many periods later ...

    ........................................................................................................................................................................................................................................
    2015-11-04 13:07:10.829 UIApplicationBackgroundTaskExample[1146:257819] State: Background, BackgroundTimeRemaining: 3.999403
    2015-11-04 13:07:10.831 UIApplicationBackgroundTaskExample[1146:257819] __45-[AppDelegate applicationDidEnterBackground:]_block_invoke: background task is expiring.
</pre>
