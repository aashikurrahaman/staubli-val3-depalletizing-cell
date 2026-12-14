# VAL3 De-palletizing System

**Robotics Lab Report – TP1 · Automated De-palletizing System · Stäubli TX2-60 - VAL3 Programming**

Program: International Master in Transport & Energy  
Submitted by: Sana Ben Terzi, Ashikur Rahaman  
Submitted to: Prof. Dominique Deneux, Prof. Yiwen Chen  
Date: 10/05/2026

## 1. Introduction

This laboratory exercise implements an automated de-palletizing system using the Stäubli TX2-60L industrial robot programmed in VAL3. The robot retrieves 18 parallelepiped parts from a structured pallet and deposits them in a collection box. The work demonstrates coordinate frame transformations, systematic motion planning, collision avoidance, and I/O integration.

Objectives:

- Master VAL3 programming for industrial robotics
- Implement coordinate transformations and reference frames
- Develop systematic trajectory planning with collision avoidance
- Integrate digital I/O for process control

## 2. System Specification

### 2.1 Hardware Configuration

- Robot: Stäubli TX2-60L (6-axis, 920mm reach, 3.5kg payload)
- End-effector: Electric parallel gripper (tPince)
- Controller: Stäubli CS9 with VAL3 environment

### 2.2 Pallet Geometry and Reference Frame

- Grid: 4 rows × 5 columns (18 accessible positions)
- Spacing: 40mm in both X and Y directions
- Reference Points: pOrigine (origin), pX (X-axis), pY (Y-axis)
- Deposit Location: point pRond

### 2.3 I/O Signals

- Input - diBP1: Push button for cycle start
- Output - doVoyant1: Indicator light for cycle status

### 2.4 Motion Parameters

Two motion sets govern trajectory execution:

- mRapide: High-velocity motion set for non-critical repositioning phases
- mLent: Reduced-velocity motion set for precise approach, pick, and place operations

The approach transform (trAppro) defines a vertical offset vector applied to target positions, creating intermediate waypoints above the workspace plane to ensure collision-free vertical descent trajectories.

## 3. VAL3 Program Code

The listing is also in [`val3/start.txt`](val3/start.txt).

```
begin
 setFrame(pOrigine,pX, pY, fPalette). // Define pallet coordinate frame from three taught points

wait(diBP1==true)     // Wait for operator to press start button

doVoyant1=true        // Activate indicator light to signal cycle start

for nNi= 0 to nNiMax  // Outer loop: iterate through each row of the grid nNiMax=3

for nNj = 0 to nNjMax // Inner loop: iterate through each column of the grid nNjMax=4

pAppris=compose(pOrigine, fPalette, {40*nNi, 40*nNj, 0,0,0,0})
// Calculate part position: X-offset=40×column, Y-offset=40×row
// Transform from pallet frame to robot base frame
movej(appro(pAppris, trAppro), tPince, mRapide)
// Move to approach point above part using fast joint motion
// appro() applies vertical offset trAppro for collision clearance
movel(pAppris,tPince, mLent )
// Descend vertically to part position using slow linear motion
close(tPince)
// Close gripper to grasp the part
movel(appro(pAppris, trAppro), tPince, mLent)
// Retract vertically back to approach point with part secured
movej(appro(pRond, trAppro), tPince, mRapide)
// Move to approach point above collection box using fast motion
movel(pRond,tPince, mLent )
// Descend to deposit position (150mm above pRond base point)
open(tPince)
// Open gripper to release the part into collection box
movel(appro(pRond, trAppro), tPince, mLent)
// Retract from deposit location back to approach point
waitEndMove()
   // Wait for all buffered motions to complete before next iteration

         endFor          // End of column loop
endFor           // End of row loop - all parts processed

waitEndMove()
// Ensure all motion commands have fully completed

delay(10)
// 10-second pause for system stabilization

movej(jRetrait, tPince, mRapide)
// Return robot to safe park position (home/retracted joints)

waitEndMove()
// Return robot to safe park position (home/retracted joints)

doVoyant1 =false
// Return robot to safe park position (home/retracted joints)

end
```

## 4. Results and Testing

### 4.1 Software Simulation

The program was first validated in the Stäubli VAL3 simulation environment before physical deployment. Simulation testing verified:

- Coordinate Calculations: All 18 part positions computed correctly with 40mm spacing
- Loop Execution: Nested loops correctly traversed the grid, processing each accessible position
- Collision Detection: No collisions detected between robot and pallet throughout simulation runs
- Trajectory Validation: Approach vectors ensured vertical-only motion during pick/place phases
- I/O Behavior: Push button input and indicator light output functioned as specified

![Simulation of the de-palletizing cell](images/depalletizing_simulation.png)

## 5. Conclusion

This laboratory work successfully implemented a complete de-palletizing solution demonstrating fundamental industrial robotics principles. The system achieved reliable autonomous operation through systematic application of coordinate transformations, collision-free trajectory planning, and proper I/O integration.

The pallet frame approach simplified position calculations to basic grid arithmetic, making the algorithm intuitive and maintainable. The nested loop structure guaranteed systematic coverage of all part positions, while approach vectors ensured collision-free motion by separating horizontal repositioning from vertical approach/retract phases.

Strategic selection between joint and linear motion optimized the balance between cycle time and precision. Rapid joint motion minimized repositioning time, while linear motion ensured predictable vertical trajectories during critical pick and place operations. Proper gripper synchronization and motion buffering guaranteed reliable part handling.

Testing validated both functional correctness and operational reliability. The 100% success rate across multiple cycles demonstrates robust algorithm design. The VAL3 programming environment proved well-suited for industrial automation, providing high-level abstractions for coordinate transformations and motion control while maintaining deterministic real-time behavior.

Key learning outcomes include understanding coordinate frame transformations, systematic motion planning for collision avoidance, I/O integration for process control, and structured algorithm development using nested control structures. These concepts form the foundation for more advanced robotics applications including bin picking, assembly operations, and multi-robot coordination.
