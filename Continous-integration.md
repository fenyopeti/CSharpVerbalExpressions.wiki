# Continous Integration [![Build Status](https://travis-ci.org/fenyopeti/CSharpVerbalExpressions.svg?branch=master)](https://travis-ci.org/fenyopeti/CSharpVerbalExpressions)

## Initialization
We have added our repo to [Travis](https://travis-ci.org/), and added a basic .yml with the following content:

    language: csharp 
    solution: VerbalExpressions.sln

This resulted in a successful build on Travis. However, when we messed up one of the unit tests, the build was still successful, so we conclude that the unit tests were not run by Travis.

After trying to configure Travis without any luck, we divided the team to initalize Travis and AppVeyor parallel. Finally we could set Travis with rollbacking the NuGat package in the project. After we repaired the unit tests, we can see that the tests run without any error

~~~
Tests run: 63, Errors: 0, Failures: 0, Inconclusive: 0, Time: 0.1779308 seconds
  Not run: 0, Invalid: 0, Ignored: 0, Skipped: 0

~~~