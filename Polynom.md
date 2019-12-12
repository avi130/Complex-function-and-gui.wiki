****The Polynom is a complex of monoms therefore we decided to represent the object polynom from an arraylist of monoms.
This object include the forwards function :  

***
* **initFromString(String s)**- init a function type Polynom from a String.
* **equals(Object obj)** - this method checks whether the object is also instanceof Polynom_able and if so he checks if those two polynomials are equal to each other. 
* **Polynom(String s)**- init a Polynom from a String.
* **f(double x)**- this method  calculates the polynomial .
* **add(Polynom_able p1)** -this method  performs an adding operation between 2 polynomials.
* **add(Monom m1)**- this method  performs an adding operation between  polynomial and monom.
* **substract(Polynom_able p1)** - this method performs an subtract operation between 2 polynomials.
* **multiply(Polynom_able p1)**-  this method multiplies two polynomials.
* **isZero()**  - this method checks if our Polynomial equal to 0.
* **root(double x0, double x1, double eps)** - this method checks if there is a point function on the x axis between x0, x1 of exactly up to eps.
* **copy()**   - this method copies our polynomial.
* **Polynom_able derivative()**  -  this method makes a derivative of polynomial.
* **area(double x0, double x1, double eps)**   - this method finds an area between 2 points and above the X axis.
* **multiply(Monom m1)**  - this method multiplies polynomial and monom.
* **toString()**- this method prints the polynomial.

