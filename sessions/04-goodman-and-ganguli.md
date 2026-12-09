# Goodman and Ganguli labs · reasoning and memory

From the conversation *Statement of Purpose*. Exchange numbers follow the conversation. The time, when shown, comes from the source display and is recorded in UTC. [Session index](README.md).

## Exchange 143

Recorded time · 2026-12-04T17:23:57.423Z

**Jamie**

> Back at it the next day (4 December 2026).  Model switched to Astra Max.  How do you feel about that switch?

**ChatGPT**

> I’d keep Astra Max for the home stretch, Jamie. Where I’d want the switch to pay off is in editorial judgment. Yesterday, when you kept asking “Where’s the mechanism?” about Margalit, I kept explaining what the paper established. You’d understood it. You were deciding whether it raised a question you’d actually want to investigate. I should have caught that sooner.
>
> I have the thread, and on a fresh read I’d leave Yamins alone. “What must a circuit retain from the first glance to make use of the second?” sounds like you thinking your way toward an experiment. With four days to go, I’d judge the switch by how quickly we can get to that point with Goodman.

## Exchange 144

**Jamie**

> Looking through the goodman lab publications, The one you propose is interesting, but I am also intrigued by this reasoning failure paper.  There doesn't seem to be any experiments, it is more a logical breakdown of observed failures.  I'm surprised you can publish without experiments, but it leave the door open to propose them.

**ChatGPT**

> Yes. Song, Han, and Goodman published Large Language Model Reasoning Failures as a survey, and Transactions on Machine Learning Research awarded it a Survey Certification. It serves much the same purpose as a review article in biology. The authors organize findings from earlier experiments and identify cases where the behavioral failure is well documented but its cause remains open.
>
> What draws me to this paper for your statement is a question implicit in its title: When a model gives the wrong answer, how do we know its reasoning failed?
>
> Appendix E, Table 1 gives a concrete example. In an earlier experiment, Han, Song, and colleagues showed models a series of multiple-choice problems in which the correct answer was always A. On the final problem, some models persisted in choosing A even though B was correct. The authors drew a parallel to an infant who repeatedly finds a toy in one hiding place and reaches there again after watching it move. Your worm work gives you a reason to pause at precisely that inference. Two systems can produce the same behavior through different mechanisms.
>
> For a first experiment, I’d keep the examples and the final arithmetic problem fixed. On separate trials, ask the model to report either the number or the letter beside it. Can it give the right number while choosing the wrong letter? If so, you’ve narrowed the question to how the answer is selected and reported. Then your causal question becomes quite specific: Can I disrupt the tendency to repeat A while preserving the ability to solve the problem?
>
> I’d lean toward Song for your paragraph. Gandhi gives you an experiment to extend. Song gives you an observation whose interpretation you can challenge experimentally. That’s the instinct you kept coming back to with Yamins.

## Exchange 145

**Jamie**

> I am more drawn to the idea of observing the network activity of the model during correct vs in correct reasoning.  That is, "what is an error?"
>
> Is it possible to visualize neural networks the same way we use fluorescent calcium indicators to visualize neural activity in worms, or electrophysiology in higher organisms  (what are the electrode arrays called that can be implanted in the brain to provide a readout?)?  Or fMRI, for that matter?

**ChatGPT**

> Yes. With an open-weight language model you can run yourself, you can record the activity of individual units as the model works through a problem. Picture a whole-worm calcium recording displayed as a heat map. The model equivalent would have one row per unit in a chosen layer, one column per successive token, and color showing the unit’s activation. You can also follow the computation through successive layers at any one token. The values you record are the actual numbers the network uses. Calcium fluorescence and the blood-oxygenation signal in fMRI are physiological proxies. The implants you’re remembering are Utah arrays, a type of intracortical microelectrode array.
>
> GitHub
>
> One experiment comes particularly close to what you have in mind. Yucheng Sun and colleagues used the equals sign as the event to which they aligned their recordings, much as you might align worm activity to pheromone presentation. They gave a model three-digit addition problems and recorded its activity just before it produced the answer. From that activity, separate readouts could often recover both the correct hundreds digit and the digit the model was about to give, even on trials where the two differed. That gives “What is an error?” some bite. Information about the right answer can survive inside a network that gives the wrong one. Figure 3, page 4 of the paper.
>
> For your Goodman paragraph, I’d keep “What is an error?” I’d start with matched problems where each intermediate step can be checked, so you can align the activity to the first identifiable mistake. One comparison I’d especially want to see is the same mistake on trials when the model catches it and on trials when it carries it through to the final answer. That lets you ask what activity accompanies making the error, what activity predicts recovery, and whether perturbing the latter changes the model’s ability to correct itself.

