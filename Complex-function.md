Complex function represents a complex function of type y=g(f1(x), f2(x))  
 where both f1, f2 are functions (or complex functions), 
 y and x are real numbers and g is an operation:  
 plus, mul, div, max, min, comp (f1(f2(x))).
the Complex function Built to have operator,left side and right side .


***
**Complex function including the forwards function :**
* **plus(function f1)**  - This method receives a function and adds the operator plus among the 2 functions.
* **mul(function f1)**  - This method receives a function and adds the operator times among the 2 functions.
* **div(function f1)**  - This method receives a function and adds the operator div among the 2 functions.
* **max(function f1)**  - This method receives a function and adds the operator max among the 2 functions.
* **min(function f1)**  - This method receives a function and adds the operator min among the 2 functions.
* **comp(function f1)** - This method receives a function and adds the operator comp among the 2 functions. 
* **right()**  - This method returns a pointer to the right.
* **left()**  - This method returns a pointer to the left.
* **getOp()** - This method returns a pointer to the operator.  
  
  
**## Pay attention !**
the operation none is allowed only if we have just left side  
the operation error will throws exception
