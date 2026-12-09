# Reading papers and choosing labs

From the conversation *Statement of Purpose*. Exchange numbers follow the conversation. The time, when shown, comes from the source display and is recorded in UTC. [Session index](README.md).

## Exchange 1

Recorded time · 2026-11-24T19:44:38.070Z

**Jamie**

> Here are my labs of interest from this chat [private conversation link omitted]
>
> I would be interested in the following labs/research groups if I were to be admitted:
>
> Daniel Yamins — NeuroAILab. Develops computational models of perception, learning, and cognition to understand how the brain works and to build more effective artificial intelligence systems. Research overview
>
> Noah Goodman — Computation &amp; Cognition Lab. Studies the computational foundations of human and artificial intelligence, including concept learning, language, reasoning, and social cognition. Uses probabilistic modeling and machine learning to investigate how knowledge is acquired, represented, and used. Research overview
>
> Dorsa Sadigh — Intelligent and Interactive Autonomous Systems Group (ILIAD). Develops learning and control algorithms that enable robots and AI systems to interact effectively with people. Research includes modeling human behavior, learning from demonstrations and feedback, and human–robot collaboration. Research overview
>
> Surya Ganguli — Neural Dynamics and Computation Lab. Investigates how perception, memory, decision-making, and motor control emerge from interacting neural networks, using theoretical neuroscience, statistical physics, dynamical systems, and machine learning. Research overview
>
> Scott Linderman — Linderman Lab. Develops statistical models and computational methods to understand neural activity and behavior, particularly their underlying dynamics. The group also advances probabilistic inference and AI methods for complex sequential data. Research overview
>
> I am using "What is thought?"  as a framing device in my Statement of Purpose:
>
> What is thought?  My original scientific purpose was much narrower: what is a behavior?  On a fundamental level, a behavior is a manifestation of particular patterns of neural activity. What are these patterns, how are they generated, modified, and maintained? I set out to answer the narrow question in an organism with a simple nervous system.  I thought by the time I had the circuits, connections, molecules, and electrical activity worked out for a pair of well-defined, specific behaviors, it might be possible to answer the narrow question computationally.  I did not, however, anticipate the significant advances in computational technology and techniques that humanity is currently experiencing.  These advances make it plausible and desirable to broaden the question to very thoughts themselves.
>
> There is no hard problem of consciousness, no ghost in the machine, no qualia, no soul, no god.  These are just constructs created by philosophers as goalposts to move when science exposes each physical feature of thought in mechanistic detail.  All your hopes and dreams, loves and desires, all your beauty and truth, pain and sorrow—everything that is the essence of existence—are ions crossing channels, electrical gradients, action potentials, and patterns of neural activity.  With no apologies to Nagel: I have theory of mind and I can indeed, to a first approximation, tell you what it is be like to be a bat.  With a more detailed understanding of thoughts, and how thoughts vary across species, I will, very soon, be able to tell you exactly what it is like to be a bat, because the bat experience—the “ batness” of an existence—will have been re-created in neural detail. The Broad Question motivates me, but I cannot answer it in isolation: achieving an answer, or even parts of an answer requires a rich intellectual experience, access to infrastructure, and support of colleagues and mentors.
>
> Help me relate the latest published research from my top 3 labs of interest to my overall "Broad Question".  The framing device "What is thought?" is a legitimate and intentionally broad research interest.  It links my historical interest in behavior and neural circuits to current research in AI.

**ChatGPT**

> I’d keep “What is thought?” Your strongest bridge to it is a finding from your own C. elegans work. In your Neuron paper, you showed that hermaphrodites possess the capacity for sexual attraction and that sensory activity in the ASI neuron pair during development is required to repress its expression in adulthood. An animal could therefore possess a behavioral capacity that observation alone would give you little reason to suspect. You discovered it by intervening. That gives you a precise question to carry into AI: When a system is capable of several responses, what determines which one it produces?
>
> Daniel Yamins — How does a system anticipate something it has never seen happen?
>
> In a 2026 CVPR paper, Venkatesh, Yamins, and colleagues trained a visual world model on video, then gave it a virtual poke at one point in a still image. From the motion it predicted elsewhere in the scene, they could identify which parts belonged to the same movable object and which objects supported others. This gets close to one recognizable act of thought: looking at a stack and anticipating what will fall if you pull out one piece. The group’s October 2026 Ψ‑0.6 preprint takes the idea further. The model can generate an imagined scene and inspect it to answer a question, such as whether moving an object would block a path.
>
> Yamins offers the closest bridge back to your neuroscience. In a November 2026 Nature Communications collaboration, Tang, Yamins, and colleagues showed that arranging the units of a video model on a simulated cortical sheet reproduced aspects of the organization of human visual cortex, including regions selective for faces, bodies, and motion. Put the two lines of work together and you have a question of your own: Which patterns of activity allow a system to anticipate the consequence of an action, and would disrupting them produce a predictable error in what it expects to see?
>
> Noah Goodman — How does prior experience change what the same words mean?
>
> Tessler and Goodman’s October 2026 Psychological Review paper, Learning from generic language, gives you a particularly clean example. A statement such as “birds have hollow bones” tells you something about birds without saying what fraction have the property. Across three experiments, the authors measured or manipulated people’s prior beliefs. A model in which listeners used prior knowledge to infer how widespread a property was explained their judgments better than alternatives with a fixed threshold. The words could stay the same while the inference changed in a quantitatively predictable way.
>
> Goodman’s work supplies a way to specify what changed in the thinker precisely enough to test a mechanism. With an artificial learner, you could vary its prior experience, present the same sentence, and predict how far its judgment should shift. Then comes the experiment that sounds like yours: can you identify and perturb an internal representation so that the judgment shifts by the predicted amount? That would connect a computational account of belief revision to a causal account of how a network implements it.
>
> Dorsa Sadigh — What determines which possible action becomes behavior?
>
> Dong, Sadigh, and colleagues’ EXPO-FT paper at the 2026 Conference on Robot Learning makes that question unusually tangible. Their robot generates several candidate movements, refines them, and uses a learned estimate of their value to select one. The researchers tested the resulting behavior on physical tasks including routing a string of lights and making a pool shot, and examined recovery when an object or the robot was disturbed. The distinction that matters for you is experimental: a robot can miss a shot because it never generated a suitable movement, because it assigned a better movement too little value, or because it executed the selected movement poorly. The same visible failure admits different causal explanations.
>
> Stanford ILIAD
>
> This is where your original question, “What is a behavior?”, earns its place. You bring experience designing experiments that distinguish the capacity to produce an action from the conditions under which it is expressed. In Sadigh’s setting, you could hold the available movements constant, intervene on how the system evaluates them, and predict when its choice will switch.
>
> A possible transition for the statement
>
> In C. elegans, I found that an animal could possess the circuitry for a behavior it ordinarily never expressed. I came to that conclusion by changing the circuit and watching what the animal did. I would like to bring the same experimental logic to thought. Daniel Yamins’s work makes it possible to ask how a system anticipates the result of an action it has yet to take. Noah Goodman’s work asks how what a learner already knows changes what it infers from the same words. Dorsa Sadigh’s robots offer a way to ask how one of several possible actions comes to be expressed. Across these systems, the experiment I most want to do is one I recognize from the bench: identify an internal change that should alter a particular response, predict the alteration, and see whether I am right.
>
> I’d use that experimental continuity as the hinge after the bat passage. “Very soon” asks the reader to accept a timetable. “Predict the alteration, and see whether I am right” tells them what you would actually do at Stanford and why your earlier science equips you to do it.

## Exchange 2

Recorded time · 2026-11-24T21:07:17.621Z

**Jamie**

> I'm reading the yamins nature communications paper.  I'm not sure what these sentences means:
>
> [Omitted: extended quotation from a research publication.]
>
> Does it mean that neurons that activate with similar temporal dynamics are spatially organized together?

**ChatGPT**

> Yes, if by “similar temporal dynamics” you mean the two units tend to be active at the same moments in the same videos. The authors take each model unit’s activation across both videos and time points and correlate it with another unit’s activation at those same points. The spatial loss favors a map where nearby pairs have higher correlations, on average, than distant pairs.
>
> The distinction is between when a unit responds and how fast its response rises or decays. Imagine two units that both give a brief transient. One responds to leftward motion and the other to rightward motion. Their response kinetics could be identical, yet their correlation across the videos could be low because they peak at different moments. Two units that reliably respond to the same motion events would score as similar.
>
> One subtlety in “spatially organized together” is that the authors fix the model units’ positions on a simulated cortical sheet and learn a transformation that makes neighboring positions respond similarly. Local response similarity is built into the model. The empirical question is whether that rule produces the kinds of functional patches seen in human cortex. “Proxy for wiring efficiency” means that the model uses spatial proximity as a stand-in for the potential wiring savings of keeping related computations close together.

## Exchange 3

**Jamie**

> I'm looking through the methods.
>
> Model speci cs. We use a pretrained V-JEPA backbone (ViT-L/1631),
>
> which is kept frozen while optimizing the cortical-sheet transforma-
>
> tion. To locate the appropriate model blocks, we use linear ridge
>
> regression to map V-JEPA layer activations to time-averaged multi-
>
> unit responses recorded with Utah arrays from V1, V4, and IT in two
>
> macaques33 and identify the range that corresponds to IT (blocks
>
> 14–23; Supplementary Fig. 1). We uniformly sample three blocks (14,
>
> 18, and 22) within this range.
>
> What are "Utah arrays"?
>
> Why was linear ridge regression used? Is it the optimal choice?

