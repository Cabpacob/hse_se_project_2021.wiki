To create a job, use one of the functions implemented in `F451.hs`. To do this, call a function with the right type of job and pass the necessary parameters as arguments.

1. `taskStrict` - task with strict result check (no errors allowed)
2. `taskMultipleStrict` - a task, similar to `taskStrict`, but one of the passed answers is considered correct
3. `taskNonMultipleStrict` - the opposite of `taskMultipleStrict` (an answer not presented in the function arguments is considered correct)
4. `taskNumber` - a task checking that the number passed by the student satisfies a predefined property
5. `taskQuiz` - similar to `taskMultipleStrict`, but the number of correct answer in the list is passed as argument
6. `taskMultipleRequired` - a task in which it is required to list all answers which are considered correct for the full score
7. `taskOneMistake` - the task, which accepts as an answer the string and allows exactly one error
8. `taskNMistakes` - task, which accepts as an answer a string and makes `N` mistakes
9. `taskNoMoreThanOneMistake` - a task, accepting a string as an answer and not allowing more than one error
10. `taskSimpleEquation` - a task, checking that the answer is a root of a linear equation
11. `taskQuadraticEquation` - a problem checking that the answer is the root of a quadratic equation
