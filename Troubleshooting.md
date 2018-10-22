# Troubleshooting on Webex Windows SDK.
If you're having trouble with the Windows SDK, here is some more information to help troubleshoot the issue.

## SDK Requirements
Review the following requirements to make sure you are using the correct version of Visual Studio, .Net Framework, and OS.
* This SDK is built with Visual Studio 2017
* .NET Framework 4.5.2 or higher version
* Win8 or Win10
* Webex Teams Account
* Using of this SDK requires the "spark:all" scope
## Logging
* Logging Files Path  
The SDK's log is stored in the application-specific data directory (C:\Users\[User]\AppData\Roaming\[Application Name]\), such as: C:\Users\Jayden\AppData\Roaming\KitchenSink\  
There are two files including "current_log.txt" and "last_run_current_log.txt". SDK will replace "last_run_current_log.txt" using "current_log.txt" every time of SDK restart.
* Log Level  
Log levels include: Trace, Detail, Debug, Info, Warn, Error, and the default log level is debug.   
You can set the log level of the SDK.
```c#
webex.ConsoleLogger = LogLevel.Trace
```
* Add a Custom Logger  
You can add a custom logger.
```c#
class MyLogger : WebexSDK.ILogger
{
    void Log(string msg)
    {
        Console.WriteLine(msg);
    }
}
webex.Logger = MyLogger();
```

## Firewall Ports
The Windows SDK makes use of the following network ports. If you're encountering connection issues, make sure there aren't any firewalls blocking or preventing communication over these ports.

| Service | Protocol | Port(s) |
| --- | --- | --- |
| Messaging | HTTPS | 443 |
| Calls | HTTPS | 443 |
| Media | RTP/RTCP over UDP/TCP | 33434-33598, 8000-8100 or 33434 (shared port) |

## SDK Dependencies
[.NET Framework 4.5.2](https://www.microsoft.com/net/download)  

## App Crash
If your application crashed, you can find event logs to help you analyze the issue.
> Control Panel > Administrative tools > Event Viewer > Windows Logs > Application > Click the "Error" type event

## Getting Support
If you're stumped, contact the [Webex Developer Support team](https://developer.webex.com/support.html) for more help with the SDK.
