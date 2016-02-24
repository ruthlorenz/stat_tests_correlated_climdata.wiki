# Moving Blocks Bootstrap Test
## Description
Moving blocks bootstrapping resampling test for differences of means that accounts for temporal and spatial correlation. After Wilks (1997).

## Usage
`mbbTest(x, ...)`

`mbbTest(x, y = NULL, mu = 0, model = "AR1", L = NULL, siglev=0.05, alpha=0.05, nb=1000, verbose = FALSE, timevals = NULL, na.rm = TRUE, ...)`

## Arguments
  * x: a (non-empty) numeric array of data values with dimensions longitude, latitude, time where time is autocorrelated AR(1) or AR(2)
  * y: an optional (non-empty) numeric array of data values with dimensions longitude, latitude, time where time is autocorrelated AR(1) or AR(2)
  * mu: a number indicating the true value of the mean (or difference in means if you are performing a two sample test), default mu = 0
  * model: flag identifying the auto-correlation dependance in the data, either "AR1" or "AR2", determines how the block length L is calculated
  * L: optional block length, if not given estimated by *L=(n-L+1)<sup>(2/3)(1-1/V')</sup>* (for model = AR1) or *L=(n-L+1)<sup>(2/3)(1-1 sqrt(4V'))</sup>* (for model = AR2)
  * siglev: local significance level
  * alpha: global significance level
  * nb: number of bootstrapping samples
  * verbose: logical, if TRUE every 100 bootstrap is reported
  * timevals: optional number of timevalues n in the x (y) timeseries. If provided the function checks for correct dimensions.
  * na.rm: a function which indicates what should happen when the data contain `NA`s.
  * ...: further arguments to be passed to or from methods, not used at the moment.

## Details
Non-parametric resampling test for longitude x latitude x time data which is autocorrelated in time and spatially correlated (e.g. gridded temperature data).
Resampling is done with replacement, for the whole global maps to conserve patterns at a certain time step. Because the autocorrelation in the original dataset would be destroyed if single data points would be resampled, data is resampled in blocks to conserve the autocorrelation in time.
The block length is estimated by  
![](http://mathurl.com/grsulcf.png)  
with  
![](http://mathurl.com/zs8gzsy.png)  
and  
![](http://mathurl.com/goze3oz.png)  
Where ![](http://mathurl.com/zsfq9ky.png) is the autocorrelation at lag ![](http://mathurl.com/z52xzoz.png) and *n* the number of samples in the whole timeseries.
Follows the procedure in Wilks (1997) for the moving blocks bootstrapping for first-order and second-order autoregressive processes. It is a two-sample test for differences in the mean.

## Value
A list with class `mbbtest` containing the following components:
  * estimate: the estimated difference in means
  * loc.sig: numeric value of local significance level
  * field.sig: numeric value of field significance level alpha
  * h.value: longitude x latitude array with results for local significance test (1=significant)
  * h.valueFS: longitude x latitude array with results for field signficiance
  * nr.sigpt: number of significant grid points
  * total.test: total number of tests
  * loc.sig.coverage: coverage of local significance, nr.sigpt/total.test
  * FS: logical for field significance
  * nboot: number of bootstarps
  * method: string with name of the method
  * call: how the function was called

## References
Wilks, D.S., 1997, Resampling Hypothesis Tests for Autocorrelated Fields, *J. Clim.*, __10__, p.65--82.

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
mbb <- mbbTest(x,y,siglev=0.05,nb=10,verbose=FALSE)
print(mbb)
```