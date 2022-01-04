## Name
Calculate Room Occupancy Load

## Description
This workflow will report information about the selected room and its occupancy load based on the allowable number of occupants per unit area.

## Thumbnail
N/A - Jingyi is making the thumbnails now

## Inputs
- Select Room _(Renamed Select Model Element by Category node)_
- Allowable Area per Occupant _(Renamed Number node)_

## Outputs
- Result _(Renamed Watch Node)_

## Image
![](https://github.com/johnpierson/DynamoPlayerSamples/blob/main/GraphImages/2.13.x/Calculate%20Room%20Occupancy%20Load.png)

---

### Differences After 2.13 upgrade
- Fix overlap
- Added watch node for output.
- Grouped nodes accordingly
- Migrated to Python3 for selection node