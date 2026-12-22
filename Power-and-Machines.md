For **Industrial Revolution: Reborn 0.9.0**. [Back to Home](/KowboyKreations/industrial-revolution-reborn-issues/wiki)

## Steam first

**Water source → Pump → Boiler → Steam Engine → Drive Shaft → Machine**

Put a Steam Pump in source water or beside a working Primitive Well. Run a Steam Pipe to the Boiler and add Coal or Charcoal. Connect the Boiler to the Engine, then connect the Engine to a machine with Drive Shafts. A fluid pipe doesn't carry shaft power. The Steam Sawmill, Steam Ore Processing Plant, Mechanical Lathe, and Mechanical Loom are good first loads.

## Copper electricity

- **Wind Turbine:** Leave room for the three-block tower and a clear 3×3 rotor area in front of the hub. Connect a Copper Conduit at the base. Several turbines can feed one network, even at night.
- **Copper Battery:** Stores power from connected generators. This network uses Copper Conduits, not Nuclear Conduits.
- **Diesel Generator:** Feed diesel into the back and connect copper power at another face. Redstone pauses the generator. It only burns fuel when a connected machine or battery can accept power.

## Oil, gas, and air

| System | Quick setup |
| --- | --- |
| Petroleum | Use a Steam Engine and Drive Shaft to run an Oil Pumpjack. Pipe crude oil to the Refinery; heat it with steam or fuel gas. |
| Natural gas | Power a Gas Well from a side. Raw gas leaves the back. Feed it into the back of a Gas Separator; collect fuel gas at the front. A batch of 100 raw gas yields 80 fuel gas. Wells in the same 64×64 area share a finite reserve. |
| Compressed air | Power the Air Compressor from a side, keep its front clear, and run an air line from the back to an Air Receiver Tank or Pneumatic Riveter. |
| Air separation | Feed air into the back and copper power into the left side or bottom. Run separate gas lines: oxygen at the front, nitrogen at the right, argon at the top. |

Use the right pipes for each system and line up their open ends. A Gas Tank holds **8,000 units of one gas**; an Air Receiver Tank holds **4,000 air units**. Right-click the tank to check its fill.

### Oil Refinery

From the front, place **Heater → Oil Refinery → Condenser**, left to right. Stack two Tower blocks over the Refinery and face all five the same way. Crude enters the back of the center block. Attach the heat source to the Heater's outside left face.

Every 10 seconds of work, **1,000 mB crude oil** makes **450 diesel, 250 feedstock, 200 lubricating oil, and 100 heavy residue**. From the Condenser these exit front, right, back, and top, respectively. A full output stops the next batch.

## Hydraulic Press and Quarry

- **Press:** Connect copper power to the side and Hydraulic Oil to the back. Keep at least one bucket of oil in the tank; it is not consumed per job. Insert a die and the material to press.
- **Quarry:** Build a solid **16×16 platform**. Place the Quarry on the southeast block of the center four, with a walkway for access. Power it from a side, feed oil into the back, then choose **Preview** and reopen the menu to **Arm**. It mines under the platform, collects real drops in 27 slots, and pauses when full.
- **Drill heads:** Iron can mine up through diamond. Diamond adds tungsten. Tungsten runs eligible jobs at twice the speed, not twice the yield.

For the ceramic press die and gas fitting, see [Ores and Recipes](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Ores-and-Recipes).

## Copper power controls and storage

| Device | Installation and behavior |
| --- | --- |
| Copper Battery Gauge | Place rear against battery; reads charge without drawing or passing power. Warning is redstone at 25% or lower and clears at 30%; no battery means no signal. Right-click for charge. |
| Copper Line Meter | Place inline between copper conduits; facing display, amber measures power traveling left and teal traveling right. Right-click exact rates. It measures flow, not battery charge. |
| Copper Power Relay | Connect opposite copper ports. Green means the line is connected, not guaranteed powered. Redstone disconnects it. |
| Copper Backup Transfer Switch | Main input left, backup right, load rear. Teal main, amber backup, red neither. Keep supply lines separate; never bridge them around switch. |
| Copper Load Timer | Inline opposite sides; redstone cuts power. After signal clears, reconnect after a delay. Sneak-right-click with an empty hand to cycle 5/15/30 sec. |
| Copper Power Diode | Place arrow from supply toward load; no power consumed; blocks reverse power. Point toward battery to stop reserve power backfeeding the charging branch. |
| Copper Power Selector | Supply rear, branches left/right. Amber left default; redstone selects teal right. Useful for priority loads. |
| Lithium Reserve Battery | 48,000 copper power units. Assembly Bench: craft four Lithium Reserve Cells and upgrade a Copper Battery; existing gauges and switches work. |

The exact recipes are in [0.9.0 Recipe Reference](/KowboyKreations/industrial-revolution-reborn-issues/wiki/0.9.0-Recipe-Reference). Build lithium cells from Lithium Salt, Copper Plates and Mica Sheets; the circuit uses two Mica Sheets, Copper Wire and Redstone Dust. See [Ores and Recipes](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Ores-and-Recipes) for processing. A typical backup line uses Main → transfer switch LEFT; Reserve Battery → RIGHT; machine → REAR. Use a diode on the charging side if needed. Gauge warning → relay or load timer allows noncritical loads to shed automatically, rather than draining the battery.

## Troubleshooting a stopped machine

Check the correct power network: steam drives shafts; copper conduits are electrical; nuclear conduits are a distinct network. Redstone may deliberately stop a device. Check orientation, compatible fluid in correct input, available output capacity, fuel, and correct machine tier. Read the terminal's copper or nuclear screen for totals, missing ingredients, and live network status.

Next: [Factory Automation and Monitoring](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Factory-Automation-and-Monitoring) and [Nuclear Power and Radiation](/KowboyKreations/industrial-revolution-reborn-issues/wiki/Nuclear-Power-and-Radiation).
