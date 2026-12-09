# Decisions about disclosure and authorship

Excerpts from *Explain AI Detection* and *AI Transparency Repo*. The former records Jamie’s decision to document the writing process. The latter compares the actual wording. Statements about admissions policy in these chats reflect what the participants said at the time.

## Why create an archive?

**Jamie**

> I’m planning on adding a transparency statement and putting all our worth on the application in a public GitHub repo for the selection committee to review if they wish.

**ChatGPT**

> A transparency statement accompanied by a documented revision history is a substantially more defensible approach than attempting to demonstrate human authorship through AI-detection scores.
>
> However, I would distinguish transparency from unrestricted disclosure. I would not publish our entire application-related conversation history without reviewing it first.
>
> Some of our most useful exchanges are precisely those in which you challenge my scientific reasoning, reject editorial suggestions, or correct my interpretation of your research. Those exchanges document intellectual agency far more effectively than a declaration of authorship alone.

## What should the archive preserve?

**Jamie**

> Yes we should generate an organized repo and redact irrelevant sensitive personal info.

**ChatGPT**

> I propose treating this as a provenance archive of the application-development process, rather than a curated defense against accusations of AI authorship.
>
> The distinction matters: we should preserve substantive exchanges even when they are unflattering to either of us.
>
> Completeness: Include substantive application-related conversations, including abandoned drafts, disagreements, corrections, and rejected suggestions.
>
> Chronology: Preserve original conversation dates and distinguish them from repository commit dates.
>
> Attribution: Clearly distinguish your contributions from AI-generated responses.
>
> Redaction: Remove irrelevant sensitive information without altering the substantive intellectual record. Mark redactions explicitly.
>
> Reproducibility: Document how the archive was assembled, organized, and redacted.
>
> Neutrality: Avoid selectively presenting exchanges that cast you in a favorable light.

## Timing

**Jamie**

> Yes, let’s work on it after the deadline.

**ChatGPT**

> We’ll defer the repository until after the December 8 deadline. For now, the priority is the application itself.
>
> In the meantime, preserve all drafts, conversations, and revision histories. We can organize and redact them afterward without losing provenance.
>
> One exception: if you intend to include a repository URL in your submitted transparency statement, we should establish that URL before submission, even if the archive is populated later.

## Where did the certification language come from?

Recorded time · 2026-12-05T21:48:51.052Z

**Jamie**

> "One point from the earlier discussion is now clearer. Stanford’s Bulletin says applicants certify that their information is “complete, accurate, and their own work.”"
>
> show me where you found this.

**ChatGPT**

> It’s the first sentence under “Policy Statement” in the Stanford University Bulletin, §1.7, Rescission of Admission.
>
> “… applicants certify that the information they provide in their applications is complete, accurate, and their own work.”
>
> The page explicitly lists graduate students among those covered. It gives no AI-specific guidance on how Stanford interprets “their own work.”

## Jamie asks what “their own work” means

**Jamie**

> Yes, exactly.  What is, "their own work."?

**ChatGPT**

> I’d call your Statement of Purpose your own work in the ordinary sense of authorship, with AI-assisted drafting. My test is whether a reader who saw how the statement was made would come away with the same understanding of your contribution as a reader who saw only the statement and its disclosure.
>
> Take the sentence about Stanford Online. You described following lectures and using ChatGPT to generate practice problems. I proposed a shorter sentence. You adopted it and declined my suggestion to name Michigan because your CV already did that. The experience was yours, the wording of that sentence came from me, and the editorial judgment was yours. Your phrase “draft and revise portions of this statement” captures that accurately.
>
> The harder case is a research idea. If a model first proposes an experiment and you recognize its merit, “I want to run this experiment” can be entirely true. “I independently conceived this experiment” makes a different claim. That distinction matters more to scientific authorship than how many words survived an edit.
>
> Stanford CS itself advertises a student-run program where a current Ph.D. student gives applicants feedback on their statements. That establishes that outside critique is compatible with its process. What I couldn’t establish is where CS draws the line on AI-drafted prose. The Bulletin states the authorship requirement, and the public CS checklist leaves that boundary undefined.
>
> Computer Science

## A comparison with a plagiarism case

**Jamie**

> Can you provide an real-life example of the policy being violated?

**ChatGPT**

