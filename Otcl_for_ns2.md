# Welcome to the Otcl Wiki

* Site Map
    * [Otcl Commands](#commands)
    * [Otcl Links](#links)
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >
<br\ >

## commands

* List of Commands
    * **Assignment Command/Statement**
    * **set**
        * This command is used to assign a variable
        * The following example will assign a value to a variable
```perl
set b 1234 # Associate b with 1234
set b      # Return 1234 which is the value associated with b
```
<br\>
* When defining variables limit to use only: letters, digits and underscore
    * **Obtaining Variable value**
    * $variableName: will replace "variableName" with the content of that variable
    * **puts**
```perl
puts $b        # Output 1234
puts [set b]   # Output 1234
```
* Let go now with arrays
     * Arrays
```perl
set  A(2)  4567      # A(2) = 4567            
puts $A(2)           # Print content of A(2)
```
<br\>
* Now Lets review associative arrays which are used widely in NS2 otcl scripts
    * Associative arrays
    * Associateive arrays are arrays than are indexed by strings, are also called dictionaries
```perl
set  A(cs455)   Cheung    # A(cs355) = Cheung
puts $A(cs455)            # prints Cheung
set  s  cs455             # s = cs455
puts $A($s)               # prints Cheung !!!
```

* Before reviewing oTcl functions lets learn about epressions
    * **expr**
    * The expr command is used to evaluate numerical expressions, The expr command can accept a variable number of input arguments.
    * A tcl expression consist in a combination of 
```perl
set  x  4        # x = 4
expr $x + 2      # 6 Reason:  expr receives: 4 + 2 ($x is replaced by 4)
```
* Now lets review functions (procedures/subroutines)
    * **proc**
    * Sintax: proc   CMD-NAME    ARGS    BODY         
    * Example
```tcl
proc sum {arg1 arg2} {
      set x [expr {$arg1 + $arg2}];     
      return $x
}

Example invocation:
 
set  x   [sum   3  5]    
set  y   [sum  $x  2]
```
<br\>
## links
* http://www.mathcs.emory.edu/~cheung/Courses/558/Syllabus/A2-Tcl/Tcl-1-vars.html