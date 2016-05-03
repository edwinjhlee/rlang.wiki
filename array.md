---
title: "array.md"
output: html_document
---

#Array Creation

```{r}
v <- 1:24
class(v)
dim(v) <- c(2,3,4)
class(v)
v = array(1:24, c(2,3,4))
```
