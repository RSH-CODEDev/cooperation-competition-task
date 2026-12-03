# External configuration reference

[Back to the project README](../README.md) · [Two-computer lab setup](../docs/lab-setup.md)

## Get started

Save a UTF-8 file named `config.json` beside each role's EXE. For a single-file portable package, put the file beside the outer EXE. Windows can hide filename extensions, so confirm the file is named `config.json` rather than `config.json.txt`. A text editor is enough.

| Example | What it does |
|---|---|
| [A lab example](lab-A.config.example.json) | Connects to the example A address, `192.168.50.10:18765`, and disables hardware triggers. Use this beside the A EXE. |
| [B lab example](lab-B.config.example.json) | Uses the same network settings beside the B EXE. Its role comes from B's bundled defaults. |
| [Three-round scenario](scenario-three-rounds.config.example.json) | Changes the task to three rounds and two final questions, uses a distinct report prefix, and adds a `Trial_Index` sheet. Replace `127.0.0.1` with A's address in both copies for a two-computer run. |
| [Local test settings](local-test.config.example.json) | Uses loopback (`127.0.0.1`) for a single-PC test with separate application profiles. |
| [Optional-stage reference](optional-stages.reference.json) | Teaching fragments for inter-block questions, social feedback and their reports. Adapt the parts needed for a new scenario. |

The app checks for the first existing `config.json` in this order: the portable wrapper's directory, the running EXE's directory, the working directory, the Windows Desktop and `C:\config.json`. A bad file in the first matching location produces a startup error. An empty JSON object `{}` keeps the defaults and stops the search.

The external file only needs the keys you want to change. **Objects merge by key and arrays replace the entire original list.** Copy the full list if you need to change just one item in it. Omit settings you want to inherit. Keep JSON keys and strings in double quotes, with no trailing commas or comments.

The bundled defaults in `resources/ex.config.json` stay intact. To restore them, remove or rename external override files and restart both apps. The same task changes should go on both computers. Leave each computer's role and role-specific trigger settings intact unless your protocol calls for changes.

## Roles and networking

| Setting | Meaning |
|---|---|
| `asServer` | `true` starts the coordination server on this computer. The default is `true` on A and `false` on B. Only A should host the server. |
| `socketIO.name` | Player identity used in messages and report filenames. The bundled roles use `A` and `B`. Use a distinct name per participant window and retain these role names for the supplied lab configuration. |
| `socketIO.host` | The server address that **both** windows connect to. Use A's IP on both computers. The embedded default is `192.168.1.1`; the lab example shows how to override it. |
| `socketIO.port` | Shared TCP port. The embedded default is `80`; the lab example uses `18765`. Use the same value in A's and B's files and A's incoming firewall rule. |
| `socketIO.attuneMembers` | Number of players needed for a synchronized transition. Keep it at `2` for this task. |
| `socketIO.dcCheckDelay` | Interval in milliseconds for retrying pending coordination messages. Defaults to `10000`. It does not set stimulus duration or the response window. |

## Stages, blocks and slides

The default `slides.seasons` object contains these stages:

| Setting | Meaning |
|---|---|
| `start` | Opening confirmation and payoff matrix. |
| `task` | Task instructions and the repeating trial. |
| `ending` | End notice, final questions and thank-you screen. |
| `pauseStartKey` | Operator keys for pause and resume. The default array is `["p", "s"]`, in that order. The keys broadcast timer controls to the two windows. |

A stage is a named group of sections. New stages can reuse existing screens and are placed before `ending`. Adding new screen content or key handlers requires editing the renderer.

| Field in a stage | Meaning |
|---|---|
| `sections` | Ordered list of the stage's sections. In an override, supply the whole list. |
| `bigRounds` | Number of times the stage's list of sections repeats as a block. The default `task.bigRounds` is one. |
| `autoSelection` | Experimental setting used by the trial renderer to generate an opponent choice sequence. The two-participant configuration uses `false`; this setting should not be treated as a single-player launcher. |
| `autoExit` | Used by the final stage to close the application after the export sequence completes. The default is `true`. |

