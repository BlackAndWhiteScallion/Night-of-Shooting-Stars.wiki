Here are some notes for future reference, either for me, or for whoever is reading this.

* Regarding AI structures

AI is a single object, designated ai, under each skill. The AI is applied regardless of whether or not the skill actually has a corresponding effect, or if the skill even has an effect at all. As such, it is possible to adjust the AI for every single character in the game, by adding an AI object onto an universal skill, designated with an underscore as the first letter of its name. (i.e. _unequip). The effectiveness of such a method is varied.

The AI object includes skilltags, effect, and value.
value only applies to cards, which designated how valuable the card is. The value can be either a single number, or an array of numbers, in which case, each member of the array represents how valuable the card is if the player holds multiple copies of them. (for example, [6,4] indicates the card usually values at 6, but values at 4 if player is holding at least 2 copies of the card.) 

effect applies to both skills and cards, designating how much worth the value is should the player activate it. However, effect only applies if the skill is an "enable" activation skill. a "trigger" skill uses the check function to decide if the skill should be activated. effect is also an object, containing the result variable. result can either be a float number, or it can be an object consisting of 2 variables: player, or target. Both player and target can be either be a float number, or a function. the value of player function indicates how good it is for the player, and the value of target indicates how good it is for the target.

Note that it does not take much for the AI to brainlessly activate a skill: just a player result of 1 will make the AI activate it whenever possible. Also, if the skill does not have a target as activation requirement (i.e. no filtertarget or selecttarget), the target AI will not be applied.

Skilltags are simply specific flags, to add exceptions to certain rules and AI decisions. 

For example, the event 'enable:'choosetouse'' will not be enabled at the 'dying' trigger, unless the skill has a 'save:true' tag. A skill with a 'save:true' tag will always allow access to the pre-mentioned event. This applies regardless of what the skill actually does.

* BB-chan's choose all skill

While it is possible to wind back the events, using event.goto and event.redo, it is not possible to find out when an event has finished, or when a step has taken place (unless undergoing an extensive event structure rewrite). It is also not possible to indicate at which step does the choice effect finish resolving. As such, it would be impossible to implement BB-chan without a rewrite of every single choice structure in the entire game. Which is simply too much of an undertaking to go through with.