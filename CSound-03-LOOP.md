[_{ Statement_](http://www.csounds.com/manual/html/leftbrace.html) /loop times, macro name (pre-defined, value advances from 0 to [loop times-1] )  
2D array?

    { 4 CNT 
       { 8 PARTIAL ;inside loop
    
            i1  [0.00 + 0.75 * $CNT.]   [800 + (200 * $CNT.) + ($PARTIAL. * 20)]
       
        }
    }
  
[_R Statement_](http://www.csounds.com/manual/html/r.html)

    <CsSound>
    f 1 0 16384 10 1
    ;repeat this section 6 times
    r6 REPS_MACRO
    
    i 1 00.10 00.10 $REPS_MACRO 1760   
    i 1 00.10 00.10 $REPS_MACRO 880  
    
    ; the end of the section
    s  
    </CsSound>
  