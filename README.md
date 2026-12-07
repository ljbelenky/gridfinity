# Gridfinity parts

## Introduction

This is a set of storage parts for the [Gridfinity](https://gridfinity.xyz/) system: a baseplate and two custom bins.

**Thanks to Zack Freedman.** Gridfinity was created by [Zack Freedman](https://www.youtube.com/@ZackFreedman) of Voidstar Lab and released as an open, modular storage system. Many thanks to him for the design and for sharing it so freely, and to the Gridfinity community that has grown around it.

**Fully compatible.** These parts are 100% compatible with standard Gridfinity. They use the standard 42 mm grid, 7 mm height units, foot profile and baseplate cell profile, and the clipper bin has the standard stacking lip. The bins fit any standard Gridfinity baseplate, and standard bins fit this baseplate.

**One change to the grid.** The grid is modified to make it easier to print and to clean. The raised points where walls meet have been removed:
- on the baseplate, where cell walls cross and where they meet the outer wall;
- on the clipper bin, where the stacking lips meet.

These intersections are small, sharp peaks that tend to print poorly. They also trap dust and debris in the corners of each cell; with them removed, the cells are open at the corners and are easier to wipe or blow clean. Bins locate on the sloped sides of the walls, not on the peaks, so removing them doesn't change how parts fit, hold or stack.

## About these files

The parts are modelled in **SolidCraft** (`.sc` files) and are fully parametric. Every size is a named parameter, so a part can be resized by changing its parameters rather than editing its features.

### Baseplate: `baseplate/`

| File | Contents |
|---|---|
| `gridfinity_baseplate.sc` | SolidCraft design: 5 × 3 baseplate with embedded steel plates and screw holes |
| `gridfinity_baseplate.stl` | Mesh for slicers |
| `gridfinity_baseplate.step` | Solid model for other CAD programs |

### Superglue bin: `superglue/`

| File | Contents |
|---|---|
| `superglue_2x2.sc` | SolidCraft design: 2 × 2 bin for four superglue bottles |
| `superglue_2x2.stl` | Mesh for slicers |
| `superglue_2x2.step` | Solid model for other CAD programs |

### Clipper bin: `clippers/`

| File | Contents |
|---|---|
| `clipper_bin.sc` | SolidCraft design: 2 × 4 bin with a traced pocket for wire clippers |
| `clipper_bin.stl` | Mesh for slicers |
| `clipper_bin.step` | Solid model for other CAD programs |

### Shared files

| File | Contents |
|---|---|
| `gridfinity_shared.csv` | Parameters shared by all the designs (see [Shared parameters](#shared-parameters-gridfinity_sharedcsv)) |
| `gridfinity_magnet_pockets.json` | SolidCraft script that adds magnet pockets to a bin |

---

## Common Gridfinity dimensions

| Item | Value |
|---|---|
| Grid pitch | 42 mm |
| Bin clearance | 0.5 mm (a 1-unit bin is 41.5 mm across) |
| Height unit (U) | 7 mm |
| Bin foot | 4.75 mm tall: 0.8 mm chamfer, 1.8 mm straight, 2.15 mm chamfer |
| Baseplate cell profile | 4.65 mm deep: 0.7 mm chamfer, 1.8 mm straight, 2.15 mm chamfer |
| Stacking lip | 1.19 mm chamfer, 1.8 mm straight, 0.76 mm chamfer, seated at z = H |

A bin's body runs from z = 4.75 mm (the top of the feet) to `H + 3.75 mm`, where `H = hu × 7 mm`.

---

## Baseplate: `baseplate/gridfinity_baseplate.sc`

<img src="images/baseplate/baseplate_3x5.png" alt="5 × 3 baseplate showing the cell grid and the cut-outs where the cell walls meet" width="70%">

An N × M baseplate (currently **5 × 3**, 210 × 126 mm) with the standard cell profile on top and an embedded steel plate under every cell, so magnetic bins hold in place.

- **Overall height:** 7.65 mm. That is a 3.0 mm base plus the 4.65 mm cell profile.
- **Corners:** R 5 mm (`plate_R`).
- **Plate pockets:** one enclosed round pocket per cell. See the specification below.
- **Junction cut-outs:** these remove the raised points where the cell walls meet:
  - Every wall crossing, every place an inner wall meets the outer wall, and every outer corner gets the same cut.
  - Each cut is two cylinders of radius 1″ and length ½″, one along X and one along Y. Both touch the cell floor.
  - Each cut also has a ½″ cube, centred ¼″ above the cell floor.
- **Screw holes:** a countersunk through-hole for a #8 flathead screw at every interior wall crossing, for fixing the baseplate to a drawer or bench. See the specification below.
- **Key parameters:** `N`, `M`, `plate_R`, `plate_d`, `plate_t`, `pocket_d`, `plate_headroom`, `pocket_floor`, `pocket_cover`, `screw_d`, `screw_head_d`, `screw_cs_angle`.

Gridfinity has no standard baseplate thickness. Only the 4.65 mm cell profile is fixed, so the 3.0 mm base can be changed without affecting how bins fit.

---

## Superglue bin: `superglue/superglue_2x2.sc`

<img src="images/superglue/superglue_2x2.png" alt="2 × 2 superglue bin with one round and three oval bottle pockets" width="70%">

<img src="images/superglue/superglue.jpeg" alt="Printed 2 × 2 superglue bin in black, holding four superglue bottles" width="40%">

A **2 × 2, 4U** bin (83.5 × 83.5 × 31.75 mm) that holds four superglue bottles: one round and three oval.

- **Round pocket:** `round_d` = 1.5″ + 1 mm (39.1 mm), in the top-left quarter.
- **Oval pockets:** three ovals of `oval_a` × `oval_b` = 1⅞″ + 1 mm by 1⅛″ + 1 mm (48.6 × 29.6 mm), tilted 45° (`oval_ang`). One is top-right and two are along the bottom.
- **Pocket placement:** each pocket's centre is `pocket_off` = 19.9 mm from the bin centre in both X and Y.
- **Walls:** at least 2.2 mm between pockets and to the outside.
- **Pocket floor:** at `floor_z` = 7.75 mm, which leaves plastic above the magnets.
- **Top edges:** chamfered, including the pocket rims.
- **Magnets:** the standard magnet pocket in each of the 4 feet. See below.
- **Volume:** about 102,831 mm³.

The pockets were enlarged by 1 mm because the bottles were a tight fit.

This design does not yet import `gridfinity_shared.csv`.

---

## Clipper bin: `clippers/clipper_bin.sc`

<img src="images/clippers/clippers_2x4.png" alt="2 × 4 clipper bin with the traced clipper pocket, finger trough and interior lips" width="70%">

<img src="images/clippers/clippers.jpeg" alt="The wire clippers the bin was designed for, next to a dial caliper on grid paper" width="70%">

A **2 × 4, 4U** bin (83.5 × 167.5 × 31.75 mm) with a pocket shaped to a pair of wire clippers.

- **Clipper pocket:**
  - **Source:** traced from a scan of a pen outline of the clippers on 5 mm dot-grid paper, scaled from the dots.
  - **Shape:** straightened, made symmetrical and smoothed, then drawn as a symmetric spline. It measures about 77 × 128 mm.
  - **Depth:** sized for clippers 19/32″ (15.1 mm) thick (`tool_t`). The pocket floor is at `floor_z = H − tool_gap − tool_t`, so the clippers sit 2 mm (`tool_gap`) below the lip seat and bins can stack on top.
- **Finger trough:** a cylinder of radius 15 mm (`scoop_r`) running across the bin at `scoop_y` = −64 mm, for lifting the clippers out.
- **Stacking lip:** a standard Gridfinity lip.
  - It is split into one socket per cell, so the flat areas also get interior lips.
- **Junction cut-outs:** the same cylinder pairs and cubes as the baseplate, at every lip junction and outer corner, measured from the lip seat (z = H).
- **Magnets:** the standard magnet pocket in each of the 8 feet. See below.
- **Volume:** about 278,886 mm³.

---

## Pocket and screw hole specifications

> **Magnets and plates are optional.** The bins and baseplate work without them; bins just sit in the baseplate by gravity. Choose the support setting in your slicer to match:
>
> | Using magnets and plates? | Slicer support setting | Why |
> |---|---|---|
> | Yes | **Supports on build plate only** | Keeps support material out of the sealed pockets so the magnets and plates fit. Add the print pauses described below. |
> | No | **Supports everywhere** | Fills the empty pockets with support so the layers above them have something to print on. No pauses needed. |

### Magnet pockets (bins)

Every bin foot has a sealed cavity for a disc magnet. There is no hole in the bottom: the magnet is dropped in during a print pause and printed over.

#### The magnets

- **Type:** round disc magnets, 31/64″ (12.3 mm) in diameter and 1/8″ (3.2 mm) thick.
- **Source:** [Amazon B098WP6V4B](https://www.amazon.com/dp/B098WP6V4B).
- **Quantity:** one per foot, so a 2 × 2 bin needs 4 and a 2 × 4 bin needs 8.
- **Fit:** the ½″ pocket leaves about 0.2 mm of clearance around the magnet, and the 3/16″ pocket leaves 1/16″ (1.6 mm) above it, so the magnet drops in loosely and the layers printed over it don't catch it.
- **Polarity:** the baseplate holds steel plates, not magnets, so the magnets can go in either way up.
- **If you use different magnets:** change `magnet_pocket_d` and `magnet_pocket_h` in `gridfinity_shared.csv` and import it into each bin. Check that the pocket top stays below the bin floor, and move the print pause to the new pocket top.

#### The pocket

| Item | Value |
|---|---|
| Magnet | 31/64″ diameter × 1/8″ thick disc |
| Pocket diameter (`magnet_pocket_d`) | 1/2″ (12.7 mm) |
| Pocket height (`magnet_pocket_h`) | 3/16″ (4.76 mm) |
| Pocket bottom (`magnet_pocket_z`) | 1/16″ (1.59 mm) above the bin bottom |
| Pocket top | 1/4″ (6.35 mm) above the bin bottom |
| Position | Centred on each foot |

**Printing:** add a pause at **z = 6.35 mm**, insert the magnets, then resume.

- Keep the bin floor (or any pocket floor) well above 6.35 mm, ideally with at least 1 mm of plastic over the magnets.
- `gridfinity_magnet_pockets.json` adds these pockets to any bin that has the parameters `gx`, `gy` and `pitch`.

### Steel plate pockets (baseplate)

Every baseplate cell has a sealed round cavity holding a thin steel disc. The bin magnets are attracted to it.

#### The plates

- **Type:** thin round steel discs, 1.3″ (33 mm) in diameter and 0.3 mm thick.
- **Source:** [Amazon B0H6LXB6Y2](https://www.amazon.com/dp/B0H6LXB6Y2).
- **Quantity:** one per cell, so a 5 × 3 baseplate needs 15.
- **Why steel plates:** the plates aren't magnets, so the bin magnets' polarity doesn't matter, and bins can go in any cell in any orientation.
- **Why thin:** a 0.3 mm plate needs only a 1.4 mm pocket, which keeps the baseplate thin.
- **If you use different plates:** measure them and set `pocket_d` to the pocket diameter you want, and `plate_t` to their thickness. A thicker plate makes the baseplate taller. To keep the height the same, reduce `pocket_floor` or `pocket_cover` by the same amount.

#### The pocket

| Item | Parameter | Value |
|---|---|---|
| Plate | `plate_d` × `plate_t` | 1.3″ (33.02 mm) diameter × 0.3 mm thick |
| Pocket diameter | `pocket_d` | 1 13/32″ (35.72 mm) |
| Radial clearance | `plate_clr = (pocket_d − plate_d)/2` | 1.35 mm |
| Headroom above plate | `plate_headroom` | 1.1 mm |
| Pocket height | `pocket_h = plate_t + plate_headroom` | 1.4 mm |
| Material below pocket | `pocket_floor` | 0.7 mm |
| Material above pocket | `pocket_cover` | 0.9 mm |
| Base thickness | `base_t = pocket_floor + pocket_h + pocket_cover` | 3.0 mm |
| Position | | Centred on each cell |

**Printing:** add a pause at **z = 2.1 mm**, the top of the pocket. Drop a plate into each pocket, then resume.

### Screw holes (baseplate)

The baseplate can be screwed down to a drawer or bench through countersunk holes at the interior wall crossings. The screws are optional.

| Item | Parameter | Value |
|---|---|---|
| Screw | | #8 flathead |
| Clearance hole | `screw_d` | 4.5 mm diameter, all the way through |
| Countersink | `screw_head_d` | 9 mm diameter at the cell floor |
| Countersink angle | `screw_cs_angle` | 82° (US standard) |
| Position | | Each interior wall crossing |
| Quantity | `(N − 1) × (M − 1)` | 8 on a 5 × 3 baseplate |

- The screw heads sit flush with or just below the cell floor, so they don't get in the way of the bins.
- The countersinks open upward, so the holes print without supports.

---

## Shared parameters: `gridfinity_shared.csv`

SolidCraft has no live global parameters, so values common to several parts are kept in `gridfinity_shared.csv`:

- `pitch` and `clr`
- `notch_R`, `notch_len`, `block_size` and `block_z` (the junction cut-outs)
- `magnet_pocket_d`, `magnet_pocket_h` and `magnet_pocket_z`

**To change a shared value:**
1. Edit the CSV.
2. Import it into each design with **Parameters › Import** (`parameters.import`). This updates the matching parameters, adds any that are missing, and rebuilds the design.
3. Save each design.

The import copies the values; it does not link them. A design keeps its old values until the CSV is imported again.

**Current state:**
- `gridfinity_baseplate.sc` and `clipper_bin.sc` import the CSV.
- `superglue_2x2.sc` does not yet.
- Grid sizes stay in each design: `N` and `M` for the baseplate, `gx` and `gy` for bins.