**ChatGPT**

> What is a Utah array?
>
> A Utah array is a small grid of penetrating microelectrodes. Picture a bed of silicon needles whose tips record extracellular voltage at many sites simultaneously. A common version has a 10 × 10 grid with 400 µm between neighboring electrodes. In this paper, multi-unit means that a recording site picks up spikes from nearby neurons collectively. The quantity Tang and colleagues used was the time-averaged response at each site to each visual stimulus. That averaging matters for your earlier question: two responses with different temporal dynamics can have the same mean.
>
> Why linear ridge regression?
>
> Imagine choosing one electrode in macaque inferior temporal cortex (IT) and one block of V-JEPA. For each visual stimulus, you have the electrode’s measured response and a vector of model activations. The question is: Can one fixed weighted sum of those activations predict which stimuli make this recording site respond strongly or weakly? Repeating that comparison across sites and blocks gives the authors a way to identify the IT-like part of the network. V-JEPA stays frozen while they fit the weights.
>
> Linear and ridge do different jobs here.
>
> Linear specifies the scientific test. If a weighted sum predicts the neural response on new stimuli, then the block already represents the relevant distinctions in a form that a simple readout can use. A flexible nonlinear readout might predict better by learning an additional visual computation of its own. That would change what you could infer about the original block.
>
> Ridge stabilizes the fit. Suppose two model features respond almost identically across stimuli. Ordinary regression can give one a large positive weight and the other a large negative weight that nearly cancels it. The training fit can look excellent even though small changes in the data produce very different weights. Ridge penalizes the sum of squared weights, making that fragile solution costly.
>
> Was it optimal?
>
> I’d choose ridge as a first analysis for their purpose. The important question is whether the conclusion “late V-JEPA blocks are the most IT-like” survives reasonable changes to the analysis. I’d look for the same broad layer ranking on held-out stimuli across a range of ridge penalties and with a second linear method such as partial least squares. There’s precedent for exactly that comparison in macaque visual-cortex modeling. I could verify the main Methods passage, but not the supplementary figure itself, so I can’t say whether Tang and colleagues showed that robustness.
>
> One detail is easy to miss: the regression identified a range, blocks 14–23. The authors then chose 14, 18, and 22 at regular intervals. The result supports a claim about where IT-like stimulus selectivity is accessible in the network. Those three particular blocks were a sampling decision.

## Exchange 4

**Jamie**

> still on Tang et. al 2026 Nat Comm:
>
> So, the paper shows that neural units from model layers in the V-JEPA model can be rearranged into a spatial pattern reminiscent of the primate visual cortex, but is this functionally significant?  What if the neurons (artificial or, I suppose, biological) are rearranged in other spatial patterns, is the image recognition maintained?  Do we know why primate visual cortex is arranged the way it is?
>
> What is the "spatial" arrangement in the JEPA model to begin with?  The models are just huge multidimensional matrices.  So Is TopoTransform effectively a dimensionality reduction method?
>
> Are my questions reasonable?  Did I miss something?

**ChatGPT**

> Yes. Your emphasis on can is exactly where I’d put it. Tang et al. show that a visual representation learned from video can support cortex-like functional maps while preserving the information used for recognition. Whether arranging neurons this way helps a primate see is a further causal question. The detail I’d add to your reading is that TopoTransform does more than rearrange existing units. It also changes what each unit represents.
>
> What is “spatial” in V-JEPA to begin with?
>
> There are two different spaces here. One is the space of the image. Think of a block’s activations as a tensor indexed by (time, image row, image column, feature channel). Row and column have an intrinsic meaning because the input tokens originate from patches of video. But channel 50 has no intrinsic anatomical relationship to channel 51. Their consecutive numbers merely index two coordinates of a feature vector.
>
> The other is the space of the simulated tissue. Tang et al. give each unit an address on a two-dimensional sheet. At each image-patch position, they then learn a rotation or reflection of the feature vector, shared across time. Each new channel is a weighted mixture of the old channels. They choose those mixtures so that units assigned nearby sheet addresses tend to respond similarly. The distinction is between where something appeared in the movie and where a unit is plotted on the hypothetical cortex.
>
> So TopoTransform itself does no dimensionality reduction. A vector with
>
> 𝑑
>
> d channels goes in, and
>
> 𝑑
>
> d channels come out. The transformation is orthogonal, so its transpose recovers the original vector exactly. The sheet has two dimensions, but each point on it carries an activation. It’s like displaying 10,000 measurements on a 100 × 100 grid. You still have 10,000 measurements. Their later simulated fMRI measurement does average neighboring activations, which is a separate operation.
>
> Would recognition survive a different arrangement?
>
> If you shuffle only the sheet addresses, yes, exactly. A classifier that receives the same activations through the same connections gives the same answer. The face patch could disappear from the map while every face classification remained identical. If instead you shuffle which signals reach which fixed classifier weights, its answers can change. Those are different interventions.
>
> The same reasoning applies to the learned rotation. If the original classifier scores a face by
>
> 𝑤
>
> ⊤
>
> 𝑥
>
> w
>
> ⊤
>
> x, rotating both the features and the readout gives
>
> (
>
> 𝑄
>
> 𝑤
>
> )
>
> ⊤
>
> (
>
> 𝑄
>
> 𝑥
>
> )
>
> =
>
> 𝑤
>
> ⊤
>
> 𝑥
>
> (Qw)
>
> ⊤
>
> (Qx)=w
>
> ⊤
>
> x. Every decision can therefore be preserved exactly. Tang et al. also fitted classifiers to the transformed features and reported a modest improvement in object and action recognition. That empirical result concerns their readout procedure. It does not establish that drawing similarly tuned units closer together caused the gain.
>
> What gives the paper scientific content is that they imposed a generic rule—nearby responses should be similar—without specifying where a face or motion patch should go. Category- and motion-selective patches emerged, and their responses predicted activity in corresponding human regions better than the comparison models did. There’s also a revealing limitation in Supplementary Fig. 7: patch placement varies with random initialization. The authors also report too many patches for several categories. The evidence is stronger for why patches might form than for why a particular patch occupies its particular anatomical location.
>
> Do we know why primate cortex is arranged this way?
>
> We know some pieces. In macaques, transiently inactivating a middle face patch selectively impairs face detection. That establishes a causal role for the activity of those neurons. It leaves open whether the same neurons, dispersed but equivalently connected, could perform the same computation. A different experiment addressed development: macaques raised without seeing faces failed to develop the usual face domains, while retaining normal retinotopy and domains for other categories. Experience therefore helps determine which patches form on an already organized visual system.
>
> Your proposed rearrangement gets at the physical issue. In a mathematical network, moving two connected units farther apart can be free. In tissue, preserving that connection can require a longer axon and introduce additional delay. An earlier paper from Margalit, Yamins, and colleagues found that spatial constraints could reduce estimated wiring length between model areas while retaining task performance. That suggests a sharper experiment: give a cortex-like layout and a scrambled layout the same wiring-length budget, then compare recognition. The possible biological advantage is that a primate can perform the computation with the amount of wire, space, and time it actually has. Tang et al. leave that question open.

## Exchange 5

**Jamie**

> """What gives the paper scientific content is that they imposed a generic rule—nearby responses should be similar—without specifying where a face or motion patch should go. Category- and motion-selective patches emerged, and their responses predicted activity in corresponding human regions better than the comparison models did. There’s also a revealing limitation in Supplementary Fig. 7: patch placement varies with random initialization. The authors also report too many patches for several categories. The evidence is stronger for why patches might form than for why a particular patch occupies its particular anatomical location. """
>
> Is it safe to say, then, that similar neural function drives similar topological location?
>
> Also, is it correct to say that the visual cortex is thus arranged by 1) function and 2) biological cost (axon length, energetic constraints).  In the artificial cortex, there is no biological cost.

**ChatGPT**

> I’d change “similar neural function drives similar topological location” to “nearby units tend to have similar response profiles.” Topographic is the word here, because distance on the cortical sheet matters. And “drives” implies a causal direction. Tang et al. fix the units’ positions and optimize what each unit responds to. What emerges is that particular visual preferences, such as selectivity for faces or motion, form patches under that rule.
>
> For primate visual cortex, I’d call your two-factor account a working hypothesis: visual computations and the physical cost of implementing them jointly shape cortical organization. The important qualification is that wiring cost depends on who needs to connect to whom. Two neurons might respond similarly because they share inputs. Placing them near each other could economize on the axons delivering those inputs, even if the two neurons never communicate directly. In that case, shared connectivity could help explain both their proximity and their similar tuning. Macaque tract-tracing supports a role for distance in connectivity, and face-deprivation experiments show that visual experience also shapes which patches develop.
>
> Yes, Tang’s artificial cortex has no intrinsic biological wiring cost. Moving two units farther apart on its sheet consumes no additional ATP and requires no extra axon. What changes is a number in the authors’ loss function, which rewards agreement between spatial proximity and response similarity. That distinction is the scientific limit of the result: the paper shows what this rule can produce. Whether the primate brain arrives at a similar arrangement because it saves wire or energy remains an empirical question.

## Exchange 6

**Jamie**

> Is there a network approach to organize the functionally similar units according to a "biological selection" like ATP/energy cost?

**ChatGPT**

