# Placeholder Function Format Guide

## Simple Function (no args)

### Text Functions

Sluggify: `[[var|slug]]`
-------

<ins>**Description**</ins>: Converts text to lower case; anything but a letter or a digit becomes "_", trimmed from the ends.

**Valid Input Types**: Text (other types passed will be converted to text if possible

**Returns**: Text

**Chaining**: Can be chained.

**Version**: All

**Examples:**
|value|function|returns|
|:---:|:---:|:---:|
| "A text string" | `[[value\|slug]]` | "a_text_string" |
| 1234 | `[[value\|slug]]` | "1234" |
| " more text - is now: coming  " | `[[value\|slug]]` | "more_test___is_now__coming" |



## Function with args

`|replace:from:to`
-------

**Description**: Replaces sub-strings within a string.

**Valid Input Types**: Text (other types passed will be converted to text if possible

**Args:**
|Arg|Expected Type|Description|
|---|---|---|
| from | text | Text to search for |
|  | `[[variable]]` | Variable (with text) |
| to | text | Text to replace with |
|  | `[[variable]]` | Variable (with text) |



> [!NOTE]
> Variable Expansion: variables can be used in place of the `from` and `to` text

**Returns**: Text

**Chaining**: Can be chained.

**Version**: All

**Examples:**
|value|function|returns|
|:---:|:---:|:---:|
| "A text string" <br /> "more" | `[[value\|slug]]` | "a_text_string" |
| 1234 | `[[value\|slug]]` | "1234" |
| " more text - is now: coming  " | `[[value\|slug]]` | "more_test___is_now__coming" |


## Complex functions (repeat/with)