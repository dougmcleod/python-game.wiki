Welcome to the python-game wiki!
---movement, day night cycle and command base code---
import random
from random import randint
import re
class player:  #will be changed just temporary 
    def __init__(self):
        self.name = ""
        self.health = 10
        self.xcord = player.xcord
        self.ycord = player.ycord
        self.time = player.time
    def moveforward(self):
        print("{} takes a step and movesforward".format (self.name))
        player.ycord += 1 #when this happens y cord goes up changing cordinates and player location
        player.time += 1 #increases the time by one
        while player.time >23: #if the time is over 23 it resets to 0 and a new day begins
            player.time -= 23
    def movebackward(self):
        print('{} takes a step and moves backward'.format(self.name))
        player.ycord -= 1
        player.time += 1
        while player.time >23:
            player.time -= 23
    def moveleft(self):
        print('{} takes a step and moves left'.format(self.name))
        player.xcord -= 1
        player.time += 1
        while player.time >23:
            player.time -= 23
    def moveright(self):
        print('{} takes a step and moves right'.format(self.name))
        player.xcord +=1
        player.time += 1
        while player.time >23:
            player.time-= 23
    def location(self):
        print('{} is currently at {},{}'.format(self.name,self.ycord,self.xcord))
    def help(self): print("{} can move by doing move, go, step or walk (in directions) forward, backward, left or right to move.\n"
                          "{} knows that where am i?, location, map, coordinates: will check current location.\n"
                          "{} knows that cycle, look up, night?, day?: will check if its night or day.\n"  #add stuff here for when a new command is added
                          "{} knows that time?, look at sundial, look at shadow, hour, what is the time?: will tell him the current hour.\n"
                          "{} knows that help, commands, what can i do?: will display this list of guidance".format(self.name,self.name,self.name,self.name,self.name))
    def cycle(self):
        if player.time <=10:
            day = True
            if line == 'night': #contextual fillers for one command
                filler = 'can see the sun. It is not night time'
            if line == 'day':
                filler = 'can see the sun. It is day time'
            print('{} {}'.format(self.name,filler))
        if player.time >=11:
            night = True
            if line == 'night':
                filler = 'can see the moon. It is night time'
            if line == 'day':
                filler = 'can see the moon. It is not night time'
            print ('{} {}'.format(self.name,filler))
    def testtime(self):
        if line == 'look at sundial': #gives custom text that is contextual to what the user input was
            filler = 'pulls out their the pocket sundial'
        if line == 'look at shadow':
            filler = 'stares at their shadow'
        if line in ('what is the time,hour,time'):
            filler = 'does the math'
        print ('{} {} and sees that it is {} hours after 0'.format (self.name,filler,player.time))

commands = {                     #plays the commands set out under the play class when player inputs any of the kes
    'go forward': player.moveforward,'move forward':player.moveforward,'step forward':player.moveforward,'walk forward':player.moveforward,
    'go backward':player.movebackward,'move backward':player.movebackward,'step backward':player.movebackward,'walk backward':player.movebackward,
    'go left':player.moveleft,'move left':player.moveleft,'step left':player.moveleft,'walk left':player.moveleft,
    'go right':player.moveright,'move right':player.moveright,'step right':player.moveright,'walk right':player.moveright,
    'location':player.location,'what is my location':player.location,'where am i':player.location,'map':player.location,'coordinates':player.location,
    'help':player.help,'commands':player.help,'what can i do':player.help,
    'cycle':player.cycle,'look up':player.cycle,'night':player.cycle,'day':player.cycle,
    'time':player.testtime,'look at sundial':player.testtime,'look at shadow':player.testtime,'hour':player.testtime,'what is the time':player.testtime
}
print ("Mega Epic python game version 0.1")
player.name = input("What is your character's name?: ")
player.health = int(input('enter health number: '))
time = input('start your quest at night time or day time?: ')
timesplit = time.split()
while len(timesplit) >0:
    if time == 'day':
        player.time = random.randint(0,10)
        print("adventure starting while the sun is out")
        break
    if time == 'night':
        player.time = random.randint(11,23)
        print("adventure starting while the moon is out")
        break
    else:
        print('did not understand,setting time to default of day') #too lazy to loop
        player.time = 0
        break

player.xcord = 0
player.ycord = 0
print ('{} remembers that if swallowed by the unknowns of adventure, thinking about "what can i do?" will help.\n'.format(player.name))
while(player.health > 0): #input loop always asking for a command when not in battle
  line = input("> ").lower()
  args = "".join(line.split())
  line = re.sub('[!?,.;/]','',line) #replaces all the characters in [ ] with blankspace so it doesnt matter if there are periods or question marks
  if len(args) > 0:
    commandFound = False
    for c in commands.keys():
      if line == c[:]: #if line input is equal to a key in commands
        commands[c](player) #c is line so it prints whatever corosponds with the keys that are set up bassically a player.(function)
        commandFound = True
        break
    if not commandFound: #if input does not match any of the keys then commandFound is not true so this prints and then loops
      print("{} has a brain fart and does nothing." .format(player.name))

