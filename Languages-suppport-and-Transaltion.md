### 1. Multi-language implementation.

  Multi languages are supported, by applying .NET native globalization method with a little trick.

  All localize strings are defined in Resource file, by default, an English (en-US) resource ([Resources.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.resx)) is in use, alternative language strings are provided from additional resource file, such as [Resources.zh-CN.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.zh-CN.resx) or [Resources.it-IT.resx](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.it-IT.resx), the language code (zh-CN/it-IT) is in the file name.
   
  Corresponding resource will be applied according to user's environment. So if you are using Chinese system, you will see Chinese menu by default.

  Each additional culture resource generates satellites dll file, laying under < build >/< lang-code >/ApkSHellext2.resources.dll besides ApkShellext2.dll, Which is I cannot bear, I would like keep a lite and green release structure instead of bunch of files, so I put the satellites dll as a resource into the main dll and extract it out on-the-fly when needed. (see [code](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Utility.cs#L93)). 

But under this, the build process need to do twice if the resource file got updated. The first time is for generating the satellites dll, the second time will include it into main dll. In [Post-build event](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/ApkShellext2.csproj#L393), the generated satellites dll is moved to resources folder.

###2. Translate and add the language into project
  * Goto [Transifex](https://www.transifex.com/projects/p/apkshellext/)
    - Pick your language or add your language
    - Follow the translation instruction
  * With Visual Studio (Express version is ok)
    - Clone the project
    - Create a new resource file named as Resources.< your language code > .resx, check [this Microsoft page] (https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx) for your language code.
    - Check the string table in Resources.resx, and translate the string with name start by "btn","menu","str"
    - Keep the string name, put your translate into the value section.
    - Build the project according to [Build wiki](https://github.com/kkguo/apkshellext/wiki/How-to-build-and-debug#if-you-are-adding-language-resource) to test your language
    - Send me a pull request.
   

  * Or You can also do it without Visual Studio, without git. 
    - Take your favorite text editor.
    - Download [Resources.resx](https://raw.githubusercontent.com/kkguo/apkshellext/ApkShellext2/ApkShellext2/Properties/Resources.resx)
    - Change filename with your language code, like Resources.zh-CN.resx or Resources.it-IT.resx, check [this Micorsoft page](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx) for your language code.
    - Starting from [Line 121](https://github.com/kkguo/apkshellext/blob/ApkShellext2/ApkShellext2/Properties/Resources.resx#L121), looking for < data > tag, if the "name" attribute starting from "btn","menu","str", the < value >tag is the string you need translate.
    - create an [issue](https://github.com/kkguo/apkshellext/issues), and upload your translation. I will test it and update the release.

Your name will be added into contributor list.
      
