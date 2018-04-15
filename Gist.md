Simulation in R

```
coin <- function() rbinom(1,1,0.5) #bernoulli
headCount <- function(c) if(c) sum(replicate(2, coin())) else sum(coin()) 
simul <- function(n) sapply(replicate(n, coin()), headCount)
> s <- simul(10000)
> table(s)
s
   0    1    2 
3697 5007 1296 
```