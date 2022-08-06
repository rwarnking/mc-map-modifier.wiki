# _Wiki of the Minecraft Map Modifier_

# Description

This project allows you to modify a Minecraft map.
The available modifications are:
- [Fill air pockets](#fill-air-pockets)
  - tested values: 1
- [Remove blocks inside the water](#remove-water-blocks)
  - tested values: 1, 2, 3
- [Replace solid areas](#replacing-blocks)
  - tested values: 0, 1, 2, 3, 4
  - recommended value: 2
- Fill a cave at a given position
- Dig a railway tunnel between a start- and an endpoint

# Problem Description

This sections explains features that this software has and the problems that can be fixed with it in more detail.

## Fill air pockets

Some older maps might have problems with holes that appear seemingly random. These holes
are most often 1 to 10 blocks in size and create a world that is more like cheese than solid.
Using this modifier air pockets up to a specified size should be removed and filled
either by using simple stone blocks or using a replacement map.

<p float="left">
  <p>
  The left image shows an example of a .mca file where a lot of holes were generated.
  The right image shows the same spot but after applying the algorithm with size 1.

  As can be seen most of the holes where removed, only those of bigger size are still present.
  </p>
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_airp_before.png" alt="Air pockets before" width="45%" />
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_airp_after.png" alt="Air pockets after" width="45%" />
</p>

## Remove water blocks
Similar to the air pockets is it possible for older maps to spawn blocks inside waterbodies.
This might not be recognizable for smaller lakes but for big oceans it is easy to see if there
are some stone blocks without any connection to other solid blocks.
It is most likely that the blocks that create the air-pockets are the same which get placed in
the ocean.
Using this modifier allows to remove these misplaced blocks, replacing them with water.

<p float="left">
  <p>
  The left image shows an example of a .mca file where blocks inside an ocean can be found.
  The right image shows the same spot but after applying the algorithm with size 1.

  As can be seen some of the structures were removed.
  </p>
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_waterb_before.png" alt="Water blocks before" width="45%" />
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_waterb_after.png" alt="Water blocks after" width="45%" />
</p>

## Replacing blocks
Even though porting an old map to a newer version is possible without any problems,
this does not result in replacement of blocks that are already generated.
This modifier can be used to achieve that. All blocks that are usually found below `y=70`
are checked and replaced if a replacement map is given. The replacement block is received by
looking at the same spot in the replacement map. Therefore it is beneficial to
use the same seed as the original map for the replacement map.
The seed of a map can be obtained by using the ingame command:
```bash
/seed
```
The neighborhood parameter determines the amount of blocks that are between the first
replaced block and an transparent block. This is used to reduce the possibility of
destroying handmade structures. Due to the neighborhood parameter no blocks are
replaced that are visible.

<p float="left">
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_replb_before.png" alt="Block replacement before" width="45%" />
  <img src="https://github.com/rwarnking/mc-map-modifier/blob/master/docs/images/ex1_replb_after.png" alt="Block replacement before" width="45%" />
</p>

# Implementation Details

The algorithm for all modifications can be divided into the following steps:
- classification
- identification
- modification
- copying

The first two steps are calculated for a complete region. This is done to allow for
multiprocessing and prevent borders between chunks where the algorithm would either not
be able to run or would need a extensive special case.

The Idea is, to assign each block to one of two or three groups, such that it is known
whether a block may be of interest and therefore adjusted later, or totally uninteresting
for the given modification.

After that a labeling algorithm is used to get all connected groups of one type.
This allows to loop through all groups and check whether they should be modified.
One possibility is to use the size of the group as a criterion - meaning that for example
is the group is of size one, than it is known that there is a single block of the
given type created by the classification step.

Using this data the modification step loop through all blocks of the region an modifies
the blocks that where identified accordingly.

## Filling algorithm

### Classification
### Identification

## Deletion algorithm

## Replacement algorithm