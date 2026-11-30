# Mitsubishi M700 laser preview

The maintenance web app now includes a 2D laser drawing and NC preview workbench. Its workflow follows common CAD/CAM patterns used by Mitsubishi CamMagic LA and SigmaNEST: import vector geometry, review contours, order cuts, configure a machine post, preview the motion, then export NC.

## ML2512HV2-R setup and datum

The default sheet workspace is **2500 × 1250 mm**, matching Mitsubishi's published X/Y travel for the ML2512HV2-R (Z travel 300 mm). Configure the actual laser oscillator suffix and machine options from the machine nameplate. The editor offers lower-left (default), lower-right, upper-left, upper-right, and sheet-center program datums. The selected datum translates the generated XY coordinates relative to `G54`; the operator must establish the matching work offset on the machine. This is not a claim about the machine's physical home or pallet datum. Confirm the travel limits, usable sheet area, axis directions, and G54 convention in the installed machine documentation before use.

The workbench follows broad CAD/CAM workflow patterns described for Mitsubishi CamMagic LA: vector geometry, contour checking, sequencing, machine/process setup, and NC output. Mitsubishi describes CamMagic LA as machine-linked CAD/CAM with nesting and NC-data functions; this web preview is not a replacement for its technology database, machine-specific post, nesting, or production linkage.

## Drawing and project files

- Draw lines with an optional exact length, rectangles, circles and dimensions on the XY sheet. Dimensioning uses three clicks: snap the two measured points, then place the dimension line; select and drag the dimension line to reposition it. Object snap includes contour endpoints, segment midpoints and arc centers, alongside grid snapping. Use zoom/pan, per-contour erase, undo/redo, and an inside-out cut-order suggestion.
- Import ASCII DXF `LINE`, `ARC`, `CIRCLE`, `LWPOLYLINE` and planar `POLYLINE` (including bulges). Connected simple line/arc entities are chained into contours. DXF `$INSUNITS` values for inches, feet, millimeters, centimeters and meters are converted to millimeters. If `$INSUNITS` is absent or unitless, coordinates are treated as millimeters. `INSERT`, `SPLINE`, 3D entities and transformed/non-planar geometry are rejected for conversion in CAD before import.
- Import basic SVG line, rectangle, circle, ellipse, polyline, polygon and path elements. Curves in SVG paths are flattened to line segments. Transforms, groups with transforms, and disconnected subpaths are rejected. SVG viewBox coordinates are interpreted as millimeters; files with other physical units should be converted before import.
- Save and reopen editable workbench projects as `.laser.json`.

## NC preview and Mitsubishi M700 setup

The current post is explicitly **Generic ISO**, not a Mitsubishi machine-builder post. It emits XY `G00`, `G01`, `G02`, `G03`, `G17`, `G90`, `G94`, `G54`, and `G20` or `G21`. Arc centers use incremental I/J. The machine builder's laser ON/OFF M-codes, power word address, and same-block/separate-block convention must be configured before the NC export unlocks. The app intentionally supplies no default laser M-codes, power address, pierce cycle, gas command, focus-height command, or PLC sequence.

This is a 2D geometry preview. It does not calculate kerf compensation, lead-ins, pierce behavior, nesting/material yield, sheet collision, head clearance, Z/focus motion, or Mitsubishi-specific technology data. The cut-order suggestion uses contour containment and area; an operator must review the order and fixture/scrap conditions.

**Every exported program requires verification against the exact M700 variant, machine builder's post/manual, PLC/laser source configuration, work offset, axis directions, arc-center convention, material technology table and safety procedures. Simulate on the control and dry-run before cutting. The app has no CNC connection and does not verify machine execution.**

## CNC monitoring connection

The maintenance site's existing live CNC bridge is FANUC FOCAS-specific and read-only; it does not connect to this Mitsubishi laser. A separate Mitsubishi-supported, machine-compatible interface or gateway could be evaluated for read-only status monitoring, but the exact ML2512HV2-R NC/control version, communication option, protocol/API, and licensed functions must first be confirmed with Mitsubishi or the machine integrator. The present web module has no machine connection and cannot upload programs, start cycles, or control the laser.

## References

- [Mitsubishi ML2512HV2-R-20XF official specification](https://www.mitsubishielectric.co.jp/fa/products/faspec/detail.page?formNm=HV2-R_ML2512HV2-R-20XF_26&kisyu=%2Flaser) publishes X/Y/Z stroke as 2500 × 1250 × 300 mm. Confirm suffix and option differences for your installed machine.
- [Mitsubishi Electric CAD/CAM software for laser processing](https://www.mitsubishielectric.com/fa/vn_en/products/mecha/laser/items/cadcam/index.html) describes 2D/3D laser CAD/CAM offerings.
- [Mitsubishi Electric M700/M70 documentation downloads](https://www.mitsubishielectric.com/fa/download/search.page?kisyu=%2Fcnc&mode=manual) provides the M700/M70 programming and connection manuals. Select the exact series/format matching the installed control.
- [SigmaNEST product overview](https://www.sigmateksystems.com/en/sigmanest) describes CAD import, part geometry tools, cut sequencing, nesting and machine postprocessors as common laser CAM capabilities.
