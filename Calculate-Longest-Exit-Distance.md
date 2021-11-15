## Name
Calculate Longest Exit Distance

## Description
Creates a single Path of Travel from a point (on the perimeter of a room within a project) that has the longest distance to its closest exit.

## Thumbnail
<img src="https://github.com/johnpierson/DynamoPlayerSamples/blob/main/Thumbnails/Calculate%20Longest%20Exit%20Distance.png" width="200"/>

## Inputs
- Select Exit Door _(Renamed Select Model Element Node)_
- Select Alternate Exit Door _(Renamed Select Model Element Node)_

## Outputs
- Longest Exit Path _(Renamed Watch Node)_

## Image
![](https://github.com/johnpierson/DynamoPlayerSamples/blob/main/GraphImages/2.13.x/Calculate%20Longest%20Exit%20Distance.png)

---

### Differences After 2.13 upgrade
- Revised to use new single node, `PathOfTravel.LongestOfShortestExitPaths`
- Fix overlap
- Added watch node for output.
- Grouped nodes accordingly