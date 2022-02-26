Class: [TjachLog](TjachLog)

Declaration: 
```
    procedure Log(ATopic: TjachLogTopicIndex; ALogSeverity: TLogSeverity; const S: string); overload;
    procedure Log(ATopic: TjachLogTopicIndex; ALogSeverity: TLogSeverity; const S: string; const Args: array of const); overload;
    procedure Log(ATopic: TjachLogTopicIndex; ALogSeverity: TLogSeverity; E: Exception); overload; inline;
    procedure Log(ATopic: TjachLogTopicIndex; ALogSeverity: TLogSeverity; const ExtraMsg: string; E: Exception); overload; inline;
    procedure Log(ATopic: TjachLogTopicIndex; ALogSeverity: TLogSeverity; const S: string; const Args: array of const; E: Exception); overload;
    procedure Log(ALogSeverity: TLogSeverity; const S: string); overload; inline;
    procedure Log(ALogSeverity: TLogSeverity; const S: string; const Args: array of const); overload;
    procedure Log(ALogSeverity: TLogSeverity; E: Exception); overload; inline;
    procedure Log(ALogSeverity: TLogSeverity; const ExtraMsg: string; E: Exception); overload; inline;
    procedure Log(ALogSeverity: TLogSeverity; const S: string; const Args: array of const; E: Exception); overload;
```

# TjachLog.Log Method

This method logs entries with desired severity level and topic. 

It differs from other logging methods in that it receives the severity level as a parameter. In fact methods like [LogWarning](TjachLog_LogWarning) internally just calls the ```Log``` method with the correspondent severity level.

The method is overloaded to provide flexible calling, for more information and examples read about [log methods](TjachLog_LogX)