## Exchange 146

**Jamie**

> what does the readout of a model's activity look like?  In worms it is the intensity of GCaMP in a particular neuron over time. What is the artificial analog?

**ChatGPT**

> The artificial analogue of your GCaMP trace is the output of one identified artificial neuron, recorded at each step. Say you choose unit 417 in the feed-forward part of layer 12. At each token position, that unit transforms its inputs and passes a number downstream. You can record that number directly.
>
> For the input 7+5=, a single-unit trace might look like this. The numbers are illustrative.
>
> Token being processed	7	+	5	=
>
> Activation of unit 417	0.12	0.03	0.69	1.41
>
> Plot that row as a line. Your worm trace plots fluorescence against elapsed time. This trace plots activation against token position. The last point is what unit 417 outputs in the context of 7+5=, just before the model predicts the next token. Its weights stay fixed throughout.
>
> I used readout in two senses earlier. The activation is the measurement. In Sun’s paper, the researchers took a snapshot of each layer’s hidden activity at the equals sign across many addition problems. They then trained a readout to predict a digit from that activity. In your worm experiment, the equivalent distinction would be between recording the calcium traces and using those traces to predict whether the animal is about to approach or withdraw.

## Exchange 147

**Jamie**

> Ah, the TransformerLens is exactly the tool for me.  It is only valid up to GPT-2, however.  Are there more up-to-date tools?
>
> TransformerLens lets you load in 15,000+ open source language models across 140+ architecture families, and exposes the internal activations of the model to you. You can cache any internal activation in the model, and add in functions to edit, remove or replace these activations as the model runs.

**ChatGPT**

> TransformerLens already does what you want on modern models. The easily missed word in the README is style. “GPT-2 Style” describes an architectural family. GPT-2 Small is the quick-start example. The current TransformerBridge supports more than 15,000 model checkpoints, including Qwen3 and OpenAI’s open-weight gpt-oss family. What matters for your experiment is access to the model’s internal activations. Ordinary ChatGPT access keeps those private.
>
> GitHub
>
> If you want to see the artificial equivalent of a GCaMP trace right now, try Neuronpedia. You can enter your own text and follow one identified unit across successive tokens. Each value is the unit’s numerical activation, and token position plays the role that time plays in your worm recordings. Here’s an actual unit you can inspect in your browser: Qwen3-8B, layer 24, neuron 2665.
>
> Neuronpedia Docs
>
> For “What is an error?”, I’d use TransformerLens. Take the arithmetic paper you were reading. The authors recorded Gemma 2’s activity at the equals sign, immediately before it produced the first digit of its answer. You could align correct and incorrect trials at that same event, identify units whose activity diverges, then perturb those units and measure whether the probability of the correct digit changes. That takes you from recording to a causal experiment you already know how to think about.
>
> NNsight is the alternative I’d keep in mind if the model you want exceeds your available GPU memory. Its NDIF service lets you record and perturb a supported model remotely. Their worked example reads layer 10 of Qwen3-8B from a machine that needs no GPU of its own. NNsight remote example.
>
> nnsight

## Exchange 148

Recorded time · 2026-12-04T18:08:55.155Z

**Jamie**

> A bit off topic from the statement, but can I do any experiments locally on my m6 mini?  What sort of compute do I need (to use the word that the kids these days use).

**ChatGPT**

> Yes. I checked Rio’s hardware report. Your M6 Mac mini has a 12-core GPU and 32 GB of unified memory. That’s enough to run the same model used in the arithmetic-error paper, record its activity, and test your own perturbations. PyTorch can use the Mac’s GPU through Apple’s Metal backend, called mps.
>
> Apple Developer
>
> Here’s what your “What is an error?” experiment would cost. The paper used Gemma 2 2B, whose weights occupy about 5.2 GB at 16-bit precision. The authors recorded activity at the equals sign, just before the model produced the first digit of its answer. Suppose you recorded the 2,304-value activity vector at that position in all 26 layers for 1,000 arithmetic problems. Your recordings would occupy about 120 MB total, in addition to the model and its temporary working memory. TransformerLens lets you select the layers and token positions you save.
>
> Where compute starts to matter is the perturbation series. You can record all 26 layers in one pass per problem. If you then silence each layer separately and repeat all 1,000 problems, that’s 27,000 prompt evaluations including the baseline. A faster GPU buys you more experiments per afternoon. I haven’t timed that sweep on Rio.
>
> Of your proposed projects, the Ganguli three-bit memory experiment is even more accessible. The published networks had 64, 128, or 256 units. You could train networks of that size from scratch on Rio, ablate units early or late in training, and repeat across random seeds. At the larger end, Qwen3-8B takes about 16.4 GB for the weights at 16-bit precision, making it a reasonable local target with short prompts, small batches, and selective recording. For the experiments you’ve actually described, I’d start with the Mac you own.

