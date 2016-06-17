CustomNPC as currently implemented mostly works for the built-in NPCs, but has a few shortcomings.

The primary example is specifying lines, like for Angel's victory scenes. In code, one of them looks like this:

    if (c.getStance().anallyPenetrated(opponent)) {
            message = "Angel leans over you as she grinds her hips against yours. <i>\"You're going to come for me, aren't you?\"</i> she purrs into your ear. You shake your head; "
                            + "no way could you live it down if you came while you had something in your ass. Angel frowns and gives your ass a firm slap. <i>\"No reach around for you "
                            + "then,\"</i> she snaps. <i>\"We'll just do this the old fashion way.\"</i> She renews her assault on your poor ass and you feel your will slipping. Another solid slap "
                            + "to ass sends you into a shuddering orgasm. Angel's triumphant laughter rings in your head as the shame makes you flush bright read.<p>Pulling her "
                            + (character.hasDick() ? character.body.getRandomCock().describe(character) : "strapon")
                            + " from your ass with a wet slurp Angel flips you over"
                            + (!character.hasDick() ? " and removes the strapon." : ". ")
                            + "She then squats down and lines your cock up with her now soaked pussy, <i>\"Do "
                            + "a good enough good job and I might not tell my friends how you came like a whore while I fucked your ass.\"</i> She gloats with a smug grin on her face. "
                            + "Appalled at the idea that she might share that information with anyone, you strengthen your resolve to fuck the woman above you.<p>Several minutes later, "
                            + "you are breathing hard. Angel sits not far from you, face flush with pleasure. You smile internally as you sit, trying to catch your breath. No way "
                            + "she could have been disappointed with that performance.  You can only gape as you look up to see Angel is gone along with your clothes. You sigh as you "
                            + "stand and ready yourself to move on. You wouldn't put past Angel to tell her girlfriends regardless of how well you performed, you just hope that's as "
                            + "far as that information goes.";

Some of this is covered by requirements. Selecting this scene could be done like this:

    "requirements": {
      "reverse": {
        "anal": "",
        "bodypart": "cock"
      },
      "bodypart": "cock"
    }
However, with the current system you would need to duplicate most of the text for every minor variant of a scene. It would be good to have a way to specify variants within the text.

Investigating the format and parsers used for CoC and TiTS may prove fruitful.