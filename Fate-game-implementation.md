(draft: 2020-04-29)

(reviewed material prior to [Aspects & Fate points](https://fate-srd.com/fate-core/aspects-fate-points))



This is the first in a series of reports that aims to create a model of the fate RPG as a automated game engine. Here we review it's rules and reflect on their possible implementation.

_Note that the game engine is to be used for processing scripted scenes. Write these scripts using the data that the game engine exposes to generate context and take action._

# Fate material

## Fate Core

Reference: [Fate Core](https://fate-srd.com/fate-core/basics)

### Game World

#### Setting

> Every setting needs to have something going on that the characters care about, often a peril they want to fight or undermine. These are the setting’s issues.

- **Current issues** Exist in the world already.
- **Impending issues** Begun to rear their head and threaten to make the world worse.

> The default number of issues in a Fate game is two: Either two current issues (for a story solely about trying to make the world a better place), two impending issues (for a story about striving to save people from threats), or one of each.

Important to note that issues can change as the game progresses, current & impending issues can be resolved and replaced with new ones.

**Implementation**

As players complete area's and zones they would resolve issues (current or impending depends on the scope). They would move on to new area's and zones with new issues.

Consider that once a issue is resolved in an area or zone a new issue replaces it. Writers should be able to specify rolling (if any) issues per area/zone.

### Characters

#### Name and description

Characters name and a description.

#### Aspects

- Are significant details about your character.
- **Invoked** using fate points.
- When used against you, gain fate points (**compel**).

Player charcaters have two important aspects. A high concept and a trouble. They help define who they are.

They then have three follow on aspects that each describe;
1. A recent interesting thing that happened.
2. How you got involved in this current adventure.
3. How you got involved with the players around you.

**Implementation**

Game writer provides a list of selectable aspects for a player to chose from. A set list allows the writers to instruct the game to compel or invoke aspects. Another option is an allowing a free-form aspect but it must be tagged, again this allows for the game to interact with aspects. The middle ground is a large selectable list that is tagged. This would allow writers to check if the player as an aspect tagged with XYZ.

#### Skills

- Players have access to all skills but by default are mediocre in using them.

> Your skills form a pyramid, with a single skill rated at Great (+4)—which is referred to as the peak skill—and more skills at each lower rating on the ladder going down to Average (+1):
 - One Great (+4) skill
 - Two Good (+3) skills
 - Three Fair (+2) skills
 - Four Average (+1) skills

**Implementation**

Skill modes (preselected & rated skills groups) can be used to present professions.

#### Stunts

> Stunts change how skills work for your character.

> You get three stunts for free, and you can take up to two more stunts at the cost of lowering your refresh by one each. (The gist is this: the more cool tricks you can do, the more you’ll need to accept compels to get fate points.)

**Implementation(s)**

- Selectable list added to characters on creation.
- Stunts are added to items allowing character building by collecting items.

#### Stress & Consequences

Two options used to avoid losing a conflict.

- Stress represents temporary fatigue. You have a number of stress levels you can burn off to help keep you in a fight, and they reset at the end of a conflict. Stress has a linear track.
- Consequences have a lasting impact. Unlike stress you have to take time to recover from these. They remain on you character sheet and can be used against you. Unlike stress consequences become more severe; mild, moderate & severe.

Both these tracks can be represented as checkboxes.

Skills, stunts & aspects can each modify these tracks. For example 'physique' could increase the number of stress boxes, while 'will' could add a slot to each consequence grade.

**Implementation**
- Could be used to support a cooldown system.
- A cost (?) could be used to clear the cooldown.

#### Refresh

The number of points you gain at the start of a session to spend.

**Implementation**

- Could be refreshed per 1/2/6/12/24 hours up to a character cap.

#### Fate points

An important resource, the measure of how much influence your character has to make the story go in used their favour.

- Spend by invoking an aspect.
- Earn by accepting a compel.

- Invoking an aspect can either +2 your roll or re-roll.

**Implementation(s)**

- Characters could gain a daily amount of fate points (refresh) up to a character maximum.
- When an aspect has the option to be invoked. The game must make choices(s). Maybe the character can have a setting that helps determine compel usage?
- Writers would have to lookup a players aspects and decide to invoke/compel on story basis.
- As per (Declaring a story detail)[https://fate-srd.com/fate-core/fate-points#declaring-a-story-detail] it could be the story auto uses a fate point (if available) to have the story go in your favor.


## Fate Accelerated
## Fate Condensed
## Fate System Toolkit
## more
### Fate Codex

# Game implementation

## Objects
> In Fate, you can treat pretty much anything as if it were a character.

Note most things in fate can be reduced to four potential atoms:
- Aspects
- Skills
- Stunts
- Stress boxes

When implementing any object (player, environment, enemies) it is worth extending from a base. This gives a common format to extras and hacks. Writers would declare in the game file.

demoGame.xml
```
...
<extras>
  <extra name="foo">
    <description>An example extra that can be used in the game scripts.</description>
    <aspects>
      <aspect name="cool_aspect"/>
    </aspects>
    <skills/>
    <stunts/>
    <stress/>
  </extra>
<extras>
...
```

gamescript.xml
```
...
<script>
  if (zone.getObject('foo').hasAspect('cool_aspect').isActive())
    return "Snow is really cool";
</script>
...
```

### Aspects

Mechanics of aspects may have to be fully written and handled in the game scripts. An alternative if possible it to determine generic base aspects that writers can extend allowing the engine to handle them mechanically.

## Progression

## Character building

**Important:** Fate is a collaborative story driven game design. By creating an automated game engine we are removing a major part of that. Players can no longer improvise on the go. Building the character and setting it forth in the world to appear to improvise is key in the success of modelling fate.

RPGs typically involve charcater progression and building. An example of character building implemented as an extra could have items that give the player stunts and/or aspects. Characters would be extended to add a item type of stress track that acts as an inventory.

### Replay

**Replaying quests**
Quests can be marked as repeatable or single use.

## Pacing

Pacing may well depend on the party size.

1. A solo player can progress at their own pace in their own time.
2. A group of players may want a timed session with a achievable goal in that timeframe.

The platform may also have an effect on the pacing of the game.

### Game pacing.

Stories themselves take time to read. But fate itself also notes that stress and consequences take time to recover. These tracks could be used to add cooldowns on actions in game.


# Writers

Follow this basic outline to build you game.

1. Characters have (does not have to use them all);
  a. Aspects
  b. Skills
  c. Stunts
  d. Stress tracks
2. Everything can be a character.
3. A game is made up of zones, a zone has areas, a area has quests, a quest has steps. Steps are written and are where the action takes place.
