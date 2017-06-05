## Research misc

### Efficiency

[for loops vs foreach](https://blog.gouline.net/kotlin-bits-for-loops-vs-foreach-30548d7472a5)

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

## Misc
 - [Loads of Kotlin libs to learn from](https://github.com/soywiz)
 - [Panda ECS](https://github.com/pandaframework/panda-ecs)
 - [Kotlin style guide](https://github.com/yole/kotlin-style-guide/issues)
