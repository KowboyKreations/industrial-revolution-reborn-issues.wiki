For **Industrial Revolution: Reborn 0.9.0**. [Back to Home](/KowboyKreations/industrial-revolution-reborn-issues/wiki)

## Automated Assembly Machine

Craft at the Industrial Assembly Bench and power from either side with Copper Conduits. Choose a learned recipe. **Lock** starts the original continuous-production mode (clear it to change recipe). Or use **Add 1** / **Add 8** to queue batches; six orders per machine run in order. Use separate machines for parallel jobs.

- Nine ingredient slots are a buffer, not a crafting grid. The active job accepts only its inputs; leftover parts stay in the buffer when jobs change. Remove unused ingredients if they occupy space.
- Four output slots collect finished parts. The stock target counts only product in the machine outputs (not a downstream crate). A batch waits if it would exceed the target. A physically full output emits redstone. Simply reaching a target does not emit a jam signal.
- Use Clear to cancel orders without discarding input items. Feed via belts or hoppers and collect from outputs below/with belts.
- Supported jobs include Frames, Bearings, Precision Gearboxes, Steam Regulators, Industrial Valves and Reinforced Casings.

## Factory Control Terminal

Craft at the Industrial Assembly Bench. Connect the Nuclear Conduit network to display generators, batteries, Steel Foundries and supported nuclear machines within 48 blocks. Coordinates are offsets from the terminal. The placer or server operator can pause/resume Centrifuge, Nuclear Smelter, Nuclear Ore Processing Plant while powered; pauses persist through reload. Other devices are read-only.

Run Copper Conduits into the sides and select **Copper**. This is a separate view/network, not a converter. It displays assemblers, batteries, line meters and load timers. Hover production rows to see exact missing ingredients and total output across completed jobs. Counters remain when output is extracted. Steel Foundry reports ingots made.

## Worked power-management example

1. Put a battery gauge against a Copper Battery and connect its warning output to a Copper Load Timer inline on an optional branch. Leave essential loads on a separate unswitched branch.
2. Place a Copper Line Meter on that branch; the meter measures actual flow rather than charge. Below 25% charge the gauge warning cuts the optional branch; at 30% it clears and the timer reconnects after 5/15/30 seconds depending on setting.
3. Keep main and backup separate: run the main to transfer switch left, reserve right, load at rear. Use a Copper Relay for immediate switching or a Power Diode to prevent reserve backfeed.
4. Power loss should pause the assembler; restoring power resumes its existing progress. Check the Terminal Copper tab and hover the row for any ingredient shortage.

See [Power and Machines](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Power-and-Machines) for ports and controls, [Factory Progression and Logistics](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Factory-Progression-and-Logistics) for freight and steel, or [Recipe Reference](/KowboyKreations/industrial-revolution-reborn-issues/wiki/0.9.0-Recipe-Reference).
