# Walkers test for field significance
## Description
Method to account for multiplicity and spatial correlation in the data. The Walker's test says that a global null hypotheses may be rejected at the alpha level if the smallest of the local p-values is smaller or equal than *p<sub>Walker</sub>*.

## Usage
`walkerTest(p_val, siglev = 0.05, ...)`

`print(walkFS)`
`summary(walkFS)`

Arguments
* p_val: p-values as returned by `modTtest3d` or `t.test`. Need p-values for grid longitude x latitude (dimension time is optional).
* siglev: field significance level alpha used for the test
* x: data of class "walkFS" as returned by `walkerTest`
* ...: further arguments to be passed to or from methods, not used at the moment.

## Details
The Walker's test is based on the question "How small must the smallest local p-value be in order to reject the global null hypothese that all of the local null hypotheses are true?"

![](http://mathurl.com/z4gnday.png)  
with K=number of local null hypotheses.

## Value:
   A list with class `walkFS` containing the following components:
  * h.value: numeric 0 or 1, 1=significant if minimum p-value smaller than *p<sub>walker</sub>*
  * p.value: p-values of local tests
  * field.sig: numeric value of field significance level alpha
  * nr.sigpt: number of singnificant tests
  * total.test: total number of tests K
  * method: string with name of the method
  * call: how the function was called

## References
Katz R.W., Brown B.G., 1991, The problem of multiplicity in research on teleconnections, _Int. J. Climatol._, **11**, p.505--513

Wilks, D.S., 2006, On "Field Significance" and the False Discovery Rate, _J. Appl. Meteorol. Climatol._, **45**, p. 1181--1189.

## Author
Ruth Lorenz

## See also:
`fdrTest`

## Examples:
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

walk<-walkerTest(test3d$p.value, siglev=0.05)
print(walk)
```
