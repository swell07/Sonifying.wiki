**AudioContext** - _dac? or 总输出_  
ac = new AudioContext(); //初始化   
ac.out.addInput(wp); //加入input  
ac.start();  
  
**WavePlayer** － _类似Cycle~ Phasor~ Saw~_  
(ac, 440, Buffer.SINE) ==> output/ input frequency(可以被glide替换)/ signal type (periodic)  

**Gain** - _音控？  
(ac, 1, 0.2);  ==> output/ 1代表线路，几入几出/ 0.2代表起始值(可以被gain替换)    
//通常放在AC和WP之间  
g.addInput(wp);   
ac.out.addInput(g);   

**Glides** - _slider＋line?_  
(ac, 0.0, 50); ==> output/ 起始值/ 变换时间milliseconds  
.setValue(mouseX / (float)width);  
可以控制多个parameters  

**加法合成**  
注：直接两个波or多个波叠加，所以是wp叠加!(＊基因与泛音)    
初始化ac，连通masterGain --> 设定frequency --> WP -->设定gain -->连通WP -->连通MasterGain  
gain[i].addInput(wp[i]); //若仅有两个，则可用一个gain控制少数wp  
masterGain.addInput(gain[i]);  

**频率调制FM**  
注：因为是频率调制，所以当然是先改变频率啦，再输入进wp!  
Function frequencyModulation = new Function(m) {  
  public float calculate(){  
  return (x[0].....);  
 }  
}  //函数以x[0]代表2D array变化？直接用于WavePlayer(ac, frequencyModulation, Buffer.SINE)  

**Envelopes** 
(ac, 0.0);//起始值  
 _ADSR/ add attack and decay_   
.addSegement(0.8, 50); ==> over 50ms rise to 0.8  
.addSegement(0.0, 300); ==> over 300ms rise to 0.0  
可以写进函数内控制
