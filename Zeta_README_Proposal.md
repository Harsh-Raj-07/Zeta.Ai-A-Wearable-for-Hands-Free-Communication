# Zeta.AI — Hands-free communication

Zeta.AI is exploring a way to compose a message when speaking or tapping a keyboard is difficult. Our first experiment will use recorded scalp electroencephalography (EEG) to identify a letter a person deliberately attended to. The proposed phone app will keep the draft private until the person chooses to speak.

**Stage · Concept and prototype design.** The first deliverables are a reproducible letter-selection benchmark and a phone interface demonstration.

## Problem and first users

Someone may know exactly what they want to say and still struggle to enter each letter during a conversation. Our first users would be people who already use an on-screen communication keyboard, can attend to a visual grid, and find repeated tapping difficult. Start with one task a person can also do with their usual input method. Can they compose a short message, correct a mistake, and choose when a conversation partner hears it?

## First prototype

| Demo mode | What the audience will see | What it will establish |
| --- | --- | --- |
| **Recorded session** | Replay a held-out EEG trial from a P300 spelling task. Show the predicted character or a retry request before revealing the recorded target. | Whether the decoder can identify a deliberately attended cell on a known grid. |
| **Interface simulation** | Use a keyboard or switch to simulate selections. Compose “Please wait,” undo a wrong letter, and choose **Finish**. The review screen offers **Speak**, **Edit**, and **Discard**. | Whether the app preserves the draft, handles a correction, and requires a fresh approval to speak. |

The first demo needs a laptop, a phone, and a labeled recording. A static display can show replay results without recreating the flashing stimulus. The mode label stays visible throughout.

## EEG and MEG signal pipeline

**EEG for the first experiment**

