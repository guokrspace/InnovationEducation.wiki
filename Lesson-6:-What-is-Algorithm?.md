## What is an Algorithm
The [Wikipedia](https://en.wikipedia.org/wiki/Algorithm) says "Algorithm is a self-contained step-by-step set of operations to be performed. Algorithms perform calculation, data processing, and/or automated reasoning tasks. "

## Let us play a Zionrithm
Zionrithm stands for ZionChurch Algorithm. This is a new way to explore and navigate in ZionChurch. We follow following algorithm to navigate ZionChurch.

```python

while True:
    if class == Innovation class:
        if hit(wall) or hit(door):
            go(left)
        
        if meet(male human):
            say(hello)
            go(left)
     
        if meet(female human):
            say(hi)
            go(right)
        
        if meet(Kyle)
           stop

        go(straight)        
```    
## ... We've got
![zionrithm action](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/Zonrithm.png)

## There is bug!!
We were stuck in a infinite loop some where at the corner of a big hall. Then we know this algorithm is buggy and need to be fixed. The solution is to add a random decision of turning right or left when hitting wall or door. The final algorithm looks like
```Python
while True:
    if class == Innovation class:
        if hit(wall) or hit(door):
            direction = random(left, right, turnaround)
            go(direction)
         
        if meet(male human):
            say(hello)
            go(left)
     
        if meet(female human):
            say(hi)
            go(right)
        
        if meet(Kyle)
           stop

        go(straight)    
```
## Action again with the fix
![infinite loop](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/infiniteloop.png)


