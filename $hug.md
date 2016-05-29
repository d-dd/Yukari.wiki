$hug
"Asks yukari to hug you back."

Yukari responds in one of three ways:  
1. User: ....  
2. (image response)  
3. _Yukari hugs user._  


The response depends on luck (random roll), user's time in channel, and user's adds/queues.

Initially Yukari checks whether user is non-guest.  
* Then users stats are retrieved: time_tier [1,3] ; add_tier [1,3].  
* A random number is selected `g` (Gaussian distribution) and rounded to fit [-1,4] `q`.  
    *  `q` = -1 for `g` < 0
    *  `q` = min(int(x), 4) for `g` >=0


If `q` <= 0, return result #1  
If `q` = 4, return result #3  
if `q` < 4 and q > 0:  
* random tier 0 or less results in results #1.    
* 1 - 3 gives results #2    
* 4 : result #3    

