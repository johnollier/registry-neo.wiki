If we have a sequence of data entries, then Merkle Trees allow us to validate a single entry both in terms of its value and its position in the sequence. 

A Merkle Tree is a binary tree structure where hashes of entries are combined repeatedly to reach a single Root Hash for the whole sequence.

The hash values of n individual entries are placed on the bottom row of a perfect binary tree. We can view the tree as a coordinate system where the 'x' coordinate runs along the rows and the 'y' coordinate runs from 0 on the bottom row to k, where n is between 2^k-1 and 2^k.

![root-hash-diagram](https://github.com/johnollier/registry-neo/blob/master/doc/root-hash-diag.png)