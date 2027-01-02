# Printable design trials

## VOLTRA 1 Mountain Peak V1 — three-piece print plate

[Download the smooth halves and Mountain Peak nut together](Mountain-V1-Plate.stl)

STL readback confirmed three closed, consistently wound meshes and 907,680 triangles. Verified 432 peaks. The S2 shell meshes and internal thread coordinates are unchanged. Use mm at 100% in the supplied orientation, with mesh simplification off. Check thread engagement by hand before fitting.

[Same-scale comparison](Mountain-V1.jpg) · [Three-piece assembly STEP](Mountain-V1.step)

Fine camera-lens-style knurl with six staggered rows of 72 solid peaks and smooth edge bands. Approximately 0.47 mm nominal relief on a 9.5 mm wide collar. Spacing and relief are design choices based on the photo. The smooth L3.3 shell halves and female thread surface are unchanged. The lower comparison ring is the earlier Volcano V1 and is excluded from the STEP.

Reopened as three valid CAD solids. Physical grip, printed detail and fit are untested. This alternative leaves the existing STL options and Volcano V1 available.

## VOLTRA 1 volcano knurl V1 CAD review

[Assembly and collar preview](Volcano-V1.jpg) · [Three-piece STEP assembly](Volcano-V1.step)

Optional collar concept for the smooth L3.3 shell. The two halves and internal thread use the original smooth CAD surfaces. Three staggered rows of 36 recessed diamond peaks wrap around the 9.5 mm collar. The preview shows the same collar twice to expose the thread. The STEP reopened with three valid solids. Physical fit, grip and FDM reproduction of the small recesses have not been tested. This CAD review leaves the S2 and S3 print files current.

## VOLTRA 1 left skull cover — V26 blended frame

[Download V26 STL](Voltra-Left-Skull-V26-Full-Frame.stl) · [Compare V25 and V26](V26-Button.png)

V26 supersedes V25. The rebuilt 4.5 mm screen rail shares its boundary vertices with the original V24 frame. The button window retains its central clearance with approximately 1.16 mm radii at the two new corners. Print in mm at 100% in the supplied orientation. Verified one closed manifold body with 263,152 triangles and an exact triangle-coordinate match on STL readback. Physical finish, button travel and indicator visibility remain untested.

## VOLTRA 1 left skull cover — V25 full screen frame (superseded by V26)

[Print STL](Voltra-Left-Skull-V25-Full-Frame.stl) · [V24 and V25 comparison](V25-Button.png)

Based on the supplied V24 STL. A 4.5 mm wide strip follows the screen edge across the old notch, leaving a separate power button opening. Retains the V24 print orientation and scale in mm. V24 remains the open-notch alternative. STL readback returned one closed manifold solid with 240,452 triangles. Physical button access and indicator visibility remain untested. Check that the frame clears the button before use.

## VOLTRA 1 smooth locking shell — S3 four-piece option

[Download both halves and both locking collars on one plate](Smooth-S3-L33-Four-Piece.stl)

S3 adds a smooth 53.2 mm diameter, 9.5 mm tall collar with the same internal thread as the knurled collar. Install either collar. S2 remains available for printing the three original parts alone. The TPU sleeve is unchanged.

STL readback confirmed four closed, consistently wound components and the original three S2 meshes unchanged. Print at 100% in mm as oriented. Skip simplification if prompted for the 1,353,504 triangles. The smooth collar has not been physically tested. Check engagement by hand off the machine. Cosmetic cover only.

## VOLTRA 1 smooth covers — S2 revised meshes

[TPU sleeve](Smooth-S2-V9A.stl) · [Both rigid halves and knurled collar on one plate](Smooth-S2-L33-Plate.stl)

S2 supersedes both S1 STLs. Regular rows sampled from the approved surfaces reduce visible faceting. The collar uses the original L3.3 knurl mesh. Across outward-facing triangles between 16 and 35 mm above the bed and over 4 mm away from the split plane, the longest measured edge dropped from 1.69 to 0.28 mm on TPU and from 3.55 to 0.48 mm on the rigid halves.

STL readback confirmed closed, consistently oriented meshes with no degenerate triangles. TPU has one component and 720,000 triangles. The plate has three components and 907,680 triangles. Heights remain 35.90 and 37.15 mm. Print at 100% in mm as oriented, large ends down, collar flat. Skip mesh simplification. Preview threads and key ramps before printing. Physical fit, finish and support-free printing remain untested on S2. Covers are cosmetic and carry no load.

## VOLTRA 1 smooth covers — S1 CAD reference and superseded STLs

[TPU sleeve STL](Smooth-S1-V9A.stl) · [Rigid shell plate STL including both halves and knurled collar](Smooth-S1-L33-Plate.stl)

Print at 100% in mm as oriented, wide openings down and collar flat. STL readback verified one closed component for TPU and three for the rigid plate, with consistent winding and no open edges. Check the sliced threads and ramps before printing.

[Side-by-side renders](Smooth-S1.jpg) · [Smooth V9A sleeve STEP](Smooth-V9A.step) · [Smooth L3.3 shell and collar STEP](Smooth-L33.step) · [Both STEP and FreeCAD files](Smooth-S1-CAD.zip)