## Exchange 149

**Jamie**

> Should I cite some of the available tools in this paragraph?
>
> What research? Artificial neural systems are experimentally tractable systems for investigating the causal relations between network structure (anatomy), network activity (firing), and network output (thought, action). There is experimental access to all neurons, and manipulations are straightforward: I can perturb a circuit, follow every unit’s activity, and ask what changes in the system’s ability to perceive, infer, remember, generate behavior, or think. In the Computer Science Department, I see many paths that bring the experimental logic of my work in worms to the work of deciphering thought—through perception, reasoning, and memory. In particular, I’m drawn to the labs of Daniel Yamins, Noah Goodman, and Surya Ganguli.

**ChatGPT**

> I’d keep the “What research?” paragraph citation-free. The phrase “I can perturb a circuit, follow every unit’s activity, and ask what changes” already tells the reader why artificial networks appeal to you. It’s also where I hear the experimentalist who worked on worms. I’d go straight to that line: “In an open-weight model, I can perturb a circuit, follow every unit’s activity, and ask what changes…” That also gives “every unit” a clear scope.
>
> If you want to name TransformerLens once, I’d put it in the Goodman paragraph, where it can make a particular experiment concrete. For instance: “With TransformerLens, I could compare activity before correct and incorrect answers, then perturb candidate units and ask whether a particular reasoning error becomes more likely.”
>
> In a two-page statement, I’d give the formal citation to the paper that sparked the question. Naming the tool is enough.

## Exchange 150

**Jamie**

> How about
>
> "With tools such as TransformerLens and Neuronpedia, I could compare activity before correct and incorrect answers, then perturb candidate units and ask whether a particular reasoning error becomes more likely."

**ChatGPT**

> Both names fit in the Goodman paragraph. I’d cut “tools such as” and make clear what makes a unit a candidate.
>
> Using TransformerLens and Neuronpedia, I could identify units whose activity consistently differs before correct and incorrect answers, then perturb those units and ask whether a particular reasoning error becomes more likely.
>
> I’d keep “a particular reasoning error.” Many perturbations could lower overall accuracy. Making the model more likely to commit the specific error you set out to explain is a sharper test. If the preceding sentence names that error, you can end with “ask whether that error becomes more likely.”

## Exchange 151

**Jamie**

> Yes, but are these the tools to use?  Does the goodman lab know what they are?  Presumably, but can I make the assumption with confidence?

**ChatGPT**

> You can be confident that TransformerLens is familiar in Goodman’s research group. Goodman coauthored the 2024 paper introducing pyvene, which cites TransformerLens in its discussion of earlier tools. Neuronpedia is useful for inspecting individual units and trying interventions, but I couldn’t verify that the Goodman lab uses it.
>
> ACL Anthology
>
> I’d revise my earlier recommendation and name pyvene alone. There’s a scientific reason to choose it. Section 2.3 of the paper shows how to perturb activity at one layer and record the consequences at another. The library also lets you exchange selected activations between runs. That gives you a concrete way to test whether an activity pattern contributes to a reasoning error.
>
> Using pyvene, I could compare activity before correct and incorrect answers. If I transferred a candidate activity pattern from an error trial to a matched problem the model usually solves, could I induce the same kind of error?
>
> That wording works even for a committee member encountering pyvene for the first time. The experiment tells them what the tool does and why you would use it.

## Exchange 152

**Jamie**

> I find neuronpedia fascinating. After the deadline we need to do some experiments.

**ChatGPT**

> I’ve set a Neuronpedia follow-up for Wednesday morning, December 9, after the Stanford deadline.
>
> I’d start with the reciprocal experiment. If transferring an activity pattern from an error trial can induce the same mistake on a problem the model usually solves, can transferring the corresponding pattern from a correct trial rescue the answer on one it usually gets wrong?
>
> Try a Neuronpedia experiment
>
> Wednesday
>
> Open
>
> Give feedback

## Exchange 153

Recorded time · 2026-12-04T18:33:19.022Z

**Jamie**

> "If transferring an activity pattern from an error trial can induce the same mistake on a problem the model usually solves, can transferring the corresponding pattern from a correct trial rescue the answer on one it usually gets wrong?"  This seems self evident. Are there reasons to think the rescue would not work?

**ChatGPT**

