# Character Schedules and System Events

Character schedules and system events are work-in-progress and are still in the early design phases. We will update this page when we have a better understanding of what schedules will look like.

Our plan is to give characters weekly schedules to follow. Schedules can be swapped at runtime to allow characters to change their behavior based on things like the time of year or the player reaching a specific part of the story.

Schedule are how we breathe life into the background simulation of the non-player characters' (NPCs) lives.

## System Description

**Warning**: The following information is speculative and does not reflect the current API

Each entry within the schedule will have a title, description.

Designers can specify new schedules by creating new `ScheduleScriptableObject`s in the Unity editor. Schedules contain a list of schedule entry scriptable objects that define actions that the character should take during this time.

**To DO:** Insert an image of using the ContextMenu to create new instances and a screenshot of the empty schedule in the inspector.

### Actions

Actions are things that characters do when executing a schedule entry. `ScheduleEntries` contain a list of actions and determines how the actions should be selected using a strategy pattern implemented with ScriptableObjects.

Example actions that a character might take include moving to another location, finding characters to interact with, and updating their current activity entry within the story database.

Actions are implemented as subtypes of the `ScheduleActionScriptableObject` class.
