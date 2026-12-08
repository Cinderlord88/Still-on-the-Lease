# Still on the Lease

**Ten Possible Truths — v2.0.0**  
An AI Dungeon romance scenario and randomized narrative script.

> Three months ago, you and Tessa Bennett broke up. Tomorrow, the lease on the apartment you once shared expires. While your friends help pack the last of your belongings, Tessa arrives with takeout from the restaurant where you had your first date.
>
> “I never wanted us to break up.”

There is something she hasn't told you. Whether you give her another chance, uncover the truth, remain friends, or walk away is up to you.

[Play Still on the Lease on AI Dungeon](https://play.aidungeon.com/scenario/6ftsm4dLu3ND/the-empty-seat?source=custom)

## Overview

Still on the Lease is a contemporary second-chance romance about regret, trust, unfinished relationships, and the choices that follow an unexpected confession.

The accompanying JavaScript engine randomly selects one of ten curated hidden truths at the beginning of an eligible adventure. Each truth establishes Tessa's private circumstances, her reason for returning, and potential directions for the story beyond move-out night. The same opening can therefore lead to substantially different adventures.

## Features

- **Ten possible hidden truths:** handcrafted narrative branches rather than unrestricted procedural backstory generation.
- **Persistent randomization:** the selected branch is stored in adventure state and reused throughout play.
- **Eligibility filtering:** ten possible branches for a recognized male player character; nine for female or unrecognized gender.
- **Player agency:** reconciliation, friendship, refusal, and independent futures remain valid outcomes.
- **Narrative guidance:** branch-specific facts, motivations, and continuation opportunities are delivered directly to the storyteller through the Context hook.
- **Legacy protection:** established adventures without an existing selection are not assigned a surprise backstory by default.
- **No Front Memory access:** no reads, writes, clearing, or dependency on `state.memory`.
- **Standalone:** no external libraries or additional scripts required.

## Installation

These scripts are designed for the original Still on the Lease scenario. They are not a complete standalone scenario or a generic romance engine.

1. Back up your existing scenario scripts.
2. Open the scenario's scripting editor in AI Dungeon.
3. Replace the contents of each tab with the corresponding file from the release.
4. Save all four tabs.
5. Start a fresh adventure to test initialization and narrative behavior.

| File | AI Dungeon tab | Responsibility |
| --- | --- | --- |
| `Library.txt` | Library | Variant definitions, eligibility, persistent selection, narrative cue construction, and context injection. |
| `Input.txt` | Input | Initializes selection without changing player input. |
| `Context.txt` | Context | Ensures selection exists and prepends the selected narrative cue. |
| `Output.txt` | Output | Returns generated narrative unchanged. |

Install all four files from the same release. Do not combine v1.1 and v2.0 hooks.

## How it works

```mermaid
flowchart TD
    A[Input or Context hook] --> B{Existing valid selection?}
    B -->|Yes| F[Reuse selected truth]
    B -->|No| C{Eligible new adventure?}
    C -->|No| G[Leave context unchanged]
    C -->|Yes| D[Filter eligible variants]
    D --> E[Randomly select and persist ID]
    E --> F
    F --> H[Context hook prepends private narrative cue]
    H --> I[Storyteller generates narrative]
    I --> J[Output passes narrative through unchanged]
```

The script retains the original `state.sotl11` namespace for compatibility with previously selected branches. Variant IDs are stable. Selection occurs through either the Input or Context hook, including when Context is reached without prior Input initialization. The Context hook avoids adding an identical cue twice at the beginning of the same context string.

The storyteller is instructed to reveal the selected truth naturally, respect established disclosures and elapsed time, avoid combining branches, and preserve the player's decisions. These are narrative instructions, not mechanically enforced outcomes.

## Configuration

Configuration is located near the beginning of `Library.txt` in `SOTL20_CONFIG`.

| Setting | Default | Purpose |
| --- | --- | --- |
| `forceVariant` | `0` | Random selection. Set to an ID from 1–10 to test an eligible branch in a fresh adventure. |
| `debug` | `false` | Logs the selected branch ID and name to the creator console when logging is available. |
| `protectOldAdventures` | `true` | Prevents initialization of unassigned adventures with more than two actions. |

An ineligible forced ID falls back to a random eligible selection. Configuration changes do not override an existing valid selection. Restore `forceVariant` to `0` and `debug` to `false` before distributing or publishing.

## Version history

### v2.0.0

- Replaced the previous memory-based delivery mechanism with direct Context injection.
- Eliminated all Front Memory access and `state.memory` dependencies.
- Preserved all ten original variants and their IDs.
- Retained the original selection state namespace for compatibility.
- Updated narrative guidance to respect previously disclosed truths and elapsed story time.
- Preserved player input and generated output without rewriting.

### v1.1.0 — Ten Possible Truths

- Introduced ten curated hidden storylines.
- Added gender-based eligibility, persistent randomized selection, creator testing overrides, and legacy-adventure protection.

## Compatibility and limitations

- Designed for AI Dungeon's Library, Input, Context, and Output scripting environment.
- The v2.0.0 update resolved the previously reported script error in the creator's test. This is not a guarantee of full hosted compatibility across every model or context setting.
- The current Context hook preserves the existing context string but does not enforce a character budget. Test with your preferred context settings.
- Narrative compliance depends on the storyteller. Private guidance may occasionally be echoed or forgotten; the Output hook does not filter generated text.
- Older adventures may retain material written by previous versions. This release intentionally does not access or clear that material. Fresh adventures are recommended when validating the update.
- The Library contains spoilers for all ten truths. Players who want to discover them naturally should avoid reading the variant definitions.

## Reporting issues

When reporting a problem, include the script version, whether the adventure was newly started or previously saved, the model and context settings if known, the relevant player action and generated response, and any error message. Avoid posting hidden truths without a spoiler warning.