> Yes. Undoing an induced error and rescuing a spontaneous error are different experiments. If you put the original activity back into the same trial and replay the computation with everything else held fixed, you should recover the original answer probabilities. Your intuition is right there. The uncertainty comes when you transplant that activity into a different trial that failed on its own.
>
> Consider a missed carry in addition. Suppose the model takes a shortcut on the failed trial. It skips the carry and computes the tens digit directly from the two tens digits. Transfer its zero carry signal into a trial doing column addition correctly, and you can induce the same mistake. Now try the reverse. You supply the correct carry, but the shortcut ignores it. In genetic terms, you’ve produced a phenocopy. That gives you one way to cause the phenotype. The rescue asks whether supplying the missing signal is enough to correct it. This asymmetry is also illustrated explicitly in the activation-patching literature.
>
> There’s an empirical reason to take that possibility seriously. In the Gemma arithmetic paper, a probe could sometimes recover the correct hundreds digit from the model’s activity even when the model emitted the wrong digit. That leaves open a question closer to your original “What is an error?”: Did the circuit fail to compute the information it needed, or did it compute enough to answer correctly and then fail to use it?

## Exchange 154

**Jamie**

> could we broaden the goodman paragraph to "what is reasoning?"

**ChatGPT**

> Yes. I’d make “What is reasoning?” the organizing question. It parallels “What is a perception?” in the Yamins paragraph and gives the error a purpose. As in your worm work, a reproducible change in behavior gives you a way to investigate how the intact system works.
>
> 2) The Goodman Lab. What is reasoning? I’m interested in how people and artificial networks use the conclusion of one step as the premise for the next. Song, Han, and Goodman (TMLR, 2026) review cases in which adding an irrelevant detail leads a language model astray on a problem it otherwise solves. Using pyvene, I could compare activity in the two runs and perturb units associated with an intermediate inference. Did the model fail to draw that inference, or did it draw it and fail to use it?

## Exchange 155

**Jamie**

> Good, but how about this for a first sentence?
>
> 3) The Goodman Lab appeals to me because it explores artificial reasoning, a component of complex biological thought.
>
> my other first sentences are
>
> 1) The Yamins Lab appeals to me because it bridges artificial and biological networks in the study of auditory and visual perception, tractable components of thought.
>
> and
>
> 2) The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought.

**ChatGPT**

> I’d keep “appeals to me because” across all three. The one snag is that “a component of complex biological thought” currently describes artificial reasoning. Moving artificial to the system preserves your parallel and makes the claim precise.
>
> 3) The Goodman Lab appeals to me because it uses artificial systems to explore reasoning, a component of complex biological thought.
>
> I’d follow that directly with “What is reasoning?” It answers the Yamins paragraph’s “What is a perception?” and gives you room to introduce reasoning failures as one way into the question.

## Exchange 156

**Jamie**

> I’d follow that directly with “What is reasoning?” It answers the Yamins paragraph’s “What is a perception?” and gives you room to introduce reasoning failures as one way into the question.
>
> Got it.  How about
>
> 3) The Goodman Lab appeals to me because it uses artificial networks to explore reasoning, a component of complex biological thought.  What is reasoning?  [Just as genetic loss-of-function mutants provide insight into biological behaviors,] failures in artificial reasoning should provide insight into the reasoning process.  Where within an artificial network does reasoning go wrong?

**ChatGPT**

> I’d keep the bracketed idea and make it personal. “Mutant phenotype” is the precise parallel. The reasoning error is the phenotype you observe. Perturbing the network is how you test what caused it.
>
> 3) The Goodman Lab appeals to me because it uses artificial networks to explore reasoning, a component of complex biological thought. What is reasoning? I would approach a reproducible error much as I would a mutant phenotype in worms. Where in the network does reasoning go wrong?
>
> That last question leads directly into the example from Song, Han, and Goodman. The analogy earns its space because it tells the reader why you would begin a study of reasoning by looking at mistakes.

## Exchange 157

Recorded time · 2026-12-04T19:56:22.491Z

**Jamie**

> are there examples of optical illusions that fool vision models, analogous to the irrelevant details that fool language models?

**ChatGPT**

> Yes. The Müller-Lyer illusion is a close visual analogue. In the word problem reviewed by Song, Han, and Goodman, adding a fact about Claire’s father can change the model’s answer to a question about Jessica’s age. In the visual experiment, changing the fins at the ends of a line can change a model’s judgment of its length. In both cases, you can vary the distracting detail while holding the correct answer fixed.
>
> Zeman and colleagues trained HMAX, a feedforward vision model, to judge which of two lines was longer. With control images, its choices balanced when the lines were physically equal. With 40° fins in the illusory configuration, one line had to be about 12.5 pixels shorter before its choices balanced again. The bias was in the same direction as in humans. A follow-up study asked something close to your “Where does it go wrong?” question. Reading out the model layer by layer, they found that some stages amplified the bias and others reduced it. See the illusion in Figure 1A.
>
> White’s brightness illusion gives you a different kind of readout. Two physically identical gray bars appear different in brightness depending on the black-and-white stripes surrounding them. Gómez-Villa and colleagues passed such an image through a convolutional network trained to remove noise. The network actually produced different output intensities for the identical gray targets, shifted in the direction of human perception. You can measure the illusion directly in the output pixels.
>
> That gives you a question that genuinely connects the Yamins and Goodman paragraphs. Does misleading context change how the network represents the relevant information, or does the network still represent it accurately and then use it incorrectly?

