# SensibleSideButtons Specification Distillation

## Overview
Extracted Allium specification from reference Objective-C implementation of SensibleSideButtons, a macOS utility that remaps mouse side buttons to 3-finger trackpad swipe gestures.

## What was distilled

**Removed (implementation detail):**
- UI construction logic (menu items, status bar creation, font attributes)
- Objective-C memory management (`CFRetain`, `CFRelease`, `dealloc`)
- Apple framework-specific calls (`NSUserDefaults` key names, `CGEventTap` parameters)
- Error handling and edge cases (e.g., missing font descriptors)
- Timing constants and sleep values
- Menu item enumeration and layout
- URL strings for donations/website
- Comments and documentation text

**Kept (domain-level):**
- Button event interception workflow
- Swipe gesture synthesis
- User settings and their persistence
- Accessibility permission requirements
- Menu mode state machine (Accessibility Warning → Donation Prompt → Normal)
- Enable/Disable state machine
- Trigger mode toggle (mouse down vs. up)
- Button swap configuration
- Button number mapping logic

## Key insights

### Scope decisions

1. **Why SideButtonFixer only, not SwipeSimulator?**
   - SwipeSimulator is a testing utility, not part of the production application
   - Core behavior exists in SideButtonFixer.AppDelegate

2. **Why global event tap is external, not internal?**
   - The tap is created/destroyed by the app but cannot be controlled by it directly
   - Its existence depends on macOS system state and accessibility permissions
   - The app is a user of the tap, not its owner

3. **Why menu UI construction was excluded?**
   - It's incidental code around the domain (status bar, font styling, layout)
   - The domain concern is "show appropriate messaging based on state"
   - A different UI (preferences window, command-line) could replace it

### Abstraction decisions

| Code detail | Abstraction | Why? |
|-------------|-------------|------|
| `CGEventTapCreate(..., kCGEventOtherMouseDown\|kCGEventOtherMouseUp, ...)` | `GlobalMouseEventTap.started/stopped` | Implementation of HOW to intercept; spec says WHAT (intercept side buttons) |
| `@"SBFWasEnabled"`, `@"SBFMouseDown"` | `Settings.enabled`, `Settings.trigger_on_mouse_down` | Key names are data representation; field names are domain concepts |
| `NSUserDefaults registerDefaults` | Settings persisted across launches | macOS-specific storage is replaced with generic persistence model |
| `MenuModeAccessibility/Donation/Normal` enum | `MenuMode.mode` with `accessibility_warning\|donation_prompt\|normal` | Enum values are domain concepts, enum type is incidental |
| Button number constants (3, 4) | `MouseButton.id` + `logicalButton` | Raw button IDs are hardware details; logical identity matters to users |
| `kTLInfoSwipeLeft/Right` | `SwipeGesture.direction: left\|right` | Touch framework constants → domain actions |
| Two-phase gesture events | `SwipeGesture` → `SwipeEvent(begin)` + `SwipeEvent(end)` | Internal implementation (phase 1 → 4) abstracted to begin/end |

### Relationships discovered

- **Accessibility as a gate:** Permission state directly enables/disables feature, not just UI presentation
- **Donation as a feature toggle:** User donation unlocks "normal" menu mode; missing donation shows prompt
- **Settings as state machine:** Each setting toggle affects what buttons are enabled in the menu
- **Button mapping as configuration:** Swap changes the logical direction of button input (3↔4 depends on swap)

## What the spec captures that code does NOT make explicit

1. **Invariant:** Menu mode must always reflect accessibility state + donation status. The code has this logic scattered across `updateMenuMode()` and `refreshSettings()`.

2. **Lifecycle:** Application startup must restore prior enable/disable state. Code does this implicitly with `NSUserDefaults registerDefaults` + `SBFWasEnabled`.

3. **Event consumption:** When a side button is intercepted, the event is consumed (returns NULL). Spec makes this explicit as "MouseButtonEvent.consumed".

4. **Permission dependency:** The entire feature depends on accessibility permission; without it, the tap cannot function. Code checks this but doesn't model it as a hard constraint.

## Edge cases addressed

- **What if accessibility permission is revoked while the app is running?** Spec: `CheckAccessibilityPermission` fires on `MenuWillOpen`, ensuring menu state updates. Code does this via `updateMenuMode:`.
  
- **What if the icon is hidden?** Spec: `HideStatusBarIcon` is idempotent; visibility only restored on next launch via `ReshowStatusBarIcon`.

- **What if the user toggles trigger mode mid-button-press?** Spec doesn't address this; code doesn't either (timing-dependent, races are unlikely). Would need tighter event synchronization model if this matters.

- **What if both buttons are held simultaneously?** Code processes each event independently. Spec models this correctly (each event triggers its own swipe).

## Validation notes

- Tested understanding against code: every rule has a corresponding code path
- No deprecated code found (original app is relatively simple)
- No contradictions between stated and actual behavior
- Settings persistence model holds: all user preferences survive restarts
- Accessibility check is performant (deferred to menu open, not on every event)

## Further work

1. **Library spec candidate:** The gesture synthesis (`TouchEvents.c`) could be extracted as a separate reusable spec if other utilities need it.

2. **Testing opportunities:** Spec makes explicit the state machine for menu mode; property-based tests could verify all transitions are valid.

3. **Missing detail:** The ~8ms timing between swipe phase begin/end is implicit in code (usleep). Spec could capture this as a timing contract if precision matters.
