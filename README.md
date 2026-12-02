# Counting Words with Binary Search Trees

A Java console program that counts word frequencies in a text file using 26 binary search trees, one for each starting letter `a`–`z`.

## How it works

1. Reads `input.txt` word by word and lowercases it.
2. Replaces every character that isn't a letter `a`–`z` with a space.
3. Picks the tree for the word's first letter. If the word is already in that tree, its count goes up; otherwise it is inserted as a new node.
4. Walks the trees from `a` to `z` and writes `word: count` lines to `out.txt`.

Example output:

```
austria: 12
australia: 182
amex: 28
```

## Running

Run from the `CountingWordsBSTree/` folder so the program finds `input.txt`:

```bash
cd CountingWordsBSTree
javac -d out src/*.java
java -cp out Main
```

## Project structure

```
CountingWordsBSTree/
├── src/
│   ├── Main.java     # Reads the input, fills the trees and writes the output
│   ├── BSTree.java   # Insert, membership check, search and traversal
│   └── BTNode.java   # Generic tree node with a frequency counter
├── input.txt         # Sample input
└── out.txt           # Sample output
```

See also [CountingWords](https://github.com/OmerKilic0/CountingWords), which solves the same problem with a linked list.
