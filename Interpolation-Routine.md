Fish density animations utilize a inverse distance weighted (IDW) interpolation with depth- and time-smoothing scalars. 

Input variables/parameters:
-(Xi,Yi) = coordinates for observations
-(Xc,Yc) = coordinates of points to interpolate over
-w = weighting coefficient = -1
-r = neighborhood size = 15
-Vc = observation values (catch)

Observation coordinates (Xc,Yc) are adjusted based on time and depth
All fall observations from the current year +/- 2yrs is subsetted from the full dataset

A latitude depth converstion factor (L) is used and defined by
L = distance change in degrees/ 10 m depth difference
Then a depth scalar (Z) is calculated as
Z = L - abs(sqrt(average depth) -sqrt(depth at location))
A year-based temporal scaling factor is defined as
T = current year - observation year (i.e. ranges from -2 to +2)

Distance calculation and adjustments:
Euclidean distance (D) between location of observations and interpolated grid points
D = sqrt( (Xi-Xc)^2 + (Yi-Yc)^2)

Adjusted Distance (D.adj) is calculated as
D.adj = D + L + 2*T

Coordinates of observation points are then adjusted based on above factors
Xc = xi + (Lon.observation - xi) * (D.adj/D)
Yc = yi + (Lat.observation - yi) * (D.adj/D)

Interpolated values (Vi) calculated as
Vi = sum(Vcc[1:r] * D[1:r]^w)/sum(D[1:r]^2)
where Vcc = is the sorted Vc vector


