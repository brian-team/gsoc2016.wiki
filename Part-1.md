# Part 1

_Before Midterm Evaluation_

### Week 1 (27.05.16)

This week was quite busy, but still with more reading than coding. Both with my mentor we wondered if there is any description of LEMS math syntax. We had to reach an external source to get an answer but now it seems clearer. Moreover, I went through Java implementation of jLEMS to get some valuable information about units parsing and equations rendering. That helped me to implement `LEMSRenderer` - the class which transforms Brian2 equations to LEMS format as well as `unitsparser.from_string` function which transforms values with units from string in LEMS format to Brian2 Quantity.

### Week 2 (3.06.16)

For the last few days I worked on exporter from Brian2 models. After meeting with Marcel we decided to write some working skeleton of that and then take an advantage of code generation mechanism to make it easier to use. I implemented some helper functions and the very first version of the exporter. Currently it doesn't support refractoriness, but only the simplest examples. I validated it only on the last year's approach, so further tests are needed. Besides of that, next week I will try to improve my exporter and add write support for refractory neurons.

### Week 3 (10.06.16)

### Week 4 (17.06.16)

### Week 5 (24.06.16)
