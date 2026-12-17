# magical_keyboard-closest_point

Two programs in C built on tree data structures:

- **Magical keyboard:** a **trie** of words with autocomplete and autocorrect, like a phone keyboard.
- **Closest point:** a **k-d tree** of points in *k* dimensions with nearest-neighbour search and
  range queries.

## Magical keyboard (`mk`)

Words are stored in a trie, one letter per level, with a counter on the last letter of each word
for how many times it was inserted. Words that share a prefix share its nodes.

| Command | Effect |
|---|---|
| `INSERT <word>` | add a word, or increase its count |
| `LOAD <file>` | insert every word of a file |
| `REMOVE <word>` | delete a word; nodes still used by longer words are kept |
| `AUTOCOMPLETE <prefix> <c>` | complete a prefix by criterion `c`: `1` first word in alphabetical order, `2` shortest word, `3` most frequent word, `0` all three |
| `AUTOCORRECT <word> <k>` | list the words of the same length that differ from it in at most `k` letters |
| `EXIT` | free the trie and exit |

All the searches are depth-first traversals of the subtrie under the prefix; autocorrect counts
mismatched letters along the way and stops a branch as soon as it passes `k`.

```
INSERT mama
INSERT masa
INSERT mare
INSERT mare
INSERT matematica
AUTOCOMPLETE ma 0
AUTOCORRECT mase 1
EXIT
```

Output:

```
mama        <- first in alphabetical order
mama        <- shortest
mare        <- most frequent (inserted twice)
mare        <- one letter away from "mase"
masa        <- one letter away from "mase"
```

## Closest point (`kNN`)

Points are stored in a k-d tree: a binary search tree that compares a different coordinate at
each level (x on the first level, y on the second, and so on).

| Command | Effect |
|---|---|
| `LOAD <file>` | read `n k`, then `n` points with `k` coordinates each |
| `NN <coordinates>` | print the point closest to the given one (Euclidean distance) |
| `RS <start₁> <end₁> ... <startₖ> <endₖ>` | print every point inside the given box |
| `EXIT` | free the tree and exit |

The nearest-neighbour search goes down the side of each node that contains the target first, and
only visits the other side when the splitting plane is closer than the best point found so far.
The range search visits every node and prints those inside the box; pruning the subtrees that lie
entirely outside it would be the next improvement.

```
LOAD points.in        (points: 2 3, 5 4, 9 6, 4 7, 8 1, 7 2)
NN 9 2
RS 3 8 1 5
```

Output:

```
8 1
5 4
8 1
7 2
```

## Build

```bash
make build
./mk
./kNN
```
