# Reshade Shader Style Guide

* Write in English.

* Optimize for readability - this isn't code-golfing.

* [Use tabs for indentation, spaces for alignment.](https://dmitryfrank.com/articles/indent_with_tabs_align_with_spaces)

* Use [Allman style indentation](http://www.terminally-incoherent.com/blog/2009/04/10/the-only-correct-indent-style/).

* Keep each line of code to a readable length.

* Do not leave trailing whitespace.

* Use spaces around operators, after commas, colons and semicolons, around `{`
  and before `}`.

* No spaces after `(`, `[` or before `]`, `)`.

* No spaces after `!`.

``` c
// Good :
if (!le_tired)
  fire(ze_missiles);
```

* Floats should contain a . and should not in with f

ReShade FX may be tolerant, but other shading languages can give you errors if forget the . or use the f.  
Using . and not using f is the only form that works across all shading languages, so getting used to it now could save you trouble in the future.

Good:  
``` c
scaled_x = 2.0 * x + 1.0;
```

Short form is also good:
``` c
scaled_x = 2. * x + 1.;
```

Bad:
``` c
color = float3(1f,1f,0f);
alpha = 1;
scaled_x = 2.0f * x 1.0f;
```

* Use empty lines to break up your code into logical paragraphs.

* Use empty lines before and after logical elements like samplers, buffers, textures, UI uniforms, functions and techniques

* Avoid the ternary operator (`?:`) except in cases where all expressions are extremely
  trivial. However, do use the ternary operator(`?:`) over `if/then/else/end` constructs
  for single line conditionals.

``` c
# bad
result = if some_condition then something else something_else end

# good
result = some_condition ? something : something_else
```

* Use one expression per branch in a ternary operator. This
  also means that ternary operators must not be nested. Prefer
  `if/else` constructs in these cases.

``` c
# bad
some_condition ? (nested_condition ? nested_something : nested_something_else) : something_else

# good
if some_condition
  nested_condition ? nested_something : nested_something_else
else
  something_else
end
```
* Don't use parentheses around the condition of an `if`.

``` ruby
# bad
if (x > 10)
  # body omitted
end

# good
if x > 10
  # body omitted
end