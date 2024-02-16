Inventor Addins must reference the Inventer Interop library (`Autodesk.Inventor.Interop.dll`) in order to access Inventor's API. This template includes a copy of the Inventor 2023 Interop in the `lib` folder. If needed, you can change the reference to a different version. The `Autodesk.Inventor.Interop.dll` can be found in the following location:

```
C:\Program Files\Autodesk\Inventor 20xx\Bin\Public Assemblies
```

`xx` should be set to the version of Inventor you want to reference.

## Keeping the Interop Up to Date

[This article on Mod the Machine](https://modthemachine.typepad.com/my_weblog/2015/01/keep-your-interop-up-to-date.html) explains how the different versions of the Interop work and how you can be sure that your app continues to work even with new versions of Inventor.