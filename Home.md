## Summation Package

**By: Kaily Rosal**

Type this code to install it in R: 
`devtools::install_github("KailyR/Summation-")`

### Introduction 

Summation is defined as an addition of a sequence of numbers. It is commonly used in statistics. I created functions for two formulas that use summation which are the variation of a population `varpop()` and variation of a sample `varsam()`.

The variation of data tells someone how spread out the data is and how close the data points are to the mean. The population variance is used when someone does have all the available data and the sample variance is used when someone does not. 

The motivation behind creating this package is so that someone can quickly calculate those two formulas. Additionally, I added the function `summ()` where someone can construct their own summation formula. It skips the set where someone assigns a set of integers to 'i' and it results in one line of code. 


### Methods 

__The variation of a sample `varsam()` follows the formula below:__ 

$S^2 = \sum \frac{(x - \overline{x})^2}{(n-1)}$

x = elements in the sample

$\overline{x}$ = sample mean 

n = sample size

When a set of integers is put typed into this function, x is every integer, $\overline{x}$ is the mean of the set of integers, and n is how many integers are in the set. 

The code I used is shown below:

```{r, eval=FALSE}
varsam <- function(x){
  equation <- eval(((x-mean(x))^2)/(length(x)-1))
  sum(equation)
}
```

__The variation of a population `varpop()` follows the formula below:__

$\sigma ^2 = \sum \frac{(x - \mu)^2}{N}$

x = elements in the population 

$\mu$ = population mean 

N = population size 

When a set of integers is put typed into this function, x is every integer, $\mu$ is the mean of the set of integers, and N is how many integers are in the set. 

The code I used is shown below: 

```{r, eval=FALSE}
varpop <- function(x){
  equation <- eval(((x-mean(x))^2)/(length(x)))
  sum(equation)
}
```


__The summation function `summ()` follows the formula below:__

$\sum_{i}^{n}e_{i}$

i = starting index

n = last index 

e = the formula for the terms 

How `summ(i,e)` is used is by first input the i:n then put a comma. Next, input the formula in terms of i and within quotation marks (making it a string). 

The code I used is shown below: 

```{r, eval=FALSE}
summ <- function(i,e){
  i <- i
  equation <- eval(parse(text = e))
  sum(equation)
}
```


__The dataset `x` is  a set of 15 random integers picked from 1 to 15__

The code I used is shown below:

```{r, eval=FALSE}
set.seed(123)
x <-sample(15, replace=T)
usethis::use_data(x)
```



### Results

In order to test the functions `varsam()` and `varpop()`, I tested the two ways the functions can be used. First I typed in 1 through 7. Secondly, I used the dataset called `x` which is included in this package. For the test the `summ()` function, I typed in 1 through 8 and put in the equation in quotations.

I tested each function by typing the code that calculates the summation equation without the function. I then used the `test_that()` function to see if the function would get the same result. The results were the same.

The outputs of the functions are demonstrated below:

```{r}
require(Summation)
```

```{r}
varpop(1:7)
```

```{r}
varsam(1:7)
```

```{r}
data("x")
x
```

```{r}
varpop(x)
```

```{r}
varsam(x)
```

```{r}
summ(1:8,'2^i/i^2 + 3^i/i^3 + 4^i/i^4')
```

### Conclusion

The functions `summ()`, `varsam()`, and `varpop()`  simplify the code that is used to calculate formulas. My future work will be on creating more packages that simplify equations or formulas that statisticians commonly use. I also would like to create functions that are compatible with complex datasets. 


