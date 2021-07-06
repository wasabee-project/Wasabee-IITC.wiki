
Tasks (markers and links) can have comments attached to them. Use those for agent placeholders if you need such. Task comments are an underused feature. 

Using NON-GEOGRAPHIC zones (don't draw anything on the map, just create the zone names) can accomplish a "critical path" process. You don't need to use the geographic part for them to be useful.

Deltas are coming (server support is in place, none of the clients support them yet). You'll need to define when the action takes place relative to the reference time of the operation (T-X and T+X thinking).

Wasabee cannot (yet) determine the ordering of the steps. That's the job of the planner. Ordering the steps in the checklist, with clear comments about "phase 1, phase 2, etc)" still takes human involvement. Even if we get around to auto-populating deltas, that will still depend on grouping and ordering the tasks in advance. Delta "reference time" is what the op planner chooses it to be. Either the checkpoint for which you are aiming, or the time you start the action in earnest... or some other value. A generic "reference time" was chosen as a default, and the planner gets to decide what that time means.