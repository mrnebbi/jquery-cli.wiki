# Introduction
The following is a standard template for building new functions in jquery-cli. 
This may keep evolving but I think it's close to static.

_At the time of writing only the **Time** function has been updated to this standard._

## Possible changes list:
* add split(' ') to stdin to break the input into [cmd][string] parts at the top of the function. - probably make this a sub function in the code
*  

## Example Code

The following code can be used as a template:
```js
    foo:function(stdin){
        /*description of function
          may use multiple lines
        */

        //required variable
        var stdout = "";
        var function_menu = "";

        //function variables
        var a = "";
        var b = "";
        var c = "";

        //function_menu structure
        function_menu = {
          'default': function(stdin) { //required option
            //default option
            stdout = "ERROR: This is not a valid command. Please see 'foo Help'"
          },
          'help': function(stdin) { //required option
            //big help statement
            stdout = '<br />HELP: FOO []<br />' + '<br  />  FOO : blah blah<br />  FOO [BAR] : blah blah<br /> FOO [BAZ] : blah blah<br />';
          },
          /* function specific options */
          'bar': function(stdin) {
            //returns bar
            stdout = "bar";
          },
          'baz': function(stdin) {
            //returns baz
            stdout = "baz";
          }
        };

        //Additional 'hidden menu' options
        switch (stdin){
          case 'function_menu': //required option
            //sends internal function_menu out of stdout - used for tabcomplete
            stdout = function_menu;
            return (stdout);
            break;
          case 'helpdir': //required option
            //oneliner help statement
            stdout = "<strong>time</strong>: Displays the current time.";
            return (stdout);
            break;
          default:
            //default is to look up function_menu
            (function_menu[stdin]|| function_menu['default'])(stdin);
            break;
        }

        //normally required echo of stdout
        BasicFunctions.echo(stdout);

        //required return of stdout
        return (stdout);
    }