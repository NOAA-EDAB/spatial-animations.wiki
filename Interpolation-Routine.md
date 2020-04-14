Fish density animations utilize a inverse distance weighted (IDW) interpolation with depth- and time-smoothing scalars. 

Input variables/parameters:  
(Xc,Yc) = coordinates for observations  
(Xi,Yi) = coordinates of points to interpolate over  
w = weighting coefficient = -1  
r1 = neighborhood size = 15  
r2 = radius = 2.5  
Vc = observation values (catch) ^1/3  

Observation coordinates (Xc,Yc) are adjusted based on time and depth  
For interpolated values of a given year and given species, fall survey data for the current year +/- 2yrs is subsetted from the full dataset  

A latitude depth converstion factor (L) is used and defined by  
L = distance change in degrees/ 10 m depth difference  
Then a depth scalar (Z) is calculated as  
Z = L - abs(sqrt(average depth) -sqrt(depth at location))  
A year-based temporal scaling factor is defined as  
T = current year - observation year (i.e. ranges from -2 to +2)  

Distance calculation and adjustments:  
Euclidean distance (D) between location of observations and interpolated grid points  
D = sqrt( (Xi-Xc)^2 + (Yi-Yc)^2)  

Adjusted Distance (D.adj) is calculated as.  
D.adj = D + L + 2*T  

Coordinates of observation points are then adjusted based on above factors  
Xc.adj = Xi + (Xc- Xi) * (D.adj/D)  
Yc.adj = Yi + (Yc - Yi) * (D.adj/D)  

Several corrections are made to adjusted coordinates:  
1. if D=0, Xc.adj = xi + D.adj + 0.02 and Yc.adj = -1+D.adj + 0.02
2. if Xc < Xi, Xc.adj = Xc.adj - 0.01
3. If Xc >= Xi, Xc.adj = Xc.adj + 0.01
4. If Yc < Xi, Yc.adj = Yc.adj - 0.01
5. If Yc >= Xi, Yc.adj = Yc.adj + 0.01

Interpolation is carried out if  the number of observations whose D.adj > r2 is more than 15 AND if the minimum distance between those observations is less than 0.5

Distance is then calculated again using adjusted observation coordinates  
D2 = sqrt( (Xi-Xc.adj)^2 + (Yi-Yc.adj)^2)  

Interpolated values (Vi) calculated as  
Vi = sum(Vcc[1:r1] * D2[1:r]^w)/sum(D2[1:r1]^w)  
where Vcc = is the sorted Vc vector  


