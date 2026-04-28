1. The bug was that the input values were being read as strings instead of numbers. Because of this, using the + operator combined the two strings together instead of adding them mathematically.

2. I would fix it by converting num1 and num2 into numbers before adding them. The fixed line would be `let result = Number(num1) + Number(num2);`.