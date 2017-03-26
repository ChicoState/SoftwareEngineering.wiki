# MC/DC Quick Guide
## What is coverage?
*Coverage refers to the extent to which a given verification activity has satisfied its objectives.*
Coverage should be treated as a measure and not a method or a test which is expressed as the percentage of an activity that is accomplished.

## Coverage Criteria Overview
1. All possible points of entry and exit in the unit being tested must be invoked at least once.
2. All possible outcomes of every decision in the unit being tested must be taken at least once.
3. All possible outcomes of every condition in each decision in the unit must be taken at least once.
4. It must be proven that every condition in each decision independently affects the outcome of that decision.

*Note: MC/DC applies to all decisions in a unit, not just decisions that result in a branch.*
## What Is the Difference Between a Condition and a Decision?
### Condition
A condition is a Boolean expression that doesn't contain any Boolean operators (&&, ||, ==, >, etc.) A condition cannot be split up into simpler Boolean expressions.
### Decision
A decision is a Boolean expression that is made up of conditions and zero or more Boolean operators. If a decision doesn't contain any Boolean operators, it is considered a condition.
## MC/DC Approaches
### Unique-Case Approach
In order to show that each condition in a decision affects the outcome of that decision only a single condition is varied at a time while the others are held fixed. If changing the value of a single condition causes the outcome of the decision to change it can be assumed that the change in the condition's value is the cause for the change in the outcome.