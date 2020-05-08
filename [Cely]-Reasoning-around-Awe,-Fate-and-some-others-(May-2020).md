*I wrote those notes mainly while reading Fate Accelerated, this is a summary*

*Also, in the words of Abraham Lincoln:*
> *Pardon my French*

*Thank you [Github support](https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax) for this one.*

# 1st of may
## Vocabulary

- Campaign: series of games played with same character
- Scenario: one short story arc (can be 2-3 game sessions of 3-4h in fate)

## Milestones

I first read about ```milestones```(p. 42). Very interesting chapter.

- In fate:
  - **minor milestone**: in the end of game session, can do one of:
    - switch the rating of 2 approaches
    - rename 1 aspect that isn't your high concept
    - exchange 1 stunt for a different stunt
    - choose a new stunt (adjust refresh if already have 3 stunts)
    - also, if have a moderate consequence for at least 2 sessions, you can clear it
  - **significant milestone**: in the end of scenario or big plot (or every 2-3 sessions). can do both:
    - severe consequence for at least 2 sessions can be cleared
    - raise the bonus of 1 approach by 1 (not above +5)
  - **major milestone**: occurs when something happens in the campaign that shakes it up a lot (end of big story arc, final defeat of main NPC villain, ...). can do both
    - take a point of refresh (and use it to add a stunt if less than 3 stunts already)
    - rename you character's high concept (optional)

