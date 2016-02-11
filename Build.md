###Build steps
1. Download and install Nodejs.
2. Download the source from GitHub.
3. In the source directory use the command ```npm install``` to install the build's components.
4. Build the application use the command ```gulp build```.  The build must be run from the Visual Studio Command Prompt (2015 community edition used).

I suggest exploring the gulpfile.js for other gulp tasks like test, compile, and package.


Note: I had to install [Microsoft .NET Framework 4.5.2 Developer Pack](https://www.microsoft.com/en-us/download/confirmation.aspx?id=42637) for the MSBuild to work.  The build was throwing the error '''...You must add a reference to assembly 'System.Runtime, Version=4.0.0.0...''' for the test projects (related the Xunit references).