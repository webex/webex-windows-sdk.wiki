# What is multistreaming?
With multistreaming, you'll see the video of the most active participants in your meetings. You can subscribe a certain number of auxiliary videos to display active participants.
The most active speaker who is talking now will display on the main remote video view, and the other active speakers will display on the remote auxiliary video views.
![Multistreaming View Example](https://github.com/webex/webex-windows-sdk-example/blob/master/docs/multistream_snapshot.PNG)
# Typical Scenario
In a meeting with more than two participants, if you want to see more active participants, you can use multistreaming.

# Terms
* LocalVideo: The local self-video.
* RemoteVideo: The video of the most active speaker.
* RemoteAuxVideo: Videos of the other most active participants in the meeting.
* ActiveSpeaker: The most active speaker representing the remote video.

# Limitations
* You can only subscribe **4** auxiliary video streams.
* You cannot specify a video showing a participant, and which is only determined by the activity of participants.

# How to Use Multistreaming
## subscribe and unsubscribe remote auxiliary videos
First of all, you should subscribe auxiliary videos. If you subscribe a remote auxiliary video, the extra video stream will be delivered to you.
There are two ways to subscribe and unsubscribe:
* The first way(recommend):  
When received RemoteAuxVideosCountChangedEvent, subscribe or unsubscribe the remote auxiliary videos.
RemoteAuxVideosCountChangedEvent will tell you the count of the available remote auxiliary videos count now.
For example: when the third participant joins in the conversation, the count is 1; when one more participant joins in, the count changes to 2; and vice versa, if a participant left, the count will decrease and until to 0 when this meeting left only two participants. So, when count increase, subscribe auxiliary videos by increased number; when count decrease, unsubscribe auxiliary videos by decreased number.
```c#
if (mediaChgEvent is RemoteAuxVideosCountChangedEvent remoteVideosCountChanged)
{
    Output($"RemoteAuxVideosCountChangedEvent: remote videos count changes to: {remoteVideosCountChanged.Count}");
    int idx = 0;
    // RemoteAuxVideoViews is the list of views.
    // If the new count increase, subscribe an auxiliary video with a view handle and get the RemoteAuxVideoView object.
    // If the new count decrease, unsubscribe with the RemoteAuxVideoView object.
    foreach (var item in RemoteAuxVideoViews)
    {
        if (item.AuxVideo == null && idx < remoteVideosCountChanged.Count)
        {
            item.AuxVideo = currentCall.SubscribeRemoteAuxVideo(item.Handle);
            Output($"Subscribe Auxiliary Remote Video [{RemoteAuxVideoViews.IndexOf(item)}]");
        }
        else if (item.AuxVideo != null && idx >= remoteVideosCountChanged.Count)
        {
            currentCall.UnsubscribeRemoteAuxVideo(item.AuxVideo);
            item.AuxVideo = null;
            Output($"Unsubscribe Auxiliary Remote Video [{RemoteAuxVideoViews.IndexOf(item)}]");
        }
        idx++;
    }
}
```
* The second way:  
Subscribe all remote auxiliary videos when a call is connected and don't unsubscribe. SDK will help you to subscribe at the proper time and unsubscribe them when the call is disconnected.
In this way, when one participant left, because you didn't unsubscribe, the view will be black and you need to try to hide this view.
## properties for multistreaming
* public int RemoteAvailableAuxVideoCount { get }  
Gets the count of available remote auxiliary videos now.
* public List<RemoteAuxVideo> RemoteAuxVideos { get }  
Gets the list of RemoteAuxVideo which has been subscribed.
* public CallMembership ActiveSpeaker { get }  
Gets the active speaker in this call. It would be changed dynamically in the meeting.
## events for multistreaming
* RemoteAuxVideoSizeChangedEvent  
When a remote auxiliary video size changed, this event tells you to get the new video dimension size of this auxiliary video by the property "RemoteAuxVideoSize" of the RemoteAuxVideo object. You can resize the view to display. 
* RemoteAuxSendingVideoEvent  
When a remote auxiliary video sending state changed, this event is triggered. For example, when the participant mute self-video or the network is poor, the sending state will be false; when a participant joins in the meeting with video or the network is stable, the sending state will be true.
* RemoteAuxVideoPersonChangedEvent  
When the person showing by a remote auxiliary video is changed, this event tells you the person this video is showing now.
* ActiveSpeakerChangedEvent  
When the most active speaker changed, in other words, the talking people changed, this event tells you who is talking now.

# References
[API Reference](https://webex.github.io/webex-windows-sdk/)  
[SDK Source Code](https://github.com/webex/webex-windows-sdk)  
[SDK Example](https://github.com/webex/webex-windows-sdk-example)  