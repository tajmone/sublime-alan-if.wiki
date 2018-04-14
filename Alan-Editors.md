# Editors And IDEs Supporting Alan Syntax

A reviewed list of editors that support Alan IF syntax.


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Editors List](#editors-list)
    - [AlanIDE](#alanide)
    - [Crimson Editor](#crimson-editor)
    - [TextPad](#textpad)
    - [ConTEXT](#context)
    - [FED](#fed)

<!-- /MarkdownTOC -->

-----

The main source of info for this page has been [Stephen Griffiths' Alan editors review], a most useful article although dating back to 2007. I haven't yet included all the editors mentioned at that page, so you might wish to refer to it in the meantime.

I'm intrested in seeing how support for Alan has been implemented in other editors and IDEs, both from a syntax highlighting perspective and in terms of editing features. As it turns out, all the third party Alan syntax definitions for these editors (except AlanIDE) were written by [Stephen Griffiths] and were updated to work with Alan 3.


[Stephen Griffiths' Alan editors review]: http://users.actrix.co.nz/stevgrif/alan_syntax_highlighters/ "Read 'Choosing a Text Editor for writing ALAN interactive fiction games', by Stephen Griffiths"

# Editors List

These are all the editors with Alan support mentioned by Griffiths.

|   editor name    |     supported OS     |  Alan syntax  | stdlib support |
|------------------|----------------------|---------------|----------------|
| [AlanIDE]        | cross platform       | Alan 3        | ???            |
| [Crimson Editor] | Windows              | Alan 3        | ???            |
| [TextPad]        | Windows              | Alan 3 alpha3 | stdlib 0.6     |
| [ConTEXT]        | Windows              | Alan 3 alpha3 | ???            |
| [FED]            | DOS, Windows & Linux | Alan 3 alpha3 | stdlib 0.6     |

If you know of any other editors offering Alan syntax support, please let me know by [opening an issue].

[AlanIDE]: #alanide
[Crimson Editor]: #crimson-editor
[TextPad]: #textpad
[ConTEXT]: #context
[FED]: #fed

[opening an issue]: https://github.com/tajmone/sublime-alan/issues/new "Open an issue on Sublime-Alan to send feedback!"

## AlanIDE

    supported Alan syntax: Alan 3

- [AlanIDE info page]
- [AlanIDE download page]
- [AlanIDE setup video tutorial] (in Flash)

AlanIDE is a complete Alan Integrated Development Environment, from the creators of Alan. It's currently still in Beta, and experimental, but it's a fully functioning application that can be used to work on Alan projects.

It's cross platform, written in Java and built on top of Eclipse.



[AlanIDE info page]: https://www.alanif.se/info-a-download "Visit the AlanIDE product description page"
[AlanIDE download page]: https://www.alanif.se/download-alan-v3/alanide "Go to AlanIDE download page"
[AlanIDE setup video tutorial]: https://www.alanif.se/files/alanide/setup.htm "Watch the AlanIDE setup video (requires Flash)"

## Crimson Editor

    supported Alan syntax: Alan 3

- http://www.crimsoneditor.com/
- [Alan syntax for Chrimson Editor] (direct download link)

Crimson is a free and open source Windows code editor for which a third party Alan 3 syntax definition is available (by [Stephen Griffiths], 2007). Although it's no longer maintained since 2008, the application is stable and fully working.

[Alan syntax for Chrimson Editor]: http://users.actrix.co.nz/stevgrif/alan_syntax_highlighters/CrimsonALAN.zip "click to download Alan syntax definition"

[Stephen Griffiths]: http://users.actrix.co.nz/stevgrif/ "Visit Stephen Griffiths' website"

## TextPad

    supported Alan syntax: Alan 3 Alpha3 + stdlib 0.6  

- https://www.textpad.com/
- [Alan syntax for TextPad] (direct download link)

TextPad is a commercial Windows code editor for which a third party Alan 3 syntax definition is available (by Al Bampton and [Stephen Griffiths], 2001–2006).

[Alan syntax for TextPad]: http://users.actrix.co.nz/stevgrif/alan_syntax_highlighters/alan3_textpadV3.syn "click to download Alan syntax definition"

## ConTEXT

    supported Alan syntax: Alan 3

- http://www.contexteditor.org
- [Alan syntax for ConTEXT]

ConTEXT is a free and open source Windows code editor for which a third party Alan 3 syntax definition is available (by [Stephen Griffiths], 2006).

[Alan syntax for ConTEXT]: http://users.actrix.co.nz/stevgrif/alan_syntax_highlighters/Alan3.chl "click to download Alan syntax definition"

## FED

    supported Alan syntax: Alan 3 Alpha3 + stdlib v0.6

- http://www.shawnhargreaves.com/fed/
- [Alan syntax for FED]

FED is a free and open source MS DOS, Windows and Linux code editor for which a third party Alan 3 syntax definition is available (by [Stephen Griffiths], 2006).


[Alan syntax for FED]: http://users.actrix.co.nz/stevgrif/alan_syntax_highlighters/Alan3.chl "click to download Alan syntax definition"
