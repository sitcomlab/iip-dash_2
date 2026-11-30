IP Dashboard — Session Log: Touch Interaction Fixes (Day 4)

Date: August 25, 2026. Maintained by: Alex. Branch: main (deploying directly, as in Day 3).
Continues: log/26-08-20_frontend_shift_4.md

    ✅ Two of three touch issues FIXED and verified on a real iPad (the experiment/booth iPad, in Alex's hands this day — rare!). Deployed as tag corner-weights-3. A NEW, unrelated error surfaced during iPad testing — see §7, handed to next instance.

0. Current state / where we are

    Live prod tag: corner-weights-3 (was corner-weights-2).
    Rollback anchor: corner-weights-2 → kubectl rollout undo deployment/frontend.
    Backup git tag of pre-session main: backup-main-2026-08-25 (created per Deployment Guide §0).
    Branch: everything committed directly to main (main user sick, prof on vacation — low disruption risk, same as Day 3).

1. The three issues we tackled

Reported after the corner-weights-2 build, all touch-screen related:

    Info tooltip (ℹ️) unusable on touch + tap freezes the page. The <InfoElement> in the weights box was an MUI Tooltip = hover-only, which touch can't do. A tester (a colleague's partner) got so frustrated they stopped testing. On some devices, tapping it froze the whole page. ← real bug + rage-quit risk before Saturday's financier demo.
    Gestures move the whole PAGE, not the map. Pinch-zoom / drag applied to the entire webpage (GUI slides off-screen) instead of the map. On touchscreens, and reportedly on ONE MacBook w/ a Magic Mouse. ← real bug.
    (Historical) iOS slider touch — carried over from Day 3, thought fixed by touch-action: none on the box + a cluster reboot. See §5.

2. Issue #1 — FIXED (removed, not repaired)

Decision: remove the info element entirely rather than attempt an unverifiable tap-to-toggle fix. Rationale:

    The info text was low-value inherited cruft (same pattern as the retired BikeabilityInfoTile / BIWeightsControlTile — this whole slider was based on borrowed code).
    The booth presenter agreed it's not needed.
    Removal kills the freeze with certainty; a fix would've been a blind deploy to prod.

Change (src/components/BikeInfrastructTile/mapContent/BikeabilityWeightsControl.jsx):

    Removed the import InfoElement from "@components/Elements/InfoElement"; line.
    Removed the <InfoElement content=… /> usage (and the now-orphan {" "}) from the "Bikeability-Gewichtungen" header span.
    InfoElement/index.jsx remains on disk, un-imported — one-line restore (same convention as retired tiles).

Commit: e4a1fcb — "Remove hover-only info tooltip from weights box…". Verified on iPad: freeze on info-tap gone (element no longer exists).
3. Issue #2 — the real diagnosis (IMPORTANT, was mis-scoped at first)

Initial hypothesis was WRONG-ish. We first assumed #2 was purely a missing touch-action (CSS gesture-ownership) problem. The iPad baseline test re-diagnosed it:

    Bug #2 does NOT happen on a fresh map if you never touch the GUI.
    It happens on the handover FROM a GUI element BACK to the map — after opening the weights box, or after entering a route, or after tapping Anwenden/Apply.
    After Apply, the map stays frozen and all gestures hit the page until you close the weights box entirely.
    Recovers after tapping the map a few times (inconsistent count). Worse in landscape than portrait.

Root cause = the SAME freezeMap/unfreezeMap imbalance family as the Day-3 close-freeze and as #1. freezeMap() calls map.dragging.disable() on interaction start; if the matching unfreezeMap() never fires, the map stays disabled → gestures leak to the page. The Apply case is the smoking gun: tap Apply → freezeMap on touchstart → pushWeights runs → the button disables itself (dirty→false) → the element that would've received touch-end is gone/changed → release lost → map frozen until the close-button's separate unfreeze path runs.

Key insight: touch-action CSS cannot fix this. With map.dragging disabled, no gesture pans the map regardless of CSS. This needed a JS fix.
Fixes applied for #2 (two parts)

Part A — CSS safety net (src/app/globals.css, commit 49ae527): scoped touch-action so the map owns its gestures, with the routing panel re-enabled:

css
.leaflet-container { touch-action: none; }
.leaflet-routing-container,
.custom-routing-control { touch-action: auto; }

