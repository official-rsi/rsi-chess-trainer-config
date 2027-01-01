# The training configs of the loop, round by round

These are the configs behind the networks of [version 13](https://github.com/official-rsi/rsi-chess/blob/main/.github/it1.md), as they ran from 27 to 29 December 2026. The trainer is [rsi-chess-trainer](https://github.com/official-rsi/rsi-chess-trainer), our labels come from [rsi-chess-labeller](https://github.com/official-rsi/rsi-chess-labeller).

- [`rounds/`](rounds): one file for each round with every option, the start, the data and the result.
- [`averages.yaml`](averages.yaml): the averages between the rounds.
- [`data/`](data): the data lists, with the address of every public file.

The history has one commit for each round. It was written on 1 January from the original plans, and every commit carries the time of its plan. To see what a round changed: `diff rounds/21-n34.yaml rounds/22-n35.yaml`.

## Pick one of these three

Each is one change of today's public recipe, [`threats.yaml`](https://github.com/official-rsi/rsi-chess-trainer-config/blob/nettest-main/threats.yaml) of [stockfish-nettest](https://github.com/official-rsi/stockfish-nettest), for a single network, in a pull request of its own. One line there is enough: "Take it", "Reject it" or "None of the three".

| Change | What it does | What speaks for it | Size | To know before |
| --- | --- | --- | --- | --- |
| [Fixed label share of 0.8](https://github.com/official-rsi/rsi-chess-trainer-config/pull/1) | The target is 0.8 × label + 0.2 × result all the time, instead of a cycle between 1.0 and 0.7. | +5.7 ± 3.1 | 6 lines | sscg13 [is training it already](https://github.com/official-rsi/stockfish-nettest/tree/lambda-08). |
| [MontyValue7 with BT6 labels](https://github.com/official-rsi/rsi-chess-trainer-config/pull/2) | 9.1 billion more positions in the C4 stage, about a third of its data. | +4.5 ± 3.3 | 523 lines, all file names | 286 GB more to download. In our trial these positions counted three times in the loss. |
| [Larger over-estimation term](https://github.com/official-rsi/rsi-chess-trainer-config/pull/3) | `qp-asymmetry` 0.5 instead of 0.23 in the C4 stage, as in the stage after it. | +3.3 ± 3.1 | 1 line | 0.8 was not better than 0.5. |

The figures are normalised Elo with 95 % error bars, from our own fine-tuning: single networks with the change against single networks without it, 25,000 nodes a move. None of the three has been through a full run of the public recipe.

**Next in line:** weight 0.9 instead of 0.3 for the games with BT6 labels (`bt6-game-loss-weight`), +4.0 ± 2.5, measured with all layers learning. Today's recipe uses 0.3 only in its last stage, in which the first layer is fixed.

## The rounds

Eight networks learn together, each on one RTX 5090. Since `n3` a round has 131,072 batches of 65,536 positions and takes about half an hour.

| | Round | Planned (UTC) | Start | Data | Learning rate | Common loss | What changed |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [`j2`](rounds/01-j2.yaml) | 27 Dec 19:02 | eight public networks | [`c4`](data/c4.tsv) | 1.5e-5 | 0.45 | Train eight public networks on as one team |
| 2 | [`j2f`](rounds/02-j2f.yaml) | 27 Dec 19:02 | `j2` | [`c4`](data/c4.tsv) | 3e-5 | 0.45 | Last stage of j2 with a frozen first layer |
| 3 | [`m1`](rounds/03-m1.yaml) | 27 Dec 23:14 | `j2f` | [`c4`](data/c4.tsv) | 1.5e-5, 3e-5 | 0.45 | Twice as long, and the search trees are really read |
| 4 | [`m1f`](rounds/04-m1f.yaml) | 27 Dec 23:14 | `m1` | [`c4`](data/c4.tsv) | 3e-5 | 0.45 | Last stage of m1 with a frozen first layer |
| 5 | [`n3`](rounds/05-n3.yaml) | 28 Dec 20:30 | `m1f` | [`c7`](data/c7.tsv) | 4.2e-5 | 0.6 | Short rounds that learn from a third of the positions |
| 6 | [`n4`](rounds/06-n4.yaml) | 28 Dec 23:28 | `n3` | [`c8`](data/c8.tsv) | 4.2e-5 | 0.6 | MontyValue7 with our BT6 labels, and a goal of label and result |
| 7 | [`n5`](rounds/07-n5.yaml) | 29 Dec 00:16 | `n4` | [`c8`](data/c8.tsv) | 4.2e-5 | 0.6 | The same recipe once more, label 0.8 |
| 8 | [`n8`](rounds/08-n8.yaml) | 29 Dec 03:17 | `n4` | [`c9`](data/c9.tsv) | 4.2e-5 | 0.6 | BT6 labels for more kinds of positions |
| 9 | [`n10`](rounds/09-n10.yaml) | 29 Dec 14:36 | `n8` | [`c11`](data/c11.tsv) | 4.2e-5 | 0.6 | 2.1 billion labels of MontyValue7 |
| 10 | [`n11`](rounds/10-n11.yaml) | 29 Dec 15:02 | `sf1` | [`c11`](data/c11.tsv) | 4.2e-5 | 0.8 | From the first average, common loss 0.8 |
| 11 | [`n12`](rounds/11-n12.yaml) | 29 Dec 15:09 | `sf1` | [`e5`](data/e5.tsv) | 4.2e-5 | 0.8 | Twin of n11 on other data |
| 12 | [`n13`](rounds/12-n13.yaml) | 29 Dec 16:06 | `h3` | [`c12`](data/c12.tsv) | 4.2e-5 | 0.7 | More search trees with BT6 labels, half of MontyValue7 |
| 13 | [`n14`](rounds/13-n14.yaml) | 29 Dec 16:06 | `g3` | [`e6`](data/e6.tsv) | 4.2e-5 | 0.7 | Beside n13 on the other data |
| 14 | [`n17`](rounds/14-n17.yaml) | 29 Dec 17:02 | `g4` | [`f1`](data/f1.tsv) | 1.4e-5 | 0.7 | A third of the learning rate |
| 15 | [`n18`](rounds/15-n18.yaml) | 29 Dec 17:02 | `h4` | [`c12`](data/c12.tsv) | 2.4e-5 | 0.7 | Beside n17 at a little more than half of the old rate |
| 16 | [`n21`](rounds/16-n21.yaml) | 29 Dec 17:40 | `k5` | [`c12`](data/c12.tsv) | 1.4e-5 | 0.7 | Test80 games count five times as much |
| 17 | [`n24`](rounds/17-n24.yaml) | 29 Dec 19:00 | `n21` | [`e6b`](data/e6b.tsv) | 2.8e-5 | 0.7 | Twice the rate, more search trees |
| 18 | [`n25`](rounds/18-n25.yaml) | 29 Dec 19:00 | `n21` | [`f1`](data/f1.tsv) | 2.8e-5 | 0.7 | Twin of n24 on the other half |
| 19 | [`n27`](rounds/19-n27.yaml) | 29 Dec 19:26 | `g7` | [`f1`](data/f1.tsv) | 2.8e-5 | 0.7 | One more round from the average of n24 and n25 |
| 20 | [`n33`](rounds/20-n33.yaml) | 29 Dec 21:54 | `g7` | [`e11`](data/e11.tsv) | 2.8e-5 | 0.7 | Every file from a random chunk on, and new files |
| 21 | [`n34`](rounds/21-n34.yaml) | 29 Dec 21:54 | `g7` | [`f5`](data/f5.tsv) | 2.8e-5 | 0.7 | Twin of n33 on the other half |
| 22 | [`n35`](rounds/22-n35.yaml) | 29 Dec 22:07 | `g8` | [`e13`](data/e13.tsv) | 2.8e-5 | 0.7 | Fresh files of every kind |
| 23 | [`n36`](rounds/23-n36.yaml) | 29 Dec 22:08 | `g8` | [`f9`](data/f9.tsv) | 2.8e-5 | 0.7 | Twin of n35 with positions out of our own searches |

Names with `g`, `h`, `k5` or `sf` are averages:

```mermaid
graph LR
  pub([eight public networks])
  sf1([sf1])
  h3([h3])
  g3([g3])
  g4([g4])
  h4([h4])
  g5([g5])
  k5([k5])
  g7([g7])
  g8([g8])
  g9([g9 = version 13])
  pub --> j2
  j2 --> j2f
  j2f --> m1
  m1 --> m1f
  m1f --> n3
  n3 --> n4
  n4 --> n5
  n4 --> n8
  n8 --> n10
  sf1 --> n11
  sf1 --> n12
  h3 --> n13
  g3 --> n14
  g4 --> n17
  h4 --> n18
  k5 --> n21
  n21 --> n24
  n21 --> n25
  g7 --> n27
  g7 --> n33
  g7 --> n34
  g8 --> n35
  g8 --> n36
  n5 & n8 -.-> sf1
  n10 & n11 & sf1 -.-> h3
  n5 & n8 & n10 & n11 & n12 -.-> g3
  n5 & n8 & n10 & n11 & n12 & n13 & n14 -.-> g4
  n5 & n8 & n10 & n11 & n12 & n13 -.-> h4
  g4 & n17 -.-> g5
  h4 & n18 -.-> k5
  n24 & n25 -.-> g7
  n27 & n33 & n34 -.-> g8
  g5 & n35 & n36 -.-> g9
```

## What the games said

60+0.6 with 8 threads, our own openings, 95 %:

| Networks | Against | Elo |
| --- | --- | --- |
| `j2f` | the four networks of version 12 | +4.0 ± 1.0 (58,914 games) |
| `m1f` | the four networks of version 12 | +7.8 ± 2.6 (18,358 games), in all matches together +6.4 ± 1.6 |
| `n4` | `m1f` | +2.7 ± 1.4 |
| `n8` | `n4` | +3.2 ± 3.4 |
| `g3` | `n4` | +3.5 ± 2.8 |
| `g5` | `n4` | +3.7 ± 3.0 |
| `g9`, version 13 | `g5` | +1.0 ± 4.8 |

In these matches changes of the search were tried at the same time, which makes the differences between networks look larger than they are. In all, version 13's networks are worth about +6 ± 5 Elo over version 12's. The other rounds were not measured alone.

## The data

| Kind, as in `weights` | Files | Public |
| --- | --- | --- |
| `tree` | Positions out of search trees, all labels | |
| `tree6` | Of these the ones with BT6 labels: xushawn's 17 files, and our labels for positions out of xushawn's BT4 files | ours not |
| `tree8` | Quiet positions out of searches of version 11, only in `n36` | no |
| `game6` | test80 games from April 2023 on with BT6 labels | yes |
| `t80a`, `t80b` | test80 games of 2022, and of 2023 and later, with BT4 labels | yes |
| `mv7` | [MontyValue7 with our BT6 labels](https://huggingface.co/datasets/Viren6/MontyValue7_BT6) | yes |
| `ltc6` | Long games of Fishtest with our BT6 labels | no |
| without a weight | Older Leela games, leela96, nodes5000 and its relatives, tablebase positions, long games of Fishtest | yes |

Every file was cut into pieces of 64 MiB. The lists say how many pieces of a file were used and how often they stand on the list. Files marked `(ours)` are the ones that are not public.

## Names

| Here | In [`it1-commits`](https://github.com/official-rsi/rsi-chess-trainer/tree/it1-commits), which ran | As a proposal for nnue-pytorch |
| --- | --- | --- |
| `stream` | `runs/feed4.py` | [`--shared-stream`](https://github.com/official-rsi/rsi-chess-trainer/pull/1) |
| `files-begin-at: random chunk` | the loader | [`--random-start`](https://github.com/official-rsi/rsi-chess-trainer/pull/3) |
| `nnz-sparse-penalty`, `active-block-threshold` | `--nnz-sparse-penalty`, `BLK_TAU` | [`--active-block-penalty`, `--active-block-threshold`](https://github.com/official-rsi/rsi-chess-trainer/pull/4) |
| `pick: share` | `PICK` | [`--pick-share`](https://github.com/official-rsi/rsi-chess-trainer/tree/it1-pick-positions) |
| `pick: weights` | `PICK_KIND` | |
| `team: common-loss` | the line `joint` of a plan | [`--team-share`](https://github.com/official-rsi/rsi-chess-trainer/tree/it1-team-training), not proposed: Stockfish keeps to one network |
| `batches-per-step` | the line `raw` of a plan | |
| `networks-with-rooks` | the key `rooks` | |

[`runs/README.md`](https://github.com/official-rsi/rsi-chess-trainer/blob/it1-commits/runs/README.md) tells how a round is started. `it1-commits` is the last state of the code. The rounds before `n33` ran on earlier states of it, for example without the random starts. All options that are not in the table are those of the trainer itself.
