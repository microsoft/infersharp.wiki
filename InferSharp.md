# Overview
With this , dubbed ‘InferSharp,’ we bring the scalable, automated, and
interprocedural memory safety analytics of Infer to the .NET platform.

There are two key intellectual components of this work:
* Support for scalable, interprocedural memory safety analytics of .NET code
* Language-independent interface for representing the SIL (Smallfoot Intermediate Language), the representation of code Infer uses to produce its
analysis.

## Background

Much of the work in the realm of automated bug detection for C# today is largely intraprocedural (meaning, the extent of the context it can analyze is that of a method, as opposed to an interprocedural analysis whose context stretches across different methods) and dependent on developer annotations, particularly for issues such as null pointer detection. For example, [PreFast](https://devblogs.microsoft.com/cppblog/prefast-and-sal-annotations/) detects some instances of null derereference exceptions and memory leaks, but its analysis is purely intraprocedural. Meanwhile, [JetBrains Resharper](https://www.jetbrains.com/help/resharper/Detect_possible_NullReferenceExceptions.html) heavily relies on developer annotations for its memory safety validation. Unlike these well-known tools, [Infer's](https://fbinfer.com/) analysis is interprocedural, automated (meaning, it does not rely on developer annotations), and [scales](https://engineering.fb.com/android/finding-inter-procedural-bugs-at-scale-with-infer-static-analyzer/) effectively on large production codebases by analyzing incremental changes. It uses [Separation Logic](https://cacm.acm.org/magazines/2019/2/234356-separation-logic/fulltext), a program logic for reasoning about manipulations to computer memory, to prove certain memory safety conditions. To do so, it leverages the [Smallfoot](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.63.613&rep=rep1&type=pdf) predicate framework, which is represented in the Smallfoot Intermediate Language ([SIL](https://github.com/facebook/infer/tree/master/infer/src/IR)).

## Language-agnostic representation of SIL

The core problem of enabling Infer to analyze .NET source code is that of translating it to the SIL, the language which Infer analyzes. In the C-language translation pipeline, the abstract syntax tree (AST) is exported to a JSON format, from which type definitions are extracted via the [atdgen library](https://atd.readthedocs.io/en/latest/) and translated to OCaml. In the Java pipeline, an OCaml library known as Javalib is used to extract Java bytecode type definitions and then translated within OCaml. The drawback of this approach is that this methodology introduces language-specific library dependencies which can potentially be complex to surmount; due to the fact that OCaml is a relatively non-mainstream language, it is unlikely to find cross-language parsing libraries even for popular languages such as C# (or any other .NET language), Python or JavaScript. Moreover, atdgen and other functionally-similar libraries lack support for .NET, which prevents us from leveraging any of the prior approaches used in the Java/C-language pipelines for surmounting the OCaml language barrier. Instead, we introduce a language-agnostic JSON serialization of the SIL, coupled with a deserialization package which extracts the SIL data structures in OCaml. The output is then directly consumed by Infer's backend analysis. This representation is comprised of a type environment and a control-flow graph, which are further explained below.

## Type environment

The type environment contains information about all non-primitive data types across the source code, as well as interfaces and abstract classes. This information includes:

    * Instance Fields: Field variables belonging to a type instance.
    * Static Fields: Field variables belonging to the type.
    * Methods: Executable functions or procedures.
    * Superclasses: Classes from which the type derives.

## Control Flow Graph

The control flow graph is is formed from three conceptual components:
     * Procedures: A list of all procedures that are available in the source code to be analyzed. Each procedure also includes the metadata associated with the method, such as name, parameters, return type, and local variables.
     * Nodes/Edges: The nodes of a procedure contain the SIL instructions which comprise it; the edges connecting these nodes denote execution flow of the program.
     * Priority Set: The order in which the procedures should be analyzed. If left empty, the analysis backend will decide on the order.