## Exchange 158

Recorded time · 2026-12-04T20:06:42.600Z

**Jamie**

> I often forget human names. Self-introspection reveals that the name is stored correctly, but the recall mechanism fails.  I can recall many other details about an individual (appearance, smell, sound of voice, occupation, last time I saw them, where they live) but I cannot recall the name.  Later, the name pops into the foreground, usually when I am not actively trying to recall it.  This phenomenon indicates that the name was there all along, just not accessible.
>
> General thoughts? Are there parallels to reasoning?  That is, is the correct reasoning path present, but output diverted?  Or is it gone?

**ChatGPT**

> The strongest evidence that you knew the name is that it comes back without anyone telling you. That supports your interpretation that the association between the person and the name survived. What introspection leaves open is how far retrieval got on the first attempt. You could recall the voice, the face, and the last conversation while having only partial access to the sound of the name. In a classic tip-of-the-tongue experiment, people were more likely to name a pictured celebrity if they had recently said a word that sounded like the surname. Saying pit, for example, helped them retrieve Brad Pitt.
>
> PubMed
>
> There’s a remarkably close parallel in language models. A recent preprint found that after models repeatedly failed to produce an English word from its definition, giving the first letter improved recall by about 50 percentage points over an uncued retry. Even there, two explanations fit. The cue could help retrieve a particular word, or it could narrow the search enough for the model to find it afresh.
>
> Reasoning adds a third possibility. You have known the person’s name before. You may never have drawn a particular inference before. On a failed trial, a model might know the premises and the rule yet never put them together. It might make the inference and then lose it. Or the inference might survive while an irrelevant detail steers the answer. The arithmetic paper you were reading offers evidence for that last possibility. On some trials where Gemma gave the wrong hundreds digit, researchers could recover the correct digit from its activity. They found evidence of partial, noisy information about the sum. How much of the reasoning Gemma had completed remained open.
>
> That distinction changes what I’d count as a rescue in your experiment. Supplying the correct intermediate result from another trial could rescue even a model that had skipped the inference entirely. The more revealing question is whether you can detect the inference on the error trial itself, then rescue the answer by interrupting the distractor’s influence downstream. That would give you evidence for precisely what you mean by “output diverted.”

## Exchange 159

**Jamie**

> Got it, thanks.  Here's what I have for the Goodman paragraph.  Thoughts?
>
> 3) The Goodman Lab appeals to me because it uses artificial networks to explore reasoning, a component of complex biological thought.  What is reasoning?  Failures in artificial reasoning should provide insight into the reasoning process. Where within an artificial network does reasoning go wrong? Song, Han, and Goodman (TMLR 2026) examine cases in which adding an irrelevant detail leads a language model astray on a problem it otherwise solves. Using pyvene, I would compare activity in the two runs and perturb intermediate units associated with an intermediate inference. Did the model fail to draw the intermediate inference, or did it draw it and fail to use it?  Similarly, there are  illusions that trick visual models into incorrect conclusions (ref). Are there similarities in failures within the networks between different modalities?

**ChatGPT**

> I’d end with “Did the model fail to draw the inference, or did it draw it and fail to use it?” That’s where I hear you as an experimentalist. You’ve taken one observable outcome, a wrong answer, and identified two places the process could have failed. “Failures in artificial reasoning should provide insight” makes a promise that your experiment already delivers on. I’d spend those words making the inference concrete.
>
> 3) The Goodman Lab appeals to me because it uses artificial networks to explore reasoning, a component of complex biological thought. What is reasoning? Song, Han, and Goodman (TMLR 2026) review cases in which an irrelevant detail leads a language model astray on a problem it otherwise solves. In one example, Claire will be twenty in two years, and Jessica is six years older. I would look for Claire’s current age in the model’s activity with and without a distracting detail about her father. Using pyvene, I could perturb that activity and test whether the model’s answer about Jessica’s age changes. Did the model fail to draw the inference, or did it draw it and fail to use it?
>
> The age problem comes from the paper’s Table 9. It gives “intermediate inference” a precise meaning at very little cost in words. I’d also keep pyvene. Goodman coauthored the tool, and you’ve said exactly what you would do with it.
>
> I’d cut the last two sentences about vision. There’s a real parallel: changing the direction of the fins in the Müller–Lyer illusion biased a visual model’s judgment of line length (Zeman et al., PMID 23457510). But “Are there similarities?” leaves the comparison wide open just after you’ve given the reader a much sharper question. I’d let that question land.

