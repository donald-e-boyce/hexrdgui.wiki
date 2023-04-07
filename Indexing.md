Indexing is the process of identifying crystal orientations that produce diffraction spots in the data. 

The first step to generate _eta-omega maps_. 
_Eta_ refers to the angle with the positive x-direction along a diffraction ring, and _omega_ refers to the rotation angle of the sample as it is rotated _in situ_. So for each diffraction ring, there is a map that gives intensity for a given eta as omega varies through its range. The eta-omega maps are used to identify data points on rings that are likely to be from crsytal diffraction. 

The next step is then to identify possible orientations and _score_ them. 
Peaks on the eta-maps are used generate candidate orientations, which are then _scored_ to determine how well all of the expected diffraction peaks are captured in the data for each candidate orientation.
Whereas a single HKL is used to generate an eta-omega map, many HKLs are used to score candidate orientations.