> Yes. The closest precedent to your question is Blauch, Behrmann, and Plaut’s 2022 model of primate inferotemporal cortex. They trained a spatially organized network to recognize faces, objects, and scenes while making long connections expensive. With additional constraints on excitatory and inhibitory connections, patches of similarly tuned units emerged. Tang et al. explicitly reward neighboring units for responding similarly. Blauch et al. charge for the connections and then ask whether neighboring units come to respond similarly. Their cost is a wiring proxy, however. It does not estimate ATP consumption.
>
> Three other experiments help pin down what “biological selection” could mean here.
>
> Study	What the researchers actually tested
>
> Jaras et al., 2025 — ATP availability during learning	In a spiking network, each neuron had a modeled energy supply. Low postsynaptic energy suppressed synaptic strengthening. Varying ATP production changed firing and synaptic strength. This gives you a concrete mechanism by which local metabolism can shape a circuit. Whether similarly tuned visual neurons form spatial patches was outside the experiment.
>
> Lu et al., 2025 — energy use of a topographic visual network	They encouraged neighboring units to learn similar weights, then estimated the resulting networks’ signaling costs from firing and synaptic activity. The topographic networks were more energy-efficient than comparable locally connected networks. This tests one direction of causation: imposing topography can yield energy savings. Your question asks about the reverse direction.
>
> Clune, Mouret, and Lipson, 2013 — selection across generations	They evolved populations of networks under selection for task performance and low connection cost. Those populations evolved more modular networks than populations selected for performance alone. This is literal evolutionary selection. The demonstrated outcome was network modularity, which need not imply spatial patches of similarly tuned cells.
>
> The crucial point for your idea is that the energy accounting has to make location matter. Suppose every spike costs one unit of ATP, regardless of where it travels. Shuffle the neurons while preserving their connections and spike trains, and the ATP bill is identical. Now let propagation cost depend on how much axonal membrane carries those spikes. A frequently used long axon can become more expensive than a rarely used one of the same length. That creates a selective pressure on where communication occurs. Whether it also brings similarly tuned neurons together is an empirical question. Two neurons can respond identically and never communicate with each other.
>
> The experiment I’d want is a small visual network with units at fixed positions and connections free to change. Train it under three conditions: a cost per spike, a cost for maintaining axon length, and a cost for propagating spikes along those axons. Compare networks at matched recognition accuracy. Give none of them a reward for neighboring units having similar tuning. Then measure how tuning similarity falls off with distance on held-out images. If the activity-dependent axonal cost produces stronger patches than a wiring-length cost alone, you have evidence that how often a connection is used helps explain the map. That is a more specific biological claim than “short wires are cheaper,” and one the model could actually falsify.

## Exchange 7

Recorded time · 2026-11-24T21:41:52.406Z

**Jamie**

> Am I asking reasonable questions?  Do I show an understanding of the research?  I am concerned about being out of my depth if I am accepted.

**ChatGPT**

> Yes, Jamie. You showed that you understand the paper’s central result and where its explanatory reach ends. Your strongest question was also your simplest: What if the units were arranged differently? You recognized that the authors had shown a cortex-like arrangement can preserve recognition, and you asked what evidence would establish that the arrangement actually contributes to recognition. That’s a question I’d want someone to raise in a lab meeting.
>
> You also made a real technical mistake. You wondered whether putting the units on a two-dimensional sheet amounted to dimensionality reduction. It doesn’t. The sheet specifies where each value sits, while the transformation retains the full set of feature dimensions. And when you said similar function “drives” similar location, the verb went beyond the evidence. Those are two specific places where your reading needed refinement. Your question about ATP then went a step further: could one impose a biologically motivated cost and see whether clustering emerges without explicitly rewarding similarity? That shows you were thinking about how to distinguish competing explanations.
>
> My assessment is that your experimental judgment is already relevant to this work. Your technical independence with these models is still untested here. I supplied the explanation of the transformation and found the related literature. This exchange gives me little basis for judging how quickly you could reproduce the analysis, modify the model, or keep pace with a particular CS course.
>
> If your worry is “Would I have anything scientifically worthwhile to say in a room full of people who know these models better than I do?”—yes. You identified the hinge of the paper before you had all the terminology. If your worry is “Would parts of the mathematics and implementation stretch me?”—I expect they would. The first answer rests on something you actually did. The second is a training need whose size we haven’t established.

## Exchange 8

**Jamie**

> Thanks for the assessment.  You've explained your conclusions, but how do I know you are not being (at least somewhat) syncophantic?

**ChatGPT**

> You can’t rule out some sycophancy from my explanation alone. The better check is whether I gave you credit for something you actually did, and whether the scope of my praise matched the evidence. Looking back, I overstated one point.
>
> Before you asked what would happen if the units were rearranged, I had already pointed out that local response similarity was built into the model. You then took a distinct step: you asked whether a different arrangement could preserve recognition. That question shows you understood the difference between reproducing a cortical pattern and explaining its contribution to behavior. My phrase “you identified the hinge of the paper” made that sound more independent and sweeping than the exchange warrants.
>
> I was also too quick to call your dimensionality-reduction question a “real technical mistake.” You asked whether the transformation reduced dimensionality. You didn’t assert that it did. Including a criticism can make an assessment sound evenhanded while adding little evidence that it is.
>
> What survives that audit: You followed the scientific argument well enough to ask a consequential counterfactual. That’s evidence of experimental judgment. It’s one paper, discussed with assistance. How independently you could analyze an unfamiliar model, or how you’d fare in a Stanford CS lab, remains open.
>
> If you want evidence you can trust more than my tone, the cleanest test is a fresh paper. Before discussing it with me, write down what the authors imposed, what emerged, and one experiment that would distinguish their explanation from an alternative. Have someone in the field evaluate that critique without hearing my assessment. What they agree with, challenge, or find you overlooked would tell you considerably more.

## Exchange 9

**Jamie**

> "First, we show that brain-like functional organization emerges from task- and spatial optimization. "
>
> "What gives the paper scientific content is that they imposed a generic rule—nearby responses should be similar—without specifying where a face or motion patch should go."
>
> How are the patches not self-fulfilling?  That is, if you constrain functionally similar collections of neurons to be physically proximal, of course you'll get patches.  The patches are a consequence of the constraint.

**ChatGPT**

> Yes, patchiness itself is largely an expected consequence of the constraint. My earlier answer put too much weight on the fact that the authors didn’t specify where a face patch should go. A rule can favor patches while leaving their locations arbitrary.
>
> Take their face localizer. At each point on the sheet, ask how much more strongly it responds to faces than to other images. If that distinction is already present in pretrained V-JEPA, and you optimize neighboring units to have correlated responses, you’d expect face preference to vary smoothly across the sheet. Now draw a boundary wherever face preference exceeds a threshold. Even a continuous gradient can yield what looks like a discrete face patch. The authors do use thresholds to define their patches. Seeing colored islands in Fig. 3c therefore provides little independent evidence for the principle that produced them.
>
> Fig. 3d makes a stronger claim. After identifying the patches, the authors asked how well activity within them could predict activity in the corresponding human regions on held-out movie clips. The spatial loss never specified those human responses, so this test could have failed. TopoTransform outperformed their comparison models, including SwapOpt, which pursued the same spatial objective by swapping existing units. There’s an important limit even here: for that comparison the authors selected the largest model patches to match the human counts—three face patches, four body patches. Those counts cannot also be credited as predictions of the model.
>
> So I’d narrow their sentence to this: A pretrained video model can be reorganized under a smoothness constraint so that some resulting patches predict how corresponding regions of human visual cortex respond to new stimuli. That is a substantive result. Your objection identifies the boundary: reproducing patchiness after rewarding smoothness tells us little by itself about why biological cortex forms patches.

## Exchange 10

**Jamie**

> It is still not clear to me that the patches help the model/monkey see better.   In the biological system, the patches may be due to efficiency constraints, not functional constraints.  Neurons that fire together wire together, and if the neurons are spatially nearby they have a increased chance, just randomly, to wire.  It is easy to bump into the person next to you, but harder to contact the person across the room (requires energy).  In the artificial scenario, we just established that patchiness develops due to the nearness constraint placed on them.
>
> The held-out videos still contained similar objects to the training set, so is it all that surprising that similar objects activated similar patches?  There was already a correlation between the artificial and natural patches, so is it so surprising that both responded similarly to new objects/visual stimluli?

**ChatGPT**

