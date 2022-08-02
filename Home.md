> This wiki is an incomplete WIP

# Installing Wasabee-IITC

If you need a copy of the current release - you can download wasabee from: https://cdn2.wasabee.rocks/iitcplugin/prod/wasabee.user.js

> The Wasabee team recommends using Chrome as the browser for anything Wasabee related.  Chrome is the ONLY browser that is known to fully support all features.  Wasabee relies upon IITC-CE in order to function. Regardless of platform, you must have already installed IITC-CE from [https://iitc.app/](https://iitc.app/) in order to use Wasabee.


> If your .rocks email is different than the email you use for intel, you need to use OneTimeToken for Wasabee login. The token can be found on the settings page on your regional server.

## Wasabee-IITC on Desktop

Navigate to [https://cdn2.wasabee.rocks/iitcplugin/prod/wasabee.user.js](https://cdn2.wasabee.rocks/iitcplugin/prod/wasabee.user.js) and you will see the install screen. Click the install button to proceed. Once Wasabee is installed you will need to refresh (F5) the intel page in order to see and interact with Wasabee.

## Wasabee-IITC on Android Mobile

Navigate to [https://cdn2.wasabee.rocks/iitcplugin/prod/wasabee.user.js](https://cdn2.wasabee.rocks/iitcplugin/prod/wasabee.user.js) and select the IITC-CE app in the program selection menu. From there you will be asked if you want to install. Click okay. IITC should automatically reload. If not, please manually reload from the menu.

## Wasabee-IITC on iOS IITC Mobile

Please see this tutorial video on how to install Wasabee-IITC on iOS devices: [https://www.youtube.com/watch?v=UTNW6w1WCqk](https://www.youtube.com/watch?v=UTNW6w1WCqk)

<a href="http://www.youtube.com/watch?feature=player_embedded&v=UTNW6w1WCqk
" target="_blank"><img src="http://img.youtube.com/vi/UTNW6w1WCqk/0.jpg" 
alt="Tutorial for installing Wasabee on iOS" border="10" /></a>

# Verifying installation

When Wasabee is active your screen will show a upper left vertical toolbar with the five Wasabee buttons.

> TODO: Insert image illustrating the Wasabee toolbar with the five buttons.

In IITC's link section you can activate **About Wasabee** to open the **About Wasabee** dialog window, telling you the current version of Wasabee-IITC installed..

> TODO: Insert image illustrating About Wasabee dialog.

# The Toolbar buttons

Button | Name | Description 
-------|------|-----
<img width="28px" style="vertical-align: top;" src="https://github.com/wasabee-project/Wasabee-IITC/blob/master/src/code/images/toolbar_wasabeebutton_out.svg"/> | Wasabee | Main menu controlling server access, available operations and Settings dialog.
<img width="28px" style="vertical-align: top;" src="https://github.com/wasabee-project/Wasabee-IITC/blob/master/src/code/images/toolbar_viewOps.svg"/> | [Operation](https://github.com/wasabee-project/Wasabee-IITC/wiki/Operation)| Allow you to control the active operation.
<img width="28px" style="vertical-align: top;" src="https://github.com/wasabee-project/Wasabee-IITC/blob/master/src/code/images/toolbar_quickdraw.svg"/> | [Quick Draw Layers](Quick-Draw) | Allow to quickly draw Herringbone fields (two anchors and spines) or individual links.
<img width="28px" style="vertical-align: top;" src="https://github.com/wasabee-project/Wasabee-IITC/blob/master/src/code/images/toolbar_addlinks.svg"/> | Links | Access to Add Links dialog and Auto-Draw (fields) dialog.
<img width="28px" style="vertical-align: top;" src="https://github.com/wasabee-project/Wasabee-IITC/blob/master/src/code/images/toolbar_addMarkers.svg"/> | Markers | Set and edit markers.

# Basic Usage


- Drawing fields using [Quick Draw Layers](Quick-Draw), covering modes to toggle between anchor-spine / link mode and seeing visual link guides. Or the link dialog if you are a recovered smurf used to reswue

- Autodraws
  - Multimax (Maximize Layers/MU from two anchors)
  - Fan Field [(Maximize Fields/AP)](https://www.youtube.com/watch?v=C97xCtswH2E)
  - Starburst
  - Onion (Maximize Annoyance/Difficulty to kill)
  - Homogeneous Field [(Uniform Multilayer)](https://www.youtube.com/watch?v=OvxD-iMgVPM)
  - Madrid Protocol (Multimax, but from every anchor)
  - Save Links
  - Flip flop

- Blockers
  - cached / reset
  - self-block detection
  - disabling blocker layer for performance

- [Easily Fixing Drawing Mistakes] (https://github.com/wasabee-project/Wasabee-IITC/wiki/Solving-OP-Design-Problems---How-To-Easily-Fix-What-You-Just-Messed-Up)

- [Setting Link Color](Changing-Link-Color)

- Using the links dialog

- [Markers](https://github.com/wasabee-project/Wasabee-IITC/wiki/Markers)

- The Checklist
  - setting order

# Advanced Usage for Operations
- Server functions in Wasabee-IITC
  - logging in
  - using an alternate server

- Using the WebUI

- [Tracking Keys](https://github.com/wasabee-project/Wasabee-IITC/wiki/Key-management-in-Wasabee)

- Pushing ops to server
  - updating
  - [Working with multiple editors](https://github.com/wasabee-project/Wasabee-IITC/wiki/Multiple-Simultaneous-Editors)
  - don't forget to push/update after a change

- [Teams](https://github.com/wasabee-project/Wasabee-IITC/wiki/Teams)
  - creating a team
  - adding agents to teams (must be in W first)
  - join link token (recommended method for most situations)

- [Operation Permissions](https://github.com/wasabee-project/Wasabee-IITC/wiki/Operation-Permissions)

- Assignments
  - gotta push the op to the server first
  - gotta give teams permission second
  - assign via checklist or markers dialog
  - marking state (pending/assigned/ack/completed)

- Agent location
  - send location via : (in order of preference) the mobile client, the IITC plugin, webui, telegram
  - displaying agent location

- [Firebase real-time updates](https://github.com/wasabee-project/Wasabee-IITC/wiki/Wasabee-and-Firebase-Cloud-Messaging)

- Associated Plugins
  - [Here](https://github.com/wasabee-project/Wasabee-IITC/wiki/Wasabee-Associated-Plugins) is where a list of plugins are which work with Wasabee and IITC

## Niantic TOS and Wasabee

Overall information is [Here](https://github.com/wasabee-project/Wasabee-IITC/wiki/Niantic-TOS-and-Wasabee). Anything within Wasabee which may come under scrutiny vs the TOS will be referenced in those Specific areas, and full explanations to current actual processes will be included.
