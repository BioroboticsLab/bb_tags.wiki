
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
t = Text("Bee Hamming code (16,11) Even Parity " + str(numT) + " Tags, " + str(canvasW) + " x " + str(canvasH) + " mm" , 75, canvasH*2-2)
t.set_font_size(8)

s.addElement(t)

#the file is saved
s.save('./testOutput/Bee16bitsEven.svg', encoding='UTF-8')
print('done! ' + str(numT) + ' Tags')
```

One more snippet
```
#!python
    #Tag's ID
    tID = int(ind%maxID)
    #The ID in 11 bits
    markBin = getBin(tID,numBits)
    #The ID in Hamming code (16,11)
    markBin2= hamming_16_11_encode(markBin)    
    #The marker is printed
    drawTag(s,markBin2,cx,cy,rC,SWC,rA,rO,SWO)
```
One more snippet
```
#!python
#this function calculates the partity bit of an integer
def parity(s,opt):
    if opt == 'even':
        return str(str.count(s, "1") % 2)
    elif opt == 'odd':
        return str((str.count(s, "1")-1) % 2)
```

One more snippet
```
#!python
#this function returns x in binary with n bits
def getBin (x,n):    
    return (bin(x)[2:].zfill(n))
```
One more snippet
```
#!python
#this function calculates the partity bit of an integer
def parity(s,opt):
    if opt == 'even':
        return str(str.count(s, "1") % 2)
    elif opt == 'odd':
        return str((str.count(s, "1")-1) % 2)
```
One more snippet
```
#!python
# Encode a customized version of the hamming code with general parity bit, a blockLength from 16 and a msgLength of 11  
def hamming_16_11_encode(bin11):
    # First parity bit
    E1 = parity(bin11[0] + bin11[1] + bin11[3] + bin11[4] + bin11[6] + bin11[8] + bin11[10], 'even')
    # Second parity bit
    E2 = parity(bin11[0] + bin11[2] + bin11[3] + bin11[5] + bin11[6] + bin11[9] + bin11[10], 'even')
    # Third parity bit
    E4 = parity(bin11[1] + bin11[2] + bin11[3] + bin11[7] + bin11[8] + bin11[9] + bin11[10], 'even')
    # Fourth parity bit
    E8 = parity(bin11[4] + bin11[5] + bin11[6] + bin11[7] + bin11[8] + bin11[9] + bin11[10], 'even')
    # Global parity bith
    P  = parity(E1 + E2 + bin11[0] + E4 + bin11[1:4] + E8 + bin11[4:11], 'even')
    
    hamming = E1 + E2 + bin11[0] + E4 + bin11[1:4] + E8 + bin11[4:11] + P
    
    return hamming
```