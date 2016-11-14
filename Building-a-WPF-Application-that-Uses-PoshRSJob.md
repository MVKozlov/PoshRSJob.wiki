
1. Showing a WPF window either via `Show()` or `ShowDialog()` **MUST** be done from the WPF owner thread.
2. This means that you cannot create a window in one thread and open it from another, even with `dispatcher.invoke()`. This is due to the fact that if you create the window in one thread that thread will be closed once it has been created. This will cause `Enumeration Errors`. See #105
3. The correct way to accomplish this is either by generating all of the windows within the main thread and invoking them separately (which can be done from separate threads however will cause ui blocking), or by showing the window the first time from the thread which created it and then later hiding the window from another thread. This will force the thread which it was created on to remain open.
4. Using `dispatcher.begininvoke()` will not keep the thread open and is subject to the above issues.

For multi-window applications written in powershell (using PoshRSJob), I recommend the following:
First, creating a splash-screen in the main thread or a background thread and showing it.
Then, creating all subsequent windows (or initializing them) on the main thread. (Don't worry they have your pretty splash screen to look at while they wait.)
Third, closing the splash-screen from either the main thread or another background thread using dispatcher invoke. This gives you the option of either directly or indirectly invoking actions against the windows which you have initialized.
