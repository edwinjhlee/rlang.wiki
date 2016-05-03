---
title: "BookNotes"
output: html_document
---

#About Matrix

#Matrix Creation

The following are equivalent

```{r}
matrix(1:8, c(4, 2))
matrix(1:8, nrow=2, ncol=4)
```

row-first creation

```{r}
matrix(1:8, nrow=2, byrow=T)
t(matrix(1:8, nrow=4))
```

Obviously, the first way is more readable.

#Deal with Dimension Shrink Problem P67

```{r}
z = matrix(1:8, c(4,2))
z[2,]
z[2,,drop=F]
class(z[2,]) #or attributes(z[2,])
class(z[2,,drop=F]) #or attributes(z[2,,drop=F])
```

#Cookbooks

```{r}
random_matrix_generated <- matrix(runif(lrows * lcols), nrow=lrows)
```




