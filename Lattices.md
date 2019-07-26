## Overview
#### Formal Definition
* a partial order (L, < ) : for all a,b (a pair of elements) an element of L
  has a least upper bound and a greatest lower bound
Another Definition:
* Let P be a non-empty ordered set. If the x \/ y and x /\ y exist for all x,y an element of P then P is a lattice.
    * /\ denotes greatest lower element
    * \/ denotes least upper element

## Properties
* The connecting lemma
    * Let L be a lattice. Then the following are equivalent
        * a <= b
        * a \/ b = b
        * a /\ b = a
* Idempotent
    * a.a = a
    * a+a = a
* Communicative
    * a.b = b.a
    * a+b = b+a
* Associative 
    * (a.b).c = a.(b.c)
    * (a+b)+c = a+(b+c)
* Absorption
    * a.(b+c) = a
    * a+(b.c) = a
* (sometimes!!) Distributive 
    * Leads you to great than or equal to OR less than or equal to

## Types

Distributive
* If distribution holds, **distributive** lattice 

Bounded
* Has greatest and least element
* Not an infinite list
* Formal definition:
    * A lattice <L;\/,/\> possessing 0 and 1 where 

Complete
* Has least upper bound and greatest lower bound
* Can be an infinite list

Complement
* a is a complement of b 
    * a.b = 0
    * a+b = 1 

## Representation

LUB (a,b) -> a + b -> meet

GLB (a,b) -> a . b -> join

## Glossary
infimum (join) 
* greatest lower bound

supremum (meet)
* least upper bound

## Examples
1. Natural numbers partially ordered by divisibility
* unique supremum least common multiple

