# Roller Support Bracket Assembly

3D mechanical assembly of a flanged roller mounted on ribbed support brackets in **SolidWorks 2021**.

![Roller Support Bracket Assembly](roller-bracket.jpg)

## Assembly Components
- Base mounting plate with stepped bosses (`Part1` — fixed base)
- Twin ribbed upright support brackets (`Part2`, `Part3`)
- Flanged roller / wheel and axle shaft (`Part4`, `Part5`)
- Locating bushings and collars (`Part6`)

## Part Modelling Details
- **Support Brackets:** Extruded upright webs with triangular stiffening ribs
- **Flanged Roller:** Symmetric `Revolve` profile for wheel rim, web, and hub
- **Base & Bosses:** Stepped cylindrical mounting bosses and through-bores

## Assembly Details
- Multi-part assembly (9 component instances)
- `Concentric` and `Coincident` mates aligning axle, roller, and bracket bores
- `LocalLPattern1` and `LocalLPattern2` linear component patterns for repeated brackets and mounting bosses
- Units: MMGS

## Surface & Detailing
- Revolved wheel rim/hub profile with smooth web transitions
- Filleted bracket corners and stepped boss chamfers
