Deploying your addin is fairly simple. Just copy the build contents of your project and put them in the correct folder so that Inventor can find them.

The only catch is there are multiple locations that Inventor looks for addins to load. Deciding on which location to use will depend on the following factors:

1. Should it load for all users of the computer or only a specific user?
2. Should it load for all versions of Inventor or only a specific version?

## Load for All Users and all Versions of Inventor

```
%AllUsersProfile%\Autodesk\ApplicationPlugins
```

## Load for All Users and a Specific Version of Inventor

```
%AllUsersProfile%\Autodesk\Inventor 2024\Addins
```

## Load for a Specific User and all Versions of Inventor

```
%AppData%\Autodesk\ApplicationPlugins
```

## Load for a Specific User and a Specific Version of Inventor

```
%AppData%\Autodesk\Inventor 2024\Addins
```


