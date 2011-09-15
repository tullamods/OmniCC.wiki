## What is OmniCC? Some kind of orange juice?
OmniCC is a cooldown count addon. That is, OmniCC is an addon that adds text to items/spells/abilities that are on cooldown to indicate when they'll be ready for use, like this:

> ![OmniCC on Dominos](http://tullamods.googlecode.com/svn/images/omnicc/omnicc.png)

Basically, OmniCC turns your standard analogue cooldown timer into a digital one.

## Does that mean that OmniCC displays buff durations on my action buttons?
**No**. OmniCC only adds text information to cooldown models. If you want that kind of information, then I suggest installing [Inline Aura](http://wow.curse.com/downloads/wow-addons/details/inline-aura.aspx). It works great with OmniCC.

> ![Image missing](http://tullamods.googlecode.com/svn/images/omnicc/inline_aura.png) (Inline Aura working with OmniCC)

## Is there any limit to what OmniCC will display text on?
OmniCC works on anything that's visible and has a cooldown model.

> ![Image missing](http://tullamods.googlecode.com/svn/images/omnicc/cooldown_model.png) (A cooldown model)

By default, OmniCC automatically adjusts its text size based on the size of the object it is displaying text for.

## But I don't want OmniCC to show up on everything.
OmniCC can display text on everything, but I also provide several methods or preventing OmniCC from showing text on stuff. Two can be altered by the built in **configuration menu**, and one is something that addon authors can do.

## Wait, there's a configuration menu?
Yes, its available at _Game Menu > Interface > Addons > OmniCC_. You can also type _/omnicc_ to bring it up.

> ![Image missing](http://tullamods.googlecode.com/svn/images/omnicc/omnicc_gui.png) (The OmniCC configuration interface)

## Nice, and can you control what stuff OmniCC shows up on using this?
Yes, via the **Minimum size to display text** slider, or the **Enable cooldown text** checkbox.

## What does the Minimum Size slider do?
The minimum size slider is used to control how big something must be for OmniCC to display text on it. The bigger the value, the bigger something must be in order for it to have cooldown text.

## Great, but what do the numbers mean?
The minimum size slider values translate to how big something is, relative to the size of an action button: 100 is the same size as an action button, 150 would be 1.5 times the size of one, 50 would be half the size. Here are some other points of interest:

* 80 - The size of a pet or class button
* 50 - The size of a buff on the target frame

## What about that Enable Cooldown Text option?
That option completely turns on or off cooldown text.

## That doesn't sound very useful. Why would you want to install OmniCC, but then turn it off?
Well, its best used with the **groups feature** of OmniCC.

## Groups? What are those?

This is an advanced feature of OmniCC. A group is a set of configuration settings. You can define multiple groups of settings, and then add rules to assign a cooldown to one group or another. For instance, you could create a group called "Blacklist", disable the Enable Cooldown Text setting for that group, and then assign any cooldown you don't want to display cooldown text for.

## That's so...magenta! So how do I create a new group?
First, open up the OmniCC configuration menu (you still remember how to do this, right?). Next, click on the groups dropdown in the top right corner, and select **Add Group...**

> ![Add Group](http://tullamods.googlecode.com/svn/images/omnicc/add_group.png)

From there, you'll be prompted to name your new group. There's no real restriction on names, other than you cannot create two groups with the same name.

![Enter Group Name](http://tullamods.googlecode.com/svn/images/omnicc/enter_group_name.png)

Once you're done, your new group will be selected by the groups drop down.

![Groups Dropdown](http://tullamods.googlecode.com/svn/images/omnicc/added_group.png)

## I've created a group, now how do I assign cooldowns to it?
To do that, you need to use the rules editor. To use the rules editor, open up the OmniCC GUI again, and select the Rules tab:

> [!Rules Panel](http://tullamods.googlecode.com/svn/images/omnicc/rules_panel.png)

## The rules tab is greyed out and I cannot click on it
That means you're trying to adjust settings for the Default group. The default group has no rules: Its members are any cooldowns that do not belong to any group.

## Oh, OK, I've selected another group
Next, you simply want to type in the name of a rule, and press the add button to add it to the group's list of rules.

## But what is a rule?
OmniCC determines which group a cooldown belongs to by checking the name of the cooldown against the list of rules associated with each group. Group rules are nothing more than either partial (ex, ActionButton), or full names (ex ActionButton1Cooldown) of cooldowns. The more general the rule, the more items are captured by the rule. For example, ActionButton will match both PetActionButton1, ActionButton1, and MultiActionButton6, while something like PetActionButton will only match pet actions.

## So, how do I figure out the names of things?
The easiest way is via the _/framestack_ command. Type it, hover over a button, and pick out the name that looks closest to what you're expecting. Typing _/framestack_ again will turn it off.

> ![Framestack](http://tullamods.googlecode.com/svn/images/omnicc/framestack.png) (Framestack showing the name of a player frame buff)

## What's that table: stuff in the framestack screenshot?
That's a nameless frame. Not all frames have names, and OmniCC's group filtering works only on frames with names. Nameless frames will pull in their cooldown settings from the Default group.

## This sounds too complicated for me
**It is**. Hence why groups are an advanced feature. We are hoping that users help other users here.