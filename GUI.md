# Creating Applications

Applications are user-visible processes with windows, buttons, and interaction.

## Basic Application

```csharp
using AVOS.System64.Processing;
using System.Drawing;

public class MyApp : Process
{
    public MyApp()
    {
        Name = "My Application";
        Developer = "YourName";

        Type = ProcessType.Application;

        WindowData = new WindowData
        {
            WinPos = new Rectangle(
                100,
                100,
                500,
                300
            ),

            AllowResize = true,
            MoveAble = true,

            ShowCloseButton = true,
            ShowMinButton = true,
            ShowMaxButton = true
        };
    }

    public override void Run()
    {

    }
}
```

## Starting an Application

```csharp
ProcessManager.Start(
    new MyApp()
);
```

## Process Types

Applications should use:

```csharp
Type = ProcessType.Application;
```

Available process types:

```csharp
ProcessType.Application
ProcessType.Service
```

## WindowData

`WindowData` controls window appearance and behavior.

Example:

```csharp
WindowData = new WindowData
{
    WinPos = new Rectangle(
        100,
        100,
        500,
        300
    ),

    AllowResize = true,
    MoveAble = true,

    ShowCloseButton = true,
    ShowMinButton = true,
    ShowMaxButton = true
};
```

### WinPos

Defines window position and size.

```csharp
WinPos = new Rectangle(
    X,
    Y,
    Width,
    Height
);
```

### AllowResize

Allows the user to resize the window.

```csharp
AllowResize = true;
```

### MoveAble

Allows the window to be moved.

```csharp
MoveAble = true;
```

### ShowCloseButton

Displays the close button.

```csharp
ShowCloseButton = true;
```

### ShowMinButton

Displays the minimize button.

```csharp
ShowMinButton = true;
```

### ShowMaxButton

Displays the maximize button.

```csharp
ShowMaxButton = true;
```

## Showing a Message Box

```csharp
MessageBox.Show(
    "Hello World!",
    "My Application"
);
```

## Requesting Administrator Privileges (UAC)

```csharp
UAC.Request(
 new UAC.ElevationRequest(
  this,
  UAC.SecurityLevel.System
)
```

Example:

```csharp
if (!IsElevated)
{
    UAC.Request(
        this,
        "Administrator privileges are required."
    );

    return;
}

// Administrator code
```

# Creating Services

Services are background processes that run without a visible window.

## Basic Service

```csharp
using AVOS.System64.Processing;

public class MyService : Process
{
    public MyService()
    {
        Name = "My Service";
        Developer = "YourName";

        Type = ProcessType.Service;

        WindowData = null;
    }

    public override void Run()
    {

    }
}
```

## Starting a Service

```csharp
ProcessManager.Start(
    new MyService()
);
```

## Windowless Services

Services normally do not create windows.

```csharp
WindowData = null;
```

# Service Communication

Applications and services can communicate using shared variables or process references.

## Shared Data

```csharp
public static class SharedData
{
    public static string Message =
        "Hello";
}
```

## Reading Data

```csharp
string text =
    SharedData.Message;
```

## Finding a Service

```csharp
var service =
    ProcessManager.GetProcess<MyService>();
```

## Calling Methods

```csharp
service?.Restart();
```

## Example Communication

Service:

```csharp
public class ClockService : Process
{
    public static string CurrentTime;

    public override void Run()
    {
        CurrentTime =
            DateTime.Now.ToString();
    }
}
```

Application:

```csharp
GUI.DrawText(
    ClockService.CurrentTime,
    Color.White,
    10,
    10
);
```
