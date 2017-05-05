### Visual Studio's Code Analizer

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

### SonarQube
We have also run the SonarQube scanner. The results are avaliable [here](https://sonarqube.com/dashboard?id=VerbalExpressions). The original test has found 3 bugs and 5 smells, working on them right now.

All bugs were "Provide an 'AssemblyVersion' attribute for this assembly." I have marked them false positive since the assembly version info is provided in the AssemblyInfo.cs file.

One of the smells was "Implement 'IEquatable<Key>'". This suggests that since the Key class in RegexCache.cs has an Equals method, we might as well implement the interface which has this method. See [this commit](https://github.com/fenyopeti/CSharpVerbalExpressions/commit/1190c89d45cfc735d1c19df5cb771c79e99a1cd1).

Another smell was caused by a method overload with a default value hiding the original method:

* Add(string value) {...}
* Add(string value, bool sanitize = true) {...}

Now, if a call Add("something"), which overload is called? Fortunately the first overload could be deleted (since it only called se second one) in [this commit](https://github.com/fenyopeti/CSharpVerbalExpressions/commit/2dd89efc1a098b3800faafc19d3f9113a480b299).

The remaining three smells suggest to make some field readonly. Fixed [here](https://github.com/fenyopeti/CSharpVerbalExpressions/commit/2a0f9ced922dfc7fe9a07d52e0f7cba61559a2f3).