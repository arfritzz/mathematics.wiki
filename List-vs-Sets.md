#T he Question: 
### Should we model the target's list of protocols as a list or as a set?

## Lists
* Order of entries matters
* Repeated elements counted as separate elements
* Two lists with exact same numbers but different orders will be considered different

## Sets
* A collection of numbers or objects called elements
* Sets are identical if they contain the same values
* No order in a set
* Sets can have subsets and power sets
    * Power set is all subsets of the set
* Sets have cardinality
    * cardinality = the number of members 
* Duplicates are not counted
* We could enforce one big set and let the appraiser choose the protocol to make a subset?
    * Lattice defines order, we wouldn't really need a lattice because it would only be a list of protocols

#### Set Operators
* Union
    * "adding" the sets together
    * the union is the set of all of things that are either members of one or the other
* Intersections 
    * set of all things that are in members of both A and B
    * everything "in common"
    * disjoint if nothing in common
* Complements
    * subtracting the sets
    * set of all elements that are members of A but not members of B
* Cartesian product
    * new set constructed by associating every element of one set with every element of another set

# Conclusion
* We should use a set
    * Negates duplicates
        * Would those ever be returned? 
* The target's order doesn't matter to the appraiser
    * The appraiser may enforce a different ordering

#Sources
[reliable?](https://magoosh.zendesk.com/hc/en-us/articles/115000695126-Set-vs-List-vs-Set-of-Data-What-Are-the-Differences-GRE-and-GMAT-)