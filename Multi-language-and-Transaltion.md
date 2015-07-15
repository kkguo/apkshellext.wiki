### 1. Multi-language implementation.

  Multi languages are supported, by applying .NET native globalization method.

  All localize strings are defined in Resource file, by default, an English (en-US) resource (Resources.resx) is in     use, alternative language strings are provided from additional resource file, such as Resources.zh-CN.resx, the language code (Culture in .NET term) is in the file name.

  By default, additional culture resource generates satellites dll file. Like the resource above will generate zh-CN/ApkSHellext2.resources.dll besides ApkShellext2.dll. For keeping only one dll in the release, the satellites dll is added as a resource into the main dll. And it will be extracted and loaded on-the-fly. (see code). So that the build process need to do twice, the first time is for generate the satellites dll, the second time will include it into main dll. In Post-build event, the generated satellites dll is moved to resources folder.

###2. Translate and add another language into the project

  * With Visual Studio (Express)
    - Clone the project
    - Create a new resource file named as Resources.< your language code > .resx, if you don't know what is language code, check [this](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx)
    - Check the string table in Resources.resx, and translate the string with name start by "btn","menu","str"
    - Keep the string name, put your translate into the value section.
    - Commit and pull request.

  * Or You can also work without Visual Studio, without git. 
    - Take your favorite text editor.
    - Download [Resources.resx](https://raw.githubusercontent.com/kkguo/apkshellext/ApkShellext2/ApkShellext2/Properties/Resources.resx)
    - Change the language code into the filename, like Resources.zh-CN.resx or Resources.ar-LB.resx, if you don't know what is language code, check [this](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx)
    - Starting from [L121](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.resx#L121), looking for < data > tag, if the "name" attribute starting from "btn","menu","str", the < value >tag is the string you need translate.
    - create an [issue](https://github.com/kkguo/apkshellext/issues), and upload your translation.

Your name will be added into contributor list.
      
