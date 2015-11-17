```python
#direction is a boolean
#true is forward; false is left
def drive(direction):
    while (autonomous and enabled):
        if (direction == True):
            drive a bit forward
        else:
            drive a bit left
        get reading from <direction> sensor
        if (sensor == True):
            drive(not(direction))