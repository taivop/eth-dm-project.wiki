Small dataset:
* 1000 random features -> 0.879000 (batch size 500)
* 100 random features -> 0.780000 (batch size 500)

Submission server (Infinite batch size):
* 10 random features: [0.63968](http://project.las.ethz.ch/submissionresult?id=2063)
* 100 random features: [0.77096](http://project.las.ethz.ch/submissionresult?id=2065)
* 120 random features: [0.7733](http://project.las.ethz.ch/submissionresult?id=2066)
* 250 random features: [0.78752](http://project.las.ethz.ch/submissionresult?id=2076), C=0.1, dual=False, penalty='l1'

Submission server (new)
* 800 random features: [0.7601](http://project.las.ethz.ch/svmsubmit)
* 400 random features, sklearn training algorithm: [0.78507](http://project.las.ethz.ch/submissionresult?id=2260)
* 400 random features, everything from Taivo: [0.78601](http://project.las.ethz.ch/submissionresult?id=2267)
* 400 random features, L2 and intercept: [0.79779](http://project.las.ethz.ch/submissionresult?id=2270)
* 800 random features, L2 and intercept: [...](http://project.las.ethz.ch/submissionresult?id=2272)

Easy baseline: 0.77576

Hard baseline: 0.83011