# Logging to the Minecraft log

If your script prints a large amount of debug information, you likely do not want it to fill up chat. You can use the functions `goofy:logToLog(...)` to print text to the Minecraft log, which will appear in your launcher and latest.log, but not chat. However, logging will only be enabled if [TODO PoolloverNathan]. You can use `goofy:isLogEnabled()` to check if logging is enabled.

## Alternative Log Types

Scripts can log using any supported log type, if enabled. The following log types are present:

* `error`, always enabled and usually highlighted red in logs
* `warn`, always enabled and usually highlighted yellow in logs
* `log`, usually enabled and the default log type
* `info`, usually enabled and a secondary log type (for e.g. showing where your code is)
* `debug`, which is hidden from latest.log and your launcher's logs (but still present in debug.log iirc), and can be used for verbose output
* `trace`, which is hidden by default everywhere, so not sure why you'd use this.

`goofy:[type]ToLog(str)` will add a message to Minecraft's log. Replace `[type]` with one of the available types

`goofy:is[type]Enabled()` will check if logging the log type is enabled. Replace `[type]` with one of the available types and capitalize it's first letter

<hr>

Available types: `debug`, `info`, `warn`, `error`, `trace`

`debug` and `trace` are disabled by default (this is a Minecraft thing, not an us thing)
