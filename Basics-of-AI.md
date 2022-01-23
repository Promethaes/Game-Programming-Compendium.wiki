# The Basics of AI
Notes from [this GDC talk](https://www.youtube.com/watch?v=IvK0ZlNoxjw&ab_channel=GDC)
As with all things in software development, we want to try our best to think abstractly about the problems we face at each different stage of development. To summarize briefly, AI like any other system, should be built off of single-purpose loosely-coupled modules intended for future reuse and refactoring. Here are some data structures:

### As a quick note
Since this is an abstract system, a lot of these types have default starter function prototypes such as:
- Init
- Select
- Deselect

Select gets fired when the action / decision / etc. gets selected, deselect gets fired when it is deselected. Events!

# Reasoner
## The thing that makes decisions.
The reasoner is essentially your finite state machine. It's the thing that's going to be telling the agent what to do.
### Sequence Based
A reasoner that doesn't have to make decisions based on input. Example given was an agent that just aims and then fires repeatedly.
### Utility Based
"The general concept of a utility-based system is that every possible action is scored at once and one of the top scoring actions is chosen. By itself, this is a very simple and straightforward approach." from [this paper](http://www.gameaipro.com/GameAIPro/GameAIPro_Chapter09_An_Introduction_to_Utility_Theory.pdf)
### Rule Based
Your typical if this then do that style of architecture.

# Considerations
## Evaluate a single aspect of the current situation.
Evaluate the situation and determine how good an option is using "weights", essentially working with the Utility Based Reasoner. Examples Include:
- Distance
- Execution History (How long have i been doing something?)
### The Picker
Picks a decision based on several considerations, essentially a reasoner in combination with a picker. Also typically used to pick entities.

# Actions
## What to do when a particular option is selected.
Includes:
- Move
- Fire Weapon
- Activate a subreasoner

# Targets
## Represents a position and optionally an entity
Includes:
- fixed position
- named entity
- controlled entity

# Weight Functions
## Convert an input to weight values
Essentially, convert considerations into a floating point number (or some other type) that is then used to determine the "weight" of the particular option.

# Region
## A standard way to represent a region of space with an inside and outside.
- Circle
- Rectangle
- Polygon
The region should know if you're within the region or not.

An example from military simulation:
<blockquote class="imgur-embed-pub" lang="en" data-id="a/n2nu73t" data-context="false" ><a href="//imgur.com/a/n2nu73t"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>
