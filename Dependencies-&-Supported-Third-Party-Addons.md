The SDHI Service Module System parts pack derives some of its functionality from certain utilities plugins, while also providing support for others. Ensure that you have the latest version of all dependencies before installing and using this pack.

### Dependencies

These add-ons are mandatory - without them, many parts will not work properly.

* **AnimatedDecouplers plugin (Starwaster)** - _[Info](https://github.com/Starwaster/AnimatedDecouplers) / Download ([32-bit](https://github.com/Starwaster/AnimatedDecouplers/raw/master/AnimatedDecouplers.zip), [64-bit](https://github.com/Starwaster/AnimatedDecouplers/raw/X64/AnimatedDecouplers.x64.zip))_<br>
Required for the Service Module and Avionics Ring umbilicals that animate when the Command Pod is decoupled

* **Firespitter plugin (Snjo)** - _[Info](http://snjo.github.io/) / [Download](https://github.com/snjo/Firespitter/releases/)_<br>
Required for IACBM docking port guidance fin and Pod Boost Protective Cover crew hatch animations

* **Klockheed Martian Special Parts plugin (dtobi)** - _[Info](http://forum.kerbalspaceprogram.com/threads/84224-Klockheed-Martian-Special-Parts-27-June-2014-Development-thread) / [KM Main Utilities Library Plugin Download](https://www.dropbox.com/sh/r93q90vpbeavoye/AAC1gKQ7mSXkt-P8cQkVGShda/KSP/Klockheed_Martian) + [KM Special Plugin Download](https://www.dropbox.com/sh/r93q90vpbeavoye/AAAXBsiKOUvP-Ft94Vv2Fi4Ga/KSP/Klockheed_Martian_Special)_<br>
Required for the Heat Shield's self-inflating floatation collar
  * **NOTE: Due to the unusual way dtobi is packaging / distributing his plugins, you must download both in order for the floatation collar feature to work; you can just keep the plugins and safely delete his parts / sounds, as SDHI provides its own local copies of the inflation / deflation audio files**
<br><br>
* **ModuleManager plugin (sarbian)** - _[Info & Download](http://forum.kerbalspaceprogram.com/threads/55219-Module-Manager-2-2-0-%28July-18%29)_<br>
Required for applying patches that modify stock parts to make them work with the Service Module pack

* **RealChute plugin (stupid_chris)** - _[Info & Download](http://forum.kerbalspaceprogram.com/threads/57988-0-24-x-RealChute-Parachute-Systems-Fixed-Seriously-v1-2-2-2-22-07-142)_<br>
Required for the docking ports to properly deploy the sequenced drogue-mains parachute system


### Supported Third Party Add-ons

These add-ons are highly recommended but otherwise optional - if they are installed along with this parts pack, certain additional features may become available.

* **Deadly Reentry Continued plugin (NathanKell)** - _[Info](http://forum.kerbalspaceprogram.com/threads/54954-0-23-5-Deadly-Reentry-Continued-v4-7-5-5-14) / [Download](https://github.com/NathanKell/DeadlyReentry/releases)_<br>
If installed, the SDHI Heat Shield will protect the Mk1-2 Pod from the heat and stresses of atmospheric reentry; most other Service Module components will also consistently be burned up when deorbited

* **Ferram Aerospace Research plugin (ferram4)** - _[Info](http://forum.kerbalspaceprogram.com/threads/20451-0-24-2-Ferram-Aerospace-Research-v0-14-1-1-7-25-14) / [Download](https://github.com/ferram4/Ferram-Aerospace-Research/releases/)_<br>
If installed, the Boost Protective Cover and Service Module Fairings will properly shield other components from aerodynamic stresses experienced during launch, reducing drag and making your rockets more efficient at getting into orbit<br>
  * **NOTE: When first installing FAR and/or SDHI, you *must* delete _CustomFARPartClassification.cfg_ from your _GameData\FerramAerospaceResearch\_ folder in order for FAR to properly rebuild its part classification definitions to include the SDHI parts**)
<br><br>
* **HotRockets! plugin (Nazari1382)** - _[Info & Download](http://forum.kerbalspaceprogram.com/threads/65754-HotRockets!-Particle-FX-Replacement-Tutorial)_<br>
If installed, the LV-909 variant included in the Service Module pack will display improved particle effects in its exhaust

* **Node Resizer plugin (Starwaster)** - _[Info](https://github.com/Starwaster/NodeResizer) / [Download] (https://github.com/Starwaster/NodeResizer/raw/master/ReleaseFiles/NodeResizer.Release.zip)_<br>
If installed, will allow easier attachment of Avionics Ring part variant to heat shield in the VAB/SPH editor scenes

* **TAC Life Support plugin (TaranisElsu)** - _[Info](http://forum.kerbalspaceprogram.com/threads/40667-0-23-0-23-5-WIP-TAC-Life-Support-0-8-22Dec) / [Download](https://github.com/taraniselsu/TacLifeSupport/releases)_<br>
If installed, will add a total of Kerbin eight day's worth of life support provisions to the Mk1-2 Pod and Service Module, plus Carbon Extractors and Water Filters

* **Ship Manifest plugin (Papa_Joe)** - _[Info](http://forum.kerbalspaceprogram.com/threads/62270-0-23-5-Ship-Manifest-%28Crew-Science-Resources%29-v0-23-5-3-2-2-2-May-14) / [Download](https://github.com/PapaJoesSoup/ShipManifest/releases)_ and **Connected Living Spaces API plugin (codepoet)** - _[Info](http://forum.kerbalspaceprogram.com/threads/70161-0-23-5-Connected-Living-Space-%28API%29-v1-0-4-1-%288th-May-2014%29) / [Download](https://github.com/codepoetpbowden/ConnectedLivingSpace/releases/)_<br>
If installed, crew can be transferred between vessels that use the parachute-equipped docking ports included in the Service Module pack