1. Load the Wadsworth P300 speller recordings, which include the EEG and the timing and identity of each row or column highlight. The recorded participant attended to one character in a 6 × 6 grid. [Dataset protocol](https://www.bbci.de/competition/iii/desc_II.pdf)
2. Align scalp voltages to highlight onset, filter the signal, flag bad channels, and reject segments contaminated by blinks or movement. Extract a short response window after each usable highlight.
3. Fit a linear discriminant classifier for each participant using the labeled training data. Score how strongly each response resembles a target response. The test decoder receives only EEG, timing, and highlight identity. The recorded target stays with the evaluator. [P300 classifier comparison](https://pubmed.ncbi.nlm.nih.gov/17124334/)
4. Combine scores across repeated highlights. The best-supported row and column identify one cell. When the signal is poor or either margin over the runner-up is too small, return **Retry** and leave the draft untouched.

**MEG for a later laboratory study**

Magnetoencephalography (MEG) measures tiny magnetic fields associated with brain activity. Even a published wearable MEG demonstration used a shielded room and background-field control. A partner lab could record the same selection task, synchronize stimulus markers, account for head movement and magnetic interference, and score the same targets. Trial-level fusion would require simultaneous, time-aligned EEG and MEG from the same person. Compare EEG alone, MEG alone, and their combination on the same held-out sessions before committing to combined hardware. [Boto et al., wearable MEG](https://pmc.ncbi.nlm.nih.gov/articles/PMC6063354/)

## System architecture

```mermaid
flowchart TD
    R["Recorded EEG and highlight markers"] --> D["Laptop decoder"]
    D -->|Uncertain| A["Request another selection"]
    D -->|Character| P["Private phone draft"]
    I["Interface simulation"] --> P
    P -->|Finish| V["Review current wording"]
    V -->|Edit| P
    V -->|Discard| X["Clear draft"]
    V -->|Confirm Speak| S["On-device speech"]
```

The proposed laptop stack uses MNE-Python for signal processing and scikit-learn for classification. A paired, encrypted local connection carries a character, control, or retry event with its source mode and sequence number. Raw EEG stays on the laptop.

The phone supports Space, Undo, Clear, and Finish. Recorded trials can supply characters. Only a fresh approval on the review screen can authorize playback of that draft. Editing, timing out, or disconnecting cancels pending approval. Duplicate events are ignored. If an offline voice is unavailable, the message stays on screen.

## Research assumptions and feasibility limits

- **Signal.** A response calibrated for one person may support letter selection on their later trials. Keep every repetition for a character together, tune on training data, then evaluate each person on the official held-out set. The benchmark contains two participants. [Dataset description](https://www.bbci.de/competition/iii/desc_II.pdf)
- **Usability.** Visual attention, setup time, fatigue, and corrections could outweigh the benefit of hands-free input. In a later supervised comparison, let each person use their familiar input method and Zeta for the same short message. Record time, corrections, and which method they would choose again.
- **Long-term vision.** Two questions motivate Zeta. Could a wearer deliberately communicate self-chosen inner speech? Could they ask for words to describe a recollection or feeling, then decide whether those words fit? Both are open research questions. Published studies matched MEG to speech people heard and reconstructed aspects of meaning with fMRI in a scanner. Evidence for a portable EEG device to recover self-chosen thoughts would require a different experiment. [Défossez et al., speech perception](https://www.nature.com/articles/s42256-023-00714-5) · [Tang et al., semantic reconstruction](https://pubmed.ncbi.nlm.nih.gov/37127759/)

## Safety and privacy

The intended use is voluntary communication research. Clinical diagnosis, emergency communication, and passive monitoring of other people are outside its scope.

- **Wearer control.** A future live session starts by explicit choice. Provide an accessible stop control independent of the decoder. A letter selection edits a private draft. Speaking requires separate confirmation of the current wording.
- **Data handling.** Keep live signals in memory by default, history off, and speech synthesis on the phone. Discard clears the draft. Saving recordings or reusing them for research would require separate opt-in, a stated deletion date, restricted access, and a way to request deletion. [UNESCO guidance on neural data and consent](https://www.unesco.org/en/legal-affairs/recommendation-ethics-neurotechnology)
- **Live testing.** Use recording-only equipment and review consent, comfort, accessible controls, and visual-stimulus safety with a qualified partner before a live study. Flashing displays can trigger seizures in susceptible people. [Epilepsy Foundation guidance on photosensitivity](https://www.epilepsy.com/what-is-epilepsy/seizure-triggers/photosensitivity)

## Milestones and success criteria

All criteria below are proposed engineering targets.

| When | Deliverable | Evidence for moving forward |
| --- | --- | --- |
| Weeks 1–2 | Dataset replay and phone simulation | Validate event alignment and grid mapping on training examples. Demonstrate correction, discard, timeout, and approval. Ask people who use communication aids to identify one everyday message worth testing. |
| Weeks 3–4 | Reproducible offline benchmark | Freeze the model, retry threshold, and a budget of ten highlight sequences per character. Aim for at least 70 correct first choices out of 100 held-out characters **for each participant**. Count retries as misses on the first attempt. |
| End of week 4 | Two-mode demo and failure report | Publish counts of correct, wrong, and retry outcomes per participant, plus total recorded selection time divided by the number of accepted characters. Report the uniform-guess baseline of 1/36 (about 2.8%). Require zero unapproved playbacks in scripted edit, timeout, duplicate-event, and disconnect tests. |
| After replay and usability review | Supervised live EEG feasibility study | Verify headset coverage and display timing. Measure setup time, corrected message time, unintended selections per idle minute, comfort, and user preference. A lab MEG comparison would be a separate research decision. |

If either participant misses the offline target, publish the shortfall and investigate it in replay. Reserve claims about everyday communication speed and reliability for a study that measures them directly.

## Data and license

Start with BCI Competition III, Dataset II. Link to the provider’s files and follow its citation and use terms. The repository license is pending the owner’s decision. The first runnable release should include a tested replay command, pinned dependencies, and an example prediction alongside its recorded target. [Competition data and terms](https://www.bbci.de/competition/iii/)
