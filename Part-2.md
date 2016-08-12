# Part 2

_After Midterm Evaluation_

### Week 6 (01.07.16)

After passing midterm evaluation I focused more on code generation mechanism. I made a first attempt to implement *build* method of my `Device`. I see now that some parts of previous functions will have to be restructured. Moreover, I tested exporter class on Hodgkin&Huxley example from Brian2 tutorial. Besides I added to my exporter functionality of including new Units which are not defined in *NeuroMLCoreTypes*. Finally, we clarified with my mentor some doubts about LEMS syntax. It will help to write automatic unit tests.

### Week 7 (08.07.2016)

This week I restructured my project and improved examples to show two currently supported methods of exporting Brian2 code. We had some problems with supporting networks in LEMS and with initialization of each neuron separately inside the network, so currently we use `MultiInstantiate`. It wasn't that easy, because some `pylems` methods were unable to create XML structure serving our purposes. In order to fix that I contributed to `pylems` repository. Next week I am going to take a look at synapses creation and how to connect neuron in LEMS. Besides I will dedicate some time to create `StateMonitor` and `SpikeMonitor` validator.

### Week 8 (15.07.2016)

Recently I extended exporter to support `StateMonitors` and `SpikeMonitors`. In order to achieve this I had to restructure my code a bit again. On the way I stumbled across some problems with `pylems` module, which at the very beginning I tried to solve just by naive monkey patching, but eventually I decided to contribute to `pylems` repository which is a way better solution. Furthermore, as neither `pylems` nor `neuroml` support `Simulation` tag I had to write my own class extending their functionalities. I decided to use DOM XML structure which is quite flexible solution. Another thing is that currently I have some minor problems with spikes recordings, because LEMS saving to file is somehow counter-intuitive for me. Fortunately I guess that I am on the right track.

### Week 9 (22.07.2016)
This week I focused on updating functionalities of my exporter to extend it in a way that it could generate a ready to go LEMS file . Currently it was tested on the same example with two approaches of generating output: *using exporter object* or *code generation mechanism*. In order to do that I had to change the way `pylems` is exporting model. Before it allowed only saving to XML file, now it is possible to export DOM structure as well to python. Then I added classes which create a *Silumation* XML code. It had to be done from scratch as it hadn't existed in `pylems` or `neuroml`. I didn't manage to write Synapses support this week, so I shift that plan for the next one.

### Week 10 ()

*break*

### Week 11 (05.08.2016)

After the break I came back to the issues reported in the repository. I started from adding recording of voltage to XML simulation when user calls StateMonitor. The bug in CGM example as fixed as well. After that I moved towards working on testing example. In order to make it easier I introduced `setup.py` file and treated `brian2lems` as a separate module. Now automatic tests validated simulation used all the time for visual testing. Next week I am going to finally take a closer look at Synapses export and think of wrapping up what I did so far.

### Week 12 (12.08.2016)

This week I was wrapping up the project, polishing docstrings and started working on final description of my attempt, which is needed to pass the Final Evaluation of GSOC. There are some things which I failed to do. For instance: implementing synapses appeared to be more complex part than I assumed, but this is something I would like to finish even after the period of the project. Moreover, I think that I was getting close to implement network input, but to make it properly I need to have Synapses part defined well. All in all, plan for next few days is to complete description of the project, fix some bugs and if time allows move forward with synapses and network inputs.