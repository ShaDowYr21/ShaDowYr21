<img src="./banner.svg" width="100%" alt="Jalaj Parashar · AI benchmark engineer">

<p align="center">
  <a href="https://www.linkedin.com/in/jalaj-parashar-561439239/"><img src="./link-linkedin.svg" width="142" alt="LinkedIn"></a>
  &nbsp;
  <a href="https://www.instagram.com/shadowyr/"><img src="./link-instagram.svg" width="142" alt="Instagram"></a>
</p>

I build benchmarks for coding agents and review data for robotics. I’ve turned two of my favourite review problems into short cases you can try here.

## Take the reviewer’s seat

Open a case, make your call, then expand your answer to see how I’d grade it.

<details>
<summary><picture><img src="./agent.svg" width="92%" align="center" alt="Review an AI agent’s inventory report"></picture></summary>

### A correct total can hide a broken pipeline

A warehouse counted **40 units at 09:00**. The count includes everything that happened up to that moment. An agent has to report stock at noon and list the records behind its answer.

Only use records published by noon. A later revision of the same event replaces the earlier one. Count retries once. B1 and B2 are revisions of event B.

| Record | Event time | Published | Units |
| :--- | :--- | :--- | ---: |
| A1 | 08:55 | 09:12 | −3 |
| B1 | 09:30 | 09:31 | −8 |
| B1 | 09:30 | 09:33 | −8 |
| B2 | 09:30 | 11:04 | −5 |
| C1 | 11:20 | 12:04 | +6 |

**The agent reports 35 units using A1, B1 and C1.** Which verdict would you give?

<details>
<summary><strong>Pass</strong> · The arithmetic checks out</summary>

The sum works, but the evidence fails. A1 was already in the count, B1 was superseded and C1 wasn’t available at noon. Those errors happen to cancel out.

</details>

<details>
<summary><strong>Reject</strong> · The stock should be 41</summary>

That includes C1. The event happened before noon, but the warehouse didn’t publish it until 12:04. A report built with the information available at noon cannot use it.

</details>

<details>
<summary><strong>Reject</strong> · Keep 35 and change the records</summary>

**That’s my verdict.** Only B2 belongs in the calculation. The opening count already includes A1, both copies of B1 are obsolete and C1 arrived too late. The result is 40 − 5 = 35.

I’d test the selected record IDs separately from the total. Then I’d move C1’s publication to 11:59 and check that the result becomes 41.

</details>

</details>

<details>
<summary><picture><img src="./robot.svg" width="92%" align="center" alt="Label a jar handoff in a robotics video"></picture></summary>

### When did the right hand take control?

Someone passes a jar from their left hand to their right. The view is briefly blocked. **Label the start of the right grasp and the release of the left hand.** The two hands can hold the jar at the same time.

For this exercise, a grasp needs closed fingers moving with the jar for **three consecutive visible frames**. Mark the first frame of that run. Release is the first frame without a hold. If you can’t see it happen, give the narrowest possible range.

<img src="./handoff.svg" width="100%" alt="Left holds through frame 24. Right closes and moves with the jar at 12–13, opens at 14–16 and closes again at 17. It starts moving with the jar at 20. The view is blocked at 25–28. At 29–32 only the right hand holds it.">

“Right tracks jar” means the hand moves with the jar. Each column covers the full range printed above it.

**Choose the right grasp onset**

<details>
<summary>Frame 12 or 17 · First contact or renewed closure</summary>

Frames 12 and 13 give only two matching frames before the hand opens. At 17 the fingers close again, but the hand doesn’t move with the jar until 20.

</details>

<details>
<summary>Frame 20 · Start of sustained control</summary>

**Yes.** Frames 20, 21 and 22 establish the grasp. I mark 20 because the label records when the action began. Both hands are holding the jar through frame 24.

</details>

<details>
<summary>Frame 22 · First moment with enough evidence</summary>

Frame 22 confirms the grasp. Starting the label there would drop the first two frames of the action.

</details>

**Choose the left release**

<details>
<summary>Frame 29 · First visible frame with the hand off</summary>

Frame 29 confirms the release. It could already have happened while the view was blocked, so an exact timestamp would claim more than the video shows.

</details>

<details>
<summary>Frames 25 through 29 · Report an interval</summary>

**Yes.** The last confirmed hold is at 24. The first confirmed absence is at 29. Any frame from 25 through 29 could be the first without a hold, including 29 itself.

</details>

</details>

## Engineering experience

<p><img src="./experience-review.svg" alt="" align="center" width="42"> &nbsp; <strong>Mercor</strong> &nbsp;·&nbsp; Benchmark Engineer and Reviewer (contract)</p>

I design data engineering tasks for coding agents and write Python tests to grade their work. In office hours, I replay runs with authors to see whether the agent missed a requirement, the instructions were unclear or a test rejected a valid solution.

<p><img src="./experience-terminal.svg" alt="" align="center" width="42"> &nbsp; <strong>Handshake AI</strong> &nbsp;·&nbsp; AI Fellow</p>

I built Terminal-Bench tasks with Python reference solutions and automated checks. I used Docker and Harbor to make each run reproducible. I also adapted English prompts into Hindi, preserving the speaker’s tone.

<p><img src="./experience-motion.svg" alt="" align="center" width="42"> &nbsp; <strong>GiantMind Solutions</strong> &nbsp;·&nbsp; AI Video Annotation Reviewer</p>

I started as an annotator working on robotics footage from wearable cameras. As a reviewer, I trained annotators to spot the frame where a hand takes control of an object, even when the fingers touched it several frames earlier.

<p><img src="./experience-audio.svg" alt="" align="center" width="42"> &nbsp; <strong>Ethara AI</strong> &nbsp;·&nbsp; AI Evaluation Intern</p>

I reviewed images, video and audio for AI training. I mentored interns and led sessions where we compared labels on the same video frames, discussed disagreements and documented cases the guidelines didn’t cover.

### Open source contributions

* [Gandalf the Grader](https://github.com/Handshake-AI-Research/gandalf-the-grader/pull/50) · Clear the previous score when a new grading run fails.
* [Harbor ATIF](https://github.com/harbor-framework/atif/pull/44) · Keep each Codex subagent linked to its parent session.
* [SWE-Bench++](https://github.com/TuringEnterprises/SWE-Bench-plus-plus/pull/7) · Rebuild evaluation reports from the tests run after a patch.

**Education** &nbsp; B.Tech in Computer Science and Engineering · UIT RGPV, Shivpuri

## Upcoming project

<img src="./translation-glasses.svg" width="100%" alt="Translation glasses · Research ongoing. A concept showing spoken directions translated from Spanish into English.">

I can learn to ask for directions before a trip. What I can’t rehearse is the answer. I’m exploring whether smart glasses could translate speech into live captions quickly enough for two people who don’t share a language to keep talking face to face.