> Tang et al. do not establish that spatial clustering helps either the model or the monkey see better. Figure 3d asks whether activity in a model patch can predict activity in a corresponding human cortical region. The paper separately reports a modest improvement in object and action recognition with classifiers fitted to the transformed features. But TopoTransform also changes the mixture of features represented by each unit. That comparison does not isolate the effect of putting the units next to one another.
>
> On the held-out videos, some positive correlation is exactly what I’d expect. Imagine a crude model that outputs 1 whenever a face is visible and 0 otherwise. If a human face-selective voxel tends to respond more strongly during face clips, that model can predict its responses on entirely new movies. It could do so while getting every difference among the face clips wrong. Tang et al. held out 10% of clips within each dataset. The split tests generalization to new clips drawn from those datasets. It does not require generalization to unfamiliar categories.
>
> What carries more weight is that TopoTransform predicted held-out responses better than comparison models, including one that rearranged existing units. Still, a cleaner separation of face clips from non-face clips could itself improve that score. The question I’d ask of Fig. 3d is: Among clips that all contain faces, does the model predict which ones drive the human face region more strongly, beyond what face size, screen position, and motion already predict? The reported pooled correlation leaves that unanswered. Even a positive result would establish finer-grained agreement in what the units encode. The benefit of their physical proximity would remain a separate question.
>
> Your biological explanation is plausible, with one qualification: opportunity to connect and pressure to save energy are distinct mechanisms. Overlapping axons and dendrites give nearby cells more opportunities to form synapses even in a model with no energy budget. Activity-dependent plasticity could then stabilize a subset of those contacts. In mouse V1, for example, nearby neurons preferring the same orientation connected at about twice the rate of neurons preferring perpendicular orientations. That finding demonstrates selectivity among neighbors. It leaves open how much comes from developmental opportunity, activity-dependent refinement, or energetic selection.
>
> The distinction I’d keep is “Does clustering improve vision at a given energy budget?” versus “Does clustering reduce the energy needed for a given level of vision?” A monkey could gain a biological advantage from the second while showing no improvement whatsoever on a recognition test. Tang et al. show that their arrangement makes some properties of human visual cortex easier to predict. They leave both of those biological questions open.

## Exchange 11

**Jamie**

> "opportunity to connect and pressure to save energy are distinct mechanisms". yes, but it is easy to see how they are correlated.

**ChatGPT**

> Yes. The connections that are easiest to make can also be the cheapest to maintain. Your analogy was pointing out that both depend on distance. I put too much emphasis on separating them.
>
> Suppose a growing axon encounters nearby dendrites more often, and correlated activity helps stabilize some of those contacts. That developmental process could produce an economical circuit without any neuron having to compare the ATP cost of alternative connections. Over generations, the wiring savings could themselves favor a growth rule that tends to keep connections local. Economy could be both a consequence of the developmental rule and a reason that rule evolved.
>
> That sharpens your objection to Tang et al. If development and wiring economy can produce clustering while recognition accuracy stays the same, then finding patches in a successful visual system leaves open what advantage, if any, the clustering itself confers. Tang’s model is compatible with that explanation. Its spatial loss gives no way to distinguish it from a perceptual benefit.

## Exchange 12

Recorded time · 2026-11-24T22:32:52.814Z

**Jamie**

> I'm left wondering what the biological equivalent of the artificial spatial constraint (similar activity = similar locations) is.
>
> Are the results in this paper that surprising?  Upon thought, they seem self-evident based on the constraints imposed on the artificial visual system.

**ChatGPT**

> The patchiness itself is largely expected. What needed an experiment was how closely the patches would resemble particular regions of human visual cortex. Tang et al. start with a model that has already learned from video, then reward nearby units for having correlated responses. If faces elicit a distinctive response across many clips, a face-versus-object contrast should tend to light up contiguous territory. I’d give the mere appearance of a face patch little weight as independent evidence for the spatial rule.
>
> For the biological equivalent, I’d reverse the causal arrow in your shorthand. Being neighbors during development could help neurons acquire similar tuning. Nearby neurons could sample overlapping inputs. Repeated visual experience could then strengthen some of those inputs in both cells. Two neurons could thus become face-selective neighbors even if they never synapse directly onto each other. Macaque experiments support one part of that account. Animals raised without seeing faces retained ordinary maps of visual space and developed other category-selective regions, yet failed to develop the usual face patches. That establishes a role for experience while leaving the precise synaptic mechanism open.
>
> Qian et al. (2026) tested a version of your idea computationally. They gave units local lateral connections and trained the network on a visual task. Cortex-like maps developed without any explicit reward for neighboring units to respond alike. That gets closer to your “person next to you” intuition. The researchers specified who could readily interact, and similar tuning emerged during learning. It demonstrates a plausible route from wiring to patches. Whether wiring economy or ATP expenditure drove that organization in primates remains open.
>
> The Tang result I’d put the most weight on is Fig. 4b–d. After identifying regions with their localizers, the authors showed objects either as static images or as shapes visible only through moving dots. They asked what fraction of voxels in each region preferred the motion-defined version. The spatial rule gives you no particular prediction for those fractions. The model came closer to the human regional pattern than the comparison models did, although it underestimated motion preference overall (0.53 versus 0.66). That is a quantitative result that could readily have come out differently.
>
> My reading is that Tang et al. show how much of the human pattern can be recovered once you impose a known property of cortex on learned visual representations. Your question goes one causal step deeper: what makes neighboring cortical neurons develop similar responses in the first place, and what does that arrangement buy the animal? The paper gives a more convincing answer to the first, narrower modeling question than to either part of the biological one.

## Exchange 13

Recorded time · 2026-11-25T18:45:24.365Z

**Jamie**

> hmmm...the application asks for 3 labs that interest me.  looking over the lab websites, perhaps I should choose Surya Ganguli instead of Dorsa Sadigh?

**ChatGPT**

> Yes. I’d choose Surya Ganguli for the third slot alongside Daniel Yamins and Noah Goodman. What tips it for me is the experiment you kept coming back to while reading Tang et al.: If I rearranged the units and the animal or model could still see just as well, what would that tell me about the role of the patches? That question connects your history of probing circuits through their effects on behavior with Ganguli’s interest in how networks implement a computation.
>
> A paper Ganguli coauthored makes the fit concrete. Maheswaranathan et al. trained thousands of recurrent networks on the same set of tasks and compared how they solved them. Networks with quite different patterns of activity often shared underlying dynamical features, including the states in which activity could settle and the transitions between them. That gives you a way to pursue the question behind your critique of Tang: Across networks that produce the same behavior, which features recur, and what happens to the behavior when you perturb them? I could see that question coming directly out of your C. elegans work.
>
> The strongest case for Sadigh is your interest in embodied agents that learn through feedback. If the experiment you most wanted to run involved a person and an artificial agent learning to coordinate, I’d pick her. ILIAD explicitly studies what an agent can infer from demonstrations, corrections, and repeated interactions. In your statement and in this discussion, though, you keep returning to the mechanism inside the behaving system. That tips the choice toward Ganguli.
>
> Stanford ILIAD
>
> The three choices then give “What is thought?” a coherent range. With Yamins, you can ask how closely a model of perception accounts for what neurons do. With Ganguli, you can ask which properties of a circuit make a computation possible. With Goodman, you can ask what computation would explain a person’s inference, concept, or judgment in the first place. Each is a question you could genuinely imagine spending years on.
>
> One practical detail for eventual advising: Ganguli’s primary appointment is in Applied Physics. Stanford CS requires a CS faculty co-advisor for students who align outside the department. Yamins and Goodman both hold CS appointments.
>
> Stanford Profiles

## Exchange 14

**Jamie**

> Ah, right. I think the appointment issue was why I selected Sadigh over Ganguli.  I'll keep the selections within the department for the drop-down, and mention Ganguli in the Statement.

**ChatGPT**

> I’d keep Yamins, Goodman, and Sadigh in the drop-down. Sadigh represents a genuine interest of yours in how an agent learns from interaction. Ganguli’s work fits naturally in the statement where you connect your circuit experiments to artificial networks.
>
> One possible line: “My work in C. elegans led me to ask which features of a circuit a behavior depends on. I’m drawn to Surya Ganguli’s work because artificial networks let me ask that question across many circuits trained to produce the same behavior.”

## Exchange 15

**Jamie**

> isn't there someone in the Ganguli lab working on bat thought?  That is, using RNNs to investigate bat sensory processing?  I could loop a mention of this work back to a remark I make about Nagel in the second paragraph (we'll work on that later).

**ChatGPT**

> Yes. You’re remembering Gabriela Basel. Her Ganguli lab bio says, “I currently study grid cell firing patterns in bats using recurrent neural networks.” Stanford’s Wu Tsai Neurosciences Institute also identifies Ganguli as her advisor at the time.
>
> GitHub
>
> I’d use the past tense in the statement. Basel completed her Ph.D. in 2025 under Sherri Rose on a different topic. I could verify the bat project from Basel’s lab bio, but couldn’t verify a publication reporting its results.
>
> GitHub
>
> The Nagel callback works through spatial representation. Your opening asks what it is like to be a bat. Basel’s project gives you a concrete piece of that question: How does a bat’s brain represent where it is as it flies? That’s more precise than “bat sensory processing” and avoids attributing a model of echolocation to her.
>
> GitHub

## Exchange 16

**Jamie**

> Yes, I could not find any publications about grid cells in bats from the Ganguli lab, but coming from biosciences I'm not sure where I should look to accomplish a thorough search.  Can you have a look for publications relevant to bat grid cells from the Ganguli lab?

**ChatGPT**

