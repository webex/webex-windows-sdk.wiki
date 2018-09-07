# What is multistreaming?
With multistreaming, you'll see the video of the most active participants in your meetings. You can open a certain number of auxiliary videos to display active participants.
The most active speaker who is talking now will display on the main remote video view, and the other active speakers will display on the auxiliary video views.  

![Multistreaming View Example](https://github.com/webex/webex-windows-sdk-example/blob/master/docs/multistream_snapshot.PNG)
# Typical Scenario
In a meeting with more than two participants, if you want to see more active participants, you can use multistreaming.

# Limitations
* You can only open **4** auxiliary video streams at most.
* You cannot specify a stream showing a participant, and which is only determined by the activity of the participants.

# How to Use Multistreaming
In order to implement multistreaming, the client should inherit from the multistreaming interface and implement it. The following is the main steps you should follow.

```c#
public interface IMultiStreamObserver
{
    IntPtr OnAuxStreamAvailable();
    IntPtr OnAuxStreamUnAvailable();
    void OnAuxStreamEvent(AuxStreamEvent auxStreamEvent);
}
```
### 1. provide a view to open an auxiliary stream on it
when there is a new available auxiliary stream, such as the third participant join in the meeting, SDK will callback OnAuxStreamAvailable and the client should give SDK a view handle for rendering, and the AuxStreamOpenedEvent would be triggered indicating whether the stream is successfully opened.
```c#
public IntPtr OnAuxStreamAvailable()
{
    // find an idle view to return
    var idleView = AuxStreamViews.FirstOrDefault(x => !x.IsInUse);
    if (idleView == null)
    {
        return IntPtr.Zero;
    }
    idleView.IsInUse = true;
    // SDK will open this auxiliary stream with this view and the result will be notified by AuxStreamOpenedEvent.
    return idleView.Handle;
}
```
### 2. provide a view to close the auxiliary stream on it
when there is an auxiliary stream unavailable, such as a participant left the meeting and the number of joined participants is smaller than the number of opened streams, SDK will callback OnAuxStreamUnAvailable and the client should give SDK a view handle which will be closed or if the given view handle is IntPtr.Zero, SDK will automatically close the last opened stream.
```c#
public IntPtr OnAuxStreamUnAvailable()
{
    // You can indicate to close which view or let SDK automatically close the last opened view.
    // The result will be notified by AuxStreamClosedEvent.
    return IntPtr.Zero;
}
```
### 3. display the view of the auxiliary stream
When an auxiliary stream is opened successfully or unsuccessfully, AuxStreamOpenedEvent will be triggered. On this event, the client can display the view of the auxiliary stream if the result is successful.
### 4. hide the view of the auxiliary stream
When an auxiliary stream is closed successfully or unsuccessfully, AuxStreamClosedEvent will be triggered. On this event, the client can hide the view of the auxiliary stream if the result is successful.
```c#
public void OnAuxStreamEvent(AuxStreamEvent auxStreamEvent)
{
    if (auxStreamEvent is AuxStreamOpenedEvent auxStreamOpenedEvent)
    {
        if (auxStreamOpenedEvent.Result.IsSuccess)
        {
            // Get the view handle of the opened auxiliary stream
            var handle = auxStreamOpenedEvent.Result.Data
            // Display this view.
            Show(handle);
        }
        else
        {
            // Error Info.
            Output($"{auxStreamOpenedEvent.Result.Error.ErrorCode}, Reason:{auxStreamOpenedEvent.Result.Error.Reason}");
        }
    }
    else if (auxStreamEvent is AuxStreamClosedEvent auxStreamClosedEvent)
    {
        if (auxStreamClosedEvent.Result.IsSuccess)
        {
            // Get the view handle of the closed auxiliary stream
            var handle = auxStreamClosedEvent.Result.Data
            // Hide this view.
            Hide(handle);
        }
        else
        {
            // Error Info.
            Output($"{auxStreamClosedEvent.Result.Error.ErrorCode}, Reason:{auxStreamClosedEvent.Result.Error.Reason}");
        }
    }
}
```

## properties and APIs for multistreaming in class Call
* public int AvailableAuxStreamCount { get }  
Gets the count of available auxiliary streams now.
* public List<AuxStream> AuxStreams { get }  
Gets the list of AuxStream which has been opened.
* public CallMembership ActiveSpeaker { get }  
Gets the active speaker in this call. It would be changed dynamically in the meeting.

* public AuxStream GetAuxStream(IntPtr handle)  
Gets the instance of the AuxStream by a view handle.
* public void OpenAuxStream(IntPtr handle)  
When the client manually closed an auxiliary stream, the client can call this API to reopen the auxiliary stream again.
* public void CloseAuxStream(IntPtr handle)  
Close the indicated auxiliary stream.

## events for multistreaming
* AuxStreamOpenedEvent  
This might be triggered when an auxiliary stream is opened successfully or unsuccessfully. In this event, you can display the view.    
* AuxStreamClosedEvent  
This might be triggered when an auxiliary stream is closed successfully or unsuccessfully. In this event, you can hide the view.  
* AuxStreamSizeChangedEvent  
When an auxiliary video stream size changed, this event tells you to get the new video dimension size of this auxiliary stream by the property "AuxStreamSize" of the AuxStream instance. You can resize the view to display.  
* AuxStreamSendingVideoEvent  
When an auxiliary stream video sending state changed, this event is triggered. For example, when the participant mute self-video or the network is poor, the sending state will be false; when a participant joins in the meeting with video or the network is stable, the sending state will be true.  
* AuxStreamPersonChangedEvent  
When the person showing by an auxiliary stream is changed, this event tells you the person this stream is showing now.  
* ActiveSpeakerChangedEvent  
When the most active speaker changed, in other words, the talking people changed, this event tells you who is talking now.

# References
[API Reference](https://webex.github.io/webex-windows-sdk/)  
[SDK Source Code](https://github.com/webex/webex-windows-sdk)  
[SDK Example](https://github.com/webex/webex-windows-sdk-example)  