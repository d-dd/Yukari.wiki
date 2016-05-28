$hug
"Asks yukari to hug you back."

Yukari responds in one of three ways:  
1. User: ....  
2. (image response)  
3. _Yukari hugs user._  


The response depends on luck (random roll), user's time in channel, and user's adds/queues.

Initially Yukari checks whether user is non-guest.  
* Then users stats are retrieved: time_tier [1,3] ; add_tier [1,3].  
* A random number is selected (Gaussian distribution) and rounded to fit [-1,4].  
    *  -1: anything less than 0
    *   0 - 2: rounded to integer
    *   3: everything 3 and above

If <= 0, return result #1
If 4, return result 3
If 1-3, 
random tier 0 or less results in results #1.  
1 - 3 gives results #2  
4 : result #3  

