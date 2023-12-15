# Telling user stories

Example mapping is often used to come up with user stories that are void of technical specs.

At the same time, it provides
- An indication of the complexity involved
- Clear examples that can readily be translated in acceptance criteria [ATDD](https://www.agilealliance.org/glossary/atdd/)
- A shared understanding of the required functionality

## Introduction Example mapping

> Example Mapping is a technique teams use to break a big unit of work 
> into smaller ones - often called story slicing. Example Mapping can slot 
> right into a typical scrum team to help define stories and define 
> agreeable estimations. -- [How we do Example Mapping at Harver](https://www.linkedin.com/pulse/how-we-do-example-mapping-harver-phil-mander/)

Example mapping seamlessly fits in with TDD, as is discussed in that very same article and shown in the figure below.

<img alt="ATDD" src="https://github.com/zhendrikse/tdd/raw/master/assets/atdd.png" width="40%" height="40%"/>

## Example mapping in a nutshell

In an example mapping session, we can roughly identify the following steps:

1. Define a user story and place it at the top of the board
2. Define one or more business rules
3. For each of the business rules, come up with one or more examples
4. Write down any questions that cannot be answered by anybody in the room.

<img alt="Example mapping" src="https://github.com/zhendrikse/tdd/raw/master/assets/example-mapping.png" width="60%" height="60%"/>

The image above is based on the [Scrumblr](http://scrumblr.ca/) board running in 
[this replit repository](https://scrumblr.zwh.repl.co/Example%20mapping). 
If you're entering from the main page, the board is called "Example mapping".

Note that if you end up with
- too many business rules, your story may be too complex. 
  You may want to arrange the business rules from left to right in 
  descending order of priority.
- too many examples, the business rule they pertain to 
  may be too complex and hence may need to be split up further.
- too many questions, the user story may still be too unclear at this point in time.


## A Practical Example

As an example, another user story related to the reservation of train tickets
is given below:

<img alt="Ticket cancellation" src="https://github.com/zhendrikse/tdd/raw/master/assets/ticket-cancellation.png" width="60%" height="60%"/>


## Example mapping References

- [How we do Example Mapping at Harver](https://www.linkedin.com/pulse/how-we-do-example-mapping-harver-phil-mander/)
- [Introduction video](https://www.youtube.com/watch?v=VwvrGfWmG_U) to example mapping
- Short [blog post](https://cucumber.io/blog/bdd/example-mapping-introduction/)
- [Prepared online board](https://scrumblr.zwh.repl.co/Example%20mapping) that can be used

# Slicing user stories

A user story is preferably [INVEST](https://www.agilealliance.org/glossary/invest/), i.e.
- “I” ndependent (of all others)
- “N” egotiable (not a specific contract for features)
- “V” aluable (or vertical)
- “E” stimable (to a good approximation)
- “S” mall (so as to fit within an iteration)
- “T” estable (in principle, even if there isn’t a test for it yet)

Most of the time, the challenge is to make user stories as small as possible while
at the same time keeping them valuable. This is also known as vertical slicing,
as opposed to horizontal slicing, where user stories are sliced into pieces of
technical work that either doesn't appeal to users or even worse, 
isn't understood at all by users. 

Summarizing, the challenge is to always slice user stories _vertically_, so that 
each user story remains valuable, however small that added value may be!

![vertical user stories](https://github.com/zhendrikse/tdd/raw/master/assets/vertical_user_stories.png)

Image credits: [Elephant Carpaccio facilitation guide](https://docs.google.com/document/d/1TCuuu-8Mm14oxsOnlk8DqfZAA1cvtYu9WGv67Yj_sSk/pub)

Story slicing boils down to the art of making the slices as thin as possible
_while at the same time_ retaining business value for each slice

![sliced user stories](https://github.com/zhendrikse/tdd/raw/master/assets/sliced_user_stories.png)

Image credits: [Elephant Carpaccio facilitation guide](https://docs.google.com/document/d/1TCuuu-8Mm14oxsOnlk8DqfZAA1cvtYu9WGv67Yj_sSk/pub)

This is of utmost importance, as the value delivered is maximized as early as
possible. This is caused by the fact that frequent and early delivery 
enables users to use to product much sooner thus providing the opportunity
to give feedback as well as reprioritization requests to the product owner. 

![vertical user stories](https://github.com/zhendrikse/tdd/raw/master/assets/value_delivered.png)

Image credits: [Elephant Carpaccio facilitation guide](https://docs.google.com/document/d/1TCuuu-8Mm14oxsOnlk8DqfZAA1cvtYu9WGv67Yj_sSk/pub)

## Techniques for slicing stories

