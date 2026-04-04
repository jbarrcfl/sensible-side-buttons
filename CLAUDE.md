# sensible-side-buttons (Reference Clone)

This repository is a **read-only reference** for the Swift rewrite integrated into ProductivityDaemon.

## What this is

Fork of archagon/sensible-side-buttons — Objective-C/C macOS app that remaps mouse M4/M5 side buttons to 3-finger trackpad swipe gestures (Back/Forward navigation).

## How it is being used

The Obj-C application layer is being rewritten in Swift as `SideButtonMonitor` + `SwipeGestureSynthesizer` inside:
`/Users/jacob/projects/personal/obsidian-quickcapture/ProductivityDaemon/Platform/`

## Decision: Keep TouchEvents.c as-is

`External/TouchEvents.c` and `External/TouchEvents.h` (Nathan Vander Wilt, Apple Public Source License) are being **copied directly** into the ProductivityDaemon Xcode project and bridged via the Swift bridging header. They are NOT rewritten in Swift because:
- `CGEventCreateFromGesture()` is a private Apple API regardless of language
- The C code is 14 years battle-tested with no public replacement available
- Rewriting in Swift `UnsafeRawPointer` provides no safety benefit

## Key source files

| File | Purpose |
|------|---------|
| `SideButtonFixer/AppDelegate.m` | Obj-C reference — being rewritten as `SideButtonMonitor.swift` |
| `SwipeSimulator/main.m` | Gesture synthesis reference — being rewritten as `SwipeGestureSynthesizer.swift` |
| `External/TouchEvents.c` | C HID event synthesis — **copied as-is**, not rewritten |
| `External/TouchEvents.h` | C header — **copied as-is** |
| `External/IOHIDEventData.h` | Private Apple HID structs — **copied as-is** |

## Do not

- Modify this repo
- Commit new code here
- Use this as the implementation target — all code goes in `obsidian-quickcapture`
