## Hodgkin & Huxley (1952)

## Introduction

I'd like to start by saying how fascinated I am by the fact that this paper was written over 7 decades ago. The model's formulation and mathematical description of its parameters are so precise and clear. 

At this point I also have to mention that I - unfortunately- did not read all 40 pages of the paper in detail, due to time constraints and the looming shadow of the finals and deadlines. But this is what I have gleaned from the formulae, figures, and the abstract of the paper; as well as my own experimentation with Python simulation.

## Historical Background and Main Findings

First a little bit of history: Hodgkin and Huxley were physiologists, and this 1952 paper completed a series of 5 research papers that were published in The Journal of Physiology; and it won them The Nobel Prize!
What they were looking for was the mechanism of neuronal firing and how current travelled through the cell membrane. They studied the current going through the giant axon of a squid, and came to these conclusions:

1- As the membrane voltage increases, more sodium activation gates become activated, thereby allowing more sodium ions through the channels. They expressed this as "sodium conductance".
2- Similarly, as the membrane voltage increases, potassium conductance also increases; but what Hodgkin and Huxley found was, that this rate of change was higher in sodium conductance than in potassium conductance. Sodium conductance initially increases rapidly, but subsequently decreases due to inactivation, whereas potassium conductance increases more slowly.
!! something I would like to stress here, because I don't think it is obvious, is that a sodium channel isn't either closed or open; it can be closed, open, or inactivated, and when it is inactivated, there is no way it can open. 
3- Changes in permeability are independent of membrane current, and dependent on membrane potential. To prove their point on this, they list two observations: 
   i) At a fixed depolarization, the sodium current follows a time-course, independent of that of the membrane current.
   ii) Restoration of the normal membrane voltage decreases sodium/potassium conductance.
Which now we know to be true.

## Permeability, Membrane Potential, and the Electric Field

One thing that I find really interesting is how they do not factor out the possibility that these permeability changes can be caused by chemical reactions. But they do state that due to the dependency of gK and gNa on membrane potential, the most probable conclusion is that this change in permeability is being caused by an electric field caused by a difference in charge distribution - or to directly quote Hodgkin and Huxley, and to do their explanation justice "The dependence of gNa and gK on membrane potential suggests that the permeability changes arise from the effect of the electric field on the distribution or orientation of molecules with charge or dipole moment." (Hodgkin & Huxley (1952), page 2)

## Sodium and Potassium Selectivity

Another interesting hypothesis that Hodgkin and Huxley present in their paper is regarding the selective permeability of the membrane. Why does it let more sodium ions through than potassium? And why is there a drop in permeability after hyperpolarization? Among other hypotheses, they very correctly introduce a rough sketch of what we now call sodium and potassium gates. To again quote the writers "Much of what has been said about the changes in sodium permeability applies equally to the mechanism underlying the change in potassium permeability. In this case one might suppose that there is a completely separate system which differs from the sodium system in the following respects:(1) The activating molecules have an affinity for potassium but not for sodium; (2) they move more slowly; (3) they are not blocked or inactivated." (Hodgkin & Huxley (1952), page 4) As you can see, they are not at all far from the idea of ionic channels. We know now that it is in fact true that potassium channels are generally separate from sodium channels, that they are also slower in function compared to their sodium counterparts, and although we know now that some potassium channels do have an inactivation phase, we also know that many delayed-rectifier voltage-gated channels don't. Such is the wonder of a 70-odd-year-old research paper. 

## The Mathematical Model

To move on to the computational part, Hodgkin and Huxley arrived at this set of formulae via experimentation and equation-fitting, which makes this an even greater fit to accomplish - or maybe I'm too Gen-Z for these kinds of calculations. 
They start with a very understandable equation: I = (Cm * dV/dt) - Ii
where I is the total membrane current density, Ii is the ionic current density, V the displacement of the membrane potential from its resting value, Cm the membrane capacity per unit area, and t is time. They very amusingly reason that "The justification for this equation is that it is the simplest which can be used," here the amusing part ends, "and that it gives values for the membrane capacity which are independent of the magnitude or the sign of V and are little affected by the time course of V." (Hodgkin & Huxley (1952), page 6)