| Field in a section | Meaning |
|---|---|
| `section` | Section name, such as `main`. Report selectors use this exact name. |
| `rounds` | Number of times this section's slide sequence repeats in a block. The default `main` section runs twice. |
| `slides` | Zero-based indices of screens in the client HTML, in presentation order. The default trial is `[5, 6, 7, 8]`. |
| `timeouts` | One value per slide. A number is a duration in milliseconds, `null` supplies no timer, and a named value invokes a renderer timer. |
| `events` | One entry per slide. A string enables one key, an array enables several, and `null` enables no slide-specific key. The handler for that key must exist on that screen. |
| `attunes` | One entry per slide. `"next"` waits until both players are ready before proceeding. Use `null` for independent progression. |
| `triggers` | One event name or `null` per slide. A named event requests a hardware marker when that slide is presented. Event names reference the top-level `triggers` codes. |

For a given section, every supplied per-slide array must have as many items as `slides`, even where those items are `null`. The built-in option `"hastilySelection"` starts the choice sequence on slide 6. It includes a randomized pre-green delay and then switches to the main response window. General slide durations are configurable. The pre-green delay and main response-window timing are implemented by the renderer's named timers in this release.

| Default screen index | Screen |
|---:|---|
| 0 | Opening confirmation; both players press `ArrowUp`. |
| 2 | Payoff matrix; each player advances with `ArrowUp`. |
| 4 | Choice instructions; timed and synchronized. |
| 5, 6, 7, 8 | Initial fixation, choice, second fixation and result; synchronized. |
| 12, 13, 14 | End notice, final questionnaire and thank-you/export sequence. |

To change the default from two rounds to three, copy the `slides.seasons.task.sections` array from the bundled defaults or use the three-round sample. Set `rounds` to `3` on its `main` section and load the same change on both computers.

## Scores and randomization

| Setting | Meaning |
|---|---|
| `values.wealths.default` | Starting total for both players. The default is zero. |
| `values.supports.cooperation` | Points for each player when both cooperate. Default: 3. |
| `values.supports.competition` | Points for each player when both compete. Default: 1. |
| `values.supports.sacrifice` | Points earned by the cooperator in a mixed-choice round. Default: 0. |
| `values.supports.fraud` | Points earned by the competitor in a mixed-choice round. This is the config key for the asymmetric payoff. Default: 5. |
| `values.autoCooperation` | Target share of cooperation choices in the generated opponent sequence when `autoSelection` is enabled. Use a proportion from 0 to 1. Default: 0.5. |
| `values.PRNGSeed` | Seed for the renderer's pseudorandom timer logic. Record the value with the study configuration. It does not make the entire experiment deterministic. |

## Questions and optional feedback

| Setting | Meaning |
|---|---|
| `manipulation.questions.Psycho` | Final questionnaire. Replace this full array to change the questions or their order. |
| `manipulation.questions.Intercurrent-Psycho` | Questions for the optional inter-block screen. Dormant in the bundled scenario. |
| `manipulation.questions.PFeedback` and `NFeedback` | Question sets for the optional positive and negative feedback conditions. Dormant in the bundled scenario. |
| `Q` | Text of one question. |
| `A` | Ordered array of response labels shown on screen. Use strings, for example `["0", "1", "2"]`. |
| `manipulation.questions.splitSign` | Marker that splits question text into separately formatted pieces. Default: `*`. |
| `manipulation.questions.boldSign` | Prefix that marks a text piece for emphasis in the renderer. Default: `#`. The English stylesheet determines its appearance. |
| `manipulation.emotional_sustenance.Positive` and `Negative` | Text for the optional feedback screen. Changing it has an effect only when that screen is in the scenario. |
| `manipulation.svg_human.me` and `you` | Legacy avatar fields. `txt` stores a label and `x` stores its horizontal position. The English screens use WebP images, so these fields do not change the visible player labels in the supplied build. |

