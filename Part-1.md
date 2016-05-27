# Part 1

_Before Midterm Evaluation_

### Week 1 (27.05.16)

This week was quite busy, but still with more reading than coding. Both with my mentor we wondered if there is any description of LEMS math syntax. We had to reach an external source to get an answer but now it seems clearer. Moreover, I went through Java implementation of jLEMS to get some valuable information about units parsing and equations rendering. That helped me to implement `LEMSRenderer` - the class which transforms Brian2 equations to LEMS format as well as `unitsparser.from_string` function which transforms values with units from string in LEMS format to Brian2 Quantity.