1. Install .NET 4.0 and Windbg on the host.
Copy files from 9.21.58.55:
a. C:\Users\Administrator\Downloads\dotNetFx40_Full_setup.exe
b. C:\fxfang\WSDK\Setup\WinSDKDebuggingTools_amd64\dbg_amd64.msi
Install .NET4.0 firstly then install Windbg.

2. Configure environment variables
Open System Environment Variables,
a. New "_NT_SYMBOL_PATH" and the value is: srv*C:\Symbols*http://msdl.microsoft.com/download/symbols;
"srv*C:\Symbols*http://msdl.microsoft.com/download/symbols" is must, the next parts included your Symphony variables. Maybe Symbols folder need to create.

b. Add umdh path into "PATH" such as: ....;C:\Program Files\Debugging Tools for Windows (x64)

3. Add flag for the binaries you want to check then do umdh:
gflags -i sd.exe +ust       <<<sd.exe is your binary name
umdh -p:3568 -f:sd1.log     <<<3568 is the PID of sd, sd1.log is log file name of the first time

Same actions for other binaries to get the first log.

Start cluster and submit jobs. After finished, umdh again to get second log: umdh -p:3568 -f sd2.log
Do compare to generate the report: umdh sd1.log sd2.log >sd.log

ssm can submit a short task to start it, after umdh first time, start long tasks again. For sim, Guanghan said use pre-start for it. I didn't try this.


More information on-line: https://support.microsoft.com/en-us/kb/268343