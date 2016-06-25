#Function Library

###JoyClear

    int JoyClear(int origVal) { 
	    if (abs(origVal) < 10)
	        return 0 
	    else  
                return origVal;   
        }
    }

Takes input and analyzes value  
- If between -10 and 10, returns 0  
- Otherwise, returns original value  

This function is used to stop to motors from whining when the joysticks are very near zero.