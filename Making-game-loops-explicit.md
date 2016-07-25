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

This loop is not spelled out anywhere. It is implicitly defined via a series of chained methods, some of which are asynchronously invoked by JButton ActionListeners. Its implementation is roughly this (not using the real method names):

    // Nighttime
    something calls setUpMatch() // makes a button then exits (implicit blocking)
    click button -> startMatch()
    oneMatchTurn() // adds buttons for player action options then exits
    click an action -> { somethingHappens(); // This is where moves, combat, etc. happen.
                                             // Combat has its own implicit loop analogous to this one.
                         resume() }
    resume() calls oneMatchTurn()
    // This cycles until match time runs out
    oneMatchTurn() instead calls endMatch() // makes a button then exits
    click button -> goToSleep()
    
    // Daytime
    goToSleep() calls startDay()
    startDay() calls doOneDaytimeThing() // adds button for daytime activities then exits
    click an activity -> doActivity() // The activity probably has its own prompts, but activities tend to be
                                      // less complicated than night actions
    doActivity() calls doOneDaytimeThing()
    // This cycles until day time runs out
    doOneDaytimeThing() instead calls endDay()
    endDay() calls setUpMatch()