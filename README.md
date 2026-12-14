# De-palletizing 18 parts with a Stäubli robot, programmed in VAL3

*M1 International Master in Transportation and Energy, INSA Hauts-de-France · Robotics lab TP1 · May 2026*

A pallet holds small parallelepiped parts on a regular grid. The robot has to take them one by one and drop each into a collection box, without hitting the pallet or the parts that are still on it. We programmed this cell for a Stäubli TX2-60L six-axis arm in VAL3, Stäubli's robot language. We checked the program in Stäubli's simulator first, then ran it on the robot.

| | |
|---|---|
| **Course** | Robotics, lab TP1 (M1, INSA Hauts-de-France) |
| **Teachers** | Prof. Dominique Deneux and Prof. Yiwen Chen |
| **Work** | Team of 2 (Sana Ben Terzi and Ashikur Rahaman); report handed in on 10 May 2026 |
| **Hardware** | Stäubli TX2-60L arm (6 axes, 920 mm reach, 3.5 kg payload), CS9 controller, electric parallel gripper |
| **Software** | VAL3, Stäubli's offline simulation environment |

## Task and outcome

**Task.** Pick 18 parts from a 4 × 5 grid with a 40 mm pitch and place each one in a collection box.

**Method.** A pallet frame taught from three points; part positions computed from the row and column numbers; an approach point above every pick and every place; fast joint moves between points and slow straight-line moves near the parts.

**Outcome.** In the simulator, every position was computed correctly, the loops visited every part, nothing collided, and the start button and status light behaved as specified. The report states that the program then worked in every cycle we ran on the robot.

## Cell layout

![The de-palletizing cell in Stäubli's simulator](images/depalletizing_simulation.png)

*Figure 1. The cell in the simulator: the TX2-60L arm on its base, the pallet with the blue parts, and the collection box marked in red at the front. The purple trace is the path of the gripper over a run: straight up and down above the pallet and the box, and a smooth arc between them.*

| Item | Name in the program | Role |
|---|---|---|
| Pallet origin, X point, Y point | `pOrigine`, `pX`, `pY` | Three taught points that define the pallet frame |
| Pallet frame | `fPalette` | Frame in which the part positions are computed |
| Drop point | `pRond` | Above the collection box |
| Approach transform | `trAppro` | Vertical offset that gives a safe point above each target |
| Gripper | `tPince` | Electric parallel gripper |
| Motion sets | `mRapide`, `mLent` | Fast moves between points, slow moves near the parts |
| Start button, status light | `diBP1`, `doVoyant1` | Operator starts the cycle; the light is on while it runs |
| Park position | `jRetrait` | Safe joint position at the end |

## Program logic, step by step

**1. A frame for the pallet.** Instead of teaching 18 points, we taught three: the pallet origin, a point along its X axis and a point along its Y axis. `setFrame` builds the pallet frame from them. If the pallet is moved, re-teaching these three points is enough.

**2. Part positions by arithmetic.** In the pallet frame, the part in row *i* and column *j* sits at (40·*i*, 40·*j*) mm. `compose` turns that offset into a point the robot can reach:

```
pAppris = compose(pOrigine, fPalette, {40*nNi, 40*nNj, 0, 0, 0, 0})
```

Two nested `for` loops, over rows and then columns, visit every position.

**3. Collision-free moves.** Every pick and place goes through an approach point straight above the target, given by `appro(point, trAppro)`. The robot travels between approach points with a fast joint move (`movej`, `mRapide`), then goes straight down and back up with a slow linear move (`movel`, `mLent`). Horizontal travel and vertical descent never happen at the same time, so the gripper cannot clip the pallet or a neighbouring part.

**4. Operator interface.** The cycle waits for the start button, lights the status lamp while it runs, parks the arm at the end and switches the lamp off.

The full program is in [`val3/start.txt`](val3/start.txt). Its core, one pick and one place, is:

```
movej(appro(pAppris, trAppro), tPince, mRapide)   // fast, to the point above the part
movel(pAppris, tPince, mLent)                     // slowly straight down
close(tPince)                                     // grip
movel(appro(pAppris, trAppro), tPince, mLent)     // straight back up
movej(appro(pRond, trAppro), tPince, mRapide)     // fast, to the point above the box
movel(pRond, tPince, mLent)                       // down to the drop point
open(tPince)                                      // release
movel(appro(pRond, trAppro), tPince, mLent)       // back up
waitEndMove()                                     // finish all moves before the next part
```

## Review of the code

*Two points noticed while preparing the code for publication.*

- **18 or 20 parts?** The report says the grid has 18 accessible positions, but the loop bounds in its code comments (`nNiMax = 3`, `nNjMax = 4`) run over all 4 × 5 = 20. The way the two unused corners were skipped is not shown in the report, so the listing here keeps the loops as written.
- **Comments.** The last two comments in the report's listing repeated "Return robot to safe park position". In [`val3/start.txt`](val3/start.txt) the comments are reworded and say what each line does. The code lines are unchanged.

## Who did what

Lab work and report by Sana Ben Terzi and Ashikur Rahaman, for Prof. Dominique Deneux and Prof. Yiwen Chen, INSA Hauts-de-France, May 2026. Robot, controller and simulation software by Stäubli. The original report is not included here.

The second lab of the course, an assembly cell on a conveyor, is at [staubli-val3-conveyor-assembly-cell](https://github.com/aashikurrahaman/staubli-val3-conveyor-assembly-cell).
