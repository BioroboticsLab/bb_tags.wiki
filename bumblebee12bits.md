First snippet
```
#!python
#Number of bits to be used for the ID
numBits = 11
maxID = math.pow(2,numBits)

#Units in mm
canvasW = 210
canvasH = 405
```
Second snippet
```
#!python
#ALL THESE VALUES ARE SET ACCORDING TO THE VIEWBOX
# 2 Uniits = 1 mm

#radius of circle
rC = 3.5
#stroke width circle
SWC = 0.1

#radius of arcs
rA = 2.2

#radius of orientation semi-circle
rO = 1.2
#stroke width orientation semi-circle
SWO = 0.0
```

Third snippet
```
#!python
#Distance between tags (number of rC)
dst = 3.5

#Number of rows
row = int(math.floor((canvasH*2-10)/(dst*rC)-1))
#Number of columns
col = int(math.floor((canvasW*2-10)/(dst*rC)-1))

#Number of tags
numT = row*col
```

Fourth snippet
```
#!python
#the set of Tags that was generated
t = Text("Bee 12 Bits Even Parity " + str(numT) + " Tags, " + str(canvasW) + " x " + str(canvasH) + " mm" , 75, canvasH*2-2)
t.set_font_size(8)

s.addElement(t)

#the file is saved
s.save('./testOutput/Bee12bitsEven.svg', encoding='UTF-8')
print('done! ' + str(numT) + ' Tags')
```

The resulting tag follows the same design as the bee tag but with slightly different dimensions.

![TagDimensionsBumbleBee](https://git.imp.fu-berlin.de/bioroboticslab/bb_tags/uploads/01ff8fca47d278ac8816283358c076ff/TagDimensionsBumbleBee.png)