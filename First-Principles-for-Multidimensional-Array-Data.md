# First Principles for Multidimensional Array Data

### Codomain

  * The _codomain element space_ is a subset of elements residing within a contiguous span of memory.
  * Elements are (typically) of the same type and in-memory representation.

### Domain

  * The _domain index space_ is a Cartesion product of integer ranges. 
  * Index ranges are (typically) dense.
  * The number of integer ranges is the _rank_ of the domain index space.

### Layout

  * The _layout_ is a mapping from the domain index space to the codomain element space.
  * A layout mapping is (typically) an _O(rank)_ computation.
    * Common rank-2 layout mappings are _row major_ and _column major_.
  * A layout mapping is typically, but not required to be, injective.

### License _(definition: permission or freedom to act)_

  * A computation may have a temporary _license_ to operate on the codomain of a multidimensional array
  * Read (const): computation does not modify elements
  * Read-volatile: computation does not modify elements with expectation that elements are concurrently modified
  * Read-restrict: computation does not modify elements with guarantee that elements are not modified
  * Write: computation modifies elements
  * Write-volatile: computation modifies elements with expectation that elements are concurrently read
  * Write-restrict: computation claims exclusive access to elements for modification
  * Write-atomic: computation modifies elements with expectation that elements are concurrently modified

### Locality

  * Characterization of a computations' accesses to elements with respect to the location(s) of those elements in memory
  * Dependent upon computations' scheduling and patterns in execution resources, and elements' scheduling and layout in memory resources

