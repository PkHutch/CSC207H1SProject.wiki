# Actions

N/A

# Attributes

### [Fax Machine](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Fax-Machine)s

A warehouse has multiple [fax machine](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Fax-Machine)s, which receives [fax](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Fax)es.

### [Floor](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Floor)

A warehouse [floor](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Floor) contains the [zone](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement:-Floor#requirement-zone)s.

### Loading Bay

Similar to the warehouse floor, but instead for unloading and loading trucks.

### Reserve

A reserve room has the extra fascia, but it is in unlimited supply.

### Server

A server controls the communication between the workers.

### Workers

The workers fulfill the many different roles of the warehouse, facilitating actions.

# Description

Acts similar to a container, containing the entities that act within it. The loading bay was never mentioned, but seems reasonable considering trucks unload from the floor, and load to the reserve. The fax machines might belong in the server, but the server doesn't actually "exist" per se, and instead controls the logic for that warehouse. It controls basically all the decision making, whereas the workers do the actions. The fax machines communicate directly with the server.


