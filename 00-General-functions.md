---
title: "Glossary - R functions"
author: "Carl Herrmann"
date: "11/26/2020"
output: 
  html_document: 
    keep_md: yes
---




## 1. Data structure

### 1.1 simple variables


```r
a = 2
b = TRUE
name = 'Rosalinde'
```

We can perform tests on simple variable using the `==`, `>`,`<` operators


```r
name == 'rosalinde'
```

```
## [1] FALSE
```

```r
name == 'Rosalinde'
```

```
## [1] TRUE
```

```r
a > 5
```

```
## [1] FALSE
```


### 1.2 vectors

Vectors are created using the `c()` function:


```r
x = c(1,4,3,7)
values = c('high','high','low','high')
```

The number of elements in a vector can be determined with `length`:


```r
length(values)
```

```
## [1] 4
```

Single elements can be accessed using the `[]`:


```r
values[3]
```

```
## [1] "low"
```

We can also perform tests on elements of a vector; these tests will be applied for each element:


```r
values == 'high'
```

```
## [1]  TRUE  TRUE FALSE  TRUE
```

```r
x < 4
```

```
## [1]  TRUE FALSE  TRUE FALSE
```

These test give a vector of logical values; in order to find the TRUE elements, we can used `which`:


```r
which(values=='high')
```

```
## [1] 1 2 4
```

### 1.3 matrices

Matrices are tables which can only contain one type of data: numbers, logical values, strings; we can create a matrix in multiple ways:

#### matrix-function

Using the `matrix` function, we can create a matrix by wrapping a long vector row-by-row; hence we provide a vector containing all columns concatenated, and simply indicate how many rows or columns the matrix should have:


```r
## create a vector of 50 values
x = rnorm(50)
x
```

```
##  [1]  0.82499413  0.27494812  0.83226344 -0.76338830  1.44497631 -0.48625554
##  [7]  0.49916504  0.63437124  0.51598045 -1.47417047  0.81822628 -0.80290257
## [13] -0.11407355 -1.29545511 -0.23284324 -0.72394406  1.60635686  2.03400230
## [19] -0.75209896 -1.72942421  0.30397539 -0.46987131  0.94955011 -0.21338141
## [25]  0.54468196  1.72179283  0.51997829  2.08360108  0.77822140 -2.12819021
## [31] -0.35467054  1.57233393  0.05553714 -0.21840727 -0.96201408 -1.04462396
## [37] -1.55997314 -0.22597495 -1.35733958 -1.44859814  0.28394940  1.83927956
## [43] -1.09377619 -1.15052861 -0.64074157  0.37887910  0.46096407 -0.46475386
## [49] -1.06754541  0.01954162
```

Now build a matrix of 10 columns and 5 rows


```r
A = matrix(x,nrow=5)
A
```

```
##            [,1]       [,2]       [,3]       [,4]       [,5]       [,6]
## [1,]  0.8249941 -0.4862555  0.8182263 -0.7239441  0.3039754  1.7217928
## [2,]  0.2749481  0.4991650 -0.8029026  1.6063569 -0.4698713  0.5199783
## [3,]  0.8322634  0.6343712 -0.1140736  2.0340023  0.9495501  2.0836011
## [4,] -0.7633883  0.5159805 -1.2954551 -0.7520990 -0.2133814  0.7782214
## [5,]  1.4449763 -1.4741705 -0.2328432 -1.7294242  0.5446820 -2.1281902
##             [,7]      [,8]       [,9]       [,10]
## [1,] -0.35467054 -1.044624  0.2839494  0.37887910
## [2,]  1.57233393 -1.559973  1.8392796  0.46096407
## [3,]  0.05553714 -0.225975 -1.0937762 -0.46475386
## [4,] -0.21840727 -1.357340 -1.1505286 -1.06754541
## [5,] -0.96201408 -1.448598 -0.6407416  0.01954162
```

#### cbind-function

We can also build a matrix by joining multiple column-vectors using `cbind`:


```r
## create 3 vectors of 10 numbers each
x = rnorm(10)
y = rnorm(10)
z = rnorm(10)

## now join these 3 columns into a matrix
A = cbind(x,y,z)
A
```

