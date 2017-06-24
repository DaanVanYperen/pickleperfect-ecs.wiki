## Research misc

### Gotcha's 

- kotlin stdlib 1MB on js
- multi-target build isn't that easy yet:
    - [Limitations detailed](https://discuss.kotlinlang.org/t/multitargeting-requires-actual-stdlib-not-just-wrappers/2261/3)
    - [Example multi-backend build (jvm & javascript)](https://github.com/Kotlin/kotlinx.html)  
    - [feedback-questions-about-multitarget-jvm-js-native-projects-libraries/2595](https://discuss.kotlinlang.org/t/feedback-questions-about-multitarget-jvm-js-native-projects-libraries/2595)
- Multi-target Math trick [by using typealias](https://youtrack.jetbrains.com/issue/KT-16175)
 - no reflection and/or metaprogramming support in roadmap for 1.2, as well as DI and serialization. [kotlin docs on js-reflection](https://kotlinlang.org/docs/reference/js-reflection.html)

## Questions
- How can we handle resetting components in kotlin? Code generation?

## Alternatives 
- https://www.scala-js.org/
- https://github.com/jtransc/jtransc (java/kotlin/scala -> javascript, haxe, etc)

## Performance
 - [Loops vs foreach bytecode difference](https://blog.gouline.net/kotlin-bits-for-loops-vs-foreach-30548d7472a5)
 - [Hidden costs PART 1](https://medium.com/@BladeCoder/exploring-kotlins-hidden-costs-part-1-fbb9935d9b62)
 - [Hidden costs PART 2](https://medium.com/@BladeCoder/exploring-kotlins-hidden-costs-part-2-324a4a50b70) 
 - [Hidden costs PART 3](https://medium.com/@BladeCoder/exploring-kotlins-hidden-costs-part-3-3bf6e0dbf0a4)


## Misc
 - [Loads of Kotlin libs to learn from](https://github.com/soywiz)
 - [Panda ECS](https://github.com/pandaframework/panda-ecs)
 - [Kotlin style guide](https://github.com/yole/kotlin-style-guide/issues)
