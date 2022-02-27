# jachLog

**jachLog** is a pure pascal, flexible, extensible and lightweight library to add advanced logging capabilities to your Delphi applications. 

The library supports multithreaded applications and can be itself multithreaded, which helps minimize the impact it have on the performance of mission critical software.

As for now, only Windows is supported, Android and Linux support is comming soon.
It can be used in Desktop, console and server applications.

The main logging class provide methods to add log records in a simple, yet powerful manner.

# How to use the library

To learn how to use the library, read:

* Basic logging:
  * [Get started](GetStartedWithJachLog) page. 
  * Simplifying the project setup, use the [ujachLogAuto](ujachLogAuto) unit.
  * Learn how to use the [logging methods](TjachLog_LogX).
  * [Log levels and filter by level](LogLevels) - Learn about the standard meaning of the [Severity levels](SeverityLevels).
* Advanced:
  * [Log message indentation](LogMessageIndentation)
  * Limiting the log output:
    * [Topics and filter by level by topic](LogTopics).
    * [Debug verbosity](DebugVerbosity).
  * [Multiple log destinations](MultipleLogDestinations).
  * Manually creating and configuring the logging object and destinationsTaking control of all aspects of the log, [getting rid of the ujachLogAuto unit](noUjachLogAuto).
  * [Multiple, independent logs in the same application](MultipleLogs).
  * Performance
    * [Caching log messages](CachingLogMessages).
    * [Writing to destinations using multiple threads](MultiThreadedWriters).

# Documentation:

## Units and classes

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

## Demos:

The library comes with a set of demo programs aimed to show you how to use it. Read the [Demos](Demos) section to learn about them.

# Further reading

Recommended topics:
* [Severity levels](SeverityLevels)
