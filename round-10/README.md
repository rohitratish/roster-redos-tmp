# Stellarch II · round-10

9 images: 3 reworks + 6 Mara Ilsen phone selfies.

**Release:** `round-10`  
**House rule:** no Grok watermark. Delivered files had the bottom-right ~7% edge cropped out before resize so the corner is plain (tool still stamps; we cropped it).

## Files

### Reworks (Part 1–2)

| File | Size | Notes |
|------|------|-------|
| `story-ch3-crossing-concord.png` | 1920×1080 | t2. Moving fleet with amber drives, blue-white star dominant, open cryo pods, Jonah lower-left from behind. Faint yellow home sun visible as a point on the left. |
| `valley-canopy.png` | 2560×1440 | t1. Flat vacant clearing (parade-ground lot) ringed by ultra-dense crystal-bark forest wall. No buildings/paths/steps. |
| `valley-water.png` | 2560×1440 | t1. Single vacant pale-stone island plateau, open ocean to every horizon, gold sunset. No other land/floes. |

### Selfies (Part 3) — under `selfies/`

| File | Size | Notes |
|------|------|-------|
| `selfies/selfie-mara-01-shed.png` | 1152×1728 | t2. Arm's-length high-angle, work jacket + steel mug, Long Shed sci-fi workshop, laughing. |
| `selfies/selfie-mara-02-mess.png` | 1152×1728 | t1. Timer/propped low angle, amber hoodie, biscuit tin, mess hall + porthole moon. |
| `selfies/selfie-mara-03-locker.png` | 1152×1728 | t1 + phone fix. Mirror selfie, rust tank + suit at waist, plain black slate (no logo/bump). |
| `selfies/selfie-mara-04-roof.png` | 1152×1728 | t1. Over-shoulder teal sundress, hab roof, moon, water-plant towers, golden hour. |
| `selfies/selfie-mara-05-quarters.png` | 1152×1728 | t2 (t1 moderated). Seated low-angle, champagne silk loungewear + cardigan, bunk quarters. Soft smile (lip-bite wording moderated). |
| `selfies/selfie-mara-06-moonbase.png` | 1152×1728 | t2 + planet edit. Mirror/full-length, midnight-blue one-shoulder mini, plain slate. Homeworld reworked with spiral cloud bands (still somewhat Earth-like — see note). |

## Moderated / changed prompts

1. **selfie-mara-05-quarters (t1)** — moderated (likely silk camisole + "biting her lower lip" combo).  
   **Change:** added open ivory cardigan over camisole; expression → soft shy smile, eyes on lens. Delivered t2.

2. **selfie-mara-06-moonbase** — t1 had Earth continents + phone with Apple logo/camera bump.  
   **Change (t2):** plain black slate no logo/bump; forced alien homeworld wording.  
   **Follow-up image_to_image:** replace Earth continents with spiral alien cloud bands. Result is better but still reads somewhat terrestrial; noted for owner.

3. **selfie-mara-03-locker** — t1 phone had Earth-style camera bump.  
   **Change:** image_to_image → slim plain black rectangular comm slate, no bump/logo.

4. **story-ch3-crossing-concord** — t1 good motion/star; t2 kept motion, made yellow home sun more explicit as a faint warm point on the left, reaffirmed Jonah small lower-left. Delivered t2.

5. **Watermark** — generation still stamps "Grok" bottom-right. All nine delivery PNGs had ~7% right+bottom cropped before final resize so the corner is plain (per house rule).

## Refs used

- Mara locked portrait / casual / flirt expr (ghostpitches refs)
- Jonah steward-concord portrait + view-back
- round-09 bases: story-ch3-crossing-concord, valley-canopy, valley-water (+ vhorr scale mood for crossing)

## Asset IDs (for pipeline continuity)

- crossing-concord final: `5f747570-eadd-455e-9e92-65435e69f697`
- valley-canopy: `d595b514-35b2-4cbd-8e12-0e21d7c92f03`
- valley-water: `f632221e-6167-463a-9437-fddb8cc82cd1`
- selfie-01: `378f7751-b7e6-4a7a-b29b-578cfecf4d49`
- selfie-02: `5e1678a3-5842-4a4b-87c9-fafe497b8dae`
- selfie-03: `39723cc0-90aa-4e13-89ba-0715019cd62d`
- selfie-04: `46a6cb44-41e4-44f8-8697-235dd4e92345`
- selfie-05: `97fa9d23-da01-44fe-94fd-4a769f516917`
- selfie-06: `aeb8ec4c-f412-435a-8f3b-19c6f1162953`
