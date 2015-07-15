### 1. Multi-language implementation.

  Multi languages are supported, by applying .NET native globalization method.

  All localize strings are defined in Resource file, by default, an English (en-US) resource ([Resources.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.resx)) is in use, alternative language strings are provided from additional resource file, such as [Resources.zh-CN.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.zh-CN.resx) or [Resources.it-IT.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.it-IT.resx), the language code (zh-CN/it-IT) is in the file name.

  By default, additional culture resource generates satellites dll file, it's laying down under < lang code >/ApkSHellext2.resources.dll besides ApkShellext2.dll. I would like to only release one dll file instead of bunch of files, so I add some trick to put the satellites dll as a resource into the main dll. It will be extracted and loaded on-the-fly. (see [code](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Utility.cs#L93)). Under this situation, the build process need to do twice once the resource file get updated, the first time is for generating the satellites dll, the second time will include it into main dll. In [Post-build event](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/ApkShellext2.csproj#L393), the generated satellites dll is moved to resources folder.

###2. Translate and add the language into project

  * With Visual Studio (Express)
    - Clone the project
    - Create a new resource file named as Resources.< your language code > .resx, if you don't know what is language code, check [this](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx)
    - Check the string table in Resources.resx, and translate the string with name start by "btn","menu","str"
    - Keep the string name, put your translate into the value section.
    - Build the project under debug mode, you will find a folder named as the language code generated under bin/debug/, move this folder to ApkShellext2/Resources folder, and add the folder in the solution view, and set the dll as a embedded resource in it's property.
    - if you want, you can move the folder automatically by [PostBuildEvent](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/ApkShellext2.csproj#L393)
    - 
    - Send me a pull request.
   

  * Or You can also work without Visual Studio, without git. 
    - Take your favorite text editor.
    - Download [Resources.resx](https://raw.githubusercontent.com/kkguo/apkshellext/ApkShellext2/ApkShellext2/Properties/Resources.resx)
    - Change filename with your language code, like Resources.zh-CN.resx or Resources.it-IT.resx, if you don't know what is language code, check [this](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx)
    - Starting from [Line 121](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.resx#L121), looking for < data > tag, if the "name" attribute starting from "btn","menu","str", the < value >tag is the string you need translate.
    - create an [issue](https://github.com/kkguo/apkshellext/issues), and upload your translation.

Your name will be added into contributor list.
      
