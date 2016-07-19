Notes for work in progress on Extopenscad:

Big picture:

1. Create a new expression parser that is highly compatible with the current OpenSCAD
language, and parses much more quickly.

1. It should support Extopenscad syntax without sacrificing

1. Provide helpful feedback to the user about compatibility and the 
location and meaning of errors.

TODO:
* Make function call and vector index application work recursively, so that multiple can be chained together. 
* Add ++ operator
* Add ^ operator
* Benchmark new and original expression parsers
* Figure out how to select parser for Extopenscad on the command line and in test site.
* Add more positive tests to suite
* Add negative tests to suite to show invalid syntax fails nicely, e.g. "3 +" or "[1 : 2 : ]"
* Test with interpreter on many files.
