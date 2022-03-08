# Get started with jachLog

## Download the code and configure the IDE/Project
To start, download and store the source code of the library in a local folder.

You can use Git/Github and SubVersion clients to maintain the link to the online source, so you can get updates of the library as soon as they are published.

This guide will use the ```c:\source\lib\jachLog``` as the root path for the library, you can use any path available for your system.

In a Delphi project, configure the _search path_ in the project options, so the compilers can find the library, adding the ```.\src``` folder to it, for example: 

[![Project options with the library source path added](https://i.imgur.com/vtg2Ujem.png)](https://imgur.com/vtg2Uje).

If you plan to use the library in different projects, you can also configure the IDE to allow the compilers find the library for all projects you open in your machine. In your IDE go to _Tools_/_Options_/_Library_ and add ```;c:\source\lib\jachLog\src``` at the end of the _Library Path_ field for the desired platforms (32-bit Windows and 64-bit Windows are supported in v2.0).

## Create and configure the main log object and destinations

The simple way to start logging is to [include the ```ujachLogAuto``` unit in the uses clause](ujachLogAuto) of your project or any of your project units.

If you're an advanced user, you may want to [create and configure all by hand](noUjachLogAuto).

## Start coding the logs

Add the ```ujachLogAuto``` and ```ujachLogMgr``` to the uses clause of any unit where you want to write a Log message. 
Invoke the any of the [Log methods](TjachLog_LogX) of the log object to add entries to the Log.

Take a look at the following example:

```pascal
uses
  ujachLogMgr, ujachLogAuto;

{$R *.dfm}

procedure TmyForm.ProcessData(InputFileName: string);
var 
  I: Integer;
begin
  jachLog.LogInfo('Data processing start, FileName: %s', [InputFileName]);
  try
    jachLog.LogInfo('Opening file...');
    OpenDataFile(InputFileName);
    jachLog.LogInfo('Processing %d records on file...', [FDataFile.RecordCount]);
    for I := 0 to FDataFile.RecordCount - 1 do
      ProcessDataRecord(I);
    jachLog.LogInfo('Closing file...');
    CloseDataFile();
    jachLog.LogInfo('Sending notifications...');
    SendNotifications;
    jachLog.LogInfo('Data processing finished succesfully');
  except
    on E:Exception do
    begin
      jachLog.LogError('Data processing finished with Error', E);
      raise;
    end;
  end;
end;
```

## Learn with the demo applications

Explore the available [demo applications](Demos) as they show how to integrate the library, how it works and how to code to take advantage of it's characteristics.