These are optional smooth-body variants. The spiral versions remain unchanged. The red bodies have continuous sidewalls with the spiral recesses filled to the previous crest profile. The rigid version keeps the rounded reinforcement behind the alignment pockets and the diamond grip on its threaded collar.

| Design reference | Solids | Body height | Nominal cable opening |
|---|---:|---:|---:|
| V9A flexible TPU | 1 | 35.90 mm | 28.7 × 23 mm |
| L3.3 rigid shell with collar | 3 | 37.15 mm | 28.7 × 23 mm |

Both STEP files reopened as valid solids. The seated rigid halves and collar showed no mesh intersections with the scanned connector. The flexible sleeve uses the snug V9A profile. The supplied CAD contains the cover parts only. The reference scan in the preview has small surface gaps. The FreeCAD documents contain boundary-representation solids without a feature history.

**First print trials.** These smooth variants have not been printed. Fit, overhangs, thread engagement, cable movement and retention require validation before use. The CAD archive remains CAD only.


## VOLTRA 1 L3.3 — support-free geometry, fit prototype

[All three parts on one plate](L33-Plate.stl) · [Separate meshes and notes](Voltra-L33.zip) · [Keys and pockets](L33-parts.png) · [Knurl close-up, L3.2 above and L3.3 below](L33-grip.png)

L3.3 supersedes L3.2 for support-free print evaluation. **Use all three L3.3 parts together.** Both thread profiles changed. The male keys now rise along a ramp and the matching pockets have sloped ceilings. A tapered shoulder replaces the previous abrupt ledge. The cable taper is 1.25 mm longer to keep its slope printable. Height is 37.15 mm and the measured opening is approximately 28.69 × 23.02 mm, close to V9A. The new rounded diamond grip uses 864 angular samples instead of 504. The longest measured triangle edge on the outer knurl fell from 0.54 to 0.25 mm.

### Print setup

Choose the plate STL or arrange one each of L33-Tongue, L33-Recess and L33-Knurl independently. The individual STLs share their assembly origin. Use millimeters, 100% scale and the supplied orientation. Keep the half shells upright with the wide threaded ends on the plate and the collar flat, with the original bed face down. Do not mirror or simplify.

Suggested PETG trial with a 0.4 mm nozzle uses 0.16 mm layers, four walls, supports off, optional outer brim for bed adhesion. Preview the sliced key ramps, thread starts and pocket roofs. Remove any first-layer flare before testing. Keep the shells aligned off the machine and try the collar by hand without forcing it. The thread is single-start, right-handed, 3.2 mm pitch with nominal 0.36 mm radial clearance across the full working profile.

### Validation and limits

Each STL is a single closed mesh with consistent winding and no detected self-intersections. Maximum downward surface angles from vertical above the build plate were 43.81° for each half, 42.27° at the alignment features and 41.99° for the ring. Cross sections were sampled at 0.16 mm spacing. Testing used the scan and exported meshes at 11 lateral and 23 collar positions. No intersections were detected, using 0.002 mm separation between seam faces for the motion checks.

These are geometry tests only. No printer-specific slicing or physical print, retention, strength or loosening tests have been performed. The scan omits the moving cable and clipped accessories. Evaluate unloaded only. Remove if the assembly shifts, loosens, binds or impedes cable or clip travel. Never put load on the cover.

## VOLTRA 1 L3.2 (superseded by L3.3) — smoother threaded shell, fit prototype

[Three parts arranged on one plate](L32-Plate.stl) · [Separate STLs and notes](Voltra-L32.zip) · [L3.1 left and L3.2 right](L32-comparison.png) · [L3.2 assembly](L32-preview.png)

L3.2 supersedes L3.1 for print evaluation. Both shells have a rounded transition around the closed alignment pockets and a smoother shoulder. The meshes use regularly spaced samples around the circumference. The 3.2 mm pitch, mating key dimensions and V9A cable opening remain. Use the three L3.2 files together. The earlier STEP files represent earlier versions.

### First print

Use the combined plate OR arrange the three separate STLs as individual objects. The individual files share an assembly origin, so separate them in the slicer. Print at 100% in millimeters. Keep the shells threaded end down and the collar flat. Suggested starting point for rigid PETG is a 0.4 mm nozzle, 0.12–0.16 mm layers, four walls and a brim for the shells. Retain the original mesh resolution when importing. Inspect the sliced outer paths. Check local support under the shoulder and projecting keys. Avoid support trapped in threads or pockets. No machine-specific slicing or physical print was performed.

### Checks and limitations

Each mesh is one closed solid with paired edges and consistent winding. No self-intersections were detected. The longest triangle edge in the sampled spiral region fell from 2.34 mm to 0.45 mm (combined halves, height 12.4–34.4 mm, radius above 21 mm and over 3 mm from the seam plane). This is mesh edge length, not a surface finish tolerance.

The 35.9 mm height and nominal 28.7 × 23 mm opening agree with measured V9A mesh sections within 0.01 mm. Outer pocket backing measured 1.04–1.48 mm at the sampled locations. Mesh checks found no intersections with the original scan at the seated position or during sampled travel (11 lateral positions and 22 collar positions). A 0.002 mm seam separation excluded touching faces. These checks do not cover moving accessories, cable travel, extrusion tolerances or thread security.

