# InferSharp Overview
With this , dubbed ‘InferSharp,’ we bring the scalable, automated, and
interprocedural memory safety analytics of Infer to the .NET platform.
# Details of the invention
There are two key intellectual components of this invention:
* Support for scalable, interprocedural memory safety analytics of .NET code
* Language-independent interface for representing the SIL (Smallfoot Intermediate Language), the representation of code Infer uses to produce its
analysis.

## Background

Much of the work in the realm of automated bug detection for C# today is largely intraprocedural (meaning, the extent of the context it can analyze is that of a method, as opposed to an interprocedural analysis whose context stretches across different methods) and dependent on developer annotations, particularly for issues such as null pointer detection. For example, [PreFast](https://devblogs.microsoft.com/cppblog/prefast-and-sal-annotations/) detects some instances of null derereference exceptions and memory leaks, but its analysis is purely intraprocedural. Meanwhile, [JetBrains Resharper](https://www.jetbrains.com/help/resharper/Detect_possible_NullReferenceExceptions.html) heavily relies on developer annotations for its memory safety validation. Unlike these well-known tools, [Infer's](https://fbinfer.com/) analysis is interprocedural, automated (meaning, it does not rely on developer annotations), and [scales](https://engineering.fb.com/android/finding-inter-procedural-bugs-at-scale-with-infer-static-analyzer/) effectively on large production codebases by analyzing incremental changes. It uses [Separation logic](https://cacm.acm.org/magazines/2019/2/234356-separation-logic/fulltext), a program logic for reasoning about manipulations to computer memory, to prove certain memory safety conditions. To do so, it leverages the [Smallfoot](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.63.613&rep=rep1&type=pdf) predicate framework, which is represented in the Smallfoot Intermediate Language ([SIL](https://github.com/facebook/infer/tree/master/infer/src/IR)).
