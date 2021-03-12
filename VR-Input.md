## (Public - Static)

Booleans for when an Input is pressed, released, and or held 

Nested Enum 

Name : "Input"
Contains
[
   A = 10,           
   B = 20,            
   X = 30,           
   Y = 40,
            
   LeftTrigger = 1,           
   RightTrigger = 2,            
   LeftGrip = 3,           
   RightGrip = 4
]

Methods:

* GetButtonDown(Input input) - True if said input has been pressed on that targeted frame
* GetButtonHeld(Input input) - True if said input has been held past the targeted frame
* GetButtonUp(Input input) - True if said input has been released on the targeted frame