```
##                 x          y          z
##  [1,]  0.16086080 -0.8888430  1.4484334
##  [2,]  0.01935466  0.9595718  0.1027780
##  [3,] -0.04529514 -1.9273679 -1.2309493
##  [4,] -0.53538444  1.5585430  2.8826708
##  [5,] -0.73412206  1.1431025 -0.4896399
##  [6,] -0.53145276 -1.2591603  0.2588622
##  [7,]  0.19570831 -0.6539823 -0.3316757
##  [8,]  1.51536717  0.5209211  0.6633801
##  [9,]  1.00400792  1.1321740 -1.5380662
## [10,] -0.87231890  0.4171172  0.8983304
```


### 1.4 data frames

Data frames are like matrices, but they can contain multiple types of values mixed; we can create a data frame using the `data.frame` command. we can also convert a matrix into a data frame with `as.data.frame`:


```r
## vector of numbers
x = rnorm(10)
## vector of letters
y = letters[1:10]
## vector of logical values
z = c(TRUE,TRUE,FALSE,TRUE,FALSE,FALSE,TRUE,FALSE,FALSE,TRUE)
x;y;z
```

```
##  [1] -2.57369267  1.27633798 -0.07416649 -1.12707279 -1.42217781  0.91298312
##  [7] -1.48518637  1.03114032 -0.32052460 -1.49708459
```

```
##  [1] "a" "b" "c" "d" "e" "f" "g" "h" "i" "j"
```

```
##  [1]  TRUE  TRUE FALSE  TRUE FALSE FALSE  TRUE FALSE FALSE  TRUE
```

Now create a data frame:


```r
B = data.frame(x,y,z)
B
```

```
##              x y     z
## 1  -2.57369267 a  TRUE
## 2   1.27633798 b  TRUE
## 3  -0.07416649 c FALSE
## 4  -1.12707279 d  TRUE
## 5  -1.42217781 e FALSE
## 6   0.91298312 f FALSE
## 7  -1.48518637 g  TRUE
## 8   1.03114032 h FALSE
## 9  -0.32052460 i FALSE
## 10 -1.49708459 j  TRUE
```

## 2. Working with matrices or data frames


### 2.1 dimension

Dimension of a matrix/data.frame:


```r
dim(A)
```

```
## [1] 10  3
```

### 2.2 column/row names


```r
A
```

```
##                 x          y          z
##  [1,]  0.16086080 -0.8888430  1.4484334
##  [2,]  0.01935466  0.9595718  0.1027780
##  [3,] -0.04529514 -1.9273679 -1.2309493
##  [4,] -0.53538444  1.5585430  2.8826708
##  [5,] -0.73412206  1.1431025 -0.4896399
##  [6,] -0.53145276 -1.2591603  0.2588622
##  [7,]  0.19570831 -0.6539823 -0.3316757
##  [8,]  1.51536717  0.5209211  0.6633801
##  [9,]  1.00400792  1.1321740 -1.5380662
## [10,] -0.87231890  0.4171172  0.8983304
```




```r
rownames(A) = letters[1:10]
colnames(A) = c('patient1','patient2','patient3')
A
```

```
##      patient1   patient2   patient3
## a  0.16086080 -0.8888430  1.4484334
## b  0.01935466  0.9595718  0.1027780
## c -0.04529514 -1.9273679 -1.2309493
## d -0.53538444  1.5585430  2.8826708
## e -0.73412206  1.1431025 -0.4896399
## f -0.53145276 -1.2591603  0.2588622
## g  0.19570831 -0.6539823 -0.3316757
## h  1.51536717  0.5209211  0.6633801
## i  1.00400792  1.1321740 -1.5380662
## j -0.87231890  0.4171172  0.8983304
```

### transposing a matrix/data.frame


```r
A
```

