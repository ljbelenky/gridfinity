# Gridfinity parts

## Introduction

This is a set of storage parts for the [Gridfinity](https://gridfinity.xyz/) system: two baseplates (the original and a newer "arched" version) and three custom bins.

**Thanks to Zack Freedman.** Gridfinity was created by [Zack Freedman](https://www.youtube.com/@ZackFreedman) of Voidstar Lab and released as an open, modular storage system. Many thanks to him for the design and for sharing it so freely, and to the Gridfinity community that has grown around it.

**Fully compatible.** These parts are 100% compatible with standard Gridfinity. They use the standard 42 mm grid, 7 mm height units, foot profile and baseplate cell profile, and the clipper bin has the standard stacking lip. The screwdriver bin has no lip, because the screwdriver stands above its rim. The bins fit any standard Gridfinity baseplate, and standard bins fit these baseplates.

**One change to the grid.** The grid is modified to make it easier to print and to clean. The raised points where walls meet have been removed:
- on the baseplates, where cell walls cross, where they meet the outer wall, and at the outer corners;
- on the clipper bin, where the stacking lips meet.

These intersections are small, sharp peaks that tend to print poorly. They also trap dust and debris in the corners of each cell; with them removed, the cells are open at the corners and are easier to wipe or blow clean. Bins locate on the sloped sides of the walls, not on the peaks, so removing them doesn't change how parts fit, hold or stack.

There are two ways of doing this:
- **Arched walls** (the arched baseplate and the clipper bin): a cube is cut away at every crossing, leaving a short piece of full-height wall in the middle of each cell edge (`wall_keep`, 1/4″). Each end of that piece then slopes smoothly down to the floor, like a low arch. See [Arched walls](#arched-walls).
- **Cylinder and cube cut-outs** (the original baseplate): a pair of 1″-radius cylinders and a ½″ cube at every crossing.

## About these files

The parts are modelled in **SolidCraft** (`.sc` files) and are fully parametric. Every size is a named parameter, so a part can be resized by changing its parameters rather than editing its features.

### Baseplate: `baseplate/`

| File | Contents |
|---|---|
| `gridfinity_baseplate.sc` | SolidCraft design: 5 × 3 baseplate with embedded steel plates and screw holes |
| `gridfinity_baseplate.stl` | Mesh for slicers |
| `gridfinity_baseplate.step` | Solid model for other CAD programs |

### Arched baseplate: `arched_baseplate/`

| File | Contents |
|---|---|
| `arched_baseplate_5x3.sc` | SolidCraft design: 5 × 3 baseplate with arched walls, embedded steel plates and screw holes |
| `arched_baseplate_5x3.stl` | Mesh for slicers |
| `arched_baseplate_5x3.step` | Solid model for other CAD programs |

`baseplate_2x2/` holds the first 2 × 2 prototype of this design. Its wall ends were built a different way and don't follow a change of grid size, so use `arched_baseplate_5x3.sc` as the starting point for new sizes.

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

### Screwdriver bin: `screwdriver/`

| File | Contents |
|---|---|
| `screwdriver_bin.sc` | SolidCraft design: 2 × 5, 5U bin for a Kobalt 4V screwdriver, its bits and a bit extension |
| `screwdriver_bin.stl` | Mesh for slicers |
| `screwdriver_bin.step` | Solid model for other CAD programs |

### Screw bins: `screw_bins/`

| File | Contents |
|---|---|
| `screw_bin_1x2.sc` | SolidCraft design: 1 × 2, 5U open bin for screws, with a scoop at one end |
| `screw_bin_1x2.stl` | Mesh for slicers |
| `screw_bin_1x2.step` | Solid model for other CAD programs |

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
| Bin foot | 4.75 mm tall, from the bottom up: 0.8 mm chamfer, 1.8 mm straight, 2.15 mm chamfer |
| Baseplate cell profile | 4.65 mm deep, from the bottom up: 0.7 mm chamfer, 1.8 mm straight, 2.15 mm chamfer |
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

> **Known issue:** this baseplate's cell profile is upside down. It has the 0.7 mm chamfer at the top and the 2.15 mm chamfer at the bottom, the reverse of the standard. The arched baseplate below has the profile the right way up.

---

## Arched baseplate: `arched_baseplate/arched_baseplate_5x3.sc`

An N × M baseplate (currently **5 × 3**, 210 × 126 mm) with the standard cell profile, the same embedded steel plates and screw holes as the original baseplate, and [arched walls](#arched-walls) in place of the cylinder and cube cut-outs.

- **Overall height:** 7.65 mm: a 3.0 mm base (`base_t`) plus the 4.65 mm cell profile.
- **Cell profile:** the standard one, from the bottom up: 0.7 mm chamfer (`h_low`), 1.8 mm straight (`h_mid`), 2.15 mm chamfer (`h_top`). Each cell is 42 mm across at the top with 4 mm corners (`cell_R`), the same radius as the outer corners.
- **Plate pockets:** one enclosed pocket per cell, the same as the original baseplate. See [Steel plate pockets](#steel-plate-pockets-baseplate).
- **Walls:** arched, with 1/4″ (`wall_keep`) of full-height wall in the middle of each cell edge. The wall ends slope down to the 3.0 mm floor over about 12 mm.
- **Screw holes:** the same #8 countersunk holes at the interior crossings. See [Screw holes](#screw-holes-baseplate).
- **Key parameters:** `N`, `M`, `cell_R`, `h_low`, `h_mid`, `h_top`, `wall_keep`, `end_drop`, plus the plate pocket and screw hole parameters.
- **Volume:** about 67,000 mm³.

---

## Arched walls

Used on the arched baseplate and on the clipper bin's stacking lip. The steps are the same on both; only the wall profile and the floor it sits on differ.

1. **Crossing cut-outs** (`CrossCut`, `CrossCuts`): a cube of side `cross_cut = pitch − wall_keep` is centred on every crossing, including where inner walls meet the outer wall and at the outer corners. It removes all the wall above the floor (the baseplate's cell floor, or the bin's lip seat at z = H). That leaves `wall_keep` of full-height wall in the middle of each cell edge.
2. **Sloped ends** (`WallEnd…` on the baseplate, `LipEnd…` on the bin): the wall's own cross-section is revolved about a horizontal axis that runs across the wall end, `end_drop` (1/2″) below the floor. The revolve stops at `end_angle = acos(end_drop / (end_drop + wall height))`, the angle at which the top of the wall reaches the floor, so each end curves smoothly down to it.
3. **Trim** (`OutlineTrim` on the baseplate, `LipTrim` on the bin): the same two-sided cross-section is used for the outer walls, so anything that falls outside the part's outline is cut away.

There is one sloped-end feature for each direction a wall end can face (−X, +X, −Y, +Y), each repeated across the grid. They follow the grid size, `wall_keep` and `end_drop`. A lower axis (larger `end_drop`) gives a longer, gentler slope.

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
- **Lip junctions:** [arched](#arched-walls). Every lip crossing and outer corner is cut away down to the lip seat (z = H), leaving 1/4″ (`wall_keep`) of full-height lip in the middle of each cell edge. Each lip end slopes down to the seat over about 10.5 mm. These features come before the finger trough and the clipper pocket in the timeline, so the pocket and trough still cut cleanly through the lip.
- **Magnets:** the standard magnet pocket in each of the 8 feet. See below.
- **Volume:** about 278,173 mm³.

---

## Screwdriver bin: `screwdriver/screwdriver_bin.sc`

A **2 × 5, 5U** bin (83.5 × 209.5 × 35 mm) for a Kobalt 4V handheld electric screwdriver, with a shelf for bits and a bit extension. It has no stacking lip and isn't meant to have bins stacked on it.

- **Screwdriver pocket:**
  - **Shape:** taken from a STEP model of the screwdriver: a 152 mm body (42 mm across the handle, 34 mm across the nose) plus the driver's fixed 13/16″ (20.6 mm) extension, 172 mm in all. The lower half is the screwdriver's own round shape; above its centre line the walls go straight up, so it drops in from above. The outline's tightest inside bends are eased to at least 1.5 mm radius so the rim can be rounded, which only adds clearance (up to 0.5 mm at the step behind the nose).
  - **Clearance:** 0.75 mm all round (`tool_clr`). A check against the STEP model shows at least 0.73 mm everywhere.
  - **Depth:** the bottom of the pocket is 10.5 mm above the bin bottom (`tool_floor`). The handle stands about 18 mm above the 35 mm rim, so it's easy to grab.
  - **Position:** along one long side, with 2.5 mm walls (`tool_wall`).
- **Finger trough:** a 30 mm wide slot with a round bottom (radius 15 mm, `scoop_r`) across the bin under the handle (`scoop_y`). It runs from the screwdriver's centre line across the bit shelf to the outer wall. The trough goes down to 7.95 mm above the bin bottom (`scoop_floor`), 1.6 mm above the magnets and below the screwdriver. There's no wall between it and the pocket, so you can get your fingers right under the handle and lift it out. Where the trough cuts through the wall between the pocket and the bit shelf, the wall's four corners are rounded 1 mm (`wall_r`).
- **Bit shelf:** a recessed shelf along the other long side, 20 mm above the bin bottom (`shelf_z`), low enough that 25 mm bits stay 2 mm (`tool_gap`) below the rim.
  - **Bit holes:** 12 holes for 1/4″ hex bits, in 3 columns of 4 (`bit_rows`), 7.8 mm across (`bit_d`) and 12 mm deep (`bit_depth`). The middle column is offset half a row (5 mm) toward the finger trough, so the holes are staggered and there's 3.45 mm of plastic between diagonal neighbours. The end row is 6 mm (`bit_margin`) from the end of the shelf. Across the shelf the holes are spaced 10.08 mm apart (`bit_pitch`), leaving the same 2.3 mm of plastic at each side as between holes. Each hole has a 0.8 mm lead-in chamfer (`bit_cham`), and the hole bottoms are 1.65 mm above the magnets.
  - **Extension cradle:** a half-round channel 18 mm wide and 72 mm long (`ext_r`, `ext_len`) for a spare bit extension up to 16.5 mm across.
- **Rim:** all the top edges are rounded 0.8 mm (`rim_r`). That's the largest round that fits where the shelf's square ends come within 2 mm of the bin's rounded corners.
- **Magnets:** the same as the clipper bin, with a magnet in each of the 10 feet.
- **Volume:** about 348,116 mm³.

---

## Screw bins: `screw_bins/`

Open bins for loose screws. Every screw bin follows the **screw bin standard** below; size and height can vary.

### Screw bin standard

- **Stacking lip:** a standard Gridfinity lip with [arched](#arched-walls) junctions, as on the clipper and pliers bins.
- **Magnets:** the standard magnet pocket in every foot. See [Magnet pockets](#magnet-pockets-bins).
- **Cavity:** one open compartment. The walls are 2.66 mm (`wall_t`), so they line up with the inner edge of the lip at the lip seat. The lip between cells is cut away, so the whole bin is one space.
- **Floor:** 7.55 mm above the bin bottom (`floor_z`, 2.55 mm above the foot tops), which leaves 1.2 mm of plastic over the magnet pockets.
- **Scoop fillet:** the bottom inside edge of the front wall (the −Y end) is rounded with a **20 mm radius** fillet, so screws can be slid up and out with a finger. Only that one edge is rounded; the other floor edges stay square.

### 1 × 2 screw bin: `screw_bins/screw_bin_1x2.sc`

A **1 × 2, 5U** bin (41.5 × 83.5 × 38.75 mm, lip included), the same height as the pliers bin.

- **Magnets:** 2, one in each foot.
- **Key parameters:** `gx`, `gy`, `hu`, `wall_t`, `floor_z`, plus the shared lip and magnet parameters.
- **Volume:** about 43,242 mm³.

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
- **Quantity:** one per foot, so a 1 × 2 bin (screw bin) needs 2, a 2 × 2 bin needs 4, a 2 × 4 bin (clipper) needs 8 and a 2 × 5 bin (screwdriver) needs 10.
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
- `wall_keep` and `end_drop` (the [arched walls](#arched-walls))
- `notch_R`, `notch_len`, `block_size` and `block_z` (the cylinder and cube cut-outs, now used only by the original baseplate)
- `magnet_pocket_d`, `magnet_pocket_h` and `magnet_pocket_z`

**To change a shared value:**
1. Edit the CSV.
2. Import it into each design with **Parameters › Import** (`parameters.import`). This updates the matching parameters, adds any that are missing, and rebuilds the design.
3. Save each design.

The import copies the values; it does not link them. A design keeps its old values until the CSV is imported again.

**Current state:**
- `gridfinity_baseplate.sc`, `clipper_bin.sc`, `screwdriver_bin.sc` and `screw_bin_1x2.sc` import the CSV.
- `arched_baseplate_5x3.sc` imported it before `wall_keep` and `end_drop` were added, so it has its own copies of those two (with the same values). Import the CSV again to bring them under the shared file.
- `superglue_2x2.sc` does not yet.
- Grid sizes stay in each design: `N` and `M` for the baseplate, `gx` and `gy` for bins.
