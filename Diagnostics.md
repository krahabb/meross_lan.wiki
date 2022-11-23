Diagnostics are fundamental to get insights on what is happening behind the hood. We have two main scenarios for which user collected diagnostics are useful or sometimes needed in order to resolve issues:
- Misbehaving or not working at all devices.
- Unsupported device types or features (i.e. devices partially supported)

When posting an issue, posting a device diagnostic together, might speed up the resolution process even though, depending on the issue, sometimes this isn't needed at all. That's why there's no strict policy on issues posting and it's not mandatory to post traces when opening issues.

In meross_lan there are 3 main diagnostics tools that could be leveraged to get these traces:

# Debug log
This is the most obvious and somewhat powerful way since it is a system-wide setting and could help diagnose subtle bugs or behaviours. Nevertheless, there are some caveats letting this feature more of a development debugging tool (which it is in reality). Also, debug logging is a 'passive' feature of the code so, when you activate debug logging, meross_lan doesn't do anything special to help gather diagnostics insights on the device which is instead used on the other 2 diagnostics mechanisms. Nevertheless, this is the standard diagnostic tool for any software and it works for some scenarios so it's nice to have it.
In order to activate 'Debug log', since it is a system feature, you have to edit the 'configuration.yaml' for your HA and add (or edit) this section:
```yaml
logger:
  logs:
    custom_components.meross_lan: debug
```
Of course you'll have to restart HA to let the configuration work, also, since the debug logging in meross_lan is quite verbose, you'd better off disabling that as soon as possible so you'll have to re-edit and re-start again. As previously stated, this method is not really straightforward and most of the times is not enough to get some device informations (especially for unsupported devices) since the software is still working in 'normal' mode and no special effort is done in order to capture interesting informations from the device

# Debug tracing
This is a custom feature of meross_lan, some of a 'debug log' on steroids without the caveats (edit/restart/verbosity) of the system debug log. This feature allows meross_lan to enter a special tracing mode on the device under inspection and trace every single message request/response together with log messages (the same you would see on the debug log) when something relevant happens. Also, this feature starts querying the device for any possible message it is claiming support: this is crucial in developing new features/devices since, if we don't know what the device could be capable of, and how it communicates these features, there's no 'guess' implementation to follow. Of course this message querying is not guaranteed to work since the message structure is almost totally unknown most of the times and meross_lan follows some heuristics to try query the device. That's why you could experience disconnections on the device while tracing because most of the times meross devices don't like at all incorrect payloads or so.
This 'Debug tracing' feature is enabled by entering the integration configuration panel (hit 'CONFIGURE' on the integration panel) and checking the 'Activate device debug tracing' on the form. meross_lan will then start collecting the trace in background for a limited amount of time: it was hardcoded to 10 minutes in previous versions while it is now (since 2.5.3) user configurable. Also, there's a 64 kb hardcoded limit on the size of the trace file.
The trace file will be saved under 'custom_components/meross_lan/traces' in your HA configuration directory and will contain a 'tab separated values' list of all of these message exchanges and logs of the device under inspection. While saving to the file, meross_lan will take care of obfuscating some known sensitive values like keys or ids. It could happen a new message type previously not known (remember this feature queries all of the actually supported messages on the device) is not correctly obfuscated since meross_lan doesn't know the meaning of the message itself. This feature is easy to activate (no restart - no configuration edit - no system log pollution), will stop itself automatically, will just 'require' you to access the 'traces' folder to retrieve the file after it's finished (no notification here..just wait for the timeout to expire). The next diagnostic feature works the same so it reports exactly the same kind of data but is even easier to activate and use: it leverages the new 'diagnostics' platform in HA to give you a nice UI button here or there to start and retrieve the trace in just a single step.

# Download diagnostics
WARNING: the download diagnostics feature doesn't properly work (it just fails) when you're accessing HA through a proxy (be it Nabucasa or whatever).  
Starting from HA core 2022.2.x there's a diagnostics feature available to ease diagnostics collection and sharing. You'll find it on a supported device panel and/or on a supported integration configuration panel (you'll have to open the dot menu here to access the 'Download diagnostics' feature -meross_lan 2.5.3 required). In meross_lan they'll work the same since an integration is usually linked to a unique device and vice versa (only smart hubs are actually supporting more devices linked to a single integration but that doesn't care in meross_lan diagnostics).
When you press the 'download diagnostics' the HA UI will provide you a file download containing all of the diagnostics collected. Most (if not all, I didn't check) common integrations will provide you a file built on the fly with static informations readily available so you'll click and download rightaway.
meross_lan instead will start collecting a 'debug trace' (exactly the same as the previous option) with the timeout configured in the integration panel (default = 10 minutes) and then, after it's finished, respond with the data/file to download: that's why, when you click 'download diagnostics' it looks like nothing happens while you just have to be confident some timeout later your browser will pop you up a download is available and what you want to do with that.
Sadly enough, I guess the HA developers didn't think of a 'delayed' diagnostics capture and download so they didn't provide any feature to report ongoing progress to the UI and you're left with hitting a button and not having any confirmation it works.
Beside that, I think this is the easiest and most powerful way to grab a good diagnostic from our devices so I highly recommend this for common issues/feature requests.




