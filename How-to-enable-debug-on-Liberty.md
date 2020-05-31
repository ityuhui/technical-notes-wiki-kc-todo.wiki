Grid :
To enable remote debug port on Liberty web server, add following line in file gui_service.xml(debug WEBGUI) or egorest.xml (debug EGOREST):
<ego:EnvironmentVariable name="WLP_DEBUG_ADDRESS">7777</ego:EnvironmentVariable>
Then restart related service.


Note : 1. 7777 is debug port
       2. In eclipse, debug the remote Java application via debug port (e.g. 7777)
       3. The Liberty web server will not start until the debug connection is established
       4. To override the behavior in #3 to enable dynamic remote debug, replace suspend=y with suspend=n in file ${EGO_TOP}/wlp/8.5.5.5/bin/server (Linux) or ${EGO_TOP}/wlp/8.5.5.5/bin/server.bat (Windows)



-------------------------------------------------------


DE:
To enable remote debug port on Liberty web server, comment out following line in file   ${EGO_TOP}/wlp/usr/servers/gui/jvm.options
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=7777
Then restart WEBGUI service.