Dry-fit the matching halves and collar off the machine first. Check that the seam closes and the collar threads on by hand without binding. Do not force a tight fit. For unloaded fit evaluation only. Keep all load on the factory connector. Remove the prototype if it moves, loosens or interferes with the cable, carabiner or retraction. Retention and durability are untested.

## VOLTRA 1 L3.1 (superseded by L3.2) — threaded shell, first fit print

[All three parts on one plate](L31-Plate.stl) · [Separate STLs, CAD and notes](Voltra-L31.zip) · [Revised assembly](L31-preview.png) · [Key pocket cross-section](L31-section.png)

L3.1 supersedes the L3 review CAD for printing. The original key pockets opened through the outer spiral. The paired keys now sit 0.5 mm farther out, are shorter and have matching blind pockets behind reinforced seam areas. Sampled outer backing measures 1.25–1.39 mm. Use the new halves together. L2 is a separate concept. V9A remains the selected TPU sleeve.

### First print

Use either the plate STL or one each of L31-Tongue.stl, L31-Recess.stl and L31-Knurl.stl from the ZIP. The individual STL coordinates share the assembly origin. Import as separate objects and arrange them before slicing. Units are mm. Print at 100% with no mirroring. The half shells stand on the threaded end and the collar lies flat. The combined plate footprint is about 114 × 58 mm before brim.

Suggested starting point for rigid parts is PETG, 0.4 mm nozzle, 0.16 mm layers, four walls and a brim on the shells. Check preview for support under the shoulder above the external thread and projecting alignment keys. Paint local support as needed and keep it clear of the threads and blind pockets. Inspect bridging over the pocket roofs and first-layer expansion at the thread starts. The TPU sleeve's support-free settings have not been validated for this design.

Dry-fit off the machine first. Check that both keys seat fully, the seam closes, and the collar turns by hand without binding or spreading the halves. The single-start right-hand thread has 3.2 mm pitch and nominal 0.36 mm radial clearance along the full profile. Do not force a tight thread. The intended fitting sequence is to bring the two shells together around the unloaded connector, then pass the collar over the bare eye and thread it onto both halves. No factory connector disassembly is intended.

### Verification and limits

The three individual STL meshes are each connected, watertight and consistently wound with no detected self-intersections. The plate contains the same three meshes separated by translation. The STEP reopens as three valid solids. Heights and opening widths sampled from the meshes agree with V9A within 0.01 mm (35.9 mm shell height, 28.7 × 23 mm opening). This is a digital comparison, not manufacturing accuracy.

No intersections with the original scan were detected seated or in sampled motion checks (11 lateral positions and 22 collar positions, with 0.002 mm separation at the seam for collision testing). The reference scan excludes the moving cable and attachments. Mesh sections were sampled every 0.16 mm. These checks do not simulate extrusion, shrinkage, real cable travel, vibration or thread retention.

**Unloaded fit prototype only.** No independent anti-loosening device. Physical retention, clearances and durability are unverified. Do not exercise with the prototype. Check for cable rubbing, clip obstruction, movement or loosening unloaded. Remove it if it interferes. Only the factory connector carries load.

## VOLTRA 1 rigid shells — L2 and L3 CAD review

[Mechanism close-ups](Details.png) · [Both FreeCAD and STEP assemblies, previews and notes](Voltra-L2-L3-review.zip)

These two alternatives supersede L1 for design review. V9A remains the selected flexible sleeve. Both rigid designs retain the V9A spiral styling and nominal 28.7 × 23 mm cable opening. The ivory reference in the images is the scanned factory connector, excluded from the CAD files. The renders separate parts for visibility.

### L2 · Two-piece sliding dovetail

[Assembled and exploded views](L2.png) · [Two-solid STEP](Voltra-L2.step)

Two 19 mm rails, each with a 1.8 mm neck and 3.4 mm head, run along the seams. To inspect the motion in CAD, hold Rail stationary. Offset Guide 21 mm toward the cable (+Z), bring it in from +Y, then slide it back toward the loop (−Z). The guide half has a relieved loop lip. The blind ends limit travel toward the loop. **There is no reverse lock.** Backsliding remains unresolved. This version is for reviewing alignment and motion only.

### L3 (superseded by L3.1) · Interlocking halves with a diamond-knurled collar

[Assembled and exploded views](L3.png) · [Three-solid STEP](Voltra-L3.step)

Two alignment tongues engage recesses near the cable end. A 9.5 mm wide collar passes over the bare factory eye and engages a custom single-start right-hand thread on both halves. The modeled pitch is 3.2 mm with 0.36 mm nominal radial clearance through the full thread profile. The knurl is solid geometry. To inspect removal, move Knurl toward the loop (−Z) by 3.2 mm per −360° rotation about Z. Once clear, move Recess toward +Y and Tongue toward −Y. There is no independent anti-loosening device.

### Validation and limits

Both STEP files reopened as valid assemblies with the stated solid counts. Mesh checks found no intersections at 21 sampled L2 slide positions and 22 L3 collar positions. The guide and recessed half also cleared their respective mating halves and scan at 11 lateral positions each. The checks used 0.002 mm separation at nominally touching seam faces. These discrete tests exclude the moving cable and attached accessories. FreeCAD files contain separate solids without a parametric feature history.