> A documented essay-authorship violation occurred at UCLA Anderson. In 2012, it rejected an MBA applicant who copied a passage from a 2003 Boston University application essay published online. The original writer described his own workplace experiences. The UCLA applicant reused the wording to describe his father’s experiences. The Los Angeles Times published both passages, so you can compare them directly.

## Jamie asks how the example applies

**Jamie**

> This sounds like direct plagiarism.  Have I committed plagiarism?

**ChatGPT**

> No. I found no evidence of plagiarism in your December 4 Statement of Purpose when I compared it with the sources you cite.
>
> For example, in the Ganguli paragraph, you cite your own worm-ablation study, credit Maheswaranathan and colleagues for the three-bit memory result, and then pose the experiment you would like to run. A reader can tell whose findings are whose and where your proposal begins.

## Jamie challenges an assumption about independent conception

**Jamie**

> I don't make this claim.  Are you saying that I do?

**ChatGPT**

> No. Your disclosure explicitly says you used ChatGPT to “develop and critique proposed experiments.” The claim about independent conception was my hypothetical. Putting it alongside my assessment of your statement made it sound like a criticism of something you wrote. I should have left it out.

## Feedback from other readers

**Jamie**

> My spouse read the Statement and made some suggestions that I will include.  Does this violate the policy?

**ChatGPT**

> No. Having your spouse read your draft and incorporating suggestions you agree with is consistent with Stanford CS’s published guidance. The department points Ph.D. applicants to a student-run program where a current Ph.D. student reads their Statement of Purpose and offers feedback. Your spouse is doing the same kind of editorial reading.

## Feedback from a scientific colleague

Recorded time · 2026-12-05T21:56:19.660Z

**Jamie**

> [name redacted] also made some suggestions, which I included. Is this allowed?

**ChatGPT**

> Yes. You can incorporate [name redacted]’s suggestions. Stanford Academic Advising specifically recommends sharing draft essays with recommenders and involving them “while you are deciding how to present yourself in the application materials.”
>
> Academic Advising

## Three versions of the preparation paragraph

**Jamie**

> I originally wrote this:
>
> 3) Preparation. My data science degree provides the technical background I need to succeed. I participate in AI-relevant Stanford Online courses by following the lectures and working with ChatGPT Astra 6+ to generate review, problem sets, and plausible test questions.  I’ve familiarized myself with the latest published research from CS labs of interest by reading the papers and conducting journal club with Astra.
>
> Most recently, you suggested this:
>
> 1) Preparation. My master’s in applied data science gave me the technical foundation for this work. I follow Stanford Online lectures and test myself on problems I generate with ChatGPT. I read papers from the CS labs that interest me and discuss them with Astra in journal club. I run mini-experiments on mini-models on my mini-Mac.
>
> I went with this (so far):
>
> 1) Preparation. To gain a technical foundation, I earned an applied data science degree from the University of Michigan.  To keep myself up-to-speed, I follow Stanford Online lectures and test myself on problems I generate with ChatGPT.  To acquire a feel for the field, I read an analyze the latest papers from Stanford CS labs and I conduct AI journal club with Astra.  I conduct AI mini-experiments on mini-models on my mini-Mac.
>
> Is this my work or yours?

**ChatGPT**

> It’s your paragraph. I drafted some of the wording you kept.
>
> The clearest example is “I follow Stanford Online lectures and test myself on problems I generate with ChatGPT.” You had already described following the lectures and generating practice questions. I supplied that wording, made the self-testing explicit, and you retained the clause verbatim.
>
> The mini-Mac line went the other way. In an earlier draft, you wrote “I conduct AI mini-experiments on mini-models on my mini-mac.” By the time I suggested “I run mini-experiments,” the alliteration was already yours.
>
> Your latest revision also makes an editorial choice I didn’t propose. “To gain,” “To keep,” and “To acquire” organize the paragraph around why you do each thing. You also decided to put Michigan back in after we discussed whether to name it. Your disclosure that ChatGPT helped “draft and revise portions of this statement” describes this exchange accurately.
>
> One small typo slipped through. “I read an analyze” should be “I read and analyze.”

## Naming the repository for the entering year

**Jamie**

> stanford-cs-2027-provenance
>
> since the application will be for the academic year starting in 2027.

**ChatGPT**

> I renamed the repository and verified the public URL for your Statement of Purpose:
