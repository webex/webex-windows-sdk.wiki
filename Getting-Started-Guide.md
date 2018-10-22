# Getting Started Guide
The Cisco Webex Windows SDK makes it easy to integrate secure and convenient Cisco Webex calling and messaging features in your Windows applications.
# Overview
* [Import Windows SDK](#step-1-import-windows-sdk)
* [Integration And Credentials](#step-2-integration-and-credentials)
* [Calling Quickstart](#step-3-calling-quickstart)
* [Messaging Quickstart](#step-4-messaging-quickstart)
# Requirements
* This SDK is built with Visual Studio 2017
* .NET Framework 4.5.2 or higher version
* Win8 or Win10
* Webex Teams Account
* Using of this SDK requires the "spark:all" scope

# Usages
## Step 1: Import Windows SDK
In your Windows application, for example, WPF project, here are steps to integrate the Cisco Webex Windows SDK into your project:
1. Right-click your project, and select "Manage NuGet Packages..."  
2. Search "Cisco.Webex.WindowsSDK" in the Browse tag  
3. Install the latest stable version
4. Adding following code in your source code
```c#
using WebexSDK;
```
## Step 2: Integration And Credentials
To use the SDK, you will need Cisco Webex integration credentials. If you do not already have a Cisco Webex account, visit the [Cisco Webex for Developers portal](https://developer.webex.com/) to create your account and [register an integration](https://developer.webex.com/authentication.html#registering-your-integration). Your app will need to authenticate users via an [OAuth](https://oauth.net/) grant flow for existing Cisco Webex users or a [JSON Web Token](https://jwt.io/) for guest users without a Cisco Webex account.
1. Create a new *Webex* instance using Webex ID authentication ([OAuth](https://oauth.net/)-based):  

    ``` c# 
    string clientId = "your client id";  
    string clientSecret = "your client secret";
    string redirectUri = "KitchenSink://response/";
    string scope = "webex:all";
    var auth = new OAuthAuthenticator(clientId, clientSecret, scope, redirectUri);
    // authCode(64 bits) can be extracted from url by loading auth.authorizationUrl with a WebBrowser
    var webex = new Webex(auth);
    auth?.Authorize(authCode, result =>
    {
        if (result.Success)
        {
            System.Console.WriteLine("authorize success!");
        }
        else
        {
            System.Console.WriteLine("authorize failed!");
        }
    });
    ```
2. Create a new *Webex* instance using Guest ID authentication ([JWT](https://jwt.io/)-based):  

    ```c#
    var auth = new JWTAuthenticator();
    var webex = new Webex(auth);
    auth?.AuthorizeWith(jwt, result =>
    {
        if (result.Success)
        {
            System.Console.WriteLine("authorize success!");
        }
        else
        {
            System.Console.WriteLine("authorize failed!");
        }
    });
    
    ```
3. Now that you're authenticated, let us quickly check yourself identity.
    ```c#
    webex.People.GetMe(result =>
    {
        if (result.IsSuccess)
        {
            Person Self = r.Data;
            System.Console.WriteLine($"login as: {Self.DisplayName}");
        }
    });
    ```
## Step 3: Calling Quickstart
This is the most significant SDK feature which enables users to make and receive audio/video calls. Calling in the SDK is very easy to use.   

1. First, we need to register the device:  
 
    ``` c#
    webex?.Phone.Register(result =>
    {
        if (result.Success == true)
        {
            System.Console.WriteLine("webex cloud connected");
        }
        else
        {
            System.Console.WriteLine("webex cloud connect failed");
        }
    });
    ```
    
2. Once registration is complete, make a call:  

    ```c#
    // dial
    // calleeAddress can be email address, person ID, or a space ID
    webex?.Phone.Dial(calleeAddress, MediaOption.AudioVideoShare(curCallView.LocalViewHandle, curCallView.RemoteViewHandle, curCallView.RemoteShareViewHandle), result =>
    {
        if (result.Success)
        {
            currentCall = result.Data;
            RegisterCallEvent();
        }
        else
        {
            System.Console.WriteLine($"Error: {result.Error?.errorCode.ToString()} {result.Error?.reason}");
        }
    });
    
    // register call event handlers
    void RegisterCallEvent()
    {
        currentCall.onRinging += CurrentCall_onRinging;
        currentCall.onConnected += CurrentCall_onConnected;
        currentCall.onDisconnected += CurrentCall_onDisconnected;
        currentCall.onMediaChanged += CurrentCall_onMediaChanged;
        currentCall.onCapabilitiesChanged += CurrentCall_onCapabilitiesChanged;
        currentCall.onCallMembershipChanged += CurrentCall_onCallMembershipChanged;    
    }
    
    // when video window such as local/remote/sharing window is resized or hided, call corresponding updateView with the windows handle
    currentCall.UpdateLocalView(curCallView.LocalViewHandle);
    ```
    The calls can be made to Webex Teams users/devices, Telepresence systems, SIP devices, and regular telephones. If the user calls a telephone system such as an IVR, the SDK also supports DTMF transport so users can navigate IVR menus. SDK users can also share content and view the content shared from any Telepresence system. It is a fully-integrated collaboration SDK.

3. In order to receive a call, the event OnIncoming is used:   
    ```c#
    // register incoming call event
    webex?.Phone.OnIncoming += Phone_onIncoming;
    
    // get call object
    void Phone_onIncoming(WebexSDK.Call obj)
    {
        currentCall = obj;
    }
    
    // register call event handler and answer the call
    RegisterCallEvent();
    
    // answer current call  
    currentCall?.Answer(MediaOption.audioVideo(curCallView.LocalViewHandle, curCallView.RemoteViewHandle), result =>
    {
        if (!result.Success)
        {
            System.Console.WriteLine($"Error: {result.Error?.errorCode.ToString()} {result.Error?.reason}");
        }
    });
    
    ```

## Step 4: Messaging Quickstart
1. Post a message to a person
    ```c#
    // Post a message to a person by email or person ID.
    webex?.Messages.PostToPerson(toPerson, text, files, r =>
    {
        if (r.IsSuccess)
        {
            Message message = r.Data;
            System.Console.WriteLine($"{message.PersonEmail} {message.Created}");
            System.Console.WriteLine($"{message.Text}");
        }
        else
        {
            System.Console.WriteLine($"send the message failed. {r.Error.ErrorCode} {r.Error.Reason}");
        }
    });
    ```
    
2. Post a message to a space   
    Firstly we should create a new Cisco Webex space, add a user to the space:
    ```c#
    // Create a Cisco Webex space:
    WebexSDK.Space space = null;
    webex?.Spaces.Create("hello world", null, rsp =>
    {
        if (rsp.Success){
            space = rsp.Data;
            System.Console.WriteLine("create space successfully");
        }
    });
    
    // Add a user to the space
    webex?.Memberships.CreateByPersonEmail(space?.Id, "email address", false, rsp =>
    {
        if (rsp.Success)
        {
            System.Console.WriteLine("add user successfully");
        }
    });
    ```
    Then we can post messages to this space.
    ```c#
    // Post a message to a space by spaceId.
    webex?.Messages.PostToSpace(space?.Id, text, mentions, files, r =>
    {
        if (r.IsSuccess)
        {
            Message message = r.Data;
            System.Console.WriteLine($"{message.PersonEmail} {message.Created}");
            System.Console.WriteLine($"{message.Text}");
        }
        else
        {
            System.Console.WriteLine($"send the message failed. {r.Error.ErrorCode} {r.Error.Reason}");
        }
    });
    ``` 
3. Receive a message 
    ```c#
    webex?.Messages.OnEvent += OnMessageEvent;
    private void OnMessageEvent(MessageEvent e)
    {
        if (e is MessageArrived)
        {
            System.Console.WriteLine("received a message.");
            var messageArrived = e as MessageArrived;
            var msgInfo = messageArrived?.Message;
            if (msgInfo != null)
            {
                // message text
                System.Console.WriteLine($"{msgInfo.PersonEmail} {msgInfo.Created}");
                System.Console.WriteLine($"{msgInfo.Text}");
            }
        }
    }
    ```

# Complete Demo App
A complete [demo application](https://github.com/webex/webex-windows-sdk-example) is available to see the complete functionality of the SDK.