# Rewrite F# kit source code
1. Open `Assets/F#kit/Editor/FSharpBuildOSX.cs`
1. Change `xamarinPath` to `"/Applications/Visual Studio.app/Contents/MacOS/vstool"`

```c#
public class FSharpBuildOSX
{
    // download links found at: monodevelop.com/download/
    // public static string xamarinPath = "/Applications/Xamarin Studio.app/Contents/MacOS/mdtool";
    public static string xamarinPath = "/Applications/Visual Studio.app/Contents/MacOS/vstool";
    public static string xamarinUrl = "http://download.xamarin.com/studio/Mac/XamarinStudio-5.10.1.6-0.dmg";

```

# Open `FSharpProject.sln` in Project Folder with Visual Studio Community
![open sln](https://github.com/jdoiwork/unity-try-fsharp-kit/wiki/images/open-sln.png)