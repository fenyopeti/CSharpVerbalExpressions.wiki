# BDD-style testing using SpecFlow

## Motivation:

We have learned about Behavior Developed Development, and decided to try it with this project. It should be noted, that for this project, it is not the best approach, since the project was already finished when we started writing tests for it, and BDD's workflow is basically about writing the user-stories, tests, and the code itself at the same time. So in this particular instance it was more of an experiment, rather than something that actually enhances the quality of the project. 

## Technical Details:

We set up SpecFlow with nUnit's test runner. The process went pretty much seamlessly, the only hardship we experienced was getting the right version of nUnit (the SpecFlow.nUnit package wanted to update to a different version of nUnit). Then we added a new "specification project" to the solution, and put all SpecFlow related code into this project. After completing the feature file we used SpecFlow's built-in step definition generator to generate a skeleton. From this point on, just had to write the actual tests.

## About the test-scenario:

Our test-scenario is pretty simple, it tests wether the provided argument is a valid URL or not, using the library-functions from the project. If we want to explore this area more, we can add some more scenarios, like testing if we have a valid e-mail address, etc.