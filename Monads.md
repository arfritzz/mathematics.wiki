### Definition

A monad is a particular style of combinator. It combines different functions such that it appears to be single. 

### Example

Suppose we have two functions f and g and in z = f(y) and y = g(x). Then composing them means we first compute y=g(x) and then use y to compute z=f(y). 

First approach (functional chaining) :

float x, y, z;

y = g(x);
z = f(y);

Second approach (functional composition) : 

z = f ( g ( x ) )

***

Monads are like wrapping a value in a box, unwrapping the value from the box, and passing it the function to get the wrapped value.

![](https://lh3.googleusercontent.com/t3jhO-KqAaiXQMJi8_eehzA95u-8_hSpKtU2Z7W02h1LyMhtAapoFQf0DfpieGsjyW2BXitXF5-AOorhL75aBI_JneNFbxUZWQKTucuCQ0rxJdnlD4gkLrotTf3tHnHZF_lJFZm_)

### Works Cited 

![Monad Functional Programming](https://www.webonise.com/monad-functional-programming)