# What is Screen Sharing
When in a one-on-one call or a space call, SDK provides APIs for sharing function:  
* share entire desktop
* share an individual window
# How To Use Sharing APIs:
* Dial or answer a call which support sharing
* Fetch sharing sources
* Select one of the sources to start share
* Change another source to share
* Stop share 
### Dial or answer a call which supports sharing
Dial or Answer the call with AudioVideoShare MediaOption.
```c#
webex.Phone.Dial(calleeAddress, MediaOption.AudioVideoShare(curCallView.LocalViewHandle, curCallView.RemoteViewHandle, curCallView.RemoteShareViewHandle), result =>{});
currentCall.Answer(MediaOption.AudioVideoShare(curCallView.LocalViewHandle, curCallView.RemoteViewHandle, curCallView.RemoteShareViewHandle), result =>{});
```
### Fetch sharing sources  
You need fetch share sources by a kind of type which includes desktop and application. And then you will get a list of share sources. Every item includes source ID and source name. The source ID actually is the process ID of the application, so you can get details of the application by PID in your own application, such as the icon of the process, the snapshot of applications and so on. And the source name shows the title of the application window.
> desktop means entire desktop screen.  
> application means an individual application window only.  
```c#
public void FetchShareSources(ShareSourceType sourceType, Action<SparkApiEventArgs<List<ShareSource>>> completedHandler)
```
### Select one of the sources to start share    
You need to select one of the sources to start to share with a specific source ID. If the selected is an application, it will display in the foreground. 
```c#
public void StartShare(string sourceId, Action<SparkApiEventArgs> completedHandler)
```
> NOTE:
> Start share can only be invoked when the call status is already connected, otherwise, API will return error callback.

### Change another source to share    
During the period of sharing, you can change another source to share by invoking start share API again.
### Stop share  
In terms of stop share, you can stop share at any time of sharing by invoking stop share API.
```c#
public void StopShare(Action<SparkApiEventArgs> completedHandler)
```
### Properties For Screen Sharing
```c#
/// True if the remote party of this call is sending share. Otherwise, false.
public bool Call.IsRemoteSendingShare { get }
/// True if the local party of this call is sending share. Otherwise, false.
public bool Call.IsSendingShare { get }
/// Gets or sets a value indicating whether [the local party of this call is receiving share].
public bool Call.IsReceivingShare { get; set; }
/// The remote share render view dimensions (points) of this call.
public VideoDimensions Call.RemoteShareViewSize { get }
/// True if the CallMembership is sending share. Otherwise, false.
CallMembership.IsSendingShare
```
### Events For Screen Sharing
```c#
/// Remote share rendering view size has changed.
MediaChangedEvent.RemoteShareViewSizeChangedEvent
/// This might be triggered when the remote party started or stopped share stream.
MediaChangedEvent.RemoteSendingShareEvent
/// This might be triggered when the local party muted or unmuted the video
MediaChangedEvent.ReceivingShareEvent
/// This might be triggered when the local party started or stopped share stream.
MediaChangedEvent.SendingShareEvent
```

# References
[API Reference](https://webex.github.io/webex-windows-sdk/)  
[SDK Source Code](https://github.com/webex/webex-windows-sdk)  
[SDK Example](https://github.com/webex/webex-windows-sdk-example)  