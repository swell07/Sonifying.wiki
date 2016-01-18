[GEN functions](https://csound.github.io/docs/manual/ScoreGenRef.html) (tutorial 3) 
Functions  
1 function number. A negative number requests that the table be destroyed.  
2 Action time of function generation (or destruction) in beats.  
3 Size of function table (i.e. number of points) Must be a power of 2, or a power-of-2 plus 1 if this number is positive. Maximum table size is 16777216 (224) points.  
4 Gen routine number
5 parameters (varies from GEN numbers)  
Here is the example of GEN10
    <CsScore>
    ;function name / start point/ table size / gen-routine num /partial
    f1 0 1024 10 1 str1 str2 str3
    
    ;p1 p2 p3(pre-assigned) / p-field
    i1 0 2 440 5000
    i1 0 2 466.16 2500
    
    </CsScore>

_**Partials**_   
str1, str2, str3, etc. -- relative strengths of the fixed harmonic partial numbers 1,2,3...zero if not required