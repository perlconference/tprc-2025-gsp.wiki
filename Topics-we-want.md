# Perl topics

* Perl Web development, including the HTML/CSS/JS you need to succeed.
* TIMTOWTDI:
    * Same problem, solved with different Perl features/modules.
    * Same problem, solved in Perl *and* other language(s).

# Raku topics

* Beginner level:
    * Control flow (for&while, if&with + arrow blocks, gather&take)
    * Basics of context, from Perl's original "it is a number when you treat it as a number" and "it is a string when you treat it like a string", and kludges like `0+$foo` and `!!$foo` to Raku's contextualizers, list contexts, and itemization.
    * CLI - How to use MAIN, including `multi` and types and `:l(:long($param)), to get both the interface you want, and the usage message your user needs.
    * OO - Basics of `class` and `method`, and when to use `$!foo` vs `$.foo` in `has` declarations vs body-of-methods.