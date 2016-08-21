# Extopenscad parser:

## module definition:
	parameter name 
	parameter name = expression
	parameter name ( lambda parameter names ) = expression -- throws away args list wtf?
	parameter default allowed
	no pattern matching

## module call:
	expression
	parameter name = expression
	parameter name ( lambda parameter names ) = expression
	no pattern matching

## function definition:
	function name ( pattern matchers ) = expression

## function application:
	expression ( expressions )

## pattern matcher:
	_ -- the wildcard
	name
	[ pattern matchers ]
	e.g. [_, a, b, [c, [d, _], _]]

# alt parser:
## module definition:
	parameter name
	parameter name = expression
	no pattern matching

## module call:
	expression
	symbol = expression
	expression = expression -- ignores expr before the '='

## function definition:
	parameter name
	parameter name = expression
	no pattern matching

## function application:
	expression ( expressions )