The [optional-stage reference](optional-stages.reference.json) shows how the legacy sections, feedback text and reports fit together. Some inactive screens need translation or UI work for an English study. The historical repeated-choice penalty `values.supports.sameChooses` and `values.repetitiveSelectionLimit` require renderer changes to act on this build's payoff calculation.

## Parallel-port triggers

See [hardware setup and verification](../docs/lab-setup.md#optional-parallel-port-triggers) before enabling the output. The software-only lab samples keep it off.

| Setting | Meaning |
|---|---|
| `triggers.enable` | Turns hardware marker output on or off. With `false`, the task can still run and export behavioral data. |
| `triggers.portAddress` | Base hardware I/O address of the LPT data port. Read the device's I/O range from Device Manager. The bundled driver wrapper accepts `0x378` (888), `0x3BC` (956), `0x278` (632), or `0x4EFC` (20220). An unsupported value falls back to 20220 in this build. Verify the address before enabling markers. |
| `triggers.duration` | Pulse length in milliseconds. The wrapper accepts values 1 through 9 and otherwise uses its default of 10 ms. Verify the actual pulse with the acquisition equipment. |
| `triggers.base` | Idle output byte restored after each pulse. This build accepts `0` or `255`, with default `255`. |
| `triggers.path` | Optional path to the compatible DLL. The default is `resources/inpoutx64.dll`. Preserve the bundled DLL unless your lab setup requires a verified alternative. |

The remaining entries under `triggers` are event bytes. Use integer codes from 0 to 255 and record their mapping for your acquisition system:

| Event code | When it is used |
|---|---|
| `fixationStart` | Initial fixation screen of each trial. |
| `activateGreenCircle` | Circle turns green and the main response window starts. |
| `hastilySelection` | An early selection is registered before green activation. |
| `mainSelection` | A selection is registered during the main response window. |
| `resultStart` | Trial result is presented. |
| `blockEnd` | Block-end marker when assigned to a slide in an optional stage. |
| `feedingStart` | Start of the optional feedback stage when assigned to its slide. |
| `end` | End-of-task notice before the final questions. |

`triggerValues.main` is a reference map of common trigger codes. `triggerValues.reserve.A` and `triggerValues.reserve.B` store role-specific reference mappings under `hs` (early selection), `ms` (main selection) and `e` (end). The English runtime emits the codes in `triggers.*`; editing these reference maps does not change the bytes sent to the port.

## Excel reports

| Setting | Meaning |
|---|---|
| `report.enable` | Enables Excel generation. Keep it `true` for a data-collection run. |
| `report.outputName` | Filename prefix. The app appends the role and run date/time. |
| `report.destDir` | Optional output-folder override that the exporter actually reads. Use an absolute path, for example `"C:\\Study\\Reports"` in JSON. The default destination is Desktop. |
| `report.userDir` | Legacy bundled setting used by configuration validation. The exporter uses `destDir` to choose another folder. |
| `report.outputs` | Named worksheets, each containing selectors and the columns to write for those selectors. |
| `report.colWidths` | Optional map from worksheet name to column widths in order. A zero or omitted width leaves the default. The bundled `Trial_Data: []` entry has no effect on a sheet with a different name. |

A report selector identifies **stage, block, section and slide**. For example, `task@1@main@5` selects slide 5 in the first block's main section. For an inclusive block range, use a selector such as `task@#1-3@main@5`. The short form `ending@end@14` uses block 1. A column mapping pairs a display name with a field recorded by the renderer. A bracketed expression calculates a value from those fields.

This example adds a worksheet without replacing the existing worksheets:

```json
{
  "report": {
    "destDir": "C:\\Study\\Reports",
    "outputs": {
      "Trial_Index": {
        "task@1@main@5": {
          "Round": "round",
          "Fixation Time (ms)": "[presentTimestamp-firstSlideStart]"
        }
      }
    },
    "colWidths": { "Trial_Index": [10, 22] }
  }
}
```

The standard sheets are `Main_Data`, `Trial_Present_Time` and `Psycho`. A new sheet can only export fields that are present at the selected point in the task. Before data collection, run a practice session and inspect both workbooks. Save the two external configs with the study records.
