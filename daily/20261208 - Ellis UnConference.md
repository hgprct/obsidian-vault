# Opening - Carina Prunkl - AI safety and the evaluation Gap

International Ai Safety report 02/2026. 3 core questions :
- Capabilities
- Risks
- Risk Management

Capabilites are improving rapidly but unveenly

# LeCun - What should WM Capture ?

WHat is intelligence ? Not an accumulation of knowledge, but the ability to handle new situations with little or no priori training
Measure by the speed of training (number of trial, of examples)

Output is the results of optimization

Hierarchical planning


# GLM




Summarize :
Agreement on world modeling 
Least reconstructive (JEPA) all in the latent space
Eric : Latent space is good but need a reconstruction space loss

Need to include actions to learn


Yann : 
Inverse dynamic is a good idea : latest try : SIGReg + inv dyn
There is situation wher you can infer hidden causes

Work by Quentin Guarido : Use inverse dyn, but do not see the action. Action = a latent variable that reduce prediction error
Can collapse if it model the identity globally (the two modules)

Pitfall, cofound the cause and consequence (e.g. wind and leave movement)

Bernard : 
Causal WM, help to learn representation actually
World Model is NOT supposed to be fidelity to the world, bc we do not have direct acces to the world

Eric :
Language is a useful abstraction (oppose to YLC). 
Action involve an agent. So Action-conditionned WM requieres training an action generation/agent simulator
Need to create organic data at low cost : where language is useful
Language give a lot of advantage and shortcuts for signals present in images
Use LLM as a co-backbone in world modeling

# Next Generation of Discovery Loops - 2pm to 4:30pm
![[Pasted image 20261208140103.png|871]]

## Prof [Max Welling](https://amlab.science.uva.nl/people/MaxWelling) - Living Through a Paradigm Shift
How science is changing ?
4 dimensions :
- Compute : Metric : Intelligence per Joule. The compute is the AI bottleneck, so we need hardware-software co-design
- Data : tool is data, make the tools go faster
- Self


## Tom Rainforth, Target Actions, Not Uncertainty:  a New Framework for Bayesian Experimental Design

Traditionnaly, data was valued by the amount of uncertainty reduction is offer (maximize info contained in the data). For that we build on optimal data collection policy

Problem 1 : Customization
Problem 2 : Nested Posteriors

Instead : evaluate the data value based on how well we do a task based on it afterward (ex linear regression)

Future Bayesian Expected loos
Our goal is to minimize the final expected loss
The minimal achievable Bayesian expected loss is a function of our data.
So better data collection policy yield a lower achievable Bayesian expected loss -> Find the optimal policy for that (Bayesian Optimal Experimental Design)

Nasty to optimize.
To do it : historically : use proxy : bayes loss as a score. We see the pob as min an expected posterior uncertainty

Novelty : Go forit through action policy -> transofrt into a joint optimization problem, an end-to-end pipeline to backpropagate through
