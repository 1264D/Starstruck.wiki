#Function Library

###JoyClear

    int JoyClear(int origVal) { 
	    if (abs(origVal) < 10)
	        return 0 
	    else  
                return origVal;   
        }
    }

Takes  Joystick input and analyzes value  
- If between -10 and 10, returns 0  
- Otherwise, returns original value  

This function is used to stop to motors from whining when the joysticks are very near zero.

###PowerCap

     int PowerCap(int motorPower){ //intake joystick position
	    if(abs(motorPower) <= 127){ //if power value is between 127 & -127 then return actual power
		 return motorPower;
	    }
	    else if(motorPower > 127){ //if above 127, set to 127
		 return 127;
	    }
	    else{ //if below -127, set to -127
		 return -127;
	    }
    }

Takes Motor Power input and analyzes value
-If within range of -127 and 127, then return normal value
-If below -127, then set to -127
-If above 127, then set to 127

This functions stops code from setting motor power to a value it cannot handle.