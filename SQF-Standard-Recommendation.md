# SQF Standard Recommendation

## Basic coding standard
This section of the standard comprises what should be considered the standard coding elements that are required to ensure a high level of technical interoperability between shared SQF code.

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](http://www.ietf.org/rfc/rfc2119.txt).

### 1. Overview
* Files MUST use only UTF-8 without BOM.
* Files SHOULD *either* declare symbols (functions, constants, etc.)
  *or* cause side-effects (e.g. generate output, etc.)
  but SHOULD NOT do both.
* Class names MUST be declared in `StudlyCaps`.
* Method names MUST be declared in `camelCase`.
* Code MUST use 4 spaces for indenting, not tabs.
* There MUST NOT be a hard limit on line length; the soft limit MUST be 120 characters; lines SHOULD be 80 characters or less.
* Constants MUST be declared in all upper case with underscore separators.
* Control structure keywords MUST have one space after them; method and function calls MUST NOT.
* Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.
* Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.

### 2. Files
#### 2.1 File Ending
Every file MUST end with an empty line.

#### 2.2 Character Encoding
SQF code MUST use only UTF-8 without BOM.