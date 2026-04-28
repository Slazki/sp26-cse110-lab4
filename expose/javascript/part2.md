1\. It prints 3. Since i was declared using var inside the for loop, it has function scope, so it can still be accessed after the loop finishes. The loop goes through i = 0, i = 1, and i = 2, then increases to 3. At that point, i < prices.length is false, so the loop stops and the final value of i is 3



2\. Prints 150, although discountedPrice is declared inside the loop, using var makes it function-scoped, so it’s still accessible after the loop ends. After the final iteration, it keeps the last computed value, which is 300 \* (1 - 0.5) = 150.



3\. Prints 150, the variable finalPrice is declared with var at the start of the function, so it has function scope and is accessible throughout the entire function. After the loop finishes, it retains the value from the last calculation, which is Math.round(150 \* 100) / 100 = 150.



4\. It returns \[50, 100, 150]. The loop goes through the array \[100, 200, 300], applies the discount by multiplying each value by 0.5, rounds the result, and adds it to the discounted array, producing \[50, 100, 150].



5\. It throws a ReferenceError: i is not defined. The variable i is declared with let inside the loop, so it only exists within that loop block. After the loop finishes, i is no longer in scope, so accessing it causes an error.



6\. It throws a ReferenceError: discountedPrice is not defined. Since discountedPrice is declared with let inside the loop body, it is limited to that block. Once the loop ends, the variable no longer exists.



7\. It prints 150. The variable finalPrice is declared with let outside the loop but inside the function, so it remains in scope after the loop completes. Its final value is 150.



8\. It returns \[50, 100, 150]. The logic of the loop is the same as before, so the discounted values are calculated in the same way. Using let instead of var only affects scope, not the result.



9\. It throws a ReferenceError: i is not defined. The variable i is declared with let inside the loop, so it cannot be accessed outside the loop block.



10\. It prints 3. The variable length is declared with const at the function level, so it is accessible throughout the function. It holds the value of prices.length, which is 3.



11\. It returns \[50, 100, 150]. Even though discounted is declared with const, the array itself can still be modified. Values can still be added using push, so the function builds and returns the correct array.



12\.



A. student.name

B. student\['Grad Year']

C. student.greeting()

D. student\['Favorite Teacher'].name

E. student.courseLoad\[0]



13\.

A. '3' + 2 → '32'. Since one operand is a string, JavaScript performs string concatenation and converts 2 into '2'.

B. '3' - 2 → 1. Subtraction forces numeric conversion, so '3' becomes 3.

C. 3 + null → 3. null is treated as 0 in numeric operations.

D. '3' + null → '3null'. String concatenation occurs, so null becomes 'null'.

E. true + 3 → 4. true converts to 1.

F. false + null → 0. Both values convert to 0.

G. '3' + undefined → '3undefined'. Concatenation turns undefined into a string.

H. '3' - undefined → NaN. undefined becomes NaN, and arithmetic with NaN results in NaN.



14\.

A. '2' > 1 → true. The string is converted to a number, so 2 > 1.

B. '2' < '12' → false. Strings are compared lexicographically, so '2' is considered greater than '1'.

C. 2 == '2' → true. Loose equality converts '2' to 2 before comparing.

D. 2 === '2' → false. Strict equality checks both value and type, which do not match.

E. true == 2 → false. true becomes 1, not 2.

F. true === Boolean(2) → true. Boolean(2) evaluates to true.



15\. It compares using both value and type with ===, while == performs type coercion before comparison. Because of this, === is generally safer and more predictable, while == can lead to unexpected results.



17\. It returns \[2, 4, 6]. The function iterates through the array \[1, 2, 3] and applies the callback to each value. The callback multiplies each number by 2, producing \[2, 4, 6].



19.It prints:

&#x09;1

&#x09;4

&#x09;3

&#x09;2



The synchronous code runs first, so 1 and 4 are printed immediately. The setTimeout calls are handled later by the event loop. The callback with 0ms executes first, printing 3, and the one with 1000ms runs after, printing 2.