**CAD concepts only.** No print files, physical fit, strength, retention or fatigue testing. Neither design is ready for loaded exercise. The cover must never carry load or obstruct the factory loop, cable or retraction.

## VOLTRA 1 two-piece locking shell — L1 CAD review

[Assembled and exploded views](Shell-L1.png) · [Latch section](Latch-L1.png) · [Two-solid STEP](Voltra-L1.step) · [Review ZIP including FreeCAD](Voltra-L1-review.zip)

This is a separate rigid-shell concept. V9A remains the selected one-piece TPU design. The scan shown in ivory is a reference in the rendering. The dark patches on the loop and cable exit are scan gaps. The supplied CAD contains only the two shell halves.

The halves approach from opposite sides of the attached connector. The Tabs half has two outward-flexing arms per seam. Ramped tips catch in four windows on the Sockets half. No screws or separate collar are modeled. The intended material is PETG for initial trials. The 14 spiral grooves, 35.9 mm height and nominal 28.7 × 23 mm cable opening follow V9A. The walls were expanded outward by about 0.76 mm radially to accommodate a rigid fit. The cavity targets about 0.32 mm radial clearance over the sampled housing, with modified lip and shoulder transitions.

In FreeCAD, hide either solid or translate Tabs toward negative Y and Sockets toward positive Y to inspect the joint. These are separate boundary-representation solids without a parametric feature history. The 4.6 mm wide tabs are 1.45 mm thick along the arm. Nominal hook engagement is 0.67 mm. There is no dedicated release button.

The STEP reopens as two valid solids. The seated CAD halves have zero common volume. Triangle intersection checks against the original scan found no hits seated or at outward offsets of 0.5, 2, 5, 10, 16 and 22 mm per half. These discrete checks exclude the moving cable and do not simulate deflection.

**CAD review only.** Snap insertion, retention, removal, fatigue, print tolerances and operating clearances remain untested. No print files or load rating are provided. Keep the factory connector as the sole load path. Check fit and full cable and clip movement unloaded before any use.

## VOLTRA 1 TPU sleeve — V9 CAD options for review

[Same-scale comparison](V9-CAD.jpg) · [A midpoint mesh](V9A.stl) · [B smaller opening mesh](V9B.stl) · [Both models, preview and editable generator](V9-review.zip)

| Option | Cable opening across bumps × perpendicular | Total height | Maximum overhang from vertical |
|---|---|---|---|
| A · halfway between V6 and V8 | 28.7 × 23 mm | 35.9 mm | 43.8° |
| B · V8 opening | 23.4 × 18 mm | 38.6 mm | 44.2° |

Both candidates replace V8's abrupt shoulder transitions with a spline and blend 14 curved grooves into the shoulder. Peak radial relief is 1 mm. V8 remains available as the previous revision pending selection.

Both mesh generators passed edge pairing and winding checks. Cross sections sampled at 0.16 mm intervals showed one ring with less than 0.156 mm radial overhang per step. The target is TPU 95A, 100% scale, wide round opening down, 0.16 mm layers and supports off. Both are unprinted prototypes. Verify surface finish, connector seating and free cable travel unloaded before use. Remove if rubbing or movement occurs. The sleeve carries no load.

Run python BootV9.py alongside V4profile.txt with NumPy and SciPy installed. Run python CheckV9.py V9A.stl or substitute V9B.stl for the second model.

## VOLTRA 1 connector cover — V8 extended open sleeve

[Print STL](BootV8.stl) · [V6 and V8 comparison](RimV8.png) · [ZIP with Python generator, scan profile and checks](TPU-V8.zip)

V8 supersedes V6 and V7 for the wide-end-down print. The preview shows V6 on the left, V8 in the center and angled V8 on the right. The V6 grip and twin side bumps continue into a rounded rim. Height increases from 33.4 to 38.6 mm. The narrowest cable opening measures 23.4 × 18 mm instead of 34 × 28 mm.

**Print as supplied with the large round carabiner opening on the bed and the smaller shaped opening up.** Start with TPU 95A, 100% scale in mm, 0.16 mm layers, four walls and supports off. Inspect the inner taper in your slicer.

Paired edges and orientation passed. The maximum downward overhang above the bed is 44.1° from vertical against a chosen 45° target. Sections sampled at 0.16 mm intervals show one continuous ring and at most 0.156 mm of unsupported radial advance per step. These geometric checks do not establish a printer-specific maximum. V8 has not been physically tested.

Check that the detached cable end passes through before fitting. Follow the manufacturer's connector instructions. Verify seating, cable movement at all angles and retraction unloaded. Remove if the sleeve rubs, shifts or obstructs the connector. The sleeve carries no load.

## VOLTRA 1 connector cover — V7 cable-end-down prototype (superseded by V8)

[STL](BootV7.stl) · [Comparison](RimV7.png) · [ZIP with generator and scan profile](TPU-V7.zip)

V7 extends the two rounded side bumps into a flat cable face with a flared 14 mm circular opening. The preview shows V6, V7 and V7 in print orientation from left to right. The shallower retaining lip lets the loop end print last. V6 remains available for the larger opening.

