# Part 2

_After Midterm Evaluation_

### Week 6 (01.07.16)

After passing midterm evaluation I focused more on code generation mechanism. I made a first attempt to implement *build* method of my `Device`. I see now that some parts of previous functions will have to be restructured. Moreover, I tested exporter class on Hodgkin&Huxley example from Brian2 tutorial. Besides I added to my exporter functionality of including new Units which are not defined in *NeuroMLCoreTypes*. Finally, we clarified with my mentor some doubts about LEMS syntax. It will help to write automatic unit tests.

### Week 7 (08.07.2016)

This week I restructured my project and improved examples to show two currently supported methods of exporting Brian2 code. We had some problems with supporting networks in LEMS and with initialization of each neuron separately inside the network, so currently we use `MultiInstantiate`. It wasn't that easy, because some `pylems` methods were unable to create XML structure serving our purposes. In order to fix that I contributed to `pylems` repository. Next week I am going to take a look at synapses creation and how to connect neuron in LEMS. Besides I will dedicate some time to create `StateMonitor` and `SpikeMonitor` validator.

### Week 8 ()