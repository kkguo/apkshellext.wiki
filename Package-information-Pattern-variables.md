Following is the list of supporting variables, you could use for Infotip and renaming:

|Variable | Description | Comment |
| ------- | ------------| ------- |
|%AppName%| App Name ||
|%Version%| Main Version number| for apk, it's the version name.|
|%Revision%|Revision Number |for apk, it's the version code, for iOS and windows, this value is empty|
|%Package%|Package name space||
|%Publisher%|Author||
|%OS%|Android / iOS / Windows|
|%FileSize%|File size|
|%LastModify%| Last modify date|

Example:
```
Info Tip Pattern:
%AppName%
%Package%
Version: %Version% %Revision%
```

```
Rename Pattern:
%Publisher%_%AppName%_%Version%_%Revision%
```