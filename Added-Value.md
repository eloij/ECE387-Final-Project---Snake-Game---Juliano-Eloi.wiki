`void setDirection() {
    if((ypr[1] * 180/M_PI)<(-30) && (ypr[2]*180/M_PI)>(-15) && (ypr[2]*180/M_PI)<15){//up
          if(curDirection!=2)
            newDirection = 1;
   }
   else if((ypr[1] * 180/M_PI)>30 && (ypr[2]*180/M_PI)>-15 && (ypr[2]*180/M_PI)<15){//down
           if(curDirection!=1)
             newDirection = 2;
   }
   else  if((ypr[1] * 180/M_PI)>(-15)&&(ypr[1] * 180/M_PI)<15 && (ypr[2] * 180/M_PI)<(-20)){//left
           if(curDirection!=4)
             newDirection = 3;
   }
   else if((ypr[1] * 180/M_PI)>(-15) &&(ypr[1] * 180/M_PI)<15 && (ypr[2] * 180/M_PI)>20){//right
           if(curDirection!=3)
             newDirection = 4;
   }
}
`
Since the four original buttons were exchanged for an Accelerometer/Gyroscope and the values of this new device are not stable it was necessary to create a logic that would not let the sudden vibrations and alterations of value of the 74HC595  affect the movements of the snake, but it could be used as a controller at the same time. The solution was to create a bound in which the angle would be considered as 0 degrees, by tests, the best angle reached was 15 degrees for the angle that was not been altered (so that it would 0 at all times), 30 degrees for the Y axis while it is been moved and 20 degrees for the X axis that is been moved (the difference between X and Y axis are caused because the Y axis seems to be more sensitive to noise than the X axis while the user is moving it).

The rest of the code has not been changed from the scratch, but when fusing both codes some thought was needed in which way to set both interruptions (the interruption to set the timer of the snake game and the interruption to inquire the angle on the Accelerometer/Gyroscope) so that the timer was not interrupted by the controller.