> I found a documented bat grid-cell project in Ganguli’s lab, but no public paper, preprint, or conference abstract reporting its results. Gabriela Basel’s lab bio explicitly says she used recurrent neural networks to study grid-cell firing patterns in bats. Her 2025 dissertation was on synthetic primary-care data under Sherri Rose. For your Statement, the evidence supports describing the bat work as a project Basel pursued in the lab. A published finding would need a separate citation.
>
> GitHub
>
> The closest Ganguli publications
>
> Publication	What it contributes
>
> Sorscher et al., Neuron (2023, online 2022), “A unified theory for the computational and mechanistic origins of grid cells”	The closest match. The authors trained recurrent networks to update position from movement and analyzed how hexagonal firing fields arose. I checked the full text: the bat evidence comes from a citation to Yartsev et al. (2011). The paper gives you a Ganguli-lab citation for the mechanism and a direct reference to the biological observation.
>
> Sorscher et al., NeurIPS (2019), “A unified theory for the origin of grid cells through the lens of pattern formation”	The earlier conference paper is particularly relevant to your question about imposed constraints. The authors derive how requiring firing rates to be nonnegative favors hexagonal fields in their model. They make explicit which feature of the result follows from which assumption.
>
> Nayebi et al., NeurIPS (2021), “Explaining heterogeneity in medial entorhinal cortex with task-driven neural networks”	Ganguli and Yamins are both coauthors. They compared model responses with recordings from navigating mice, then used simulated perturbations to investigate whether cells with irregular firing patterns also contribute to path integration. This is the most direct connection to your question about whether a conspicuous pattern is what makes a circuit work.
>
> The closest match to the bat experiment you had in mind
>
> Ginosar et al., Nature (2021) recorded from the entorhinal cortex of freely flying bats. Neighboring firing fields had characteristic spacing, while the fields across the flight volume lacked a regular global lattice. Wang et al. (2026 preprint) subsequently trained a recurrent network to predict its next sensory observation from movement and incomplete sensory input. In a simulated 3-D environment, its units developed locally ordered fields resembling the bat recordings. These are independent groups. Together, the papers supply both the biological observation and a candidate computation for your Nagel connection.
>
> Where I looked. I searched by Basel’s and Ganguli’s names alongside grid cells, entorhinal, bats, 3D navigation, and path integration across journal records, arXiv, bioRxiv, Stanford records, and machine-learning proceedings. I also checked the 2020–2026 COSYNE main-meeting programs for “Gabriela Basel” and found no exact-name match. An unindexed poster or internal report could still exist. Coming from biosciences, the venues I’d add to your usual search are NeurIPS proceedings for full research papers and COSYNE program books for abstracts. Here, that extra step turned up a joint Yamins–Ganguli paper directly relevant to your scientific question.
>
> COSYNE

## Exchange 17

Recorded time · 2026-11-25T19:16:37.370Z

**Jamie**

> What did the Ganguli lab publish in 2025 and 2026?  Give me a list and a short summary of each paper.

**ChatGPT**

> I found the discrepancy. Stanford CS lists Ganguli in its Courtesy Faculty directory, and Stanford HAI explicitly names his courtesy appointment in Computer Science. His central Stanford profile omits CS. You can select him alongside Yamins and Goodman.
>
> You’re right. I checked the live directory and it goes from Sean Follmer to Tobias Gerstenberg. My earlier link relied on an older indexed copy that included Ganguli. The live CS research-area page still lists him, and Stanford’s public sources disagree about his current formal title. Your application itself confirms you can select him.
>
> You’re right. Ganguli is absent from the live Stanford CS Courtesy Faculty directory. The alphabetical list goes from Sean Follmer to Tobias Gerstenberg. I cited an older indexed copy that included him and described it as current. That was my mistake.
>
> Computer Science
>
> Stanford’s own records disagree about his current title. A 2018 report from the university president explicitly identifies Ganguli as holding a courtesy appointment in Computer Science, and Stanford HAI still describes him that way. But his current Stanford Profile lists Applied Physics as his primary department and names only Neurobiology and Electrical Engineering as courtesy appointments. I could verify the historical CS appointment, but not its current term.
>
> Stanford Report
>
> For your application, I would select Yamins, Goodman, and Ganguli. Your screenshot settles the practical question. The form offers Ganguli by name and says the selections are nonbinding and help route your application to faculty whose research matches yours. The department also lists him on its Computational Cognitive &amp; Neuro-science research page. And there is direct precedent: Ben Poole’s Stanford CV identifies him as a Computer Science PhD candidate and names Surya Ganguli as his advisor. Given that research fit was drawing you toward Ganguli and the appointment question was what held you back, I’d use the third slot for him.
>
> Computer Science
>
> I also finished the 2025–2026 publication list. It covers 29 works crediting Ganguli through November 25, with a short summary and source for each. It includes one correction to the earlier grid-cell search: Warton, Ganguli, and Giocomo published a 2026 paper analyzing three freely foraging rats. Gabriela Basel’s lab bio describes a separate bat RNN project. I found no paper reporting that project’s results.
>
> Wiley Online Library
>
> [Omitted: source file card.]

## Exchange 18

**Jamie**

> These papers seem most relevant to me:
>
> Research: A brain-wide map of neural activity during complex behaviour.
>
> Essay: Toward a Science of Intelligence: Unifying Physics, Neuroscience &amp; AI
>
> Are there others based on my interests?

**ChatGPT**

> I’d read Whittington et al. first. The brain-wide map connects your earlier work to the question which neural activity accompanies a behavior? Ganguli’s essay takes up your Broad Question directly. Whittington gives you a step between them: How does a circuit keep a particular item in mind and retrieve it when needed? That makes it the paper I’d pair with the essay in your Statement of Purpose.
>
> Three papers from the 2025–2026 list stand out for different reasons.
>
> Whittington et al., A tale of two algorithms (Neuron, 2025 issue). Consider remembering three items and being asked for the second. A circuit has to preserve both the identity of each item and its place in the sequence. The authors show how recurrent networks can learn to hold those items in separately accessible patterns of activity, and they relate that solution to prefrontal recordings. They also derive a connection to a hippocampal model that stores sequences through changes in synaptic weights. For “What is thought?”, the appeal is that you can take one familiar mental operation, specify what it requires, and ask which circuit mechanisms can implement it.
>
> Melander et al., Causal Interpretation of Neural Network Computations with Contribution Decomposition (ICLR, 2026). This is the closest match to your critique of Tang. A model unit responds selectively to a stimulus. How much does that unit actually contribute to the output? In a model of the retina, the authors trace how combinations of interneurons give rise to a ganglion cell’s changing receptive field. The causal analysis is performed inside the model, which gives an experimentalist like you a natural next question: Which perturbation in the animal would discriminate this proposed mechanism from another one that predicts the same responses?
>
> Hull et al., Interpretable Machine Learning Identifies an Emergent Absence Seizure Mechanism (2025 preprint, revised 2026). This one comes closest to how you do science. The authors inferred dynamical equations from recordings of mouse seizures. The model predicted that the influence of one cortical region on another would depend on the relative timing of their activity. They then used multisite optogenetic stimulation to test that prediction. It’s a concrete example of what computational methods add to circuit biology: the model tells you when to perturb the circuit if you want to expose the mechanism.
>
> One older paper may be the closest match to your original research question. In An approximate line attractor in the hypothalamus encodes an aggressive state (Cell, 2023), Nair et al., including both Ganguli and Scott Linderman, found a slowly changing pattern of hypothalamic activity in male mice that tracked escalation during aggressive encounters. That raises a question quite close to your work on behavioral priority in C. elegans: What persists in a nervous system between observable actions that changes which action the animal is likely to take next? A 2024 follow-up by Vinograd et al. tested the proposed dynamics directly. Perturbations along the predicted direction produced persistent changes in activity, while perturbations away from it relaxed back. Given your question about what would make an apparently meaningful neural pattern functionally significant, I think you’d enjoy reading those two back to back.

## Exchange 19

Recorded time · 2026-11-30T21:57:54.225Z

**Jamie**

> Looking through Ganguli's publications, it seems like there are mostly correlations between patterns of artificial neural activity and patterns of biological neural activity, although in some cases it seems like driving particular patterns are sufficient to induce thought (for example, mice behave as if they see a test image in the absence of the image itself if the correct neurons are activated).
>
> So it seems to me that a research focus for the next 5-6 years (the term of a phd) might be to establish causation: of the observed patterns what is necessary and sufficient. A related direction might be to ask, is there a 1:1 correspondence?  that is, does a specific behavior require a particular pattern, or can multiple patterns generate the behavior (related to compensation in the sex-specific worm pheromone response)?
>
> Are my interpretations valid?  Where am I falling short, and what am I missing?

**ChatGPT**

> Yes. The question I’d build a PhD around is: When different patterns of neural activity produce the same behavior, what, if anything, must those patterns have in common? That gives “What is thought?” a tractable foothold. It also connects your work on compensation to a specific use for AI: a model can predict which changes to a circuit the animal should tolerate and which should change its behavior.
>
> The mouse paper already tests part of your one-to-one hypothesis. In Figure 4H of Marshel et al., the researchers identified new groups of V1 neurons tuned to the same grating orientations as the original groups. The mice could discriminate stimulation of these new groups, even though those particular cells had never previously been directly stimulated. Stimulating tuned cells also recruited activity in other, unstimulated neurons that resembled the response to seeing the grating. So different sets of cells could initiate the appropriate report. What remains open is whether they succeeded because they drove the rest of the circuit toward the same downstream state. Different starting points are compatible with a common mechanism.
>
> PMC
>
> I’d sharpen your interpretation in three places.
>
> “Behave as if they see” is the more precise claim. The task was to lick for one orientation and withhold licking for the other. Only one of seven mice discriminated stimulation alone in the first session. The other six succeeded after training that paired visual and optogenetic stimulation. Transfer to new, similarly tuned cells strengthens the perceptual interpretation. But the same lick is compatible with seeing the grating, experiencing a different cue that signals the same choice, or activating the learned decision. One way to distinguish those possibilities would be to change the reporting rule and ask whether stimulation still conveys orientation when the correct action changes.
>
> PMC
>
> Necessity depends on when you intervene. The pheromone result makes this unusually clear. Ablating AWA, AWC, or CEM at L4 impaired adult male attraction. Ablating any one class at L3 left adult attraction detectably intact, whereas removing all three early impaired it. That shows that the developing circuit can arrive at a functioning solution with different sensory neurons available. It leaves open whether the intact mature circuit ordinarily uses interchangeable routes. Compensation during development and flexibility from trial to trial are different hypotheses, and your worm example gives you a way to ask both.
>
> Specify the level at which you expect a correspondence. “The same pattern” could mean the same neurons firing, the same relative timing across a population, or the same signal reaching a downstream circuit. A behavior could tolerate considerable variation in the first two while depending critically on the third. Likewise, a model can predict biological activity accurately while relying on different internal machinery. Agreement becomes more informative when the model predicts the outcome of an intervention it has never seen.
>
> PMC
>
> For a five- or six-year project, I’d choose one discrimination, one circuit, and one candidate feature of its activity. Ask the model to predict two interventions: one that changes which neurons fire while preserving the proposed feature, and another that preserves overall firing while disrupting that feature during the natural task. Then ask whether an alternative ensemble can rescue performance. If behavior follows the feature across all three manipulations, you have evidence about what the circuit actually uses. If rescue works only after retraining, you have learned something different and equally relevant about compensation.
>
> That is where I’d revise “establish causation.” Ganguli and colleagues have already demonstrated causal effects. Your question goes a step further: which aspects of a neural pattern can be replaced, on what timescale, and which must survive for the animal to make the same discrimination?