This is a genuine improvement for gesture-ownership generally, and left in as a safety net — but it is NOT what fixed the reported symptom. (Kept because harmless + defensible; the routing-panel override may not fully win over the parent's none — see §6 caveat.)

Part B — the actual fix: reliable map release (BikeabilityWeightsControl.jsx, commit for this session):

    Removed onMouseEnter, onMouseLeave, onTouchEnd from the control container div. Kept onMouseDown={freezeMap} and onTouchStart={freezeMap} (freeze still happens the instant you touch the control, so the map won't pan while dragging the slider).
    Added a useEffect that registers document-level release listeners (mouseup, touchend, touchcancel, pointerup, pointercancel → all call unfreezeMap()), cleaned up on unmount.

Why this works: freeze on down (local), release at the end of ANY gesture ANYWHERE (document). Can't be lost when a button disables itself or the cursor sits still. Tap = freeze→release (net: interactive). Slider drag = freeze→drag→release.

⛔ Does NOT re-introduce L.DomEvent.disableClickPropagation — that's the Day-2 slider-killer. Slider stays draggable.

✅ Verified on the real iPad: the handover / Apply-freeze is GONE. This was the main reported problem.
4. Deploy performed this session

Followed the Deployment Guide. No branch merge needed (worked directly on main). Sequence: §0 connect + backup tag → git push origin main → docker build --provenance=false … :corner-weights-3 . → docker push → kubectl set image … :corner-weights-3 → kubectl rollout status. Verified on live site + iPad.

Commit history this session:

    e4a1fcb — Remove hover-only info tooltip from weights box (#1)
    49ae527 — Add touch-action to map container (#2 CSS safety net)
    [hash] — Reliably release map on interaction end (fix touch handover/Apply freeze) (#2 real fix)

5. Still open / not fully resolved

    Old iOS slider touch (Day-3 #3): believed OK (reboot + touch-action), but re-test the slider thumb drag with a finger while the iPad is available.
    MacBook + Magic Mouse zooming the page: explicitly deferred. NOT a Saturday device (belongs to a different colleague). The Magic Mouse is a touch surface (swipes = gesture events), so it's probably the same gesture-ownership family — likely helped by the §3 CSS but unverified. Cleanup-week item.

6. Caveats / watch-outs

    Routing panel finger-scroll: the touch-action: auto override on .leaflet-routing-container may lose to the parent .leaflet-container { touch-action: none } (an ancestor's none can override a descendant's auto). If routing is used at the booth, test finger-scrolling the directions list. If broken, move touch-action: none onto a wrapper that isn't an ancestor of the controls. (Moot if routing isn't demoed.)
    Local testing lies for touch/map: no backend locally → data 404s → the loading overlay (z-[900]/z-[1000] in BicycleInfrastructTile.jsx) sits over the map and eats interaction. "Can't move the map locally" is EXPECTED, tells you nothing. Also, touch-action has zero effect on a desktop mouse. Trust only the iPad/prod. (Confirmed again this session.)
    The freeze/unfreeze pattern has bitten this project repeatedly (Day-2 introduced it, Day-3 patched close, Day-4 made release bulletproof). If touch weirdness recurs, suspect this first.

7. ⭐ NEW ISSUE — handed to next instance (start here)

During iPad testing of corner-weights-3, a new, separate error appeared. It is unrelated to the freeze/touch-handover work above (which is now working). Alex switched to a fresh instance to tackle it with clean context.

→ Next instance: get from Alex: exact symptom, which view/gesture triggers it, portrait vs landscape, and whether it repros on prod corner-weights-3 only or also earlier. Then request the relevant component file(s) before proposing anything. Remember the project rule: touch/map/data bugs are only honestly verifiable on the real iPad or prod — the iPad is with Alex TODAY, so use that window.
8. Known noise (NOT bugs — do not chase; carried forward)

    "Cannot update a component (Batcher/Router) while rendering" → pre-existing Recoil setState-in-render.
    BicycleIconGreen.svg width/height modified → navbar warning.
    404 /sensebox/… + "Failed to fetch biSegment data" → no local backend.
    woff2 preload warning.
    MouseEvent.mozPressure/mozInputSource is deprecated → Firefox chatter only.
    ChunkLoadError / "literal not terminated" → corrupted .next, nuke it (pkill -f "next dev" → rm -rf .next → npx next dev).
    Dependabot vulnerability count on push → known noise.

9. Safety reminders

    Undo a file: git checkout <file>. Rollback prod: kubectl rollout undo deployment/frontend → corner-weights-2.
    Retired components (BikeabilityInfoTile, BIWeightsControlTile, now also InfoElement) on disk, un-imported — one-line restore.
    ⛔ Do NOT re-add L.DomEvent.disableClickPropagation to the weights control (Day-2 slider-killer).
    Deploy always from main, tag with --provenance=false, never reuse a tag.