They account for other currents moving through the membrane in Il, the "leak current". This represents the combined contribution of ionic currents not explicitly represented by the sodium and potassium conductances, and is not necessarily a current flowing out of the membrane.

Now we have ionic currents that we know are potential-dependent. We can therefore describe them mathematically as follows:

      INa = gNa * (V - VNa)
      IK = gK * (V - VK)
      Il = gl * (V - Vl)

And if you know Ohm's law, the equations above must be quite self-explanatory. Current is equal to voltage divided by resistance, or as we put it here, multiplied by conductance. The voltage term here is the difference between the membrane potential and the corresponding ion's reversal potential.

## Gating Variables and Conductance

Now another problem arises: we know that permeability, or as we renamed it here, "conductance", is also a variable and not constant. but how does it change, and what is it dependent on?

After measuring sodium and potassium conductance, Hodgkin and Huxley fitted the equations to their results. They had previously made the assumption that potassium permeability was only dependent on what we now may call the activation probability of the potassium gate "n". After that the assumption can be made that the changes in this probability are linked to the rates of transition of the gating particles between their non-activated and activated states.

      gK = g'K * n^4
      dn/dt = (alpha_n * (1 - n)) - (beta_n * n)

n represents the fraction/probability of potassium activation gates being in the activated state.
1-n represents the fraction in the resting, non-activated state.
alpha_n * (1-n) represents the rate at which non-activated gates become activated.
beta_n * n represents the rate at which activated gates return to the non-activated state.

The same reasoning can be done for the equation regarding sodium channels:

      gNa = g'Na * h * m^3
      dm/dt = (alpha_m * (1 - m)) - (beta_m * m)
      dh/dt = (alpha_h * (1 - h)) - (beta_h * h)
      
m : the fraction/probability of sodium activation gates being activated.
h : the fraction/probability of sodium inactivation gates being available (not inactivated).

## My Python Simulation

Now to the simulation. Well, the code is quite self-explanatory as far as simulation codes go. The formulae and variables are there, and it runs without any errors!

I plotted the changes in alpha and beta for m, h, and n with respect to V, mostly to see how their rates of change differed and how pronounced these differences were.

As is clearly visible, the changes in the rates associated with sodium activation gates are among the most pronounced of the group. As membrane voltage rises and becomes more positive, alpha_m increases and beta_m decreases, with the decrease in beta_m being steeper than the increase in alpha_m. This is in accordance with what we know happens during depolarization: sodium activation gates become activated, increasing sodium conductance and allowing sodium ions to enter the cell. This inward sodium current contributes to the rapid rise in membrane potential and the overshoot of the action potential. Meanwhile, potassium conductance increases more slowly, allowing potassium ions to move out of the cell. Because potassium conductance remains elevated for a while, even as the membrane potential begins to recover, it contributes to repolarization and the subsequent hyperpolarization. The sodium-potassium pump eventually helps restore the ionic gradients, although it is not responsible for the rapid repolarization or the immediate afterhyperpolarization.

Another experiment that I did was increasing and decreasing the external current and inspecting the changes in the neuron's spiking and potential amplitude. It is observable that when the current is applied for a longer period (say, 20 ms, if we are using milliseconds as the time unit), the neuron spikes more than once, with an obvious decrease in the spikes' amplitude as the spiking continues.

Increasing the amplitude of the injected current also produces some interesting effects. Generally, a stronger current causes a faster initial depolarization, bringing the membrane to threshold sooner and shortening the time to the first spike. When the current is sustained, increasing its amplitude can also increase the firing frequency, resulting in more spikes over the same period of time. However, the action potential amplitude does not necessarily increase proportionally with the injected current, since it is largely determined by the voltage-dependent sodium and potassium conductances and their reversal potentials.

In my simulation, I also observed what appeared to be slightly higher spike amplitudes and more pronounced afterhyperpolarization when increasing the amplitude of the injected current. However, I'm not entirely certain whether these differences are genuine or simply an artifact of my visual inspection, so this is something I'd like to investigate further.


THE END (for now...)

