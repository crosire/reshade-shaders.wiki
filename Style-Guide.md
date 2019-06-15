* Write in English.

* Optimize for readability, not size - this isn't code-golfing.

* [Use tabs for indentation, spaces for alignment.](https://dmitryfrank.com/articles/indent_with_tabs_align_with_spaces)  
    If you prefer indents to be smaller or larger look instead for a setting in your editor that will alter their display. Most editors use a tab size that is equivalent to 4 spaces. 

* Use [Allman style indentation](http://www.terminally-incoherent.com/blog/2009/04/10/the-only-correct-indent-style/)  
   Allman style is both the most popular worldwide but also among the Reshade shader developers who have submitted their shaders. However if you wish to work on a shader actively maintained by another developer who have not yet seen the light of Allman style, try to leave their style intact as you otherwise might risk angering them. Indentation style is very personal to some developers.

* Keep each line of code to a readable length.

* Do not leave trailing whitespace.

* Use descriptive but short names for variables. Descriptive enough to not leave anyone guessing what it contains, and short enough to be quick to type and so it doesn't bloat the length of a line.  
    Short single character names can be descriptive enough if they are used for the same common and obvious thing throughout the code and their letter hints at what they contain. `c` could be used for color, `i` and `j` are often used as index counters in loops.

    ``` c
    // Bad
    my_var = 2.0; // not descriptive enough
    effect_name_sub_category_alpha_color_variable = 0.5; // too long

    //Good
    color = float3(1.0, 1.0, 1.0); // color contains a color - descriptive and short
    c = float3(0.0, 0.0, 1.0); // might be descriptive enough if used in a obvious way
    ```

* Use CAPITAL names for constants, PascalCase for uniforms and lowercase for variables.  
   This makes optimization easier as math done on constants can be precalculated by the compiler.  
   Uniforms can be used for branching and UI uniforms will also be turned into constants when Performance mode is enabled.  
   Once variables are mixed in however all following calculations have to be done by the shader units.  
   Distinguishing constants, uniforms and variables in this manner thus allows you to better group math done on each to avoid them mixing so precalculation can no longer be used. 

    Do not however change the names of already established settings if at all possible, as past presets for SweetFX and Reshade rely on using the same setting names to maintain compatibility.

* Use swizzles that relate to the content of the variable. `.rgba` for colors, `.xyzw` for coordinates and other things not color-related.

* Comment your code. Not just for others but yourself too - It can help you get back to work on a shader you haven't worked on for a long time and have trouble remembering how works.

* Use spaces around operators, after commas, colons and semicolons, around `{`
  and before `}`.

* Use spaces after flow control keywords like `do`, `for`, `if`, `switch` and `while`

* No spaces after `(`, `[` or before `]`, `)`.

* No spaces after `!`.
  ``` c
  // Good
  if (!le_tired)
    fire(ze_missiles);
  ```

* Floats should contain a `.` and should not end in `f`.\
  ReShade FX is tolerant, but other shading languages can give you errors if you forget the dot or end the float with an `f`.  
  Getting used to this form now could save you trouble in the future.
  ``` c
  // Bad
  color = float3(1f, 1f, 0f);
  alpha = 1;
  scaled_x = 2.0f * x 1.0f;

  // Good
  scaled_x = 2.0 * x + 1.0;

  // Short form is also OK
  scaled_x = 2. * x + 1.;
  ```

* Use empty lines to break up your code into logical paragraphs.

* Use empty lines before and after logical elements like samplers, buffers, textures, UI uniforms, functions and techniques.

* You can give the code the equivalent of headlines to signify new "Chapters" and subheaders by using comments and a little bit of ascii-art like so : 
    ```c
    /*-------------------.
    | :: Header Title :: |
    '-------------------*/

    // :: Smaller Header :: //

     /*-----------------(
    ( :: Fancy Header :: )
     )-----------------*/ 
    ```

* Use the ternary operator (`?:`) for assigning one or two values depending on a condition.  
    Avoid using the ternary operator for more complex expressions. However, do use the ternary operator over `if/else` constructs for simple single line conditionals.

* Use one expression per branch in a ternary operator. This also means that ternary operators should not be nested. Consider using `if/else` constructs in these cases.
  ``` c
  // Bad
  some_condition ? (nested_condition ? nested_something : nested_something_else) : something_else;

  // Good
  if (some_condition)
  {
    nested_condition ? nested_something : nested_something_else;
  }
  else
  {
    something_else;
  }
  ```

* Ternary operator conditionals may be one liners, but if you wish you can multi-line them with indentation like so:
    ```c 
    clipped_colors = any(color > saturate(color)) // any colors whiter than white?
      ? float3(1.0, 0.0, 0.0)                     // display red
      : color;
    ```