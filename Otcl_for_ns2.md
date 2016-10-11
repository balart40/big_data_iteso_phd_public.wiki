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
```tcl
set b 1234 # Associate b with 1234
set b      # Return 1234 which is the value associated with b
```
<br\>
* When defining variables limit to use only: letters, digits and underscore
    * **Obtaining Variable value**
    * $variableName: will replace "variableName" with the content of that variable
    * **puts**
```tcl
puts $b        # Output 1234
puts [set b]   # Output 1234
```
* Let go now with arrays which is used to define a lot of options in NS2
     * Arrays
```tcl
set  A(2)  4567      # A(2) = 4567            
puts $A(2)	     # Print content of A(2)
```
<br\>
* Now 
## links
* http://www.mathcs.emory.edu/~cheung/Courses/558/Syllabus/A2-Tcl/Tcl-1-vars.html