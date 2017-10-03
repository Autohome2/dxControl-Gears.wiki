# Gearbox Configuration in Utils.ino #
The firmware looks up the selected gearbox type in utils to determine what solenoids ,gears,gear pattern etc are applicable to that gearbox.
here is an extract from utils.ino for the A340e config

     case 0: //A340E
            //outputs
            shiftsolenoid[1] = 1;            // shift solenoid active == 1 , pwm == 100, and  not used == 255
            shiftsolenoid[2] = 1;  
            shiftsolenoid[3] = 255;  
            shiftsolenoid[4] = 255;  
            shiftsolenoid[5] = 255;    
            shiftsolenoid[6] = 255;    
            shiftsolenoid[7] = 255;   
            shiftsolenoid[8] = 255;   
            lockup_solenoid[1] = 1;     //   
            lockup_solenoid[2] = 255;     // lockup solenoid pin active    
            starter_inhibit = 1;        //inhibit relay use enable/disable   
            spareOut[12] = 255;   
            spareOut[13] = 255;   
            spareOut[14] = 255;   
            spareOut[15] = 255;   
            spareOut[16] = 255;   
            spareOut[17] = 255;    
            spareOut[18] = 255;   
            spareOut[19] = 255;   
            spareOut[20] = 255;   
            spareOut[21] = 255;    
            spareOut[22] = 255;    
            spareOut[23] = 255;     
            spareOut[24] = 255;    
            spareOut[25] = 255;   
            spareOut[26] = 255;   
            spareOut[27] = 255;   
            spareOut[28] = 255;    
            spareOut[29] = 255;   
            spareOut[30] = 255;   
            spareOut[31] = 255;    
            spareOut[32] = 255;    
            //shift pattern   
            gear[1] = 1;                // solenoid pattern eg 1 is only shiftsolenoid1    
            gear[2] = 3;                // solenoid pattern eg 3 is both shiftsolenoid1 and solenoid2   
            gear[3] = 2;                // shiftsolenoid pattern eg 2 is only solenoid2    
            gear[4] = 255;   
            gear[5] = 255;   
            gear[6] = 255;   
            gear[7] = 255;    
            gear[8] = 255;      

            rev_gear = 1;   
       Break;   
## Outputs ##
Any output that is NOT in use should be set to 255.
An output of simple on/off only should be set to 1
An output that requires a pwm signal set to 100 

## Gear pattern ## 
The gear pattern is put into the gear[x] entries.
A unused gear should be set to 255.
A gear that is valid should be set to the decimal value created by the bit pattern of the solenoids needed.

    eg:             gear[2] = 3;                // solenoid pattern eg 3 is both shiftsolenoid1 and solenoid2

  In binary 3 == 00000011 , shiftsolenoid1 is the lsb bit.  