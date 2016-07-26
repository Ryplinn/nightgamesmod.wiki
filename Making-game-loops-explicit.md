The nightgames gameplay loop is not laid out anywhere explicitly. Instead, it is defined implicitly, spread out across several methods, classes, and button actionlisteners. Inspired by John Carmack's [commentary on game loops](http://number-none.com/blow/blog/programming/2014/09/26/carmack-on-inlined-code.html), I aim to make the various loops in nightgames explicit.

A day of nightgames follows this loop:

    // Nighttime
    select match, modifiers, and npcs
    match starts
    do match rounds until time is up // combat and stuff goes here
    match ends
    go to sleep
    // Daytime
    go to class (or other morning events)
    do daytime activities until time is up
    daytime ends

This loop is not spelled out anywhere. It is implicitly defined via a series of chained methods, some of which are asynchronously invoked by JButton ActionListeners. Its implementation is roughly this (not using the real method names):

    // Nighttime
    something calls setUpMatch() // makes a button then exits (implicit blocking)
    click button -> startMatch()
    startMatch() calls oneMatchTurn() // adds buttons for player action options then exits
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

During just the Nighttime phase, execution context passes from `Global` to `Prematch` to `GUI`(implicitly) to `Match` back to `GUI`(implicitly, with a detour in `Character`) to some implementation of `Action` to `Match`(implicit loop repeat) and finally back to `GUI`(implicitly) then to `Global`.

Phew! What a mouthful! And that's with me glossing over a lot of details.

Having the main gameplay loop's definition smeared out over most of the code base makes it difficult to know where state is needed, which leads to passing state via global variables, which leads to "spooky action at a distance", like reloading a game making the game clock display stuck. In this case, it also makes it hard to analyze behavior in a debugger, since different parts of the loop are executed on different threads, which obfuscates stack traces. Behavior that's difficult to analyze is also difficult to change, so it can be hard to tell where behavior of new features (e.g., addictions) should go.

I aim to make the loop explicitly represented in code:

    loop {
        // Nighttime
        match = setUpMatch()
        do {
            action = getAction()
            action.doStuff()
        } until time is up
        match.end()
        goToSleep()
        // Daytime
        morningStuff()
        do {
            activity = getActivity()
            activity.doStuff()
        }
        // back to the top, without needing to chain methods all over the place
    }

Keen eyes will notice that this loop will not wait for user input, preventing the player from playing the game. To solve this, I intend to create a BlockingPrompt class, which defines an object with a block() method that calls Object.wait() on the current thread, and an unblock() method (callable on a button click) that wakes and completes the block() method. This gives a target for Actionlisteners, and something that can be invoked and waited on in the middle of a loop.

    class BlockingPrompt {
      private boolean blocked = true;
      
      public synchronized void block() {
        while (blocked) {
          try {
            wait();
          } catch (InterruptedException e) {
            // just continue
          }
        }

      public synchronized void unblock() {
        blocked = false;
        notifyAll();
      }
    }

There may be an existing abstraction that does this, as it seems like a reasonable use case, but I haven't been able to find one.