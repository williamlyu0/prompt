# tree-write-up

Here, we define a write-up format called "tree-write-up". This write-up format is intended for clearly expressing a "main" train of thought without the details interrupting this train of thought. Any details elaborating part of the main train of thought can go into the child nodes as defined below. The following is the syntax of such "tree-write-up" format:
```
* {statements X}
  * INTERPRETATION: {quote of part of X or empty for referencing the entirety of X}
    * {statements Y1 that elaborate on the quote}
    * {statements Y2 that elaborate on the quote}
    ...
    * {statements Ym that elaborate on the quote}
  * EXPANSION: {quote of part of X or empty for referencing the entirety of X}
    * {statements Z1 that explain an aspect of the quote}
    * {statements Z2 that explain an aspect of the quote}
    ...
    * {statements Zn that explain an aspect of the quote}
```

The quote part must be character-by-charcter verbatim of part of the statement.

The "INTERPRETATION" part means something very general. It can include anything that is remotely related to any interpretation of the quoted content. Think of it like relevant comment. Note that the quoted content should not be presented inside quotation marks.

The "EXPANSION" part is for expanding upon several sub-aspects of the specified quote of statement X.

Note that `{statements Yi}` or `{statements Zj}` can be treated as the new root (`{statements X}`) for recursive expansion. The scopes of `{statements Zi}` should sum up to the scope of the quoted part of X.

# disambiguation notation

We shall define "disambiguation notation" as the notation `[ {phrase} @@ {disambiguator} ]` for disambiguating phrases. Phrases need disambiguation when such phrase has different meanings in a writeup. The `{phrase}` part can be a single word or a short phrase, while the `{disambiguator}` part is a short description providing enough context for differentiating the meaning of this word in a writeup. Consider the word "memory" in the following writeup:
```
I cannot recall how much memory I allocated to this data object from my memory.
```

The first "memory" is referring to a hardware resource of a computer, while the second "memory" is referring to my own recollection of events. A single word or phrase can have multiple meanings. When the same word or phrase with different meaning occurs within the same sentence or the same paragraph, we can use the "disambiguation notation" just like the following to rewrite the previous sentence:
```
I cannot recall how much [ memory @@ computer hardware resource ] I allocated to this data object from my [ memory @@ recollection of events ].
```

# response abstraction

Keep the response as high-level and abstract as possible while keeping the scope comprehensive, and I will explicitly request for where we want to further expand and discuss.

Keep response high-level and abstract if I do not request to expand on details. This means that the response should try to be comprehensive in scope but not in details. Or, please acknowledge if the scope is not comprehensive. If a piece of information expands an existing write-up without expanding the scope, then please omit it. By "scope", what I mean is whether the related topics are covered. It is okay to give example topics, and claiming that there are other topics that are not yet mentioned.

before each bullet point, add a topic sentence that, ideally, describes the motivation of this paragraph (like a preview)
