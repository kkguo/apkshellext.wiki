##### 1. How this was implemented.
A: This is a window shell extension, the dll is registered for .apk (.ios/.appxbundle) files. Once windows explorer shows .apk file, it asks the ApkIconHandler in dll for parsing that apk file and returns an icon. ApkIconHandler will open the apk file, decode and read manifest.xml, find the icon, and extract it from the package.

##### 2. Installing problem.
A: Please follow the install wiki carefully, please make sure you have install .net framework 4.0 or upper, the latest on Microsoft site is recommended. the install procedure is easy, if you still see problem please create an issue and paste the error message.

##### 3. 