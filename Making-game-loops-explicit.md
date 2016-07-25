The nightgames gameplay loop is not laid out anywhere explicitly. Instead, it is defined implicitly, spread out across several methods, classes, and button actionlisteners. Inspired by John Carmack's [commentary on game loops](http://number-none.com/blow/blog/programming/2014/09/26/carmack-on-inlined-code.html), I aim to make the various loops in nightgames explicit.

A day of nightgames follows this loop:

    // Nighttime
    select match, modifiers, and npcs
    match starts
    do match ticks, some involving combat
    match ends
    go to sleep
    // Daytime
    go to class (or other morning events)
    do daytime activities
    daytime ends

This loop is not spelled out anywhere. It is implicitly defined via a series of chained methods, some of which are asynchronously invoked by JButton ActionListeners.