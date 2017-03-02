Actions(worker)
      Pickers
	> Pick fascia from racks according to the Order; identified by their attributes (color, for example) into pallets which contains 4 fascia
		> The pickers dont put them into pallets, the pickers put them onto their 
forklift, which can hold 8 fascia
	> All Fascia must be the same Orientation in the same Pallet
	> Load the pallets into trucks
      Sequencer
            > Place eight fascia into two pallets, one for front fascia and one for rear fascia; they are to be sequenced chronologically.
            > Checks for correctness after sorting(Are the fascias in the right container of the right orientation?)
            > Record the SKU for each individual fascia chronologically
            > Check again for correctness(Are the fascia in the chronological order?)
            > Delete the pallet if incorrect(Applicable for either tests)
      FAX
            > Creates orders.
	> Specifically creates ONE order per FAX.
	> Each order arrives to a fax machine



+[return to last page](https://github.com/PkHutch/CSC207H1SProject/wiki/Requirement-Page)