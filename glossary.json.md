A JSON file that contains all glossary items specific to this chapter. These can be referenced from within content.md.

## Structure

The JSON file is enclosed with { }

A glossary item is made up of a glossary ID-string, a title and the text.

In this example, `millennium-prize` is the glossary ID-string, the title is `Millennium Prize Problems` and the text is written in HTML

    "millennium-prize": {
    "title": "Millennium Prize Problems",

    "text": "<p>There are seven Millennium Prize Problems which were stated in 2000 by the Clay Mathematics Institute:</p><ul><li>P vs NP</li><li>The Hodge Conjecture</li><li>The Poincar&eacute; Conjecture</li><li>The Riemann Hypothesis</li><li>Yang-Mills Existence and Mass Gap</li><li>Navier-Stokes Existence and Smoothness</li><li>The Birch and Swinnerton-Dyer Conjecture</li></ul><p>Each problem holds $1m prize money. Only one, the Poincar&eacute; Conjecture, was solved so far, but the mathematician Grigori Perelman declined the award.</p>"
    }

This glossary item would be called in the content by
`#[x-gloss.wide(xid="millennium-prize") Millennium Prize Problems]`