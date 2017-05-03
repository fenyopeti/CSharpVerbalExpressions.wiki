### Static analysis using Visual Studio's Code Analizer

Running Analyze/Run Code Analysis/On Solution on Visual Studio 2015 Community edition gives the following output:
~~~
1>------ Rebuild All started: Project: VerbalExpressions, Configuration: Debug Any CPU ------
1>  VerbalExpressions -> F:\BME\6th\IET\CSharpVerbalExpressions\VerbalExpressions\bin\Debug\VerbalExpressions.dll
1>  Running Code Analysis...
1>  Code Analysis Complete -- 0 error(s), 0 warning(s)
2>------ Rebuild All started: Project: VerbalExpressionsUnitTests, Configuration: Debug Any CPU ------
2>  VerbalExpressionsUnitTests -> F:\BME\6th\IET\CSharpVerbalExpressions\VerbalExpressionsUnitTests\bin\Debug\VerbalExpressionsUnitTests.dll
2>  Running Code Analysis...
2>  Code Analysis Complete -- 0 error(s), 0 warning(s)
========== Rebuild All: 2 succeeded, 0 failed, 0 skipped ==========
~~~

Visual Studio 2017 Enterprise edition gives the same output.

### Using SonarQube
We have also run the SonarQube scanner. The results are avalibe [here](https://sonarqube.com/dashboard?id=VerbalExpressions). The original test has found 3 bugs and 5 smells, working on them right now.