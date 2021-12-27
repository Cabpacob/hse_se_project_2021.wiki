### Problem
* Teachers spend too much time checking tests
* Paper-based media is ー a thing of the past
* Modern proctoring systems do not provide the level of protection against cheating
* The human factor is present in the automated process

### Solution
* An app and web service for students and teachers
* Easy test builder
* Proctoring while taking a test in the app
* Automatic collection of answers and validation
* Visualization of metrics and student progress
* Integration with e-journals
* Cross-platform

### Architecture
* `data ScoreConstraints` - data storing the constraints for the calculation score
* `data Task q a` - task interface 

### Examples
##### The largest ocean in the world?

The problem assumes that there can only be one correct answer. The student must give the number of the item he or she thinks is correct as the answer.

```
taskQuiz "The largest ocean in the world?" (OneOf ["Pacific", "Atlantic", "Other"]) 0 oneZeroConstraints`
```

Answers:
* `Just 4 -> Score 0`
* `Just 0 -> Score 1`
* `Just 1 -> Score 0`
* `Just 2 -> Score 0`
* `Nothing -> Score 0`

##### Name all directions of the world
A task in which you have to list all the correct answers. If only part of the answers are listed, the student will receive fractional points.
```
taskMultipleRequired "Name all directions of the world" (AllOf [("North", 1), ("East", 1), ("West", 1), ("South", 1)]) oneZeroConstraints
```

Answers:
* `Just ["North", "East", "West", "South"] -> Score 1`
* `Just ["South", "West", "East", "North"] -> Score 1`
* `Just ["South", "wEst", "eAst  "] -> Score 0.25`
* `Just ["  norTh", "wEst", "   eAst  "] -> Score 0`
* `Just [""] -> Score 0`
* `Just ["Three whales", "Giant turtle"] -> Score 0`
* `Just ["Three whales", "Giant turtle", "South", "Park"] -> Score 0.25`
* `Nothing -> Score 0`