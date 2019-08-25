## Execution
When CScout is executed it runs backend and frontend simultaneously. 
The backend C++ server runs on port 13780. It can be changed if Cscout is ran with the flag `-P [Port no]` and front Ends connector port is changed accordingly by options in the side drawer of the app. Front End's default port is 5000 it changes with the flag `-p [Port no]` or if chosen port is not available. There is an option to only run back end with flag `-T`. Then you can run front end seperately in deployment mode with `serve` the already bult or installed folder or in development mode by running `npm start` in cscoutFront folder.

## Refactorings
To refactor the function's arguments, one simply enters in the text box a template describing the argument replacement pattern. The template consists of text, which is copied verbatim as a function's argument, and elements starting with the operator @, which have a special meaning. The combined effect of this template mechanism allows you to

* Introduce new arguments
* Remove existing arguments
* Change the arguments' order
The following types of @ operator are supported. N is always an integer starting from 1, and denotes the function's Nth argument.
#### @N
pastes the original Nth argument passed to the function. Thus, @1 will get replaced with the function's first argument. Specifying in a template for a function taking two arguments "@2, @1" will swap their order, while specifying "@1, sizeof(@1), stdin" as the arguments for gets will refactor them in a form suitable for calling fgets (if the original argument refers to a fixed-size character array).
#### @.N
pastes the Nth argument and all subsequent ones, separated by commas. This is useful for handling functions with a variable number of arguments, like printf. Specifying in a template for the printf function "stdout, @1, @.2" will introduce an extra first parameter, named stdout. (Presumably the function will also be renamed to fprintf.)
#### @+N{...}
pastes the text in the braces, if the specific function being replaced has an Nth argument. The text in the braces can include arbitrary text, including nested @ operators.
#### @-N{...}
pastes the text in the braces, if the specific function being replaced does not have an Nth argument.  
The last two operators can often be combined to achieve more complex results. For instance, the template "@1, @2, @+3{@3}@-3{NULL}" will add to any call to the function missing a third argument, a third argument with a value of NULL.