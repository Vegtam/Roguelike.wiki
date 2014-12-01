import os
from random import randrange


class GameObject(object):
    def __init__(self):
        self.xPosition = 0 #identifies position of GameObject on X Axis  
        self.yPosition = 0 #identifies position of GameObject on Y Axis
        self.zPosition = 0 #identifies position of GameObject on Z Axis
        
class Tile(object):
    def __init__(self, tileID):
        self.displayIndex = tileID #for use by display

class Terrain(GameObject):
    def __init__(self, terrainID):
        #creature movement multiplier; no movement = 0, dirt = 5, flat stone = 10
        self.moveRate = self.getMoveRate(terrainID)
        self.display = Tile(terrainID)

    def getMoveRate(self, terrainID):
        #needs work but wanted a hookpoint
        if terrainID == 0: #no terrain
            return
        elif terrainID == 1: #ocean
            return(0)
        elif terrainID == 2: #sand
            return(3)
        elif terrainID == 3: #short grass
            return(4)
        elif terrainID == 4: #dirt
            return(5)
        elif terrainID == 5: #swamp
            return(1)
        elif terrainID == 6: #flat stone
            return(10)

class TerrainGenerator(object):
    def __init__(self, surroundingTerrain = [0,0,0,0,0,0,0,0]):
        self.generateTerrain(surroundingTerrain)

    def generateTerrain(self, surroundingTerrain):
        if sum(surroundingTerrain) == 0:
            terrain = randrange(6)
            return(terrain)
        else:
            terrain = randrange(6)
            compatibleTypes = [] #for future use to prevent extremes in terrain proximity
            compatibleTypes.append(getCompatibleTypes(randrange(6)))
            return(terrain) #will return a random compatible type of terrain                        
                
            
                
        

class MapGenerator(object):
    def __init__(self, xPosition, yPosition, xSize, ySize):
        testMap = os.path.join("/home","luke","testMap.txt")
        x = 0
        y = 0
        terrainGenerator = TerrainGenerator()
        #/home/luke/NetBeansProjects
        with(open(testMap, mode = 'w')) as curMap:
            for i in range(ySize):
                line = ''
                for j in range(xSize):
                    line += str(terrainGenerator.generateTerrain([0,0,0,0,0,0,0,0]))
                print(line)

generatorOn = MapGenerator(0,0,32,32)