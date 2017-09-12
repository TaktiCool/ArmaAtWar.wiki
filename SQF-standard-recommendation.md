# SQF Standard Recommendation

## Basic coding standard
This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared SQF code.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

### 1. Overview
* Files MUST use only UTF-8 without BOM.
* Variable names MUST be declared in `camelCase`.
* Method names MUST be declared in `camelCase`.
* Code MUST use 4 spaces for indenting, not tabs.
* There MUST NOT be a hard limit on line length; the soft limit MUST be 120 characters; lines SHOULD be 80 characters or less.
* Constants MUST be declared in all upper case with underscore separators.
* Control structure keywords MUST have one space after them; method and function calls MUST NOT.
* Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.
* Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.

### 2. Folders
All folders SHOULD be named in `StudlyCaps`.

### 3. Files
All files SHOULD be named in `camelCase`.  
All files MUST use the Unix LF (linefeed) line ending.  
All files MUST end with a single line, containing only a single newline (LF) character.  

#### 3.1 Character Encoding
SQF code MUST use only UTF-8 without BOM.  

#### 3.2 Extensions
All SQF files MUST have the `.sqf` extension.  
All Header files MUST have the `.hpp` extension. The only exception is the `config.cpp` file.

#### 3.3 Lines
There MUST NOT be a hard limit on line length.  
The soft limit on line length MUST be 120 characters; automated style checkers MUST warn but MUST NOT error at the soft limit.  
Lines SHOULD NOT be longer than 80 characters; lines longer than that SHOULD be split into multiple subsequent lines of no more than 80 characters each.  
There MUST NOT be trailing whitespace at the end of lines.  
Blank lines MAY be added to improve readability and to indicate related blocks of code except where explicitly forbidden.
There MUST NOT be more than one statement per line.  

#### 3.4 Indenting
Code MUST use an indent of 4 spaces, and MUST NOT use tabs for indenting.  
N.b.: Using only spaces, and not mixing spaces with tabs, helps to avoid problems with diffs, patches, history, and annotations. The use of spaces also makes it easy to insert fine-grained sub-indentation for inter-line alignment.  

### 4. Comments
All comments SHOULD be well-written, clear and meaningful.
All comments MUST be up-to-date.

#### 4.1 Line Comments
Line comments MUST use `//` characters followed by a single space.

#### 4.2 Block comments
Use block comments for formal documentations such as file headers.  
Block comments MUST start in a new line with `/*` followed by a single newline (LF) character.  
Block comments MUST end in a new line with ` */` followed by a single newline (LF) character.  
Each line inside a block comment MUST start with ` *`.

### 5. Variables
All variable names MUST be declared in `camelCase`.

#### 5.1 Global Variables
All global variables MUST start with a prefix followed by the module name, separated by underscores.
Global variables MUST NOT contain the `fnc` prefix if the value is not callable code.  

Example: `PREFIX_Module_variableName`

_For AAW this is done automatically with the GVAR macro._  

Global variables SHOULD NOT be used to pass along information from one function to another. Use arguments instead.

#### 5.2 Private Variables
All private variables MUST start with a single underscore.  
The first occurrence in a file SHOULD be preceded by the `private` command. Exceptions are recursive functions.

To make the code as readable as possible, try to use self-explanatory variable names and avoid using single character variable names.

Example: `_velocity` instead of `_v`

### 6. Functions

#### 6.1 Header

#### 6.2 Arguments

### 7. Operators
Every operator MUST be encapsulated in spaces.

### 8. Loops


### 9. Control Structures
There MUST be one space after the control structure keyword.
There MUST NOT be a space after the opening parenthesis/braces.
There MUST NOT be a space before the closing parenthesis/braces.
The structure body MUST be indented once.
The closing brace MUST be on the next line after the body.

#### 9.1 if, else
An `if` structure looks like the following. Note the placement of parentheses, spaces and brace; and that `else` is on the same line as the closing brace from the earlier body.

```
if (expression) then {
    // if body
} else {
    // else body
};
```

#### 9.2 switch, case
A `switch` structure looks like the following.
The `case` statement MUST be indented once from `switch`.

```
switch (variable) do {
    case 0: {
        hint "First case";
    };
    case 1;
    case 2: {
        hint "Case for 1 and 2";
    };
    default {
        hint "Default case";
    };
};
```

#### 9.3 while
```
while {} do {
};
```

### 10. Macros

### 11. Conclusion