Print as supplied with the flat cable end down and wide loop end up. Start with TPU 95A, 100% scale, 0.16 mm layers, four walls and supports off. Check the first layer for excess material around the opening.

Paired edges and winding passed. The steepest downward face above the bed measures 41.03° from vertical. These are mesh checks only. Slicing, printing, retention and cable travel remain unverified.

The bore is estimated from photos. Check the guide diameter and whether the detached cable end fits through 14 mm before installation. Follow Beyond Power's connector instructions. Keep the factory guide exposed and verify clearance unloaded throughout the range of cable angles. Remove the cover if it rubs, shifts or affects seating or retraction. The cover carries no load.

## VOLTRA 1 connector cover — V6 one-piece TPU prototype (superseded by V7 for increased coverage)

[Printable STL](BootV6.stl) · [CAD comparison](RimV6.png) · [ZIP with STL, preview, Python generator and scan profile](TPU-V6.zip)

V6 supersedes V1–V5 of this connector cover. The preview shows the superseded V5 oval on the left and V6 in the center and right. The two rounded side bumps span 34 mm across the opening. The perpendicular opening measures 28 mm.

The mesh passed paired-edge and winding checks. Opposite opening radii match within 0.001 mm. Running BootV6.py beside V4profile.txt from the ZIP reproduced the STL byte for byte.

Use millimeters and 100% scale. TPU 95A is the intended material. Printing, stretch during installation, retention and cable clearance remain untested. This cover carries no load. Check fit unloaded and remove it if it shifts or interferes with the cable, clip or retraction.

## Hisense EN2A27 battery cover — V11 pocket and end-support CAD review

Review the [rear pocket and end supports](Hisense_EN2A27_V11_Pocket_End_Supports_Detail.png) and [whole cover CAD views](Hisense_EN2A27_V11_Full_CAD_Review.png). The [CAD review package](Hisense_EN2A27_V11_Pocket_End_Supports_CAD_Review_Package.zip) contains the [STEP model](Hisense_EN2A27_V11_Pocket_Gussets_CAD_REVIEW.step), review images, notes and checks. **No STL or machine instructions are included.**

V11 adds the photographed recessed channel with a solid bottom, plus triangular supports at both ends joining the ledge to the curved shell. The underside remains open between the supports. The top border stays flush with the rear rim. Proposed pocket dimensions are 8.7 × 2.85 mm, 0.95 mm deep, with a 0.8 mm floor and 0.8 mm end webs; these are estimates for visual review. The STEP reopens as one valid solid. Native CAD sections verify the closed floor, end-web connections and center clearance. Physical fit and print performance remain unverified.

The V10 body, rails, inward teeth, front tabs and rib are retained. Previous [V10 flush rear review](Hisense_EN2A27_V10_Flush_Rear_Detail.png) and [V9 CAD views](Hisense_EN2A27_V9_Full_CAD_Review.png) remain as history. Body reference dimensions are 76.02 × 39.02 mm, combined rail/tooth width 2.16 mm, and tooth datum 16.07 mm from the scan shoulder reference.

**V8 and V7 are withdrawn. Do not print them.** They retained unacceptable surface or edge defects despite passing mesh/slicing checks. V1–V6 also have incorrect rear approximations. Historical files remain for reference. No replacement STL will be supplied before CAD review.

## Apache 4800 full V5 — latest CAD-approved STL release

Download the [BL/TR + handle-pad update](Apache_4800_V5_Handle_Retainers_BL_TR_TPU_Update.zip) to update an existing matching FULL V4 set. Reprint **BL x1, TR x1 and the revised handle pad x2**. These three STL files form a matched update; the other six V4 STL files are unchanged and may be reused. The handle-pad profile changed, so do not substitute an old handle pad merely because its outer dimensions look the same.

The [complete full V5 package](Apache_4800_FULL_V5_Full_Height_Handle_Retainers_Print_Package.zip) contains all nine unique STLs for 20 physical parts, quantities, the revised colored assembly STEP, [approved CAD preview](Apache_4800_Full_Height_Recessed_Retainers_CAD_REVIEW.png), revised BREP solids, export source, CAD/mesh validation and internal checksums. The six unchanged STL files are byte-identical to FULL V4. [Download SHA-256 checksums](Apache_4800_V5_SHA256SUMS.txt) cover both ZIPs.

V5 implements the approved thin 1.65 mm smooth recessed pad and **full 32.2 mm side-retainer height**, rather than only the central 26.2 mm. Recess opening is 71.30 mm with 1.35 mm nominal side capture per end for the 74 mm rear. No outward rails, hooks or deeper thick-pad pocket. The checked divider web stays 3.1125 mm; existing wall material, fixed dovetail positions and wire channels are preserved.

**Handle pads are preoriented WIDE REAR FACE DOWN, contact face UP. Keep this supplied orientation.** Rigid sections remain bottom-down. Import at 100% scale; no shrinkage compensation is baked in. Nominal handle STL dimensions are 32.2 x 74.0 x 1.65 mm. Measure cooled parts and check fit: previous 73.02 mm printing variation is not a new design dimension.