So, we thought about having aspects and be able to change them. How and when ?
- To change aspects may be of interest later. Character evolves over time/game.
- Removing an aspect to add another can have several meanings:
  - the character evolves: a teen becomes a young man or woman. Change of state of the char with time, he/she grows and gains in experience (in life i mean, no xp point here). i don't mean it to be automatic, but a choice of the player. Player choose if the char evolves, and when. (after a bigger quest, for example, game will ask the player if he wants an aspect to evolve: yes/no)
  - player choose to remove an aspect (because it's not used or as meaningful as expected) to add another aspect with more meaning for the story/character.


## Aspects and Refresh

- With a system of points and refresh, like Fate uses
  - our thought was you gain a point/change in the end of an area or main quest *see below for more details*

- How to choose aspects? *Also in FAQ!*
  - Character creation
    - A little quiz with 3 or 4 answers possible ```What kind of ppl are you?``` ```In this situation, what would you do?``` answers define at least 1 aspect + HC + trouble (maybe 3 or 4 questions per type)
    - player choose high concept in a list, then the trouble (this list depends on the chosen HC), and finally chooses an aspect in a more or less long list.
  - During the game
    - After a quest, a question with multiple answers may pop? *not convinced though*
    - again, the list, contents depends on different aspects (lol language) of the game/character. player may choose among aspects that fit the character since the start of scenario or campaign: quest done or not, NPC char talked to, any previous choice ```if?```
  - A cost ?
    - Fate uses a system of points and refresh. You get points along the way and can be spent to change and aspect for another
      - with a time condition, like Fate milestones? ex: character is not in a quest, while getting to next area, after a big quest/dungeon, ...
      - at any moment? only a few points so not abusive

## Character

- How to create a character for a game/scenario and use it again for another adventure in the same campaign? *Also in FAQ!*
  - *One day an answer*

## Literal translation of a reasoning: About *Fate* and RPG, how to get inspired and adapt to a RPG

- We don't know exactly how to manage aspects, stunts, stress and consequences. Here is my flow
  - *Fate:* Dice result = dice roll + approach bonus + bonus from stunt + bonus from invoked aspect
  - Yes. But. In a written game, we don't have the same freedom of action as in a pen and paper game. We don't speak to each other to get things done. Here, we first interact with an API. We can harly invoke an aspect or a stunt in a precise situation during the game. There will always be an itch, an offset between what happens IG and the answer given by the player or the game. And, of course, we don't want this to happen.
  - Idea: upstream, at the creation of the character: player chooses high concept and aspects thanks to questions with multiple answers. Player has a list to choose in, so aspects are only ones which are useful for the scenario/game. **Note:** character can have 1 aspect + 1 high concept + 1 trouble at start, new ones (if chosen by player) are added in the char's aspects and Co while playing.
  - Idea: a system of points and associated aspects, like reputation. *Example:* if character choose to lower a reward 3 times in a row, he may gain the aspect "defender of the widow and the orphan". But it means a lot of stuff behind. A meter for each aspect... meh
  - Aspects can be used in dialogues and quests (NPC or items (pillar, for ex.)) to influence the way to finish the quest. Here again, aspect must match the scenario to be effective and avoid the offset. Here i was thinking about *[Divinity Original Sin 2](https://divinityoriginalsin2.wiki.fextralife.com/Tags)* which has this kind of system: a char has a few tags and later in the game you may have 1 or more answer(s) added to a dialogue (because you may be a soldier, or a dwarf, or whatever).
  - Speaking of *Divinity Original Sin 2*, i also found [this](https://divinityoriginalsin2.wiki.fextralife.com/Traits), about traits. It's almost like i was saying above: you have a meter for each trait, and the result gives you a stat. You may be **bold** or **cautious**: if **bold** then +1 initiative, if **cautious** then +1 sneaking. The meter updates with you choice along the game.
  - Give NPC aspects should be a great option. No. A base. You may have to roll "against" a NPC, so it must have aspects and approaches. Same, for dialogues. You're a dwarf talking to another dwarf: it may opens to a conversation a human couldn't have with the NPC. Human wouldn't be stuck though, but the dwarf may gain a hint on the quest, for ex.

## Balance between solo and team, thinking thinking...

- a scenario have a series of solo quests, maybe repeatable, which are played in DM. Players do their quests each in their own way, according to each character's aspects. Several players can be doing the same quest at the same time with no interference.
- Reward ? Always that question.
  - They may, at least, gain some reputation they can use to do more complex quests, or quests that requires the NPC to trust you more.
  - Also, players can make common pot of their reputation for bigger quests they do together. In that case, we can consider the NPC trust enough people of the team. Even if there's one below the others, NPC trust enough maybe 1 or 2 to manage the quest to be done. Balance
- To play in a team requires
  - reminder: no level :-)
  - area is unlocked by all characters in the team
  - team is created before to begin the quest (command type ```$team @Alfred @Michel @Alphonsine```)
  - only one character has to talk to the NPC to begin the quest, other players will follow. The starter didn't do the quest yet, except in the case of a repeatable quest, ofc. Though, invited players may have already done it but can still join and help the quest-starter.
  - when quest is done, every character in the team see their quest completed and can't start it again (as always, except in the case of a repeatable quest)
  - an item can be required to start the quest (only the char who starts it had to have it)
- When solo quests are played in DM, team quests are played in main RPG-channel, experience shared.
  - To create a multi DM, players have to be all friends (if i'm not wrong though, **@kitecube ?**)
  - The game creates a new channel when a team is created to avoid interference between multiple teams created. The channel is deleted:
    - after the quests/dungeon is completed, after 10 min? (rename: #team-@Alfred-complete)
    - by an admin (good luck with that )
    - Example of channels:
      - #main-commands-channel
      - #team-@playerAlfred (team 1 is doing a quest here)
      - #team-@playerMarie (team 2 is doing another one here)
    - anyway, the more i think about this, the less i like it. Too messy if too many players/channels...
  - *retour case départ...* ***Think more about it later***

## What next ?

A lot to do, where to start?

- to think more about that team/dungeon system. How to play together and enjoy the quest/story with no or few interference?
- to read the *Fate Accelerated* Quick References
- to work on an example of scenario, to think more concretely about the system
- to think about loot. What? Why? How? Etc?
- to sleep more to think more
- tutuyutu

# Week of 4th-10th of may

## Mostly concrete thinking

This week, i aimed to write the introduction of a scenario. A little something to think easier on the game system and how to manage commands and all. It may helps for what comes next too.

Cat took my place on desk chair and i mean to think more before to share here my thoughts ^^

***To be continued...***