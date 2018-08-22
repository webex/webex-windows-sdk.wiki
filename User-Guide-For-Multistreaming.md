# What is multistreaming?
With multistreaming, you'll see the video of the most active participants in your meetings. You can subscribe to how many auxiliary videos to display active participants.

The most active speaker who is talking now will display on the main remote video view, and the other active speakers will display on the remote auxiliary video views.

# Typical Scenario
In a meeting with more than two participants, if you want to see more active participants, you can use multistreaming.

# Terms
LocalVideo: The local self-video.

RemoteVideo: The video of the most active speaker.

RemoteAuxVideo: Videos of the other most active participants in the meeting.

ActiveSpeaker: The most active speaker representing the remote video.

# Limitations
You can only subscribe 4 auxiliary video streams for now.

You cannot specify a video showing a participant, and which is only determined by the activity of participants.

# Steps To Use Multistreaming
## subscribe remote auxiliary videos
First of all, you should subscribe to auxiliary videos. If you subscribe a remote auxiliary video, the extra video stream will be delivered to you.

There are two ways to subscribe and unsubscribe:

* The first way(recommend):
When received RemoteAuxVideosCountChangedEvent, subscribe or unsubscribe the remote auxiliary videos.
RemoteAuxVideosCountChangedEvent will tell you the count of the available remote auxiliary videos count now.
For example: when the third participant joins in the conversation, the count is 1; when one more participant joins in, the count changes to 2; and vice versa, if a participant left, the count will decrease and until to 0 when this meeting left only two participants. So, when count increase, subscribe auxiliary videos by increased number; when count decrease, unsubscribe auxiliary videos by decreased number.
```c#
if (mediaChgEvent is RemoteAuxSendingVideoEvent)
{
    var remoteAuxSendingVideo = mediaChgEvent as RemoteAuxSendingVideoEvent;
    var index = currentCall.RemoteAuxVideos.IndexOf(remoteAuxSendingVideo.RemoteAuxVideo);
    Output($"RemoteAuxSendingVideoEvent: remote aux[{index}] IsSendingVideo[{remoteAuxSendingVideo.RemoteAuxVideo.IsSendingVideo}]");
    var remoteAuxVideo = remoteAuxSendingVideo.RemoteAuxVideo;

    Application.Current.Dispatcher.Invoke(() =>
    {
        foreach (var handle in remoteAuxVideo.HandleList)
        {
            var find = RemoteAuxVideoViews.First(x => x.Handle == handle);
            find.IsSendingVideo = remoteAuxVideo.IsSendingVideo;
        }
    });

    if (remoteAuxVideo.IsSendingVideo)
    {
        UpdateRemoteAuxVideoView(remoteAuxVideo);
    }
    else
    {
        //show avatar or spinning circle
        foreach (var handle in remoteAuxVideo.HandleList)
        {
            ShowAvartar(handle, remoteAuxVideo.Person?.PersonId);
        }
    }
}
```
* The second way:
Subscribe all remote auxiliary videos when a call is connected and don't unsubscribe. SDK will help you to subscribe at the proper time and unsubscribe them when the call is disconnected.
In this way, when one participant left, because you didn't unsubscribe, the view will be black and you need to try to hide this view.

## events for multistreaming
RemoteAuxVideoSizeChangedEvent

RemoteAuxSendingVideoEvent

RemoteAuxVideoPersonChangedEvent



# when to show and hide the view.

# APIs For Multistreaming


# References
