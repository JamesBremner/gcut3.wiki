# Instance

This file specifies the inventory, and the demands to be cut from the inventory.

The file is a space delimited text file with 6 columns.  The lines can be in any order.

| Column | Description
|---|---|
1 | i for inventory<br> d for order demand
2 | Length
3 | Width
4 | Height
5 | Count of items with this dimension
6 | ID<br> string with no spaces<br> must be unique

The dimensions can be at any scale and in any units, so long as every line uses the same scale and units.

Although columns 2,3,4 are labelled L,W,H the dimensions may be entered in any order.

Example:

```
i 6000 1250 5500 1 4614
i 6000 1250 5500 1 4615
d 12000 1500 7500 3 299493
i 10000 1500 9500 1 7352
i 10000 1500 9500 1 7353
d 12000 1500 9500 2 337737
```

# Solution

This file specifies how the orders are to be cut from the inventory.

The file is a space delimited text file.  There are three line formats

## order allocated to stock

| column | description
|---|---|
1 | a for allocation
2 | inventory id
3 | order id
4 | order location in inventory length
5 | order location in inventory width
6 | order location in inventory height
7 | 1 if order rotated to fit, 0 otherwise

## cut

| column | description
|---|---|
1 | c for cut
2 | inventory id
3 | L,W or H dimension orthogonal to cut plane<br> L is greatest dimension, H is least dimension
4 | location along orthogonal dimension
5 | location along H dimension

## unpacked 

There was no suitable stock available for these orders

| column | description
|---|---|
1 | u for unpacked
2 | order id

## depleted inventory

| Column | Description
|---|---|
1 | i for inventory
2 | Length
3 | Width
4 | Height
5 | Count is always 1
6 | ID<br> string with no spaces

Currently the depleted inventory contains unused stock and the remaining part of used stock i.e levels that have not been cut

## wastage

| Column | Description
|---|---|
1 | w for wastage
2 | volume of stock wasted

Currently, levels are cut from stock and the remaining stock height is adjusted then returned to the inventory.
The remainder of cut levels are discarded and added to the wasted volume.

## Example

```
a 4614 46 0 0 0
a 4614 46:2 5 0 0
a 4614 46:3 0 2 0
a 4614 46:4 5 2 0
c 4614 W 2 0
c 4614 L 5 0
c 4614 W 4 0
i 10 5 0 1 4614
```

Note o1:2 means the second copy of the item specified with ID of o1 and a demand count of 2 or more.
