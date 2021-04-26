This wiki is an incomplete WIP

# **Installing Wasabee**

### NOTE: The Wasabee team recommends using Chrome as the browser for anything Wasabee related.  Chrome is the ONLY browser that is known to fully support all features.  Wasabee relies upon IITC-CE in order to function. Regardless of platform, you must have already installed IITC-CE from [https://iitc.app/](https://iitc.app/) in order to use Wasabee.

## Desktop:

Navigate to [https://am.wasabee.rocks/static/prod/wasabee.user.js](https://am.wasabee.rocks/static/prod/wasabee.user.js) and you will see the install screen. Click the install button to proceed.  Once Wasabee is installed you will need to refresh (F5) the intel page in order to see and interact with Wasabee.

## Android Mobile:

Navigate to [https://am.wasabee.rocks/static/prod/wasabee.user.js](https://am.wasabee.rocks/static/prod/wasabee.user.js) and select the IITC-CE app in the program selection menu. From there you will be asked if you want to install. Click okay. IITC should automatically reload. If not, please manually reload from the menu.

## iOS Mobile:

Please see this tutorial video on how to install Wasabee on iOS devices: [https://www.youtube.com/watch?v=UTNW6w1WCqk&list=PLyku9nmtwrADKQM9_EZk7NYbZXVOrBhXa&index=2&t=4s&ab_channel=ScotBontrager](https://www.youtube.com/watch?v=UTNW6w1WCqk&list=PLyku9nmtwrADKQM9_EZk7NYbZXVOrBhXa&index=2&t=4s&ab_channel=ScotBontrager)




* Basic Usage
** drawing a field using quickdraw
*** modes
*** guides
** autodraws
*** various types
*** how to use madrid
** the link dialog if you are a recovered smurf used to reswue

** blockers
*** cached / reset
*** self-block detection
*** disabling blocker layer for performance

[Setting Link Color](https://github.com/wasabee-project/Wasabee-IITC/wiki/Changing-Link-Color)

** using the links dialog

** markers
*** types
*** state (pending/assigned/ack/complete)
*** markers dialog

** the checklist
*** setting order

* Using the server
** logging in

** pushing ops to server
*** updating
*** multiple-editor communication, rebase, etc...
*** don't forget to push/update after a change

** teams
*** creating a team
*** adding agents to teams (must be in W first)
*** join link token (recommended method for most situations)
*** squads

** permissions
*** giving a team permission to your op
*** read / write / assigned-only

** assignments
*** gotta push the op to the server first
*** gotta give teams permission second
*** assign via checklist or markers dialog
*** marking state (pending/assigned/ack/completed)

** Agent location
*** send location via : (in order of preference) the mobile client, the IITC plugin, webui, telegram
*** displaying agent location

** firebase real-time updates
*** IITC plugin and mobile app should update automatically when a change is pushed
