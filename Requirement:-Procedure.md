Procedure
	> For clarity’s sake, the procedure goes from
	> Ordering fascia from unknown origin to restock(Triggered if a certain Fascia has 5 or less stocking left) Purple events only occur if this condition is met
	> Fascias arrive at the warehouse
	> Check for damage; if undamaged, enter into system - “damaged fascia or incorrect colours” - page 2, paragraph 5
	> Fascias are placed onto racks of Zone A or Zone B (Stocking)
	> Receive an Order (First iteration starts here with an initial state of stocking)
		> Only process four orders at a time
	> Fascias are then sequenced out for their delivery order
		> Each picking request recieves a unique ID
	> Fascia are placed into pallets 
	> The chosen Pallets are then loaded onto a Truck
	> The Truck delivers it and leave a log entry in the system.

+[return to last page](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement-Page)
