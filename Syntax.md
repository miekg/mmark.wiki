> WORK IN PROGESS - NOT FINISHED

# Mmark Syntax

This document describe all the syntax elements that can be used in Mmark. Mmark's syntax
is based on the standard Markdown syntax. It adds numerous enhancements to make it suitable
for writing (IETF) Internet Drafts and complete books. It <strike>steals</strike> borrows syntax
elements from [pandoc], [kramdown], [leanpub], [asciidoc], [PHP markdown extra] and [Scholarly
markdown].

[kramdown]: http://http://kramdown.gettalong.org/
[leanpub]: https://leanpub.com/help/manual
[asciidoc]: http://www.methods.co.nz/asciidoc/
[PHP markdown extra]: http://michelf.com/projects/php-markdown/extra/
[pandoc]: http://johnmacfarlane.net/pandoc/
[CommonMark]: http://commonmark.org/
[Scholarly markdown]: http://scholarlymarkdown.com/Scholarly-Markdown-Guide.html

This document is loosely based on the excellent syntax document from kramdown.

In this document we start at the highest level, i.e. the title block and coarse document structure.
From there we zoom in on the smaller parts that make up a document.

## Title Block

A title block contain a document's meta data; title, authors, date and other elements. The elements
that can be specified are copied from the [XML2RFC v2
standard](https://tools.ietf.org/html/rfc7749). More on these below. The complete title block is
specified in [TOML](https://github.com/toml-lang/toml).

The title block itself is entirely prefixed with `%` at the beginning of the line *or* three or more
`%` at the start and end of the block. A minimal title block would look like this:

~~~
% Title = "My Awesome Title"
~~~~

Or

~~~
%%%
Title = "My Awesome Title"
%%%
~~~~

Indentation does not matter, so this is also legal:
~~~
%%%
    Title = "My Awesome Title"
%%%
~~~
Doing so make the title block look good in Github (which does not know how to render such a block).

### Elements of the Title Block

PI:
:   Process Instructions ...

TODO

## Including Files

Including other files can done be with `{{<filename>}}`, if the path of `<filename>` is *not*
absolute, the filename is taken relative to *working directory* of the Mmark process.

There is also special syntax for including (parts of) source code from other files. See
[](#including-code-fragments) for the details.

## Document Divisions

Mmark support three document divisions, front matter, main matter and the back matter. Mmark
automatically starts the front matter for you *if* the document has a title block. Switching
divisions can be done with `{frontmatter}`, `{mainmatter}` and `{backmatter}`. This must be the only
thing on the line.

## Parts

Starting a new part of the document is similar to starting a new section, the syntax reflects that.
A new part is started with `-# PartName`

Specifying a part ID can be done with `-# PartName {#part1}` as is normal for headings
(see [headers](#headers).

## Special Headers and Notes

In some output formats (notably the IETF ones), the abstract is important and typeset differently.
In Mmark you signify it by using the special header syntax: `.# Abtract`. Note that the header name
must be (when lowercased) "abstract". `.# Preface` is another special header that is supported.

If you use a special header and the name is not "Abstract" or "Preface" it is considered a
[note](https://tools.ietf.org/html/rfc7749#section-2.24), a  numberless section.

IDs `{#id}` after the title are supported.

## Headers

Mmark support the standard markdown headers: atx headers and setext.

Mmark supports a nice way for explicitly setting the header ID which is taken from [PHP Markdown
Extra]. If you follow the header text with an opening curly bracket (separated from the
text with a least one space), a hash, the ID and a closing curly bracket, the ID is set on the
header. If you use the trailing hash feature of atx style headers, the header ID has to go after the
trailing hashes. For example:

    Hello        {#id}
    -----

    # Hello      {#id}

    # Hello #    {#id}

If there is no explicit header ID, an ID is generated, this takes the name of header

* lowercases it
* replaces spaces with dashes
* removes any interpunction characters

For instance `# This is a Header!?!?` will become the ID: `this-is-a-header`. If an header solely
consists out of a number, ` # 3`, the implicit header ID, will be prefixed with "section-" and
then the number: `# 3`, becomes `section-3`.

If a header ID already exists, Mmark will add a sequence number, starting with `-1`. For example
a second header: `# 3` will become `section-3-1`.

## Paragraphs

Paragraphs are the most used block-level elements. One or more consecutive lines of text are
interpreted as one paragraph. The first line of a paragraph may be indented up to three spaces, the
other lines can have any amount of indentation.

You can separate two consecutive paragraphs from each other by using one or more blank lines. Notice
that a line break in the source does not mean a line break in the output. If you want to have an
explicit line break you need to end a line with two or more spaces or two backslashes. Note,
however, that a line break on the last text line of a paragraph is not possible.

## Captions

Mmark supports caption below tables [](#tables), codeblocks [](#code-blocks) and [](block-quotes).
Each of the elements has their own caption string: `Table:`, `Figure:` and `Quote:` respectively.
For a table:

~~~
     Name    | Age
     --------|-----:
     Bob     | 27
     Alice   | 23
     Table: This is the table caption.
~~~

Or for a code block:

     ~~~ go
     func getTrue() bool {
         return true
     }
     ~~~
     Figure: This is a caption for a code block.

And for a quote:

     > Ability is nothing without opportunity.
     Quote: https://example.com -- Napoleon Bonaparte

Where the quote will be attributed to Napoleon Bonaparte, pointing to the URL.
The string ` -- ` is important here, as it separates to two parts.

## Comments

HTML comments are detected and copied to the final output form. There is one exception.
*If* a comments has the following structure: `<!--  Miek Gieben -- really? -->`, i.e. two strings
separated with ` -- `, this will be converted to a `cref` with the `source` attribute set to "Miek
Gieben" and the comment text set to "really?".

## Blockquotes

A blockquote is started using the `>` marker followed by an optional space and the content of the
blockquote. The marker itself may be indented up to three spaces. All following lines, whether they
are started with the blockquote marker or just contain text, belong to the blockquote.

The contents of a blockquote are block-level elements. This means that if you are just using text as
content that it will be wrapped in a paragraph. For example, the following gives you one blockquote
with two paragraphs in it:

    > This is a blockquote.
    >     on multiple lines
    that may be lazy.
    >
    > This is the second paragraph.

Since the contents of a blockquote are block-level elements, you can nest blockquotes and use other
block-level elements:

    > This is a paragraph.
    >
    > > A nested blockquote.
    >
    > ## Headers work
    >
    > * lists too
    >
    > and all other block-level elements

Note that the first space character after the `>` marker does *not* count when counting spaces for
the indentation of the block-level elements inside the blockquote! So [code blocks](#code-blocks)
will have to be indented with five spaces, like this:

    > A code block:
    >
    >     func main() {}

### Captions

Directly below a quote block you may specify a "caption" which adds attribution to the above quote.

     > Ability is nothing without opportunity.
     Quote: https://example.com -- Napoleon Bonaparte

Where the quote will be attributed to Napoleon Bonaparte, pointing to the URL. The string ` -- ` is
important here, as it separates to two parts. A `Quote:` without a string containing ` -- ` is
ignored (currently - this may change in the future).

## Asides

Any text prefixed with `A>` will become an
[aside](https://developer.mozilla.org/en/docs/Web/HTML/Element/aside).

## Code Blocks

Code blocks can be used to represent verbatim text like markup, HTML or a program fragment.

### Standard Code Blocks

A code block can be started by using four spaces and then the text of the code block. All
following lines containing text must be indented by four spaces as well.
The indentation is stripped from each line of the code block.

Note that consecutive code blocks that are only separate by are merged together into one code block:

        Here comes some code

        This text belongs to the same code block.

If you want to have one code block directly after another one, just put a comment in between:

        Here comes some code
    <!-- nope -->
        This one is separate.

### Fenced Code Blocks

Mmark also supports an alternative syntax for code blocks which does not use indented blocks but
delimiting lines. The starting line needs to begin with three or more tilde characters (`~`) and the
closing line needs to have at least the number of tildes the starting line has. Everything between
is taken literally as with the other syntax but there is no need for indenting the text. For
example:

    ~~~~~~~~
    Here comes some code.
    ~~~~~~~~

If you need lines of tildes in such a code block, just start the code block with more tildes. For
example:

    ~~~~~~~~~~~~
    ~~~~~~~
    code with tildes
    ~~~~~~~~
    ~~~~~~~~~~~~~~~~~~

### Language of Code Blocks

    ~~~ ruby
    def what?
      42
    end
    ~~~

### Captions

Figure:

### Callouts

In codeblocks you can use the syntax angle bracket - number - angle bracket: `<number>` to create
a callout. Such callouts can be referenced in the text after the code block. An example, where
we first create a code block with 2 callouts and then reference the callouts in the text:

~~~
{callout="yes"}
    Code  <1>
    More  <1>
    Not a callout \<3>

As you can see in <1> but not in \<1>. There is no <3>.
~~~
This would be rendered:

~~~
     Code <1>
     Code <2>
     Not a callout <3>

As you can see in (1, 2) but not in <1>. There is no <3>.
~~~

You can escape a callout with a backslash. The backslash will be removed in the output (both in
source code and text). The callout identifiers will be *remembered* until the next code block.

Note that callouts are only detected with the [IAL](#inline-attribute-lists)
`{callout="yes"}` or any other non-empty value is defined before the code block.

Using callouts in source code examples will lead to code examples that do not compile.
To fix this the callout needs to be placed in a comment, but then your source show useless empty comments.
To fix this Mmark can optionally detect (and remove!) the comment from the callout, leaving your
example pristine. This can be enabled using the [IAL](#inline-attribute-lists): `{callout="//"}`.
The allowed comment patterns are `//`, `#`, `/*`, `%`, `;`.

Prefixing code with a string on each line is possible with the IAL `prefix`:

~~~
{prefix="S: "}
line1
line2
~~~
Results in
~~~
S: line1
S: line2
~~~

### Including code fragments

This borrows from the Go present tool, which got its inspiration from the Sam editor. The syntax
used in Mmark was gleaned from leanpub, but the syntax presented here is more powerful than the one
used by leanpub.

Using the syntax: `<{{code/hello.c}}[address]`, the file `code/hello.c` will be included into the
document as a code block. With `[address]` you can describe what the line number you want
to include. The address syntax is described in <https://godoc.org/golang.org/x/tools/present/>, the
OMIT keyword in the code also works.

Including a code snippet will look like this:

~~~
<{{test.go}}[/START OMIT/,/END OMIT/]
~~~

Where `test.go` looks like this:

``` go
tedious_code = boring_function()
// START OMIT
interesting_code = fascinating_function()
// END OMIT
```

Captioning works as well:

~~~
<{{test.go}}[/START OMIT/,/END OMIT/]
Figure: A sample function.
~~~

And the entire "address" may be omitted: `<{{test.go}}`. This includes the entire file.

The `prefix` IAL can be used:

~~~
{prefix="S: "}
<{{test.go}}
~~~

Will cause `test.go` to be included with each line being prefixed with `S: `.

## Figures and Subfigures

Any paragraph prefix with `F>` will wrap all images and
code in a single figure.


## Lists

Mmark provides syntax elements for creating ordered and unordered lists as well as definition
lists.

### Ordered and Unordered lists

Both ordered and unordered lists follow the same rules.

A list is started with a list marker (in case of unordered lists one of `+`, `-` or `*` -- you can
mix them -- and in case of ordered lists a number followed by a period) followed by one tab or at
least one space, optionally followed by an [IAL](#inline-attribute-lists) that should be applied to
the list item and then the first part of the content of the list item. The leading tabs or spaces
are stripped away from this first line of content to allow for a nice alignment with the following
content of a list item (see below). All following list items with the same marker type (unordered or
ordered) are put into the same list. The numbers used for ordered lists are irrelevant, an ordered
list always starts at 1.

The following gives you an unordered list and an ordered list:

    * kram
    + down
    - now

    1. kram
    2. down
    3. now


Since the content of a list item can contain block-level elements, you can do the following:

    *   First item

        A second paragraph

        * nested list

        > blockquote

    *   Second item

If you want to start a paragraph with something that looks like a list item marker, you need to
escape it. This is done by escaping the period in an ordered list or the list item marker in an
unordered list:

    1984\. It was great
    \- others say that, too!

## Example lists

An example lists is a document wide list that is subsequently numbered throughout the document. This
is the example list syntax [from
pandoc](http://johnmacfarlane.net/pandoc/README.html#extension-example_lists). References to example
lists work as well.

An example list is started when the identifier is the first word on a line:

    (@lista)  This is the start of an example list.

Note there must be two spaces after the identifier and the text of the list item.
You can then reference the list with `(@lista`).

    (@lista)  This is another list item.

Every time you reference a list it will point to the last list item, for example:

    (@good)  This is a good example.

    As (@good) illustrates

    (@good)  Another example.

    As (@good) also illustrates

Outputs:

    (1)  This is a good example.

    As (1) illustrates

    (2)  Another example.

    As (2) also illustrates

### Definition Lists

Definition lists allow you to assign one definition to one term. (Multiple definitions and
terms is not supported, yet).

A definition list is started when a normal paragraph is followed by a line with a definition marker
(a colon which may be optionally indented up to three spaces), then at least one space.
The line with the definition marker may optionally be
separated from the preceding paragraph by a blank line. The leading tabs or spaces are stripped away
from this first line of the definition to allow for a nice alignment with the following definition
content. Each line of the preceding paragraph is taken to be a term and the lines separately parsed
as span-level elements.

The following is a simple definition list:

    Mmark
    : A Markdown-superset converter

    Black Friday
    :     Another Markdown-superset converter

The column number of the first non-space character which appears after a definition marker on the
same line specifies the indentation that has to be used for the following lines of the definition.
If there is no such character, the indentation that needs to be used is four spaces or one tab.
Indented lines may be followed by lines containing text with any amount of indentation due to [line
wrapping](#line-wrapping). Note, however, that in addition to the rules outlined in the section
about line wrapping, a list item also ends when a line with another definition marker is encountered.

The indentation is stripped from the definition and it (note that the definition naturally also
contains the content of the line with the definition marker) is processed as text containing block
level elements. If there is more than one definition, all other definition markers for the term may
be indented up to three spaces or the number of spaces used for the indentation of the last
definition minus one, whichever number is smaller. For example:

    definition term 1
    definition term 2
    : This is the first line. Since the first non-space characters appears in
    column 3, all other lines have to be indented 2 spaces (or lazy syntax may
      be used after an indented line). This tells kramdown that the lines
      belong to the definition.
    :       This is the another definition for the same term. It uses a
            different number of spaces for indentation which is okay but
            should generally be avoided.
       : The definition marker is indented 3 spaces which is allowed but
         should also be avoided.

So, while the above is possible and creates a definition list with two terms and three definitions
for them, it is not advised to use different (definition marker and definition) indents in the same
definition list as well as lazy indentation!

The definition for a term is made up of text and/or block-level elements. If a definition is *not*
preceded by a blank line, the first part of the definition will just be text if it would be a
paragraph otherwise:

    definition term
    : This definition will just be text because it would normally be a
      paragraph and the there is no preceding blank line.

    4spaces!  > although the definition contains other block-level elements

    : This definition *will* be a paragraph since it is preceded by a
      blank line.

The rules about having any block-level element as first element in a list item also apply to a
definition.

## Tables

Sometimes one wants to include simple tabular data in a Mmark document for which using a
full-blown HTML table is just too much. Mmark supports this with a simple syntax for ASCII
tables.

Tables can be created with or without a leading pipe character: If the first line of a table
contains a pipe character at the start of the line (optionally indented up to three spaces), then
all leading pipe characters (i.e. pipe characters that are only preceded by whitespace) are ignored
on all table lines. Otherwise they are not ignored and count when dividing a table line into table
cells.

There are four different line types that can be used in a table:

* *Table rows* define the content of a table.

  A table row is any line that contains at least one pipe character and is not identified as any
  other type of table line! The table row is divided into individual table cells by pipe characters.
  An optional trailing pipe character is ignored. Note that literal pipe characters need to be
  escaped *except* if they occur in code spans or HTML `<code>` elements!

  Header rows, footer rows and normal rows are all done using these table rows. Table cells can only
  contain a single line of text, no multi-line text is supported. The text of a table cell is parsed
  as span-level elements.

  Here are some example table rows:

      | First cell|Second cell|Third cell
      | First | Second | Third |

      First | Second | | Fourth |

* *Separator lines* are used to split the table body into multiple body parts.

  A separator line is any line that contains only pipes, dashes, pluses, colons and spaces and which
  contains at least one dash and one pipe character. The pipe and plus characters can be used to
  visually separate columns although this is not needed. Multiple separator lines after another are
  treated as one separator line.

  Here are some example separator lines:

      |----+----|
      +----|----+
      |---------|
      |-
      | :-----: |
      -|-

* The first separator line after at least one table row is treated specially, namely as *header
  separator line*. It is used to demarcate header rows from normal table rows and/or to set column
  alignments. All table rows above the header separator line are considered to be header rows.

  The header separator line can be specially formatted to contain column alignment definitions: An
  alignment definition consists of an optional space followed by an optional colon, one or more
  dashes, an optional colon and another optional space. The colons of an alignment definition are
  used to set the alignment of a column: if there are no colons, the column uses the default
  alignment, if there is a colon only before the dashes, the column is left aligned, if there are
  colons before and after the dashes, the column is center aligned and if there is only a colon
  after the dashes, the column is right aligned. Each alignment definition sets the alignment for
  one column, the first alignment definition for the first column, the second alignment definition
  for the second column and so on.

  Here are some example header separator lines with alignment definitions:

      |---+---+---|
      + :-: |:------| ---:|
      | :-: :- -: -
      :-: | :-

* A *footer separator line* is used to demarcate footer rows from normal table rows. All table rows
  below the footer separator line are considered to be footer rows.

  A footer separator line is like a normal separator line except that dashes are replaced by equal
  signs. A footer separator line may only appear once in a table. If multiple footer separator lines
  are used in one table, only the last is treated as footer separator line, all others are treated
  as normal separator lines. Normal separator lines that are used after the footer separator line
  are ignored.

  Here are some example footer separator lines:

      |====+====|
      +====|====+
      |=========|
      |=

Trailing spaces or tabs are ignored in all cases. To simplify table creation and maintenance,
header, footer and normal separator lines need not specify the same number of columns as table rows;
even `|-` and `|=` are a valid separators.

Given the above components, a table is specified by

* an optional separator line,
* optionally followed by zero, one or more table rows followed by a header separator line,
* one or more table rows, optionally interspersed with separator lines,
* optionally followed by a footer separator line and zero, one or more table rows and
* an optional trailing separator line.

Also note

* that the first line of a table must not have more than three spaces of indentation before the
  first non-space character,
* that each line of a table needs to have at least one not escaped pipe character so that kramdown
  recognizes it as a line belonging to the table and
* that tables have to start and end on [block boundaries](#block-boundaries)!

> The table syntax differs from the one used in [PHP Markdown Extra] as follows:
>
> * kramdown tables do not need to have a table header.
> * kramdown tables can be structured using separator lines.
> * kramdown tables can contain a table footer.
> * kramdown tables need to be separated from other block-level elements.
{: .markdown-difference}

Here is an example for a kramdown table with a table header row, two table bodies and a table footer
row:

    |-----------------+------------+-----------------+----------------|
    | Default aligned |Left aligned| Center aligned  | Right aligned  |
    |-----------------|:-----------|:---------------:|---------------:|
    | First body part |Second cell | Third cell      | fourth cell    |
    | Second line     |foo         | **strong**      | baz            |
    | Third line      |quux        | baz             | bar            |
    |-----------------+------------+-----------------+----------------|
    | Second body     |            |                 |                |
    | 2 line          |            |                 |                |
    |=================+============+=================+================|
    | Footer row      |            |                 |                |
    |-----------------+------------+-----------------+----------------|

The above example table is rather time-consuming to create without the help of an ASCII table
editor. However, the table syntax is flexible and the above table could also be written like this:

    |---
    | Default aligned | Left aligned | Center aligned | Right aligned
    |-|:-|:-:|-:
    | First body part | Second cell | Third cell | fourth cell
    | Second line |foo | **strong** | baz
    | Third line |quux | baz | bar
    |---
    | Second body
    | 2 line
    |===
    | Footer row


## Horizontal Rules

Not supported by Mmark as of yet.

## Math Blocks

use `$$` as the delimiter. If the math is part of a paragraph it will
be displayed in line, if the entire paragraph consists out of math it considered display
math. No attempt is made to parse what is between the `$$`.

## HTML/XML Blocks

An HTML block is potentially started if a line is encountered that begins with a non-span-level HTML
tag or a general XML tag (opening or closing) which may be indented up to three spaces.

The following HTML tags count as span-level HTML tags and *won't* start an HTML block if found at
the beginning of an HTML block line:

    a abbr acronym b big bdo br button cite code del dfn em i img input
    ins kbd label option q rb rbc rp rt rtc ruby samp select small span
    strong sub sup textarea tt var

Further parsing of a found start tag depends on the tag and in which of three possible ways its
content is parsed:

* Parse as raw HTML block: If the HTML/XML tag content should be handled as raw HTML, then only
  HTML/XML tags are parsed from this point onwards and text is handled as raw, unparsed text until
  the matching end tag is found or until the end of the document. Each found tag will be parsed as
  raw HTML again. However, if a tag has a `markdown` attribute, this attribute controls parsing of
  this one tag (see below).

  Note that the parser basically supports only correct XHTML! However, there are some exceptions.
  For example, attributes without values (i.e. boolean attributes) are also supported and elements
  without content like `<hr />` can be written as `<hr>`. If an invalid closing tag is found, it is
  ignored.

* Parse as block-level elements: If the HTML/XML tag content should be parsed as text containing
  block-level elements, the remaining text on the line will be parsed by the block-level parser as
  if it appears on a separate line (**Caution**: This also means that if the line consists of the
  start tag, text and the end tag, the end tag will not be found!). All following lines are parsed
  as block-level elements until an HTML block line with the matching end tag is found or until the
  end of the document.

* Parse as span-level elements: If the HTML/XML tag content should be parsed as text containing span
  level elements, then all text until the *next* matching end tag or until the end of the document
  will be the content of the tag and will later be parsed by the span-level parser. This also means
  that if the matching end tag is inside what appears to be a code span, it is still used!

If there is text after an end tag, it will be parsed as if it appears on a separate line except when
inside a raw HTML block.

Also, if an invalid closing tag is found, it is ignored.

Note that all HTML tag and attribute names are converted to lowercase!

### XML References

Any XML reference fragment included *before* the back matter, can be used as a citation reference.
The syntax of the XML is defined in [RFC 7749](https://tools.ietf.org/html/rfc7749#section-2.30).
The `anchor` defined can be used in the citation, in the example below that would be `[@pandoc]`.

~~~
<reference anchor='pandoc' target='http://johnmacfarlane.net/pandoc/'>
    <front>
        <title>Pandoc, a universal document converter</title>
        <author initials='J.' surname='MacFarlane' fullname='John MacFarlane'>
            <organization>University of California, Berkeley</organization>
            <address>
                <email>jgm@berkeley.edu</email>
                <uri>http://johnmacfarlane.net/</uri>
            </address>
        </author>
        <date year='2006' />
    </front>
</reference>
~~~


## Indices

Defining indices allows you to create an index. The define an index use the `(((item, subitem)))`
syntax. To make `item` primary, use an `!`: `(((!item, subitem)))`. Just `(((item)))` is allowed as
well.

## Citations

Mmark uses the citation syntax from Pandoc: `[@RFC2535 p. 23]`, the citation can either be
informative (default) or normative, this can be indicated by using the `?` or `!` modifier:
`[@!RFC2535]`. Use `[-@RFC1000]` to add the citation to the references, but suppress the output in
the document.

The "highest" modifier seen determines the final type, i.e. once a citation is declared normative it
will stay normative, but informative one will be "upgraded" to normative.

If you reference an RFC or I-D the reference will be added automatically.

For I-Ds you may want to add a draft sequence number, which can be done as such: `[@?I-D.blah#06]`.
If you reference an I-D *without* a sequence number it will create a reference to the *last* I-D in
citation index.

Once a citation has been defined (i.e. the reference anchor is known to Mmark) you can use
`@RFC2535` as a shortcut for the citation.

If you have (other) references that are not automatically added, you can include the raw XML in the
document (before the `{backmatter}`). Also see [](#xml-references).

## Short References

Internal references use the syntax `[](#id)`, usually the need for the title within the brackets is
not needed, so Mmark has the shorter syntax `(#id)` to cross reference in the document.

Example:

    My header {#header}

    Lorem ipsum dolor sit amet, at ultricies ...
    See Section (#header).


# Text Markup

These elements are all span-level elements and used inside block-level elements to markup text
fragments. For example, one can easily create links or apply emphasis to certain text parts.

Note that empty span-level elements are not converted to empty HTML tags but are copied as-is to the
output.

## Strikethrough

Use two tildes to make mark text that should be crossed out: `~~crossed out text~~`.

## Super- and subscript

For superscript use `^` and for subscripts use `~`. For example:

         H~2~O is a liquid. 2^10^ is 1024.

Inside a super- or subscript you must escape spaces. Thus, if you want the letter P with 'a cat' in
subscripts, use `P~a\ cat~`, not `P~a cat~`.

## Links and Images

Three types of links are supported: automatic links, inline links and reference links.

### Automatic Links

This is the easiest one to create: Just surround a web address or an email address with angle
brackets and the address will be turned into a proper link. The address will be used as link target
and as link text. For example:

    Information can be found on the <http://example.com> homepage.
    You can also mail me: <mailto:me@example.com>

It is not possible to specify a different link text using automatic links, use the other link types
for this.

Mmark takes this one step further a link ala `https://example.com` will be detected as well even
without any angle brackets.


### Inline Links

As the wording suggests, inline links provide all information inline in the text flow. Reference
style links only provide the link text in the text flow and everything else is defined
elsewhere. This also allows you to reuse link definitions.

An inline style link can be created by surrounding the link text with square brackets, followed
immediately by the link URL (and an optional title in single or double quotes preceded by at least
one space) in normal parentheses. For example:

    This is [a link](http://rubyforge.org) to a page.
    A [link](../test "local URI") can also have a title.
    And [spaces](link with spaces.html)!

Notes:

* The link text is treated like normal span-level text and therefore is parsed and converted.
  However, if you use square brackets within the link text, you have to either properly nest them or
  to escape them. It is not possible to create nested links!

  The link text may also be omitted, e.g. for creating link anchors.

* The link URL has to contain properly nested parentheses if no title is specified, or the link URL
  must be contained in angle brackets (incorrectly nested parentheses are allowed).

* The link title may not contain its delimiters and may not be empty.

### Reference Links

To create a reference style link, you need to surround the link text with square brackets (as with
inline links), followed by optional spaces/tabs/line breaks and then optionally followed with
another set of square brackets with the link identifier in them. A link identifier may not contain a
closing bracket and, when specified in a link definition, newline characters; it is also not case
sensitive, line breaks and tabs are converted to spaces and multiple spaces are compressed into one.
For example:

    This is a [reference style link][linkid] to a page. And [this]
    [linkid] is also a link. As is [this][] and [THIS].

If you don't specify a link identifier (i.e. only use empty square brackets) or completely omit the
second pair of square brackets, the link text is converted to a valid link identifier by removing
all invalid characters and inserting spaces for line breaks. If there is a link definition found for
the link identifier, a link will be created. Otherwise the text is not converted to a link.

### Link Definitions

The link definition can be put anywhere in the document. It does not appear in the output. A link
definition looks like this:

    [linkid]: http://www.example.com/ "Optional Title"

> Link definitions are, despite being described here, non-content block-level elements.
{: .information}

The link definition has the following structure:

* The link identifier in square brackets, optionally indented up to three spaces,
* then a colon and one or more optional spaces/tabs,
* then the link URL which must contain at least one non-space character, or a left angle bracket,
  the link URL and a right angle bracket,
* then optionally the title in single or double quotes, separated from the link URL by one or more
  spaces or on the next line by itself indented any number of spaces/tabs.

> The original Markdown syntax also allowed the title to be specified in parenthesis. This is not
> allowed for consistency with the inline title.
{: .markdown-difference}

If you have some text that looks like a link definition but should really be a link and some text,
you can escape the colon after the link identifier:

    The next paragraph contains a link and some text.

    [Room 100]\: There you should find everything you need!

    [Room 100]: link_to_room_100.html

### Images

Images can be specified via a syntax that is similar to the one used by links. The difference is
that you have to use an exclamation mark before the first square bracket and that the link text of a
normal link becomes the alternative text of the image link. As with normal links, image links can be
written inline or reference style. For example:

    Here comes a ![smiley](../images/smiley.png)! And here
    ![too](../images/other.png 'Title text'). Or ![here].
    With empty alt text ![](see.jpg)

The link definition for images is exactly the same as the link definition for normal links. Since
additional attributes can be added via span and block IALs, it is possible, for example, to specify
image width and height:

    Here is an inline ![smiley](smiley.png){:height="36px" width="36px"}.

    And here is a referenced ![smile]

    [smile]: smile.png
    {: height="36px" width="36px"}

## Emphasis

Mmark supports two types of emphasis: light and strong emphasis. Text parts that are surrounded
with single asterisks `*` or underscores `_` are treated as text with light emphasis, text parts
surrounded with two asterisks or underscores are treated as text with strong emphasis. Surrounded
means that the starting delimiter must not be followed by a space and that the stopping delimiter
must not be preceded by a space.

Here is an example for text with light and strong emphasis:

    *some text*
    _some text_
    **some text**
    __some text__

The asterisk form is also allowed within a single word:

    This is un*believe*able! This d_oe_s not work!

## Code Spans

This is the span-level equivalent of the [code block](#code-blocks) element. You can markup a text
part as code span by surrounding it with backticks `` ` ``. For example:

    Use `<html>` tags for this.

Note that all special characters in a code span are treated correctly. For example, when a code span
is converted to HTML, the characters `<`, `>` and `&` are substituted by their respective HTML
counterparts.

To include a literal backtick in a code span, you need to use two or more backticks as delimiters.
You can insert one optional space after the starting and before the ending delimiter (these spaces
are not used in the output). For example:

    Here is a literal `` ` `` backtick.

## BCP 14/RFC 2119 Keywords

If an RFC 2119 word is found enclosed in `**` it will be rendered
as an `<bcp14>` element: i.e. `**MUST**` becomes `<bcp14>MUST</bcp14>`.

## HTML Spans

HTML tags cannot only be used on the block-level but also on the span-level. Span-level HTML tags
can only be used inside one block-level element, it is not possible to use a start tag in one block
level element and the end tag in another. If it looks like a syntactically correct HTML tag-pair
Mmark will leave it alone. Note that for XML output the tags and anything inside are stripped
from the output.

## Footnotes

Footnotes in kramdown are similar to reference style links and link definitions. You need to place
the footnote marker in the correct position in the text and the actual footnote content can be
defined anywhere in the document.

More exactly, a footnote marker can be created by placing the footnote name in square brackets.
The footnote name has to start with a caret (`^`), followed by a word character or a digit and then
optionally followed by other word characters, digits or dashes. For example:

    This is some text.[^1]. Other text.[^footnote].

Footnote markers with the same name will link to the same footnote definition. The actual naming of
a footnote does not matter since the numbering of footnotes is controlled via the position of the
footnote markers in the document (the first found footnote marker will get the number 1, the second
new footnote marker the number 2 and so on). If there is a footnote definition found for the
identifier, a footnote will be created. Otherwise the footnote marker is not converted to a footnote
link. Also note that all attributes set via a span IAL are ignored for a footnote marker!

A footnote definition is used to define the content of a footnote and has the following structure:

* The footnote name in square brackets, optionally indented up to three spaces,
* then a colon and one or more optional spaces,
* then the text of the footnote
* and optionally more text on the following lines which have to follow the syntax for [standard code
  blocks](#standard-code-blocks) (the leading four spaces/one tab are naturally stripped from the
  text)

> Footnote definitions are, despite being described here, non-content block-level elements.
{: .information}

The whole footnote content is treated like block-level text and can therefore contain any valid
block-level element (also, any block-level element can be the first element). If you want to have a
code block as first element, note that all leading spaces/tabs on the first line are stripped away.
Here are some example footnote definitions:

    [^1]: Some *crazy* footnote definition.

    [^footnote]:
        > Blockquotes can be in a footnote.

            as well as code blocks

        or, naturally, simple paragraphs.

    [^other-note]:       no code block here (spaces are stripped away)

    [^codeblock-note]:
            this is now a code block (8 spaces indentation)

It does not matter where you put a footnote definition in a kramdown document; the content of all
referenced footnote definitions will be placed at the end of the kramdown document. Not referenced
footnote definitions are ignored. If more than one footnote definitions have the same footnote name,
all footnote definitions but the last are ignored.

## Abbreviations

See <https://michelf.ca/projects/php-markdown/extra/#abbr>, any text defined by:

    *[HTML]: Hyper Text Markup Language

Allows you to use HTML in the document and it will be expanded to `<abbr title="Hyper Text Markup
Language">HTML</abbr>`. If you need text that looks like an abbreviation, but isn't, escape the
colon:

    *[HTML]\: HyperTextMarkupLanguage

## Inline Attribute Lists

This block-level element is used to attach attributes to another block-level element. An IAL
has to be put directly before a block-level element of which the attributes should be attached.
The full syntax is: `{#id .class key="value"}`. Values may be omitted `{.class}` is valid
as well. IAL are processed for the following elements:

* Tables
* Code Blocks and Fenced Code Blocks
* Lists
* Headers
* Images
* Quotes

For all other elements they are ignored, but not discarded. This means they will be applied to the
next element that *does* use the IALs!

Here are some examples for IALs:

    {title="The blockquote title"}
    {#myid}
    > A blockquote with a title

    {.go}
        Some code here

# Bugs

*  Citations must be included in the text before the `{backmatter}` starts. Otherwise they are not available in the appendix.
*  Inline Attribute Lists must be given *before* the block element.
*  Multiple terms and definitions are not supported in definition lists.
