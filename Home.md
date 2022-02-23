jachLog is a pure pascal, flexible, extensible and lightweight library to add advanced logging capabilities to your Delphi applications. 

The library supports multithreaded applications and can be itself multithreaded, which helps minimize the impact it have on the performance of mission critical applications.

The main logging class provide methods to add log records in a simple, yet powerful manner.

To learn how to use the library, read:

* [Get started](GetStartedWithJachLog) page. 
* [Log levels and filter by level](LogLevels) - Learn about the standard meaning of the [Severity levels](SeverityLevels)
* [Topics and filter by level by topic](LogTopics)
* [Debug verbosity](DebugVerbosity)
* [Multiple log destinations](MultipleLogDestinations)
* Performance
  * [Caching log messages](CachingLogMessages)
  * [Writing to destinations using multiple threads](MultiThreadedWriters)

Here you'll find documentation for the units and classes:

* [ujachLogMgr](ujachLogMgr)
  * [TjachLog](TjachLog)
  * [TjachLogWriteCoordinatorThread](TjachLogWriteCoordinatorThread)
  * [TjachLogWriterThread](TjachLogWriterThread)
* [ujachLogClasses](ujachLogClasses)
  * [TjachLogTopicIndex](TjachLogTopicIndex)
  * [TLogSeverity](TLogSeverity)
  * [TLogLevel](TLogLevel)
  * [IjachLogEntry](IjachLogEntry)
  * [TjachLogEntryList](TjachLogEntryList)
  * [TjachLogWriter](TjachLogWriter)
  * [TLogCache](TLogCache)
* [ujachLogToDisk](ujachLogToDisk)
  * [TjachLogToDisk](TjachLogToDisk)
* [ujachLogToConsole](ujachLogToConsole)
  * [TjachLogToConsole](TjachLogToConsole)
* [ujachLogAuto](ujachLogAuto)
  * [jachLog global variable](jachLogVariable)
  * [function GetLogDiskWriter](FunctionGetLogDiskWriter)
  * [function GetLogConsoleWriter](FunctionGetLogConsoleWriter)

Demos:


Recomended topics:
* [Severity levels](SeverityLevels)