## Exchange 160

**Jamie**

> Good points. And the vision work is not from Goodman.

**ChatGPT**

> I’d cut the vision aside. The Goodman paper gives you an error to explain, and your closing question shows what you would bring to the lab: “Did the model fail to draw the inference, or did it draw it and fail to use it?”

## Exchange 161

**Jamie**

> Ok, setting Goodman aside for a bit.  I'm returning to the Ganguli paragraph.  Should I give the PMID for my own paper? Here are the possible changes, with two possible final sentences:
>
> 2) The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished a specific behavior in adults, but that ablation early in development resulted in behavior indistinguishable from controls (PMID: XXXX).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. [Similar to the biology,] I would ablate units at different stages of training and ask which features of the states—components of a memory—persist in networks that still learn?  What makes a pattern a memory?
>
> If I trained a second network to reproduce the first network’s activity, but withheld one of the bit combinations, could it reproduce the memory? That is, could it generate the state for the withheld combination from input pulses, hold it through a delay, and update it correctly when one bit changes?
>
> [or?]
>
> If I trained a second network to reproduce the first network’s activity, but withheld one of the bit combinations, could it generate the state for the withheld combination from input pulses, hold it through a delay, and update it correctly when one bit changes?

**ChatGPT**

> Yes. I’d cite PMID 17964166 immediately after your ablation result. Figure 4 of your Current Biology paper gives the reader a reason why you would think to ablate artificial units at different stages of training. I’d name the behavior and use “severely impaired,” which matches your paper’s account of the late ablations.
>
> In C. elegans, I found that ablating a class of sensory neurons in the final larval stage severely impaired adult male attraction to pheromones. Ablating the same class one stage earlier left adult attraction indistinguishable from controls (PMID: 17964166).
>
> I prefer the second ending. “What makes a pattern a memory?” is the broad question. Generate, hold, and update tell the reader what would count as an answer. I’d give the training setup its own sentence and let the experimental question stand on its own.
>
> What makes a pattern a memory? I would train a second network to reproduce the first network’s activity for seven of the eight bit combinations. Could it generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?
>
> I’d use “a state” deliberately. The second network might remember the eighth combination perfectly well using a different activity pattern. You could then ask how closely its pattern resembles the first network’s. That possibility brings the paragraph back to the question your worm work raised in the first place: what must different circuits preserve to produce the same behavior?

## Exchange 162

**Jamie**