All nine STL meshes pass closure/manifold edges, consistent winding, single connected component, positive volume, nondegenerate faces, on-bed bounds, dimensional bed fit and CAD-volume checks. Their supplied orientations pass a 46-degree geometric overhang audit; front-face-down does not pass for the revised handle bevel. The STEP reopens as 20 valid solids. **Printer-specific slicing, physical fit, insertion force, retention, creep and transport performance remain unverified.** CAD approval and mesh checks do not establish print readiness by themselves; inspect your actual slice preview and test the matched parts.

V5 supersedes V4 for the handle-seat revision. Historical files are preserved. The CAD-review sections below record earlier stages; their pending-review/no-export statements refer to those stages. Rejected protruding-lip, top-hook, rib and thin-divider trials are not used in these STL exports.

## Apache 4800 full-height recessed retainers — approved CAD reference

Review the [installed pad, continuous empty seat and side-lip cutaway](Apache_4800_Full_Height_Recessed_Retainers_CAD_REVIEW.png). This returns to the previous thin, smooth recessed-dovetail version: 1.65 mm TPU pad, 74 mm rear length, straight front stem, flared rear, and 71.30 mm seat opening. Gray is the rigid insert and orange is the matching TPU. There are no outward rails, hooks or deeper thick-pad pockets.

Both side retainers now span the full pad height, Z=41.5 to 73.7 mm (32.2 mm), instead of Z=44.5 to 70.7 mm (26.2 mm). This extends capture to the bottom and top of each seat, rather than only its middle. Nominal centered side overlap remains 1.35 mm per end; if the revised pad instead prints at the previously measured 73.02 mm length, projected overlap is 0.86 mm per end, which is not a physical retention validation.

The revised set is rigid TR/BL and matching smooth-profile TPU pads 16/17. The TPU shape is unchanged from the earlier thin smooth-profile proposal; this change extends only the rigid side-retainer coverage. The original pad envelopes, contact planes, rigid material, top stops, fixed dovetails and wire channels are preserved. [CAD validation](Apache_4800_Full_Height_Recessed_Retainers_Validation.json) checks four valid single solids, no seated overlap, no outward projection, and unchanged 3.1125 mm divider web at Y=60/Z=55 mm.

**Awaiting CAD review. Physical installation, retention, shrinkage and printing remain untested. No replacement print files are exported or published.** V4 is the historical print baseline; use the V5 release above for the current files. This supersedes the [partial-height smooth version](Apache_4800_Smooth_Recessed_Dovetail_CAD_REVIEW.png); historical files remain available. The thicker-pad trial below is not used because it reduced the divider web.

## Apache 4800 thicker matching pad — divider check CAD trial

See the [installed pad, matching side-lip section and divider cutaway](Apache_4800_Thicker_Pad_Divider_Check_CAD_TRIAL.png). Orange is TPU, gray is the rigid seat, and red marks the remaining divider web. The trial uses the other pads' 3.65 mm thickness, 1.15 mm front stem, 2.5 mm flared rear, 0.15 mm rounded seat roots and rear-relief pattern, adapted to the handle seat's 74 mm rear length and 32.2 mm height. The original contact plane is retained and no outward lips are added. Nominal side capture is 1.53 mm per end.

**This does not meet the request to preserve the divider section.** At Y=60 mm, Z=55 mm, the original web spans X=129.2375 to 132.35 mm (3.1125 mm). The deepened seat leaves X=131.2375 to 132.35 mm (1.1125 mm): a 2 mm loss. [Validation](Apache_4800_Thicker_Pad_Divider_Check_Validation.json) records the exact sections and confirms four valid single solids and no seated TPU/rigid overlap. Geometric validity is not proof of strength. No structural simulation, physical fit, retention or printing is verified.

The mirrored TR/BL seats and pads 16/17 are trial models only. Original V4 wire channels and all other parts are retained. **Not recommended as a replacement that preserves wall strength. No replacement print files have been exported or published.** V4 is the historical print baseline; use the V5 release above for the current files. Additional divider space or another layout change would be needed before this thicker arrangement could retain the original web thickness.

## Earlier thin-pad option — smooth recessed dovetail CAD review

Review the [installed pad, empty seat and horizontal cutaway](Apache_4800_Smooth_Recessed_Dovetail_CAD_REVIEW.png). Normal material colors are used: gray rigid seat and orange TPU. The front stem of each pad is now straight, followed by a continuous flared rear, following the same general dovetail arrangement as the other pads. The pinched neck in the previous inward-capture proposal is removed. Dimensions remain adapted to the thinner handle pads; this is not an identical-thickness copy of the other pads.

The opening is eased back to 71.30 mm from the earlier 70.94 mm proposal. The nominal 74 mm rear gives 1.35 mm centered capture per end (V4 had 0.48 mm; the other pads have 1.53 mm). If the revised rear prints at 73.02 mm, projected centered capture would be 0.86 mm per end; physical fit and retention are untested. The modeled side clearance at the wall plane is 0.15 mm per end. This is CAD clearance, not a shrinkage compensation or verified installation force.

