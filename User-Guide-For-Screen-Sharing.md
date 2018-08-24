# What is Screen Sharing
When in a one-on-one call or a space call, SDK provides APIs for sharing function:  
* share entire desktop
* share an individual window
# How To Use Sharing APIs:
* Fetch sharing sources
* Select one of the sources to start share
* Change another source to share
* Stop share  
## 1. Fetch sharing sources  
You need fetch share sources by a kind of type which includes desktop and application. And then you will get a list of share sources. Every item includes source ID and source name. The source ID actually is the process ID of the application, so you can get details of the application by PID in your own application, such as the icon of the process, the snapshot of applications and so on. And the source name shows the title of the application window.
> desktop means entire desktop screen.  
> application means an individual application window only.  
```c#
public void FetchShareSources(ShareSourceType sourceType, Action<SparkApiEventArgs<List<ShareSource>>> completedHandler)
```
## 2. Select one of the sources to start share    
You need to select one of the sources to start to share with a specific source ID. If the selected is an application, it will display in the foreground. 
```c#
public void StartShare(string sourceId, Action<SparkApiEventArgs> completedHandler)
```
> NOTE:
> Start share can only be invoked when the call status is already connected, otherwise, API will return error callback.

## 3. Change another source to share    
During the period of sharing, you can change another source to share by invoking start share API again.
## 4. Stop share  
In terms of stop share, you can stop share at any time of sharing by invoking stop share API.
```c#
public void StopShare(Action<SparkApiEventArgs> completedHandler)
```

Whether Is Sharing
```c#
public bool IsSendingShare{ get }
```
