Notes for work in progress on Extopenscad:

The goal of this fork is to produce a parser and interpreter(s)
that are highly performant, 100% (99.99?) syntax compatible with OpenSCAD,
and helpful to the user.

Over time, the interoperability between ExtOpenscad and OpenSCAD will
Be supported by bi-directional translation (a transpiler)
between Haskell and OpenSCAD, and by mixing files from both languages
by importing one into the other.

## Big picture:

1. Create a new expression parser that is highly compatible with the current OpenSCAD
language, and parses much more quickly.

1. Create a new statement parser, faster, helpful, and able to parse 99.99% of real world OpenSCAD files. See notes below for exceptions.

1. Support additional Extopenscad syntax without sacrificing OpenSCAD compatibility.

1. Provide helpful feedback to the user about compatibility and the 
location and meaning of errors.

1. Have the interpreter describe what it will not render, unimplemented features.

1. Write an interpreter that will convert OpenSCAD into concise Haskell ImplicitCAD source code.

1. Give the user the ability to make unimplemented features in their source a fatal error.

1. Create a renderer that will produce valid but not necessarily pretty OpenSCAD code
From an ExtOpenscad source or a Haskell source.

1. Consider an AST optimization pass, if there are potential performance benefits.

## TODO:
* Build a test suite to compile input files, save the output in several formats and allow a comparison with a set of expected results.
* Fix function evaluation.
* Modify the parser test suite to select parser based on command line flags, and to run both by default.
* Finish writing the new statement parser
  * Allow patterns using data Pattern in function calls, assignment, for statements
* Implement include and use syntax, but not at the lexical level. See note below.
* Add more positive tests to expression suite
* Add negative tests to suite to show invalid syntax fails nicely, e.g. "3 +" or "[1 : 2 : ]"
* Leverage the huge number of tests in the OpenSCAD project
  * Test using the OpenSCAD test suite that produces echo output to show expressions are working.
* Add list comprehension syntax and add support in the interpreter.
* Check operator precedence and associativity more thoroughly.
* Look at error messages generated for different types of syntax errors and try to make them more helpful. 
* Add warning messages for lint-like checking. For example, multiple extraneous commas may be parsed
As correct, as per OpenSCAD, but it is probably a typo, so issue a warning message. Same with empty 
statements in some contexts, especially extraneous commas and childless for loops.

## DONE
* Modify interpreter to return a sequence of messages with metadata instead of printing to stdout.
* Benchmark both the new and original parsers
* Enable user to choose which parser to use on the command line of ExtOpenscad.
* Pass child statements, lazily evaluated and unevaluated, to vararg modules to enable the module to control how the children are bound to variables and how many times they are repeated.
* Make a for module, allowing list comprehension, nested loops in a single statement
* Make function call and vector index application work recursively, so that multiple can be chained together. 
* Add ++ operator
* Add ^ operator
* the expression parser handles most OpenSCAD syntax, including let expression, list generation, vectors.
* Make an echo module to behave more like OpenSCAD's echo.

## Notes

The various [syntaxes of formal parameters and arguments](syntaxes of formal parameters and arguments).

Links to OpenSCAD automated testing examples:

https://github.com/openscad/openscad/blob/master/tests/CMakeLists.txt#L1559

https://github.com/openscad/openscad/blob/master/tests/regression/echotest/norm-tests-expected.echo

https://github.com/openscad/openscad/blob/master/testdata/scad/misc/vector-values.scad

## Features to add/resolve

* OpenSCAD allows defaults on parameters of functions.

* ExtOpenscad allows passing of lambda expressions as named arguments to modules and maybe to functions.

* Create levels and types of feedback: error, warning, advice. Or incompatibility, 

* include and use are performed at the lexical level in OpenSCAD. This would be a lot of messy work in Haskell.
 Parsing include/use at the lexical level allows one to do interesting things that most people wouldn't think of doing, and most would regret doing. Therefore, as a deliberate break from compatibility with OpenSCAD, these features will be statement-level syntax, not lexical

## File-based regression test

* Run all input files in each mode: Orig parser, Alt parser, Alt parser + OpenSCAD compatibility.

* tests
  * testdata
  * baseline
    * orig
    * alt
    * altcompat
      * stdout
      * stlbin
      * png2
      * png3
      * scad2
      * scad3
      * svg
      * obj
      * gcode
   * testoutput