> I made some adjustments:
>
> 2) The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished a sex-specific attraction in adult males, but that ablation early in development resulted in behavior indistinguishable from controls (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. I would ablate units at different stages of training and ask which features of the states—components of a memory—persist in networks that still learn?  What makes a pattern a memory? I might approach this question by training a second network to reproduce the first network for seven of the eight bit combinations.  Could the second network generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?

**ChatGPT**

> I’d keep both experiments. Your worm result explains why you would ablate units at different stages of training. The phrase “update one bit while preserving the other two” earns its space, too. A network could hold the eighth combination through a delay and still corrupt the memory when the next pulse arrives.
>
> I’d make one adjustment to the biological claim. “Severely impaired adult male attraction to pheromones” names the behavior and matches Figure 4. Your paper reports that late-ablated animals were indistinguishable from no-attractant controls while leaving open the possibility of a residual response. “One larval stage earlier” also makes the timing more striking than “early in development.”
>
> In the ending, I’d restore “the first network’s internal activity.” “Reproduce the first network” could mean copying its architecture or weights. I’d also drop “components of a memory,” since each stable state in the paper represents a whole three-bit combination.
>
> I would ablate units at different stages of training and ask which features of those states persist in networks that still learn the task. What makes a pattern a memory? I might train a second network to reproduce the first network’s internal activity for seven of the eight bit combinations. Could it generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?

## Exchange 163

Recorded time · 2026-12-04T20:46:22.063Z

**Jamie**

> 2) 	The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished a sex-specific attraction in adult males, but that ablation one developmental stage earlier resulted in behavior indistinguishable from controls (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. I would ablate units at different stages of training and ask which features of the states persist in networks that still learn?  What makes a pattern a memory? I might train a second network to reproduce the first network’s internal activity for seven of the eight bit combinations.  Could the second network generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?
>
> better?

**ChatGPT**

> Yes. I’d keep the ending. “One developmental stage earlier” makes it clear why you would vary the timing of ablation during training. And “update one bit while preserving the other two” gives “What makes a pattern a memory?” a concrete test. The second network could reach the eighth state and hold it through a delay, yet still corrupt the memory on the next input.
>
> I’d make two small edits and move on. Since you favor abolished, I’d write “abolished detectable attraction to pheromones in adult males.” It names the behavior and captures your finding that the late-ablated males performed indistinguishably from no-attractant controls.
>
> I’d also give the artificial ablation experiment a direct question to match the rhythm of the paragraph.
>
> If I ablate units at different stages of training, which features of those states persist in networks that still learn the task?

## Exchange 164

**Jamie**

> "Since you favor abolished,"  I'm not sure computer scientists care about the distinction in a 2-page statement for an application.   If they are interested in the nuance, they could read the paper.
>
> I'm trying to shorten, so I might try this:
>
> In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished sex-specific attraction in adult males, but that ablation one developmental stage earlier resulted in wild-type behavior (PMID: 17964166).

**ChatGPT**

> I’d let the citation carry the assay details. The phrase I’d change is “resulted in wild-type behavior.” Spared the response is shorter and keeps the emphasis on what mattered experimentally. The same ablation had a different effect just one stage earlier.
>
> I found that late ablation of a sensory neuron class severely impaired adult male attraction to pheromones, whereas the same ablation one stage earlier spared the response (PMID: 17964166).

## Exchange 165

**Jamie**

> Where would you suggest putting this sentence?
>
> "If I ablate units at different stages of training, which features of those states persist in networks that still learn the task?"

**ChatGPT**

> Put it immediately after “…eight stable states of population activity,” replacing your current “I would ablate units…” sentence. There, “those states” has a clear antecedent, and “at different stages of training” echoes the developmental timing of your worm ablations.
>
> Then keep “What makes a pattern a memory?” as the transition to the second-network experiment.

## Exchange 166

**Jamie**

> Getting there?
>
> The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished sex-specific attraction in adult males, but that ablation one developmental stage earlier left the behavior intact (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. If I ablate units at different stages of training, which features of the states persist in networks that still learn?  What makes a pattern a memory? I might train a second network to reproduce the first network’s internal activity for seven of the eight bit combinations.  Could the second network generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?

**ChatGPT**

> Yes. The timing of your worm ablations now explains exactly why you would remove artificial units at different stages of training. And I’d keep “What makes a pattern a memory?” where it is. The eighth-combination experiment gives the reader a concrete way to think about that question.
>
> For space, I’d tighten just the two sentences after your PMID while keeping your statement–question rhythm.
>
> Anatomically different circuits can thus produce indistinguishable behavior. What features of neural activity must they share?
>
> That preserves the deliberate echo of “anatomically different recurrent neural networks” in the next sentence. With that cut, I’d move on.

## Exchange 167

**Jamie**

> How's this?
>
> Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What patterns of neural activity must these anatomically different circuits preserve?

**ChatGPT**

> I’d keep “patterns of neural activity” and ask what the patterns have in common. That leaves open the possibility that the two circuits produce the same attraction response through substantially different patterns.
>
> Thus, anatomically different circuits can generate indistinguishable behavior. What, if anything, must their patterns of neural activity have in common?

## Exchange 168

Recorded time · 2026-12-04T21:02:05.780Z

**Jamie**

> I want the deliberate echo of “anatomically different recurrent neural networks”.

**ChatGPT**

> I’d put the echo in consecutive sentences so the reader hears it at the moment you move from worms to networks.
>
> Thus, the wild-type circuit and the circuit ablated early generate indistinguishable behavior. What must these anatomically different circuits preserve in their patterns of neural activity? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity.

## Exchange 169

**Jamie**

> Getting wordier and you're losing the overall structure and flow of the paragraph:
>
> 2) 	The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished sex-specific attraction in adult males, but that ablation one developmental stage earlier left the behavior intact (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What patterns of neural activity must these anatomically different circuits preserve? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. If I ablate units at different stages of training, which features of the states persist in networks that still learn?  What makes a pattern a memory? I might train a second network to reproduce the first network’s internal activity for seven of the eight bit combinations.  Could the second network generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?

**ChatGPT**

> I was editing the transition in isolation. In the full paragraph, I’d keep all three uses of “anatomically different.” The phrase moves from your finding in worms, through the question that finding raised, to Ganguli’s result in artificial networks. Then “If I ablate units at different stages of training” brings your own experimental logic back into the paragraph. “What makes a pattern a memory?” opens the second experiment.
>
> I’d make just two cuts for length. Start the worm sentence with “I found that ablating a class of sensory neurons…” and the final question with “Could it generate a state for the eighth combination…” Your structure works as written.

## Exchange 170

**Jamie**

> "the final question with “Could it generate a state for the eighth combination…” "  is the antecedent of "it" completely clear, or does it require a mental pause to check?

**ChatGPT**

> It can take a brief glance back. The preceding sentence names both networks, and “the first network’s internal activity” is the more recent reference. I’d keep your original “Could the second network generate a state for the eighth combination…?” The two extra words earn their place.

## Exchange 171

**Jamie**

> I'm considering leaving off the bracketed sentences.  They seem like an add-on, especially compared to the other two lab paragraphs.
>
> 1) 	The Yamins Lab appeals to me because it bridges artificial and biological networks in the study of auditory and visual perception, tractable components of thought. In the spirit of “What is a behavior?” I would ask “What is a perception?” In recent work, Bonnen and colleagues (PMID: 40344813) found that healthy observers given only a glance to distinguish objects performed much like patients with medial temporal lesions. Given more time, healthy observers shifted their gaze among features that helped distinguish the objects.  Given an artificial network that simulates glances (Fu et al., CCN 2025), I could perturb activity between glances and ask which visual distinctions are lost. What must a circuit retain from the first glance to make use of the second?
>
> 2) 	The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished sex-specific attraction in adult males, but that ablation one developmental stage earlier left the behavior intact (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What patterns of neural activity must these anatomically different circuits preserve? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. If I ablate units at different stages of training, which features of the states persist in networks that still learn?  [What makes a pattern a memory? I might train a second network to reproduce the first network’s internal activity for seven of the eight bit combinations.  Could the second network generate a state for the eighth combination from input pulses, hold it through a delay, and update one bit while preserving the other two?]
>
> 3) 	The Goodman Lab appeals to me because it uses artificial networks to explore reasoning, a component of complex biological thought.  What is reasoning?  Failures in artificial reasoning should provide insight into the reasoning process. Where within an artificial network does reasoning go wrong? Song, Han, and Goodman (TMLR 2026) examine cases in which adding an irrelevant detail leads a language model astray on a problem it otherwise solves. Using pyvene, I would compare activity in the two runs and perturb intermediate units associated with an intermediate inference. Did the model fail to draw the intermediate inference, or did it draw it and fail to use it?

