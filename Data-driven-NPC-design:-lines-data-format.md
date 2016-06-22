CustomNPC as currently implemented mostly works for the built-in NPCs, but has a few shortcomings.

The primary example is specifying lines, like for Angel's victory scenes. In code, one of them looks like this:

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
        "anal": {},
        "bodypart": {"type": "cock"}
      },
      "bodypart": {"type": "cock"}
    }
However, with the current system you would need to duplicate most of the text for every minor variant of a scene. It would be good to have a way to specify variants within the text.

After looking around at various template engines, I think [StringTemplate](https://github.com/antlr/stringtemplate4/blob/master/doc/introduction.md) is closest to what I want. Most of the others I found seemed to be designed to write programs entirely in the template language, which is the opposite of helpful. The whole point of this is to separate data and program logic, not entangle them in a different format!

The downside, if it is one, of using StringTemplate is that you can't do things like call arbitrary functions from inside a template. The philosophy of StringTemplate's design claims that this is a maintainability, security, and correctness feature, and I'm inclined to agree; further experience may prove otherwise.

With StringTemplate, the above scene could be written like this (I think; haven't tried it yet):

    template = "$opponent.name$ leans over you as $opponent.pronoun$ grinds $opponent.possessive$ hips against yours.
    <i>\"You're going to come for me, aren't you?\"</i> she purrs into your ear. You shake your head; no way you
    could live it down if you came while you had something in your ass. $opponent.name$ frowns and gives your ass a
    firm slap. <i>\"No reach around for you then,\"</i> she snaps. <i>\"We'll just do this the old fashion way.\"</i>
    She renews her assault on your poor ass and you feel your will slipping. Another solid slap to ass sends you into
    a shuddering orgasm. $opponent.name$'s triumphant laughter rings in your head as the shame makes you flush bright
    read.
    
    <p>Pulling $opponent.possessive$ $if(opponent.dick)$$opponent.body.cock.describe()$$else$strapon$endif$
    from your ass with a wet slurp $opponent.name$ flips you over $if(!opponent.dick)$ and removes the strapon$endif$.
    $if(opponent.pussy)$ $opponent.pronoun$ then squats down and
    $if(player.dick)$lines your cock up with $opponent.possessive$ now soaked pussy
    $elseif$grinds $opponent.possessive$ now soaked pussy against yours
    $else$grinds $opponent.possessive$ now soaked pussy against your crotch$endif$,
    <i>\"Do a good enough job and I might not tell my friends how you came like a whore while I fucked your ass.\"</i>
    $opponent.pronoun$ gloats with a smug grin on $opponent.possessive$ face. Appalled at the idea that
    $opponent.pronoun$ might share that information with anyone, you strengthen your resolve to fuck the
    $opponent.gendernoun$ above you.
    
    <p>Several minutes later, you are breathing hard. $opponent.name$ sits not far
    from you, face flush with pleasure. You smile internally as you sit, trying to catch your breath. No way
    $opponent.pronoun$ could have been disappointed with that performance. You can only gape as you look up to see
    $opponent.name is gone along with your clothes. You sigh as you stand and ready yourself to move on. You wouldn't
    put it past $opponent.name$ to tell $opponent.possessive$ girlfriends regardless of how well you performed, you
    just hope that's as far as it goes.$endif$"

This is about as readable as before, and it handles cases where Angel might have a different name, gender, or body parts (Angelo).