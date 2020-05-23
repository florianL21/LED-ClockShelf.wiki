All animations are highly adjustable. First let's talk about the animations that come reconfigured in the code.
<br>
<br>
The most important animations in the system are the ones that are responsible for morphing one digit into another to provide a smooth transition.
These animations are defined in the file `/src/SevenSegment/SegmentTransitions.cpp`
But there is one additional animation that I provide with my code, and that is the startup loading animation. This animation can be found in the file `/src/DisplayManager/Animations.cpp` but it basically works exactly the same as the others.

# Changing animations
An animation consists of the following essentials:
 - A global (or local in case of the sevenSegment digit transitions as they are part of the sevenSegment class) struct variable that holds all the animation information.
 - An initialization function that is responsible for populating the values to the above mentioned variable.

Each animation has a number of steps, it must at least be one and it can be as many as you desire.
with each step multiple animations can be started, and as soon as they are finished all animations of the next step will be started.
Each step has two arrays. One array defines all the objects for which the animations shall be started for and the actual animation effect.
The size of the arrays for each animation step has to be the same for all steps within one animation! and the `animationComplexity` attribute is set to the same value! Otherwise the system WILL CRASH!
If you need let's say 5 animations at once in the first step but only one in the second one you have to fill all unused array positions with `nullptr` for the objects. For the animations effects it does not matter but I fill them with 0 to make it clearer that there is nothing happening there.


# Adding new animations
If you want to create new transitions between two digits that currently do not have a animation just add a `ComplexAmination` variable and a corresponding init function prototype to the private section of the `SevenSegment` class in the `SevenSegment.h` file.
Then add the implementation of the init function to the Segment `Transitions.cpp` file and configure your animation like the ones that are already provided and use the section above to adjust it.
After that add a call to your newly created init function in the `initAnimations` function in the `SevenSegment.cpp` file.
Lastly you have to call your animation. You can do that by adding it to the `DisplayNumber` method in the same file. Just add another else if condition stating the old and new value and then starting your animation like it is already done for all the others.