**ChatGPT**

> I’d cut the bracketed passage. Seeing the three paragraphs together makes the choice clearer. Yamins ends by asking what a circuit retains between glances. Goodman ends by asking whether a model draws an inference and then fails to use it. Ganguli already has its counterpart in the timed ablation experiment. The one-stage difference you discovered in worms explains exactly why you would think to ablate units at different stages of training.
>
> The eighth-combination experiment opens a separate question about generalization. “What makes a pattern a memory?” works as its introduction, so I’d cut that sentence with it and put memory directly into the closing question.
>
> If I ablate units at different stages of training, which features of the memory states persist in networks that still learn the task?

## Exchange 172

**Jamie**

> Glad you agree. Good idea about "memory".  Is the word "features" the best to use in this context?
>
> If I ablate units at different stages of training, which features of the memory states persist in networks that still learn?

**ChatGPT**

> I’d use properties. In this context, features can suggest aspects of the input that a network learns to encode. Properties points to what you want to compare about the memory states themselves, such as whether a state retains its stability when different units carry the memory.
>
> If I ablate units at different stages of training, which properties of the memory states persist in networks that still learn the task?

## Exchange 173

Recorded time · 2026-12-04T21:17:59.499Z

**Jamie**

> "Properties" or "attributes"?

**ChatGPT**

> Properties. Stability, for example, is a dynamical property of a memory state. Attributes sounds more like a list of descriptors. I’d keep “which properties of the memory states persist.”

## Exchange 174

**Jamie**

> Great. That is why I need you.
>
> The Ganguli Lab appeals to me because it explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that surgically ablating a class of sensory neurons late in development abolished sex-specific attraction in adult males, but that ablation one developmental stage earlier left the behavior intact (PMID: 17964166).  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What patterns of neural activity must these anatomically different circuits preserve? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. If I ablate units at different stages of training, which properties of the memory states persist in networks that still learn?

**ChatGPT**

> I’d call the Ganguli paragraph done. The echo between “one developmental stage earlier” and “at different stages of training” shows exactly how an observation you made at the bench leads to an experiment you would bring to the lab.
>
> I’d add just “the task” at the end so the reader knows what counts as successful learning.
>
> If I ablate units at different stages of training, which properties of the memory states persist in networks that still learn the task?
