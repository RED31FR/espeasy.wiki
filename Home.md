on System#Boot do
 Pulse,12,0,1500
 timerSet,1,15      //Set Timer 1 for the next event in 10 seconds
endon

On Rules#Timer=1 do 
   //repeat after 15 seconds 
   timerSet,1,15
 
   if [Congelateur#Temperature]>22
    if [SendEmail#Value]=0
     Pulse,12,0,150
     notify 1
     TaskValueSet,5,1,1
    endif
   else
    if [SendEmail#Value]=0
     TaskValueSet,5,1,0
     //Pulse,13,0,150
     //notify 1
    endif
   endif 
endon