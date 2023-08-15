# Backtracking algorithms

For a couple of katas such as the Sudoku solver, we need to implement a backtracking algorithm.

## A simple backtracking example in Clojure

This section is based on 
[the Sudoku exercise](http://iloveponies.github.io/120-hour-epic-sax-marathon/sudoku.html) 
that is part of the Clojure course taught at the 
computer science department of the University of Helsinki.

Subset sum is a classic problem. You are given a set of numbers, 
such as the set `#{1 2 10 5 7}` and another number, let's say `23`.

The puzzle is to find out 
if there is some subset of the original set that 
has a sum that is equal to the target number. 

Let's see how we may solve this by implementing a brute-force approach
based on a backtracking search.

Here’s one possible way to implement it:

```clojure
(defn sum [a-seq]
  (reduce + a-seq))

(defn subset-sum-helper [a-set current-set target]
  (if (= (sum current-set) target)
    [current-set]
    (let [remaining (clojure.set/difference a-set current-set)]
      (for [elem remaining
            solution (subset-sum-helper a-set
                                        (conj current-set elem)
                                        target)]
        solution))))

(defn subset-sum [a-set target]
  (subset-sum-helper a-set #{} target))
```

So the main thing that happens inside `subset-sum-helper`. First of all, always check if we have found a valid solution. Here it’s checked with

```
  (if (= (sum current-set) target)
    [current-set]
```

If we have found a valid solution, return it in a vector (we’ll see soon why in a vector). Okay, so if we’re not done yet, what are our options? Well, we need to try adding some element of `a-set` into `current-set` and try again. What are the possible elements for this? They are those that are not yet in `current-set`. Those are bound to the name `remaining` here:

```clojure
    (let [remaining (clojure.set/difference a-set current-set)]
```

What’s left is to actually try calling `subset-sum-helper` with each new set obtainable in this way:

```clojure
      (for [elem remaining
            solution (subset-sum-helper a-set
                                        (conj current-set elem)
                                        target)]
        solution))))
```

Here first `elem` gets bound to the elements of `remaining` one at a time. For each `elem`, `solution` gets bound to each element of the recursive call

```clojure
            solution (subset-sum-helper a-set
                                        (conj current-set elem)
                                        target)]
```

And this is the reason we returned a vector in the base case so that we can use `for` in this way. Finally, we return each such `solution` in a sequence.

So let’s try this out:

```clojure
    (subset-sum #{1 3 4 10 9 23} 20)
;=> (#{1 9 10} #{1 9 10} #{1 9 10} #{1 9 10} #{1 9 10} #{1 9 10})
```

Okay, so the above example is not exactly optimal. It forms each set many times. Since we were only interested in one solution, however, we can just add first to the call if the helper:

```clojure
(defn subset-sum [a-set target]
  (first (subset-sum-helper a-set #{} target)))
```

And due to the way Clojure uses laziness, this actually cuts the computation after a solution is found (well, to be exact, after 32 solutions have been found due to the way Clojure chunks lazy sequences).