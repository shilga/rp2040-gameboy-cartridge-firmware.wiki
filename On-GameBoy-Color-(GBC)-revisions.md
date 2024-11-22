It got known that the cartridge has issues in double speed mode of the Game Boy Color (GBC). This effects a considerable amount of Color ROMs. A typical example is LSDJ which uses this mode on GBC to have more features. The ROM just crashes upon loading. The good thing is that this does not effect the most popular ROMs (the Po..mon games) as they do not use this mode.

After some initial investigation it's not sure if that ever can be fixed. It's unsure if this is because of a glitch in the CPU itself, or that it just samples the ROM data differently. Therefor it's a good idea to check your GBC revision before considering using the Croco Cartridge.

On can see the the the mainboard revision under the GND pin of the batteries. Use this photo as example, it shows a mainboard rev 4:
![image](https://github.com/user-attachments/assets/392a6a50-4ded-403c-8467-331317addeca)

Compatibility table:
| Mainboard Rev  | CPU Rev | DS mode compatible |
| -------------  | ------- | ------------------ |
| 01 or none     | A       | no (not tested)    |
| 02             | B       | no                 |
| 03             | C       | no                 |
| 04             | C or D  | probably (only with CPU D ) |
| 05             | D       | yes                |
| 06             | E       | yes                |

ROMs that work both and GBC and DMG can be patched to run in DMG mode only which would make them run on the Croco Cartridge. There might be a feature some day to patch those ROMs on the cartridge itself.