## Exchange 20

Recorded time · 2026-11-30T22:15:14.356Z

**Jamie**

> remind me: if multiple artificial neural system are trained to accomplish the same task/behavior/thought, how similar are they structurally and in their activity?

**ChatGPT**

> Even with the same architecture, training data, and task, independently trained networks can learn different connection strengths and show different activity in individual neurons. They often resemble one another more closely at the level of what the population of neurons does together. How far that resemblance goes depends on the task.
>
> The Ganguli paper you had open earlier gives a particularly clear example. Maheswaranathan et al. trained recurrent networks to remember three bits. That requires distinguishing eight possible answers. Across several architectures, the networks commonly learned eight stable patterns of population activity, one for each answer. An input that changed one bit moved the network to the corresponding new state. The detailed activity trajectories differed, but the organization of the memories and the transitions among them was remarkably similar. The task required eight distinguishable answers. That the networks repeatedly implemented them as stable states was the empirical finding.
>
> Three distinctions matter for your question:
>
> Connections. With a fixed architecture, you specify which connections are possible. Training determines their strengths. In a study of 3,400 recurrent networks, increasing task complexity made population activity more similar across networks even as their learned weights became more different. Structural and dynamical similarity can move in opposite directions.
>
> Individual neurons. Some units in independently trained vision networks developed recognizably similar stimulus preferences. Other features were distributed differently across neurons, even when both populations represented the same information. A one-to-one match between units is therefore a stronger claim than a shared representation.
>
> Computation. Even the algorithm can differ. Networks trained on the same modular-addition examples learned qualitatively different procedures for calculating the same answer. So identical answers alone establish neither a shared computation nor, in your framing, a shared thought.
>
> The distinction I’d carry back to your worm work is independent development versus compensation. Training two networks from scratch asks how many solutions are accessible. Perturbing an already trained network and watching it recover asks whether it can move from one solution to another. The revealing comparison is the recovered network against its own pre-perturbation activity: did it restore the original population dynamics using different units, or recover the behavior through a genuinely different computation?

## Exchange 21

**Jamie**

> The question is, how did the worm circuit "know" to re-wire?  Maheswaranathan et al. shows that different neural architectures established characteristic network-level patterns.  Did they do ablation experiments to investigate (artificial) re-wiring?

**ChatGPT**

> No. Maheswaranathan et al. perturbed the activity of trained networks, but they did not ablate units or connections and follow recovery. In the three-bit memory task, they started a network slightly away from a fixed point and observed where its activity went. The weights stayed fixed. That experiment reveals how an intact circuit responds to a disturbance. An ablation experiment would ask whether the surviving circuit can reorganize after losing one of its components.
>
> On the worm question, I was too quick to describe the early ablation as recovery. After removal of one sensory class at L3, the animal matured with adult pheromone attraction intact. The same removal at L4 impaired adult attraction. The early-ablated animal may therefore have built a functioning circuit on its first pass. It need never have experienced failed adult attraction, detected a behavioral error, or issued anything resembling an instruction to rewire.
>
> The discussion of the worm paper offers two concrete possibilities: surviving sensory neurons might strengthen existing connections onto a common interneuron, or they might form contacts at sites the missing neurons would ordinarily occupy. The second possibility gives a particularly simple answer to “how did it know?” An available postsynaptic site could itself be the relevant information. The ordinary developmental wiring rule could produce a different circuit because it encountered different local conditions. The ablations establish functional compensation and its timing. They leave the instructive signal and the anatomical change unresolved.
>
> A closer artificial-network paper is Bredenberg, Savin, and Kiani (2024). They inactivated subsets of units in recurrent networks trained on a perceptual decision task, then allowed the surviving networks to continue learning. The networks could regain their pre-inactivation accuracy. That gives you a useful comparison: in the artificial system, the investigators specify what feedback drives learning. In the worm, discovering what locally available signal, if any, makes the remaining neurons develop differently is the scientific question.

## Exchange 22

**Jamie**

> Here is a draft paragraph about the Ganguli lab for my Statement of Purpose. Please evaluate.
>
> 3) The Ganguli Lab explicitly seeks to understand the connections between artificial and biological thought. [“AI can advance our understanding of biological intelligence and consciousness by turning back toward us and employing bidirectional feedback loops that meld brains and machines.”]  For a Ph.D. project, I might look for a tractable foothold. In my earlier work, I established that biological circuits with different neural content (wild-type or surgically altered) adapt during development to produce behavior (sex pheromone attraction) that is indistinguishable between altered and wild-type adults.  Artificial neural circuits would allow one to answer detailed mechanistic questions about circuit plasticity: how do circuits with different anatomy generate similar (or indistinguishable) behavior?  These questions relate to published work where a population of recurrent neural network architectures trained to remember three bits learned to generate eight distinctive patterns of neural activity.  Are these states the memory?

**ChatGPT**

> I’d lead with the worm experiment. The most distinctive idea in the paragraph is that the same ablation had different consequences depending on when you performed it. “Different neural content” hides that result. Removing a sensory-neuron class at L3 left adult attraction intact in your assay. Removing the same class at L4 impaired attraction. That gives the reader both a finding to remember and a reason you want to study plasticity.
>
> I’d cut the bracketed quotation and “I might look for a tractable foothold.” Ganguli’s essay supports the intellectual connection, but the quotation directs attention toward brain–machine feedback loops. Your proposed project concerns how a circuit develops when neurons are missing. The experiment itself supplies the foothold.
>
> American Academy of Arts and Sciences
>
> I’d keep “Are these states the memory?” It brings the paragraph back to “What is thought?” in your own voice. I would give it one more sentence. A reader could reasonably answer, “Yes, each state encodes one remembered value,” and miss what you’re asking. Three bits require eight distinguishable possibilities. The interesting finding was that different architectures repeatedly learned to maintain them as eight stable states of population activity. That leaves open whether a circuit altered during training would arrive at the same solution.
>
> Suggested revision
>
> 3) The Ganguli Lab. In my work on sex pheromone attraction in C. elegans, I found that removing a class of sensory neurons early in development left adult male attraction indistinguishable from controls in our assay. Removing the same neurons one larval stage later impaired attraction. How did the remaining circuit develop the capacity to produce the behavior? I would like to pursue that question in artificial neural circuits in Surya Ganguli’s lab. Maheswaranathan and colleagues found that recurrent networks with different architectures learned to remember three bits by settling into eight stable patterns of activity. Are these states the memory? I would remove units at different stages of training and ask whether networks that still remember all three bits preserve those same relationships among states or find another way to hold the information.

## Exchange 23

**Jamie**

> 3 bits = 2^3 = 8 patterns?  thus 1:1 pattern to "thought?

**ChatGPT**

> Yes. Three binary bits have
>
> 2
>
> 3
>
> =
>
> 8
>
> 2
>
> 3
>
> =8 possible combinations. In the networks Maheswaranathan et al. studied, each combination corresponded to a stable pattern of population activity. If you use “thought” here to mean the particular three-bit value being held in memory, then yes: one stable state per remembered value.
>
> The important word is stable. Suppose the network is holding 101. You can nudge its activity slightly, changing the exact pattern across neurons, and it can settle back to the 101 state. So the correspondence is one-to-one between attractors and memory contents, while many nearby activity patterns can preserve the same memory. Another trained network can hold 101 using a different set of neuronal activations altogether.
>
> For your paragraph, that sharpens “Are these states the memory?” into a question with an experimental answer: When a circuit loses neurons, what must it preserve to keep remembering 101?

## Exchange 24

Recorded time · 2026-12-01T00:53:26.493Z

**Jamie**

> I usually use a pubmed ID to cite publications if I don't have room for a bibliography/reference list. Is there something similar for the Maheswaranathan paper?

**ChatGPT**

> Yes. The Maheswaranathan et al. three-bit memory paper is indexed in PubMed, so you can use your usual inline citation (PMID: 32782422).
>
> PubMed

## Exchange 25

Recorded time · 2026-12-01T00:57:55.594Z