Both handle-side rigid seats and matching TPU bevels are revised. The original pad envelopes and contact planes, original rigid wall material, top stops, fixed dovetails and wire channels are preserved. The lips remain entirely behind the existing rigid face. [CAD validation](Apache_4800_Smooth_Recessed_Dovetail_Validation.json) checks valid single solids, no seated overlap, unchanged pad envelopes and no outward projection. Use the revised pads and seats as a matched set after review.

**Awaiting CAD review; no replacement print files have been exported or published.** V4 is the historical print baseline; use the V5 release above for the current files. The [more pronounced inward-capture proposal](Apache_4800_Recessed_Inward_Capture_CAD_REVIEW.png) and its [checks](Apache_4800_Recessed_Inward_Capture_Validation.json) are superseded by this smoother proposal; files are retained as history.

## Apache 4800 original recessed handle retainers — current reference CAD

The [original V4 CAD views](Apache_4800_V4_Original_Recessed_Handle_Retainers_CAD.png) show the uploaded STEP geometry without modification: handle-side pad installed, the same recessed seat with its pad hidden, and a cutaway through one original side lip. Orange is original TPU and gray is the original rigid insert. Hiding the pad and cutting the display are inspection views only, not model edits.

**Keep the original recessed design.** No added protrusions, hooks, grooves or ribs are present in this view. The protruding copied-side-lip proposal, extra top hook and rear groove/rib proposal are rejected and withdrawn. Do not manufacture them. Their historical images remain available: [protruding side-lip proposal](Apache_4800_Handle_Pad_Copied_Side_Lips_CAD.png), [extra top hook](Apache_4800_Handle_Pad_Matching_Lip_CAD.png), [groove/rib proposal](Apache_4800_Handle_Pad_Retention_Review_Detail.png), and [prior top-stop inspection](Apache_4800_Handle_Pad_Original_Lip_Restored_CAD.png).

No new model revision or replacement print files are published here. The original V4 package below remains the latest approved print package. Physical fit and retention remain untested.

## Apache 4800 full V4 — historical, superseded by V5

Use [Full V4: short liners and fixed ridges](Apache_4800_FULL_V4_Short_Liners_Fixed_Ridges_Print_Package.zip) as the historical baseline; use V5 above for the current handle-retainer revision. It includes all four revised rigid sections, shifted Voltra cavities, fixed side dovetail positions, straight handle TPU pads, enlarged 87 × 73 mm charger cavities, and shortened square/cable-end TPU liners captured by rigid 45° ridges. Existing wire channels remain exposed above the liners.

There are **9 unique STL files; print 20 total parts** using the included quantities. Files are already oriented. All meshes passed closure, winding, bed-fit and geometry overhang checks; printer-specific slicing and full-size physical fit remain unverified. Use the four rigid sections and matching shortened liners from this package. Historical files and concept CAD downloads remain available below.

## Earlier Apache 4800 captured TPU insert — V3.1 correction

The [Full V3.1 print package](Apache_4800_FULL_V3p1_Captured_TPU_Print_Package.zip) is the earlier captured-pad design, superseded by full V4 above. **Do not print BL or TR from the earlier full V3 ZIP:** one dovetail had only 0.20 mm of material to the split edge. V3.1 relocates the two near-seam tracks in each affected half, giving 10.20 mm rear edge margins.

If you already downloaded the full V3 captured-pad package, use the [BL/TR-only correction](Apache_4800_V3p1_BL_TR_Edge_Margin_Correction.zip). Replace only `PRINT_BL.stl` and `PRINT_TR.stl`. TL, BR, and all TPU STLs are unchanged and may be reused. This patch is for full V3, not older prototypes. Historical downloads below remain available for reference. See the [actual CAD comparison](Apache_4800_V3p1_BL_TR_Edge_Margin_CAD.png).

Download and extract Print_Designs_Trials.zip for all three projects, or use the individual ZIP files.

- Rack_Jig_V2_2.zip: user-requested straight 15 mm-deep cheeks, 75.80 mm inside span, no lip or inward step. Measured75.58 upright leaves0.22 total nominal clearance. Replaces V2/V2.1 halves. Tongue and clip remain within plate thickness; broad outward faces lie on print bed. Local support needed under recessed tongues. Geometry and mesh checks pass; tight physical fit untested. Matching clip included (same geometry as V2.1).
- TPU_Cap_3p92_6p35_Stem.zip: current user-selected3.92 tip span,6.35 stem,8.78 overall; same head and hexalobular arc proportions. Fit untested.
- Beyond_Power_Badge.zip: approved traced logo recessed 0.60 mm into a 119.50 × 59.92 × 1.90 mm badge, provisional R8 corners, plus corner-fit coupon.

Read included fit and printing notes. Jig is for stationary alignment only; remove before rotation. All physical fits remain untested.

## Rogue flange handle fit

Rogue_Flange_Handle_Fit.zip contains revised45.14,45.64 and46.10 mm straight handle sockets with0.25 mm entrance chamfers, matching quick test rings, STEP/STL files, source and validation reports. Primary trial45.14 for measured44.74 handle. Print test rings first; select smallest comfortable slip fit. Socket floor retained at original depth, outside shape/logos/lower bores preserved. All6 meshes pass watertight, winding, positive volume and height/bed checks. Physical fit untested.

## Smooth flange mesh update (X1 Carbon, PLA)

