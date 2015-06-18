Welcome to the salt-states wiki!


Roles
-----

Each minion should have a grain _roles_ which is a list of all the roles this minion has. A role has a 1:1 correspondence with salt states. Additionaly, roles should be configured in the mine function grains.item:


mine_function:
  - grains.item: [roles]


Environments
------------

Environments are also meant to be configured in grains, and mined.