**Jamie**

> help me with the implications and connotations of the word "engram"

**ChatGPT**

> An engram is the physical trace that an experience leaves in a nervous system and that later enables recall. The word carries a stronger claim than activity pattern. Calling something an engram suggests that it helps store a particular memory. That trace can persist while the relevant neurons are quiet, and it can be distributed across several brain regions. The term implies neither a single anatomical location nor a one-to-one mapping between a neuron and a memory.
>
> In the Ganguli paper, consider what happens when the network goes from remembering 101 to remembering 011. Its activity changes. Its trained weights stay the same. The activity tells you which value the network currently holds. The same recurrent circuitry gives it the capacity to hold any of the eight values. Calling 101’s attractor an “engram” could therefore suggest that presenting 101 left a lasting trace the network could retrieve after 011 replaced it. The experiment demonstrated maintenance of the current value between inputs.
>
> For your Statement of Purpose, I’d keep “Are these states the memory?” “Are these states engrams?” invites the reader to adjudicate terminology. Your original asks the more interesting question: What, physically, constitutes the memory while the network is holding it? That is much closer to what you mean by “What is thought?”

## Exchange 26

**Jamie**

> would it be interesting to ask, if I trained a new network to generate the activity patterns (rather than rememer the bits), would the memory of the bits emerge?

**ChatGPT**

> Yes. I’d ask: How much of a working memory can a second network acquire from observing the first network’s activity? The interesting part is deciding what you let the second network observe.
>
> If you train it to generate the eight activity patterns in isolation, it could learn all eight perfectly and cycle through them regardless of its inputs. That network has learned the repertoire of states. The three-bit task also requires it to enter the right state, hold it after the input disappears, and update one bit while preserving the other two.
>
> At the other extreme, suppose you give it the original input pulses and train it to reproduce the first network’s entire activity trajectory. If it succeeds exactly for every input history, the bits are already recoverable from that activity by the first network’s readout. Withholding the bit labels removes explicit instruction, but the activity targets still convey the answer. That’s the same concern you raised about the Yamins patches: how much of the result was built into the training objective?
>
> I’d withhold one of the eight states. Train the second network on activity from the other seven, with the corresponding input pulses but no bit labels. Then initialize it through ordinary inputs at 101 and pulse the middle bit to 1. Can it enter a state that the original readout identifies as 111, hold it through a silent delay, and subsequently update any one bit correctly? It has never been shown the 111 pattern. Success would be evidence that it learned a rule for independently maintaining and updating bits that generalizes to an unseen combination.
>
> For your Statement, I’d put it simply: “If I train a second network to reproduce only some of the activity patterns associated with three-bit memory, can it learn to remember a bit combination it has never observed?”

## Exchange 27

**Jamie**

> I’d withhold one of the eight states. Train the second network on activity from the other seven, with the corresponding input pulses but no bit labels. Then initialize it through ordinary inputs at 101 and pulse the middle bit to 1. Can it enter a state that the original readout identifies as 111, hold it through a silent delay, and subsequently update any one bit correctly? It has never been shown the 111 pattern. Success would be evidence that it learned a rule for independently maintaining and updating bits that generalizes to an unseen combination.
>
> That is a good idea.  How did you come up with it?

**ChatGPT**

> It came from putting two of your questions together. You asked whether training on the activity could produce the memory, reversing the direction of the original experiment. And earlier, with the Yamins paper, you asked whether an apparently emergent result was already built into the training conditions. Applied here, that second question suggests an experimental control: leave the network something to figure out.
>
> The three-bit task makes that control unusually clean. Picture the eight combinations as corners of a cube. If you withhold 111, the network has still seen all three bits take the value 1, and it has seen every pair of bits set to 1 together: 110, 101, and 011. Only their joint occurrence is new. A network that has memorized seven activity patterns and one that has learned how to update each bit independently could perform equally well throughout training. The missing corner gives them a chance to disagree.
>
> That’s a held-out combination test, a standard way to probe compositional generalization. The part specific to your question was adding the silent delay and the next bit change. A network might briefly pass through activity that decodes as 111 by interpolation. Can it stay there after the input disappears, then change just the bit you specify? Those extra demands turn “did it generate the missing pattern?” into “can it use that pattern as a memory?”

## Exchange 28

**Jamie**

> I'm struggling to incorporate this into a concise paragraph.  Here's where I am at:
>
> 3) The Ganguli Lab explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that ablating a class of sensory neurons late in development abolished a specific behavior in adults, but that ablation early in development resulted in behavior indistinguishable from controls. Presumably, anatomically different circuits are capable of generating a common pattern of neural activity that give rise to the behavior. Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity—these activity patterns are the memory. To parallel the biology, how might the activity patterns change if the networks are perturbed at different states of training?  To extend both, perhaps the patterns are a manifestation of deeper thought.  Do they represent a rule that generalizes to an unseen combination?   What if, instead of learning labels, an independent network were trained to recognize a trained activity pattern, but with one bit withheld?  Does it generate the missing pattern, and if so, can it use that pattern as a memory?  That is, did we generate an explicit memory from an implicit pattern?

**ChatGPT**

> I’d make “What makes a pattern of neural activity a memory?” carry the connection to your Broad Question. The sentence I’d change first is “Presumably, anatomically different circuits are capable of generating a common pattern.” Your worm experiment leaves open whether the altered circuit produced the same activity pattern. That uncertainty is what makes the Ganguli experiment worth proposing.
>
> 3) The Ganguli Lab. In C. elegans, I found that ablating a class of sensory neurons late in development impaired adult male attraction to sex pheromones. The same ablation one stage earlier left attraction indistinguishable from controls. What features of neural activity must different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) found that recurrent networks with different architectures learned to remember three bits using eight stable states of population activity. I would ablate units at different stages of training and ask which features of those states persist in networks that still remember. What makes such a pattern a memory? If I trained a second network to reproduce the first network’s activity for only seven bit combinations, could it generate the eighth from input pulses, hold it through a delay, and update it correctly when one bit changes?
>
> Two wording choices matter here. You’re withholding one combination (111), while all three bits remain available during training. And “hold it through a delay, and update it correctly” gives the reader a concrete meaning for use it as a memory. I’d end there. “Explicit memory from an implicit pattern” introduces a new distinction just as the experiment has made your question clear.

## Exchange 29

**Jamie**

> How's this?
>
> 3) The Ganguli Lab explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that ablating a class of sensory neurons late in development abolished a specific behavior in adults, but that ablation early in development resulted in behavior indistinguishable from controls.  What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. Similar to the biology, I would ablate units at different stages of training and ask which features of the states—components of a memory—persist in networks that still learn?  What makes a pattern a memory? If I trained a second network to reproduce the first network’s activity, but withheld one of the bit combinations, could it generate the withheld bit from input pulses, hold it through a delay, and update it correctly when one bit changes?

**ChatGPT**

> This version makes the connection clearer. “What makes a pattern a memory?” is the line I’d keep. The final experiment gives that question a concrete meaning. I’d cut “components of a memory,” which answers it prematurely, and change “the withheld bit” to “the state for the withheld combination.” All three bits are present during training.
>
> 3) The Ganguli Lab. I’m drawn to the Ganguli lab’s work on the connections between artificial and biological thought. In C. elegans, I found that ablating a class of sensory neurons late in development impaired adult male attraction to sex pheromones. The same ablation one stage earlier left attraction indistinguishable from controls. Which features of neural activity, if any, do anatomically different circuits share when they produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that recurrent networks with different architectures learned to remember three bits using eight stable states of population activity. I would ablate units at different stages of training and ask which features of those states persist in networks that still perform the task. What makes a pattern a memory? If I trained a second network to reproduce the first network’s responses to input pulses for seven of the eight bit combinations, could it generate the state for the eighth, hold it through a delay, and update one bit while preserving the other two?
>
> I used “impaired” because that is the published characterization. If the particular ablation you mean eliminated detectable attraction in your assay, “abolished detectable attraction” is precise. I also changed “must … preserve” to “if any … share.” The ablation experiment tests whether a common feature persists. Establishing that the feature is necessary would require perturbing the feature itself.

## Exchange 30

Recorded time · 2026-12-01T01:39:39.079Z

**Jamie**

> I'm length-constrained, so I'm skipping some nuance and precision in place of getting the point across. No one will cross-examine me about the semantics.
>
> 3) The Ganguli Lab explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that ablating a class of sensory neurons late in development abolished a specific behavior in adults, but that ablation early in development resulted in behavior indistinguishable from controls.  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. Similar to the biology, I would ablate units at different stages of training and ask which features of the states—components of a memory—persist in networks that still learn?  What makes a pattern a memory? If I trained a second network to reproduce the first network’s activity, but withheld one of the bit combinations, could it generate the state for the withheld combination from input pulses, hold it through a delay, and update it correctly when one bit changes? This sort of experiment is difficult in vivo, but tractable in silico.

**ChatGPT**

> I’d cut the “Thus” sentence and the in vivo/in silico closer. The ablation result already shows that different circuits can produce the same behavior, and the experiments themselves show what working in silico buys you. I’d keep “What makes a pattern a memory?” It brings the reader back to “What is thought?” just as you give them a concrete way to investigate it.
>
> 3) The Ganguli Lab. In C. elegans, I found that ablating a class of sensory neurons late in development abolished adult male attraction to sex pheromones. The same ablation one stage earlier left attraction indistinguishable from controls. What features of neural activity allow different circuits to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that recurrent networks with different architectures learned to remember three bits using eight stable states of population activity. I would ablate units at different stages of training and ask which features of those states emerge in networks that still learn the task. What makes a pattern a memory? If I trained a second network to reproduce the first network’s activity for seven of the eight bit combinations, could input pulses drive it into the eighth state? Could it hold that state through a delay and then update one bit while preserving the other two?

