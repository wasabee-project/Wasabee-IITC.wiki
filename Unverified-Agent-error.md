# Problem: Agent names are being displayed as UnverifiedAgent_{numbers}

# Best solution:
Have the agents in question verify their identity with the Niantic community

# Other good solutions:
Make sure the agents are registered at V and Rocks and their information there is not set to hidden/private.

# Background
Niantic does not provide a way for third-parties like Wasabee to get a person's Ingress agent name for a google ID (or any other identifier). Wasabee doesn't "just know" who an agent is.

If an agent has done the Wasabee verification with the Niantic community system, we always trust that information.

Otherwise, to resolve a person's google ID to an Ingress name, wasabee searches [v.enl.one and enlightened.rocks](https://github.com/wasabee-project/Wasabee-IITC/wiki/Wasabee,-v.enl.one-and-enl.rocks) to see if the agent is already known to the ENL communities. If the google ID is linked at either one, wasabee uses that information to determine how to display the agent's name.