Use Rogue_Flange_Smooth.zip for the latest high-resolution STL exports of the same revised socket sizes, with STEP files and fit rings included. Absolute mesh deflection0.005mm replaces size-relative meshing. Measured maximum sloped-facet span reduced from approximately11.25 degrees in the original STL to1.76 degrees. All3 new flange STLs pass watertightness, consistent winding, positive volume and32mm height/on-bed checks. See included X1 Carbon PLA notes for calibration/seam suggestions. Print finish and physical fit remain untested; this addresses model faceting and cannot guarantee removal of every extrusion or motion artifact.

## Selected single flange model

Rogue_Flange_Final_45p14.zip contains only the selected smooth45.14mm socket model (STL/STEP), matching fit ring and print/validation notes. Exterior and logos preserved; internal socket revised as described. Physical fit untested.

## Wall consistency print-setting trial

Rogue_Flange_Wall_Consistency_Trial.zip includes an adjusted Bambu Studio project for the uploaded two-model plate (X1 Carbon,0.4 nozzle,Kexcelled Cherry Red PLA), instructions and validation reports. Geometry/placements/object metadata are byte-identical to the upload. Retains user-confirmed filament calibration and support-material setup. Changes only outer-wall speed/acceleration,wall order,Z speed smoothing and active-PLA outer-wall cooling slowdown. Both baseline and trial sliced successfully in Bambu Studio02.08.02.61; estimated plate time approximately3h08m ->3h19m. Physical reduction of the printed band remains untested. Open the3mf as a project and re-slice; do not import geometry only.

## TPU cap V2 arc-profile correction

Use TPU_Caps_V2_Arc_Profile.zip for the current cable-cover caps. Replaces the earlier shallow sinusoidal profile with12 tangent circular arcs using scaled T20-recess reference proportions. Tip spans3.74/3.79/3.84; baseline valley span approximately2.698, intentionally replacing3.38. Same10.22x2.43 head and6.30 stem length. All3 STL/STEP variants, visual comparison, source attribution and geometry validation included. This is a cosmetic T20-reference plug trial, not a certified driver or exact kit reproduction; physical fit/retention untested.

## Previous TPU fit and length trials: V3 (superseded by V4)

TPU_Caps_V3_10mm.zip responds to user feedback that3.84 V2 is slightly looser than the kit original. Provides3.89/3.94 tip spans at requested10.00 overall length (7.57 stem plus2.43 head), plus3.89 short6.30-stem control. Head10.22 and arc proportions retained. Important:7.57 stem exceeds earlier6.51–6.81 available depth, so long variants require depth confirmation; bottoming is not successful retention. All3 parts pass geometry/mesh checks; new fit/length physically untested.

## Current TPU caps: V4, modest length increase

TPU_Caps_V4_6p35_Stem.zip supersedes the long V3 trials. User requested only0.05 added to the original6.30 stem:6.35 stem plus unchanged2.43 head gives8.78 overall.3.89 and3.94 tip-span trials focus on firmer fit than the tested3.84. Same12 tangent circular arcs, same10.22 head diameter. Both parts pass CAD and STL validation; retention/full seating physically untested. The combined Print_Designs_Trials.zip now includes these V4 caps alongside the existing jig and badge.

## Current selected TPU cap:3.92

TPU_Cap_3p92_6p35_Stem.zip contains the user-selected3.92 opposing-tip version, preserving6.35 stem,8.78 overall height,10.22x2.43 head and tangent-arc profile. Validated STL/STEP included; physical fit untested. Combined Print_Designs_Trials.zip now includes this selected cap. V4 variants remain available for reference.

## Additional TPU trials:3.96 and3.98

TPU_Caps_3p96_3p98_6p35_Stem.zip supplies both requested sizes after the user reported the dried3.94 print was slightly loose. Same6.35 stem,8.78 overall and10.22x2.43 head, with the same scaled hexalobular arc proportions. Both STL/STEP pairs validated; physical fit untested.

## Latest TPU fit trial:4.02

TPU_Cap_4p02_6p35_Stem.zip contains the requested4.02 opposing-tip cap after3.96/3.98 remained slightly loose. Same6.35 stem,8.78 overall,10.22x2.43 head and tangent-arc proportions. STL/STEP validated; physical fit untested.

## Additional TPU fit trial:4.00

TPU_Cap_4p00_6p35_Stem.zip provides4.00 opposing tips with unchanged6.35 stem,8.78 total and10.22x2.43 head. Same tangent-arc profile;STL/STEP validated. Physical fit untested.

## Apache4800 two-Voltra PETG insert:stage1 fit kit

Apache_4800_Voltra_Fit_Kit.zip contains a preliminary two-row layout and6 small gauges:four3mm-high case perimeter sections plus two6mm-high complete-device envelope band halves. Proposed case footprint452.025x325.025 allows nominal1mm per side against supplied case dimensions;R40 corners are provisional. Device band opening333x111.94 includes approximate329 overall length with handle. All6 parts pass CAD/STL checks and fit individually on X1C. Existing bottom cushion retained;future100mm insert pockets remain open-bottom to avoid hard contact with rear attachment/vents. Full-height insert is not included yet:confirm case taper/perimeter and device clearance using the fit kit first.
