1\. values added: 20



2\. final result: 20



3\. var should not be used because it is function scoped rather than block scoped which means vars declared inside blocks can still be accessed outside of them, this can lead to bugs and unexpected behavior



4\. values added: 20



5\. Error: result is not defined because let is block scoped and cannot be accessed outside the if block



6\. Error: Assignment to constant variable, line 9 is never reached. The error happens on line 7 where the code tries result = num1 + num2 since result was declared as const result = 0 reassigning it causes a TypeError and the execution stops before line 9 even runs.



7\. Error: Assignment to constant variable. Same reason as line 9 the TypeErrror on line 7 stops the program so line 13 never executes.





