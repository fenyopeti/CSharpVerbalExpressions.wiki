There are 3 classes in the project.
* CommonRegex
* RegexCache
* VerbalExpressions

![Class diagram](http://i.imgur.com/kZj6sCK.png)

### CommonRegex ###

This class is used as an enum, but there is a small logic behind it. There are 2 static fields (URL, e-mail), which are used frequently, so you can easily check if your string matches an URL or e-mail pattern.

### RegexCache ###

The options are saved in this class for the regex. 

### VerbalExpression ###

This is the class where the logic of the project is. The class uses builder pattern. 

