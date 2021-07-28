# Op Settings
This is the Operation settings page.  It allows you to change:
* Operation Name
* Color
* Comments
* [Reference Time](https://github.com/wasabee-project/Wasabee-IITC/wiki/Reference-Times-and-Deltas)

Clickable Items:
* Clear Portals/Links/Markers - Deletes everything, BUT keeps the operation.  
* Remove local copy - Deletes the local copy on This device.  This does NOT Remove from Server, and removes completely IF it was not uploaded to any server. 
* [Op Permissions](https://github.com/wasabee-project/Wasabee-IITC/wiki/Operation-Permissions) - Opens menu for adding teams to your operation.
* [Zones](https://github.com/wasabee-project/Wasabee-IITC/wiki/Zones:-needs-edits-and-additional-information) - Opens menu for Zone operations for Operation Security and multi-staged operations
* Duplicate Operation - Duplicates the operation and adds a date to the Operation Name field.  
# Checklist
This is where the "step by step" checklist is.  It places Blockers as Step 0, and everything after that in a Base to Spine configuration for most fields.  

IF you start deleting and custom drawing, you may have to check the checklist and reorder lines.  

To re-order within this menu, simply select the number in the Order Column and change it to what it needs to be.  This Does allow multiple lines with the same number.    Do not forget to press the Upload operation button when doing these numbering changes.   
# Blockers
These are the Known Blockers for the operation.
The Chart at the top shows the following fields: 
* From Portal - One end which blocks drawn links
* Count - Number of links in or out from the From Portal
* To Portal - Other end which blocks drawn link.
* Count - Number of links in or out from the To Portal.

Buttons at the bottom include
* Ok - Closes window
* Auto-Mark - Marks all blockers with Either Destroy(Res Portal) or Use Virus(ENL Portal)
> It sorts that list from greatest to smallest. Taking the first one. Marking it. (if there are multiple of the same score, it is random).  Repeat, working down the list until there are no more blockers.
> Guaranteed to be the smallest number of kills, not necessarily the smartest number of kills. If it is a 5 kill solution, it might not be the only possible 5 kill solution.
* Reset - Removes All data from Known Blockers
* Load Portals - Loads portal names for blocker assignment
* Trawl Lanes - Opens the Trawl menu.  For information specific to Trawl see its [Dedicated page](https://github.com/wasabee-project/Wasabee-IITC/wiki/Trawl)
* Clear Automark - Removes markers with the comment "auto-marked"   

# Keys
This is the Key list for the operation.  Portals, Required, On-hand and Capsule data is for clear organization.  
# Export Op
This allows you to export the operation in its current state to other people.  
1. An operation which is exported in this way MAY fall into the hands of the wrong faction.  
2. It is better to have players join a team and utilize Wasabee.  
3. If using Draw Tools Export, you only get the links.  Markers are not currently supported.  
4. Export Op does not export to stock intel.  