Unit: [ujachLogMgr](ujachLogMgr)

Declaration: ```TjachLog = class```

Inherits from: TObject

# TjachLog class

This is the logger class. You have to create at least one instance of this class in order to make entries to the log. You can use the [ujachLogAuto](ujachLogAuto) unit to avoid manually creating the class. If you're new to the library, read the [get started guide](GetStartedWithJachLog) to learn how to integrate the library into your project and start logging events in 5 minutes.

You can also read about the [Log methods](TjachLog_LogX) provided by this class.

# Methods

* [CacheClear](TjachLog_CacheClear)
* [DecIndent](TjachLog_DecIndent)
* [GetIndentSpaces](TjachLog_GetIndentSpaces)
* [GetRegisteredWriters](TjachLog_GetRegisteredWriters)
* [IncIndent](TjachLog_IncIndent)
* [Log](TjachLog_Log)
* [LogAlert](TjachLog_LogAlert)
* [LogCritical](TjachLog_LogCritical)
* [LogDebug](TjachLog_LogDebug)
* [LogDebugVerbose](TjachLog_LogDebugVerbose)
* [LogEmergency](TjachLog_LogEmergency)
* [LogError](TjachLog_LogError)
* [LogInfo](TjachLog_LogInfo)
* [LogNotice](TjachLog_LogNotice)
* [LogWarning](TjachLog_LogWarning)
* [RegisterLogWriter](TjachLog_RegisterLogWriter)
* [WriteCachedLog](TjachLog_WriteCachedLog)

# Properties

* [DefaultTopic](TjachLog_DefaultTopic)
* [IncludeTopicName](TjachLog_IncludeTopicName)
* [IsCached](TjachLog_IsCached)
* [LogLevel](TjachLog_LogLevel)
* [TopicName](TjachLog_TopicName)
* [UseSeparateThreadToWrite](TjachLog_UseSeparateThreadToWrite)
