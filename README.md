# Cooperation and Competition Task

A configurable two-player experiment for studying cooperation and competition. The Windows application coordinates selected transitions between two players and exports choices, scores, timing and questionnaire responses to Excel. It supports optional parallel-port event markers for lab recording equipment.

The task was commissioned by **Sara Adnani**, Ph.D. candidate in cognitive neuroscience, Tarbiat Modares University, Tehran, Iran. Software implementation by **REZA SHAMS** ([RSH-CODEDev](https://github.com/RSH-CODEDev)).

## Download and run

From the repository's **Releases** page, download both Windows x64 roles from the same version.

| Download | How to use it |
|---|---|
| A and B standalone portable EXEs | Run the A EXE on computer A and the B EXE on computer B. Put each computer's external `config.json` beside its portable EXE. |
| A and B folder builds | Extract the whole ZIP. Run each role's EXE from its extracted folder, alongside `resources`. Put `config.json` beside the corresponding EXE. |

Use the [two-computer setup guide](docs/lab-setup.md) for Ethernet, static IPv4 addresses, the Windows Firewall rule and a software-only practice run. The downloaded applications run directly on Windows. The Python launcher is an optional development utility for single-PC tests with separate profiles. It needs to be supplied with its supporting files and is outside the regular lab workflow.

## Task procedure

The bundled scenario runs **one block of two rounds**, followed by **six final questions**. Each round presents a fixation screen, a choice screen, a second fixation screen, and a result screen. After the circle turns green, press **←** to cooperate or **→** to compete. The result screen shows the round payoff and each player's running total.

| Player A chooses | Player B chooses | A points | B points |
|---|---|---:|---:|
| Cooperation | Cooperation | 3 | 3 |
| Competition | Competition | 1 | 1 |
| Cooperation | Competition | 0 | 5 |
| Competition | Cooperation | 5 | 0 |

On the opening **Next** screen, each player presses **↑**. The first player to press waits until the second is ready. The instruction timer and the four screens in each trial also have synchronized transitions. Readiness on those screens comes from the configured timer or response sequence. The payoff matrix and final questionnaire advance independently for each player. In the questionnaire, move between choices with **←** and **→**, then confirm with **↑**.

## Configure an experiment

Create an external UTF-8 `config.json` on each computer. Use the same task settings on A and B and keep their role settings distinct. A minimal network-only override for a practice run looks like this:

```json
{
  "socketIO": { "host": "192.168.50.10", "port": 18765 },
  "triggers": { "enable": false }
}
```

Replace the example address with computer A's IPv4 address. Change the port on both computers and in the firewall rule together. The program validates the merged configuration at startup and keeps its bundled settings intact. Rename or remove the external override and restart to restore the bundled scenario, provided no override exists in a fallback location.

The [configuration reference](cooperation-competition-configs/README.md) explains every bundled option, including how to change the number of rounds and questions, synchronize selected transitions, map hardware triggers, add a worksheet and choose a report folder. The [lab guide](docs/lab-setup.md#optional-parallel-port-triggers) explains the hardware needed for event markers.

## Excel output

The default destination is the Windows Desktop. Filenames start with `M_Report_EN` and include the role, date and time.

| Worksheet | Contents |
|---|---|
| `Main_Data` | One row per trial. Records early and main key selections, final choices, payoffs, running totals and reaction times. |
| `Trial_Present_Time` | One row per trial. Records stimulus and response timestamps, client/server clock information and trigger-timing fields. |
| `Psycho` | One row per final question answered. Records the question, selected response and answer timestamp relative to task start. |

Elapsed and reaction times are in milliseconds. `Main Reaction Time` is measured relative to green-circle activation. `Answer Time` is measured from the start of the task. Save the original A and B workbooks with the external configurations and the software version used for data collection.

## Availability and citation

Citation metadata is available in [CITATION.cff](CITATION.cff).

The initial distribution provides prebuilt Windows applications, bundled builds, configuration examples and documentation. Full-source publication is planned after the remaining project modules are prepared for release.

Cite the exact GitHub Release used for data collection. Report the study's block and round counts, payoff table, and timing or questionnaire overrides in the methods.

> Shams, R. *Cooperation and Competition Task* (Version 4.4.5) [Computer software]. GitHub. Include the URL of the versioned release.

## License

The software is distributed under the [MIT License](LICENSES-cooperation-competition-task-4.4.5/LICENSE). The [third-party license inventory](LICENSES-cooperation-competition-task-4.4.5/THIRD_PARTY_LICENSES.json) and [notices](LICENSES-cooperation-competition-task-4.4.5/NOTICE) accompany the builds.
