## Quality

Constant Bit Rate to Variable Bit Rate

### Vorbis
```
CBR | VBR
-----------   
500   10      
320   9
256   8
224   7
192   6
160   5
128   4
96    2
64    1.5
48    1
```

### AAC
```
CBR | VBR
-----------   
400   2      
320   2
256   1.6
224   1.4
192   1.2
160   1
128   0.8
96    0.6
64    0.4
48    0.3
```

## Hard Limiter

https://ffmpeg.org/ffmpeg-filters.html#alimiter

#### Decibels to FFmpeg `alimiter` Value


```
dB  |  FFmpeg
-------------
-1     0.9
-2     0.8
-3     0.7
-4     0.65  
-5     0.55
-6     0.5
-7     0.45
-8     0.4  
-9     0.35			
-10    0.3	
-11    0.275	
-12    0.25	
-13    0.225 
-14    0.2  
-15    0.175
-16    0.15 
-17    0.135
-18    0.115
-19    0.1
-20    0.0975
-21    0.085
-22    0.08
-23    0.07
-24    0.0625
```