```
##      patient1   patient2   patient3
## a  0.16086080 -0.8888430  1.4484334
## b  0.01935466  0.9595718  0.1027780
## c -0.04529514 -1.9273679 -1.2309493
## d -0.53538444  1.5585430  2.8826708
## e -0.73412206  1.1431025 -0.4896399
## f -0.53145276 -1.2591603  0.2588622
## g  0.19570831 -0.6539823 -0.3316757
## h  1.51536717  0.5209211  0.6633801
## i  1.00400792  1.1321740 -1.5380662
## j -0.87231890  0.4171172  0.8983304
```


```r
t(A)
```

```
##                   a          b           c          d          e          f
## patient1  0.1608608 0.01935466 -0.04529514 -0.5353844 -0.7341221 -0.5314528
## patient2 -0.8888430 0.95957184 -1.92736786  1.5585430  1.1431025 -1.2591603
## patient3  1.4484334 0.10277797 -1.23094932  2.8826708 -0.4896399  0.2588622
##                   g         h         i          j
## patient1  0.1957083 1.5153672  1.004008 -0.8723189
## patient2 -0.6539823 0.5209211  1.132174  0.4171172
## patient3 -0.3316757 0.6633801 -1.538066  0.8983304
```

## 3. Loops

Sometimes, we need to repeat the same operation of all elements of a vector, or all rows/columns of a matrix or data.frame. This is a **loop**


### 3.1 loops over elements of a vector: the `sapply` function

We can perform a loop over all elements of a vector using the `sapply` function: `sapply` need 2 informations : (1) which vector do we consider? (2) which function do we want to apply to each element of this vector?


```r
## create a numerical vector
x = rnorm(20)
x
```

```
##  [1]  0.4194397 -0.8338703 -0.1060018 -0.6027312  0.6772709 -0.8508944
##  [7]  1.5612806  0.1103053  2.1847641  0.2791237  0.4049758 -0.3293025
## [13]  0.3215027 -0.8154216  1.7297569 -0.3866626  1.9134877  0.1031563
## [19] -0.7837013 -0.3515159
```

For each element of the vector, determine if it is positive:


```r
sapply(x,function(y) {y>0})
```

```
##  [1]  TRUE FALSE FALSE FALSE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE
## [13]  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE FALSE
```

What happens here is that during the loop, the variable `y` will take all values from the `x` vector one by one, and the corresponding function will be applied to this element.

We could have obtained the same result here with: 


```r
x > 0
```

```
##  [1]  TRUE FALSE FALSE FALSE  TRUE FALSE  TRUE  TRUE  TRUE  TRUE  TRUE FALSE
## [13]  TRUE FALSE  TRUE FALSE  TRUE  TRUE FALSE FALSE
```

However, we can do more sophisticated things here: let us introduce the `ifelse` function:


```r
ifelse(2>5,'stimmt','stimmt nicht')
```

```
## [1] "stimmt nicht"
```

See? a test is performed; if the test returns `TRUE`, the first operation is executed, if `FALSE`, the second operation is executed.

Let us use `ifelse` in a `sapply` function:


```r
sapply(x,function(y) { ifelse(y>0,y^2,0)})
```

```
##  [1] 0.17592963 0.00000000 0.00000000 0.00000000 0.45869591 0.00000000
##  [7] 2.43759722 0.01216726 4.77319428 0.07791003 0.16400540 0.00000000
## [13] 0.10336399 0.00000000 2.99205894 0.00000000 3.66143505 0.01064123
## [19] 0.00000000 0.00000000
```



### 3.2 loops over row/columns of a matrix: the `apply`-function

Using the `apply` function, we can repeat a certain task over all row or columns of a matrix:


```r
## determine the mean over all rows
apply(A,1,mean)
```

```
##           a           b           c           d           e           f 
##  0.24015040  0.36056815 -1.06787078  1.30194313 -0.02688648 -0.51058362 
##           g           h           i           j 
## -0.26331659  0.89988945  0.19937192  0.14770954
```

We can combine this to find, for example, which rows have a mean higher than 0.5:


```r
which(apply(A,1,mean) > 0.5)
```

```
## d h 
## 4 8
```

Similarly, we can repeat a task over all columns of a matrix:


```r
apply(A,2,max)
```

```
## patient1 patient2 patient3 
## 1.515367 1.558543 2.882671
```


