# There is more to TDD than “red, green, refactor”

Although most people have heard of the slogan “red, green, refactor”, 
it is only a small part of what defines TDD. From its inception, TDD 
and eXtreme Programing have always been 
[closely knitted](https://www.thoughtworks.com/en-sg/insights/blog/testing/xp-tdd). 

TDD is best understood as a set of [skills and heuristics](https://www.qwan.eu/blog-by-tag#tag-test-driven-development) 
that enable you to guarantee that every line of the code base contributes 
to the expected behavior while clearly expressing its intent at the same time.

But how do these skills and heuristics then relate to the well-known red-green-refactor 
slogan that is almost always the first response when people are asked to explain TDD? 
The short answer is that the aforementioned skills and heuristics are constantly 
being applied while traversing the red-green-refactor loop.

For example, consider the following skills, heuristics, and principles (to name just a few):

- Start a test by [writing the assertion first](https://www.qwan.eu/2021/07/05/tdd-start-with-expectation.html) → heuristic for the “red” step.
- The DRY principle (don’t repeat yourself) → principle while refactoring.
- Refactoring in (extremely) small steps → profound skill in the “refactor” step.
- [Faking and cheating](https://www.qwan.eu/2021/07/20/tdd-faking-cheating.html) → heuristic to make a test pass, i.e. the “green” step.
- [0, 1, N](https://www.qwan.eu/2021/07/09/tdd-0-1-n.html) → heuristic to generalize production code.

But how on earth are all these skills, principles, and heuristics then connected and practically applied when practicing TDD?

To illustrate this connection, consider the diagram below (inspired by [Rob Westgeest](https://www.qwan.eu/#team)). 
When going through the regular red, green, and refactor phases of TDD, 
you’ll notice that there are many heuristics, skills, and principles continually being applied. 
This happens very consciously at first but becomes gradually more ingrained in your way of 
working as you become more fluent in practicing TDD.

![Heuristics](https://github.com/zhendrikse/tdd/raw/master/assets/heuristics.png)

It is exactly this combination of countless skills and heuristics that increases the 
quality of your code so significantly (as we are effectively building quality in) 
and hence boosts your confidence to such an extent that you are able to 
promote your changes to production whenever needed.
Perhaps the best and most fun way to practice all of these skills is by 
participating in so-called [coding katas](https://github.com/zhendrikse/tdd/wiki/The-Coding-Katas).

Last but not least, TDD is a lot of fun. This repository contains more than enough
materials to learn everything about TDD and get up and running
in the wink of an eye!

## Kent Beck's four rules of simple design

![Kent Beck](https://github.com/zhendrikse/tdd/blob/master/assets/kent_beck.png)
_One of the founding fathers of test-driven development: [Kent Beck](https://en.wikipedia.org/wiki/Kent_Beck)._

Kent Beck introduced the [four design rules](https://martinfowler.com/bliki/BeckDesignRules.html).
After making a test pass, he (strictly) applies the [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) 
and the [reveal intent, hide implementation](https://dev.to/codingunicorn/reveal-intent-hide-implementation-42lc) 
principles.

Last but not least, he also (again strictly) applies the simplest thing that could possibly work,
which is also often referred to as the "fewest elements". 
This may actually be one of the trickiest practices to apply properly, as you will see.

![Design rules](https://github.com/zhendrikse/tdd/blob/master/assets/design_rules.png)

_Kent Beck's four design rules are in ascending order of priority: make the test pass, make the code so readable that it immediately reveals its intention, do not allow any code duplication, and always code the simplest thing that could possibly work &mdash; [Kent Beck](https://en.wikipedia.org/wiki/Kent_Beck)_

One of the best examples to show the principle that code should express intent is probably 
a code snippet from one of the possible solutions to the
[game of life kata](https://github.com/zhendrikse/tdd/blob/master/tdd-katas/game-of-life/game-of-life-java/README.md) (in Java). 

```java
public static List<Cell> iterateGameboard(final List<Cell> gameboard) {
  return gameboard
      .stream()
        .map(toDeadCell(which(isLiving, and(), 
            which(hasLessThanTwo(livingNeighboursIn(gameboard)), or(), hasMoreThanThree(livingNeighboursIn(gameboard))))))
        .map(toLivingCell(which(isDead, and(), hasExactlyThree(livingNeighboursIn(gameboard)))))
        .collect(Collectors.toList());
}
```

It immediately becomes clear why this principle is so important and 
at the same time, it explains why comments in code are 
generally speaking redundant.