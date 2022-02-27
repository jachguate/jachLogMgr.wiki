Class: [TjachLog](TjachLog)

Declaration: ```property LogLevel[Index: TjachLogTopicIndex]: TLogLevel read GetLogLevel write SetLogLevel;```

Type: [```TLogLevel```](TLogLevel)

# TjachLog.LogLevel property

The log level defines the filter level for entries added to the log on all topics. Only the messages that are to be included are written to the destinations or included in the cache, and all other messages are immediately discarded.

The LogLevel property acts as a threshold and only messages of that level or above are included in the log.

For more information and examples read about [log levels](LogLevels) and [log topics and filter by topic and level](LogTopics)
