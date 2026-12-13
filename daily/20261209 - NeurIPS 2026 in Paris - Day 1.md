## Oral Session 1
### Dead Salmons of AI interpretability - Maxime Méloux
Finding explanation in random looking data

Explanations are statistical-causal estimates :
Causal Model (NN) whose behavior we want to explain + Task is causal query
Results in finite sample data and so an empirical score. We'd like to extrapolate to a population score, from which we derive the explanation

So the explanation is a property of model, data, and inference procedure

3 types of issues :
- Methodological issues (is it robust): known fix (e.g. change the resampling, change the seed, error bars) (often cheap)
- Null Model ( is it meaningful) : solve case by case. Compare with the right baseline (not with 50/50 random guess, but like untrained network, control task...)
- Limits of causal analysis : The explanation may not be unique, even under intervention. Due to : underdetermination/underspecification (many explanation fit the same evidence) + Overdetermination (NN contain a lot of redundancy)

Open questions :
- Which interpretability question are identifiable at all ?
- Under which assumpation do they become identifiable ?
- When they are not, how show we report the full set of valid explanation ?

### The Hidden Binary Nature of Deep Networks - Niclas Goring
Motivation : Is the sign or the magnitude of NN activations the most important

Sign code : the matrix of all sctivation signs
The accuracy using the sign code stay unchanged, the sign code is enough to predict (but only if the model is wide and deep enough (overparametrize))

Intervention : perturb magnitude and sign separately (on a fraction of neurons). Magnitude : no degradation ; sign : strong degradation

### Learning interpretable Schur forms of recurrent weight matrices - Alexander Lanine

How connectivity shapes dynamics and computation
Which basis makes the weights interpretable ?
- Neuron (standard) basis ? No, densely coupled
- Eigenbasis ? Uncoupled but ....
- Schur Decomposition

