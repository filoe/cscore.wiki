1. Clone the repository using `git clone https://github.com/filoe/cscore.git`
2. Open up the CSCore solution file(CSCore.sln) in Visual Studio. Minimum required Visual Studio version is VS 2008 express).
3. Make sure that the CSCli, InlineILCompiler and of course CSCore project got loaded successfully. 
4. Build the CSCore project
5. The following steps will be done by the build process:
5.1. The CSCore assembly will be compiled by your C# compiler
5.2. The InlineILCompiler tool will patch the built CSCore.dll and will replace all the InlineIL code with the actual IL instructions.
5.3. The CSCli tool will patch the CSCore.dll in order to add all the COM object calls. If this step does not run propertly, the process will throw a `NotImplementedException` as soon as any COM object will be used.