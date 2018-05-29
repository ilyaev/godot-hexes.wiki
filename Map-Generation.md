Steps to generate map:

* Define Rows and Cols as map dimensions, there are will be Rows x Cols hex cells
* Define Regions_count - number of regions to be generated
* Define Players_count - number of distinct countries in play
* Create Hex/Cell 3D Objects for each cell in map
* Plant region capitals (Region_count) as random cells with rule that distance between capitals can't be less than 2(3)
* Mark all cells with their respective region_id (id of capital closest to cell)
 