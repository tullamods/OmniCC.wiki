This is an advanced feature of OmniCC. A group is a set of configuration settings. You can define multiple groups of settings, and then add rules to assign a cooldown to one group or another.

For instance, you could create a group called "Blacklist", disable the **Enable cooldown text** setting for that group, and then assign any cooldown you don't want to display cooldown text for.

### That's so...magenta! So how do I create a new group?
First, open up the OmniCC configuration menu (you still remember how to do this, right?). Next, click on the groups dropdown in the top right corner, and select **Add Group...**

> ![Add Group](http://tullamods.googlecode.com/svn/images/omnicc/add_group.png)

From there, you'll be prompted to name your new group. There's no real restriction on names, other than you cannot create two groups with the same name.

![Enter Group Name](http://tullamods.googlecode.com/svn/images/omnicc/enter_group_name.png)

Once you're done, your new group will be selected by the groups drop down.

![Groups Dropdown](http://tullamods.googlecode.com/svn/images/omnicc/added_group.png)

### I've created a group, now how do I assign cooldowns to it?
To do that, you need to use the rules editor. To use the rules editor, open up the OmniCC GUI again, and select the Rules tab:

> ![Rules Panel](http://tullamods.googlecode.com/svn/images/omnicc/rules_panel.png)

### The rules tab is greyed out and I cannot click on it
That means you're trying to adjust settings for the Default group. The default group has no rules: Its members are any cooldowns that do not belong to any group.

### Oh, OK, I've selected another group
Next, you simply want to type in the name of a rule, and press the add button to add it to the group's list of rules.

### But what is a rule?
OmniCC determines which group a cooldown belongs to by checking the name of the cooldown against the list of rules associated with each group. Group rules are nothing more than either partial (ex, ActionButton), or full names (ex ActionButton1Cooldown) of cooldowns. The more general the rule, the more items are captured by the rule. For example, ActionButton will match both PetActionButton1, ActionButton1, and MultiActionButton6, while something like PetActionButton will only match pet actions.

### And how do I figure out the names of things?
The easiest way is via the _/framestack_ command. Type it, hover over a button, and pick out the name that looks closest to what you're expecting. Typing _/framestack_ again will turn it off.

> ![Framestack](http://tullamods.googlecode.com/svn/images/omnicc/framestack.png) (Framestack showing the name of a player frame buff)

### What is that _table: stuff_ in the framestack screenshot?
That's a nameless frame. Not all frames have names, and OmniCC's group filtering works only on frames with names. Nameless frames will pull in their cooldown settings from the **Default** group.

### This sounds too complicated for me
**It is**. Hence why groups are an advanced feature. We are hoping that users help other users here.