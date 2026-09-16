**The original wiki is only available in Russian and published on Telegram, this is a translated and formatted version to make the mod accessible for more players. All credit goes to [Prosto_chelovechic](https://modrinth.com/user/Prosto_chelovechic).**

***



### Compact Speed Regulator

A rather more compact alternative to Rotation Speed Controller. Takes rotational power from one side and outputs it from the other side with configured speed.


### Compact Speed Changer

Doubles the rotation speed when powered by redstone. Output speed depends on redstone level.


### Compact Speed Changer with Clutch

The same as Compact Speed Changer, but instead output speed multiplier ranges 0x-2x instead of 1x-2x (no rotational power on output if not powered by redstone).


### Smart Speed Doubler

<img width="329" height="328" alt="image" src="https://github.com/user-attachments/assets/d449ba56-5ce9-4e92-85ea-de5c2d857eb5" />

By default only doubles rotation speed on output. Right-clicking the block opens configuration menu where rotation speed multipliers can be modified by scrolling on values. "Main" multiplier applies when the block is not powered by redstone, "top" multiplier applies when the block is powered from the top and vice versa. It is important to note that **bottom multiplier has priority over top multiplier**, meaning if both sides are powered, only bottom multiplier will be applied to output.


### Sequential Gearbox

<img width="190" height="454" alt="image" src="https://github.com/user-attachments/assets/bb1f2534-aa41-4b1f-8e88-c5e8627d2071" />

By default only halfes rotation speed on output. Right-clicking the block opens configuration menu where rotation speed multipliers can be modified, added and removed. Each redstone pulse to the top of the block shifts the gear up and vice versa. **Note that each pulse has to have max redstone level (15).** Unlike Smart Speed Doubler, modifying values of this block in survival requires right-clicking it with a **Gearbox Setting** wrench.


### Rotator

Compact alternative to Clutch + Gearshift contraption. By default it does not output rotational power. When powered with redstone from either side, output rotation direction depends on the side the block is powered from. Powering more than one side makes the rotation direction follow XOR logic (changes rotation direction with each power source added/removed).


### CO2 Scrubber

As the name suggests, expels CO2 gas from [Create: The Factory Must Grow](https://modrinth.com/mod/create-tfmg) engines. It can also be connected to the engine with Fluid Pipes.


### Injector

When applied to a [TFMG](https://modrinth.com/mod/create-tfmg) engine, reduces its fuel consumption by 25%.


### Fuel Injector

When applied to fluid pipes, automatically pumps fuel to [TFMG](https://modrinth.com/mod/create-tfmg) when powered.