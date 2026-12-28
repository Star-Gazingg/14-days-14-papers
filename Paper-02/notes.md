## Brunel, Hakim & Richardson (2014)

## Introduction

I will start with a disclaimer: this paper covers many concepts and has an overwhelming — albeit welcome — number of areas to get lost in for days on end. I will return to many of these and take a deeper dive later on.

One thing about this paper worth noting is that it considerably expands one's computational neuroscience vocabulary — if one is as illiterate as I currently am. I have learned so many new words and concepts while reading this paper, and I think it is the nature of such papers — not necessarily research papers, but reviews of contemporary advances in the field — to give the reader a general insight into their world.

All in all, I would give paper number two a 9.5 out of 10 in readability.

## The McCulloch–Pitts Neuron

This model is quite simple, actually. And the paper mentions this simplicity as well, by way of pointing out that "it [the McCulloch-Pitts neuron] ignores fundamental temporal and spatial properties of neurons" (Brunel, Hakim & Richardson, 2014). We will see this to be true as we study — or, to put it in better words, read about — the model.

Here is what the McCulloch–Pitts neuron does: a weighted summation of the inputs. That's practically it. And I do find this simplicity beautiful in its own way, albeit very analog-logic-circuit coded.

The MP neuron works on a binary basis: it receives binary inputs and gives a single binary output in return. Each input is multiplied by its corresponding weight, and the results are added up and compared with a threshold. If the weighted sum reaches or exceeds the threshold, the output is 1, and the neuron spikes. If it doesn't, well, that's quite obvious.

Now you might ask — as I did — "what does this model ignore?" 

Well, almost everything. Neurons have a mind-boggling number of different voltage-gated ionic currents flowing across the membrane, and this needs a more detailed mathematical modelling than is being done by the MP neuron. As well as that, Something new I learned was that "synaptic inputs are stochastic, history-dependent and spread over a large dendritic tree." Let's break that down: When we say that synaptic inputs are stochastic, we essentially mean that at any given moment there is a chance that the neuron we are studying could receive a signal from a presynaptic neuron, conversely there is a chance that it would not receive any such signal; and so the incoming signal is not necessarily present at all times. To word this more coherently, when we have n inputs in the MP neuron — n synapses — any number of these inputs may not be present at a given moment. As for the history-dependence, a neuron's response to an input signal is influenced by any other signals it might have received shortly before that. 

The dendritic tree, we will talk about later.


## LNP/GL models

