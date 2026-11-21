# FAQ

## The Membrane

**What is it made from?**
Pulverized commercial ion exchange resin (the kind used in water softeners) dispersed in a PVC or CPVC binder, cast from solvent into a film. Cation resin makes a cation exchange membrane; anion resin makes an anion exchange membrane.

**Why is it so cheap?**
The resin is already functionalized, so the expensive chemistry (sulfonation or amination of a polymer backbone) is skipped entirely. The rest is commodity plastic and solvent. Under $1 per square foot versus roughly $100 per sheet commercially.

**How durable is it?**
No membrane failure has been observed in about a year of use in various batch processes in harsh acidic mining conditions, using hand-cast sheets 2 to 4 mm thick. PVC and CPVC are chemically resistant matrices, and the membrane is watertight when properly cast.

**Cation vs anion membrane?**
A cation exchange membrane passes positive ions and blocks negative ones. An anion exchange membrane does the opposite. Cell designs use one or both to control where ions go.

**Has anyone else made it?**
Yes. At least four builders have done it on video: PushingButtons (March 2026), Neptunium (May 2026), NightHawkInLight (June 2026) and Hyperspace Pirate (November 2026) each built the membrane from the published recipe and tested it in an electrolysis cell, with acid forming at the anode side and base at the cathode side. NightHawkInLight made anion membranes as well. Hyperspace Pirate used materials supplied by Rowow LLC and ran the membrane in a sodium sulfate cell to make acid and base for CO2 capture. Links, methods and timestamps are in the [build log](https://github.com/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane/blob/main/BUILDS.md). None of these builds measured ion exchange capacity, resistance or permselectivity, so independent numbers for those are still open.

**Can I buy one instead of making it?**
Yes, membranes and cells are available at [rowow.net](https://rowow.net) when in stock.

**Can it produce acids and bases?**
Yes, membrane electrolysis can split salts into acid and base streams, related to industrial chlor-alkali chemistry. This generates hazardous gases; only do it with proper ventilation and monitoring.

## SEM TECH

**What is SEM TECH?**
Salt Electro Mining Technology: an open-source electrochemical platform that uses saltwater chemistry, electricity, and these membranes to extract, separate, and refine metals from ores, e-waste, tailings, and waste streams, with acid regenerated in the cell during batch runs.

**Does it actually work?**
Proof of function is demonstrated publicly at lab and prototype scale, including a working divided cell and processing of real mining materials. See the [Proof of Function video](https://www.youtube.com/@Rowow).

**Can it process e-waste?**
Yes, e-waste is a major target application: copper, gold, silver, palladium, nickel, tin, and rare earths from circuit boards and scrap.

**Can it clean contaminated water or tailings?**
Environmental remediation is one of the most promising applications: extracting heavy metals from contaminated material instead of just burying it. Performance depends on the specific contaminant profile and site.

**Can I run it at hobby scale?**
The components are accessible and the system scales down, but this is not casual chemistry. Even small cells produce chlorine and hydrogen. Read the [Safety page](safety.html) first.

## Contributing

**I built one. What now?**
[Report your build](https://github.com/Rowow-LLC/Open-sourced-off-the-shelf-ion-exchange-membrane/issues/new?template=build-report.yml). Working or not, the data helps.

**Can I use this commercially?**
Yes. The design files are published under CERN-OHL-S v2, which allows commercial use as long as you share your design source under the same license. The pending patent application is proposed for release under the draft Open Technology Charter and draft Patent Non-Assertion Pledge, which are not yet in effect.
