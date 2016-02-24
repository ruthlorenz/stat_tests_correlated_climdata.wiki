# False discovery rate for field significance testing

## Description
Method to account for multiplicity and spatial correlation in the data.The False Discovery Rate (FDR) identifies locally significant tests by controlling the expected proportion of rejected local null hypotheses that are actually true. Hence, field significance is declared if at least one local null hypotheses is rejected at the level alpha (e.g. alpha=0.05)

## Usage
`fdrTest(p_val, siglev = 0.05, ...)`

`print(fdrFS)`  
`summary(fdrFS)`

## Arguments
  * p_val: p-values as returned by `modTtest3d` or `t.test`. Need p-values for grid longitude x latitude.
  * siglev: field significance level alpha used for the test
  * x: data of class "fdrFS" as returned by `fdrTest`
  * ...: further arguments to be passed to or from methods, not used at the moment.

## Details
We reject the local test where p(i) is no greater than   
![](http://mathurl.com/jrzo5l3.png)   
with p(j) being the ith smallest p-value.
Note that the local significance level q is numerically equal to the global test level alpha.
Despite being more permissive than the Monte Carlo counting method and Walker's test, the FDR has the advantage of not only giving a yes or no answer for a field but checking at each grid point if the p-value is small enough for field significance.

## Value
   A list with class `fdrFS` containing the following components:
  * h.value: numeric 0 or 1, 1=significant if local p-value smaller than *p<sub>FDR</sub>*
  * p.value: p-values of local tests
  * field.sig: numeric value of field significance level alpha
  * nr.sigpt: number of singnificant tests
  * total.test: total number of tests K
  * method: string with name of the method
  * call: how the function was called

## References
Wilks, D.S., 2006, On "Field Significance" and the False Discovery Rate, _J. Appl. Meteorol. Climatol._, **45**, p. 1181--1189.

## Author
Ruth Lorenz

## Examples
```
x<-array(NA,dim=c(20,50,31))
y<-array(NA,dim=c(20,50,31))

for (lon in 1:20){
        for (lat in 1:50){
                #create timeseries with AR(1) correlation
                x[lon,lat,]<-arima.sim(list(ar = 0.3),n=31,rand.gen=rnorm,sd=0.1,mean=0)
                y[lon,lat,]<-arima.sim(list(ar = 0.3),n=31,rand.gen=rnorm,sd=0.1,mean=0)
        }
}

test3d<-modTtest3d(x,y,alternative = c("two.sided"),conf.level=0.95)
print(test3d)

dfr<-fdrTest(test3d$p.value, siglev=0.05)
print(fdr)
```