
This is a worked example that reproduces the steps followed in Bedia et al, 2016 throug the use of package `fireDanger`, that contains the functionalities for loading and computing the FWI. Packages `downscaleR` and `easyVerification` have also been used for data manipulation, bias correcting and verificating forecast data. 


The User Data Gateway (UDG) is the one stop shop for climate data access maintained by the Santander MetGroup. The UDG builds on the [THREDDS Access Portal (UDG-TAP)](http://meteo.unican.es/udg-tap/home) which is the entry point for authentication and data access ([information for registration](https://meteo.unican.es/trac/wiki/udg/registration)). Authorization is organized in thematic groups, according to the data policies of different projects and international initiatives. There is also public data available that is open for everyone, for instance, the NCEP/NCAR Reanalysis 1 data, that is used in this worked example. After registration, a username and pasword is provided to [sign in](http://meteo.unican.es/udg-tap/signin?referrer=http://meteo.unican.es/udg-tap/user/datasets). 

When loading data from the UDG, the ncml file is also accessed remotely, but with an additional previous step to sign in, for which function loginUDG is used: 

```r
loginUDG(username = "myuser", password = "mypassword")
```

##Loading data

```r
season <- 5:9
leadMonth <- 0
dictionary <- TRUE
years <- 1983:2009
latLim <- c(30, 45)
lonLim <- c(10, 30)
```
