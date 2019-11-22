This page assumes that the steps on the [Simplest Configuration Using Default Project](https://github.com/AlexeyDmitriev/JHelper/wiki/Simplest-Configuration-Using-Default-Project) wiki page have been completed. Following these next steps will allow Clion to automatically import from the spcppl library, and include the code in the output/main.cpp for submission. 

With the example project now open:
* Go the [spcppl github page](https://github.com/AlexeyDmitriev/spcppl) and download the zip file.
* Move the spcppl folder that you have now downloaded under the jhelper-example-project directory. 
* Go to the CMakeLists.txt that is under the jhelper-example-project (NOT the one in the spcppl directory). The last line of it should be `add_executable(test ${TASKS} ${HEADERS})`. After the last line, at the very end of this file (this is important), add the following 4 lines 
```
add_subdirectory(spcppl)  
target_link_libraries(testrunner spcppl)  
target_link_libraries(output spcppl)  
target_link_libraries(test spcppl)
```
* Clion should prompt you to now refresh the CMakeLists.txt, if you do not have auto-refresh configured. If it does not prompt you, and you are not absolutely certain you have auto-refresh configured go to `File - Reload Cmake Project`. Doing this is absolutely critical, if Clion is using the old Cmake, the importing of the library will not work! 
* Now test your usage of the library out. Add the following code block in your "Task.cpp":
```
for (int i : range(10)) {
  out << i << std::endl;
}
```
Clion will not immediately recognize what this range function is, and thus will underline it in red. Press `Option+Return` (on mac) or `Alt+Return` (on linux) with the cursor over the "range" to import it.  