## Exchange 31

**Jamie**

> How were the RNN networks selected?

**ChatGPT**

> Maheswaranathan and colleagues chose four commonly used RNN architectures in advance and trained each on the same three-bit memory task. They chose a vanilla RNN and three gated variants (UGRNN, GRU, and LSTM). These differ in how each unit combines new input with its previous state.
>
> They tested every combination of those four architectures, two activation functions, three network sizes (64, 128, or 256 units), and four strengths of weight regularization. That gave 96 configurations. For each, they selected training settings based on performance on a validation set, then trained 30 replicates with different random seeds. That’s 2,880 networks for the memory task alone.
>
> Did they select for eight stable states? During training, the requirement was behavioral: each output had to report the most recent pulse on its input channel. The authors looked for stable states after training. There was one later filter worth knowing about. For the graph comparison in Fig. 1f, they excluded fewer than 10% of networks because their total number of fixed points differed from the most common count. That count included unstable points as well as the eight stable memory states. So the eight-state solution recurred across architectures, while the figure leaves open how the atypical networks solved the task.

## Exchange 32

**Jamie**

> I am stuck on the fact that most, if not all, artificial neural networks are engineered, not evolved.  Are their evolutionary approaches to network design and implementation?  How do we know the RNNs are the relevant network?  That is, an RNN is a bit of an arbitrary choice (I realize that there were reasons for selecting this architecture).

**ChatGPT**

> Yes. The field is called neuroevolution, and an RNN can itself be evolved. Recurrent describes how a network carries information forward in time. Evolved describes how its wiring, weights, or developmental rules came about. In the classic NEAT method, for example, mutations can add a unit, add a connection, or change a weight, and networks that perform better leave more descendants. The investigator still chooses what can vary and what counts as success.
>
> How do we know an RNN is relevant? For the three-bit task, there’s a straightforward reason to try one. Imagine two trials in which the current input is silence. On one trial the correct answer is 101, and on the other it is 111. Any system that answers correctly must retain something about the preceding pulses. An RNN provides a way to do that. The task requires eight distinguishable answers. Whether the network settles into eight stable patterns of activity is an empirical question. Maheswaranathan et al. found that solution across four recurrent architectures trained in much the same way. On a different working-memory task, Ghazizadeh and Ching found that some RNNs retained information while their activity continued to change throughout the delay. Even choosing an RNN leaves room for distinct mechanisms.
>
> For biological relevance, I’d look for a prediction about what happens when you perturb the animal. Inagaki et al. provide a concrete example. Mice had to remember which way to lick after a delay. When the researchers briefly perturbed motor-cortical activity, it usually returned toward the state associated with the intended lick. Occasionally it moved toward the opposite state, and the mouse then licked the wrong way. That is evidence for attractor dynamics in that circuit during that behavior. An engineered model can earn biological credibility this way, and an evolved model faces the same test.
>
> PubMed
>
> The evolutionary approach closest to your worm experiment is to evolve the rules for growing a circuit. Hampton and Adami did this with artificial networks performing a logic task and found that some could regrow after damage and recover function. That suggests a sharper version of your experiment: If you select only for intact adult behavior, does the capacity to compensate for early neuron loss arise anyway? You could evolve the developmental rules, hold them fixed, and then ablate the same class of units early or late as individual networks develop. If only early ablation spares adult performance, you have a model in which you can trace exactly how that timing difference arises.

## Exchange 33

Recorded time · 2026-12-01T19:46:52.978Z

**Jamie**

> OK back to the Statement. I'm running long, and I feel like I'm getting bogged down in this paragraph:
>
> What research? Artificial neural systems are experimentally tractable systems for investigating the causal relation between network structure (anatomy), network activity (firing), and network output (thought, action). One has experimental access to all neurons, and manipulations are (relatively) straightforward. There are a number of focused problems that mesh with my interests and connect to my broad question: four labs that I am drawn to are the groups of Daniel Yamins, Noah Goodman, and Surya Ganguli.  1) The Yamins Lab [….] 2) The Goodman Lab [….] 3) The Ganguli Lab explicitly seeks to understand the connections between artificial and biological thought. In my earlier work, I found that ablating a class of sensory neurons late in development abolished a specific behavior in adults, but that ablation early in development resulted in behavior indistinguishable from controls.  Thus, anatomically different circuits (ablated, wild-type) generate indistinguishable behaviors. What features of neural activity must anatomically different circuits preserve to produce the same behavior? Maheswaranathan and colleagues (PMID: 32782422) showed that anatomically different recurrent neural networks learned to remember three bits as eight stable states of population activity. Similar to the biology, I would ablate units at different stages of training and ask which features of the states—components of a memory—persist in networks that still learn?  What makes a pattern a memory? If I trained a second network to reproduce the first network’s activity, but withheld one of the bit combinations, could it generate the state for the withheld combination from input pulses, hold it through a delay, and update it correctly when one bit changes?
>
> I would like to have 1-2 concise sentences linking my Broad Question to the specific work of each lab:
>
> e.g. 1) The Yamins Lab [connects to my Broad Question because...]
>
> and so forth.  Can you pitch some ideas?

**ChatGPT**

> I’d cut the sentence naming the labs and go straight from your Broad Question to three things a system can do: perceive, infer, and remember. For Ganguli, I’d keep the ablation idea. It gives the reader something the paper alone can’t tell them about why you would pursue this work.
>
> What research? I want to bring the experimental logic of my work in C. elegans to the question “What is thought?” In an artificial neural system, I can perturb a circuit, follow every unit’s activity, and ask what changes in the system’s ability to perceive, infer, or remember.
>
> 1) The Yamins Lab. Tang and colleagues showed that encouraging similarly responsive units to cluster in a video model produced face- and motion-selective patches reminiscent of visual cortex. I would ask whether clustering helps a network recognize what it sees when long connections carry a cost.
>
> 2) The Goodman Lab. Colas, Goodman, and colleagues modeled how people combine advice with experience to infer the rules of an unfamiliar game. I’m interested in what happens when the two conflict: what makes a learner revise a belief, and how does that revision change its next move?
>
> 3) The Ganguli Lab. Maheswaranathan and colleagues found that recurrent networks with different architectures learned to remember three bits using eight stable states of activity (PMID: 32782422). My early and late ablation experiments in C. elegans suggest a question I could ask of these networks: after losing units during training, do they still develop eight stable states, or can they find another way to remember?

## Exchange 34

**Jamie**

> Would it be better to select papers where the lab head is the lead (last) author?  Or does it not matter?  If they are an author on a paper, they must have an interest.

**ChatGPT**

> I’d use senior authorship as a tiebreaker. I’d keep all three papers. Coauthorship is a reasonable signal of interest. For your Statement, the stronger question is whether the professor’s contribution connects to the question you want to pursue.
>
> Yamins — keep Tang et al. This paper illustrates why author order alone can mislead. Tang and Martin Schrimpf conceived the project, Tang led it, and Yamins and Schrimpf jointly supervised it. Your question about whether cortical clustering contributes to visual performance is a direct reason to name Yamins.
>
> Goodman — keep Colas et al. if belief revision is what interests you. The contribution statement credits Goodman with helping formulate the research questions and design the computational framework. That gives you a specific basis for connecting him to your question about how a learner weighs advice against experience.
>
> Ganguli — keep Maheswaranathan et al. Ganguli coauthored it, David Sussillo is the corresponding author, and Ganguli’s lab lists the paper among its publications. Of your three choices, this one gives you the clearest bridge from an experiment you actually did to one you want to do. I’d keep your attribution, “Maheswaranathan and colleagues showed…”
>
> With only two sentences per lab, I’d spend the first on the finding and the second on the question it raised for you. That second sentence tells the committee more about your fit than the PI’s position in the byline.

## Exchange 35

Recorded time · 2026-12-01T23:05:31.275Z

**Jamie**

> Well, we could go to 3 sentences per lab.

**ChatGPT**

> I’d use the third sentence to say what you’d actually test. For Ganguli, I’d spend the extra space on your ablation result and keep one proposed experiment.
>
> 1) The Yamins Lab. Tang and colleagues produced face- and motion-selective patches in a video model by encouraging neighboring units to respond similarly. The model retained its visual performance, which leaves open what clustering contributes to perception. Given the same budget for wiring, could a network with dispersed face-selective units recognize faces as well as one with a face patch?
>
> 2) The Goodman Lab. Colas and colleagues showed that advice changed how people and artificial agents explored unfamiliar games. I would ask how each revises its beliefs when experience contradicts what it has been told. A new situation could reveal whether the learner has revised a general rule or remembered a single exception.
>
> 3) The Ganguli Lab. In C. elegans, I found that ablating sensory neurons late in development impaired adult attraction to sex pheromones, while the same ablation one stage earlier left attraction indistinguishable from controls. Maheswaranathan and colleagues (PMID: 32782422) found that recurrent networks with different architectures learned to remember three bits using eight stable states of activity. If I ablated units early or late in training, would networks that still learned the task develop eight stable states, or find another way to remember?
