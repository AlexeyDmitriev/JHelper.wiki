After going through steps mentioned on [Configuration page](https://github.com/AlexeyDmitriev/JHelper/wiki/Configuration) you will be able to use JHelper, but you may want to configure it, so that it matches your workflow.

It may be done by changing templates in root directory of your project (they get generated automatically when you run any task).
There are 3 templates.

+ `task.template` is used to create a file and class that represent some problem. It should normally have a function called `solve(std::istream& in, std::ostream& out)`
+ `run.template` is used to generate file to be run, when you are testing the solution locally. Tests get injected to it automatically. It should normally contain code to run all tests and to present result in your preferred way.
+ `submission.template` is used to generate submission file. Code from the solution and all included files and get inserted in this template.

Examples of what one can do by changing templates:

+ [Configure input and output streams](/AlexeyDmitriev/JHelper/wiki/Configuring-input-and-output-streams)
+ [Replace a class with a function](/AlexeyDmitriev/JHelper/wiki/Replacing-class-with-a-function)
+ [Add a GCJ style output](/AlexeyDmitriev/JHelper/wiki/Adding-a-GCJ-style-output)
+ [Create a method for precalculations](/AlexeyDmitriev/JHelper/wiki/Creating-a-method-to-do-precalculation-once-per-test)
+ [Generate tests on the fly](/AlexeyDmitriev/JHelper/wiki/Generating-tests-on-the-fly)
+ [colorize an output to the console](/AlexeyDmitriev/JHelper/wiki/colorize-an-output)
+ and many other things.