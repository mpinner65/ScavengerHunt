# Scavenger Hunt — Phase 1

A native SwiftUI iPhone app with a colourful adventure dashboard, six feature cards, illustrated scenery and local progress. No paid services, accounts, API keys, third-party packages or internet connection are required.

## Open and run

1. Unzip this folder and open **ScavengerHunt.xcodeproj**.
2. Select the **ScavengerHunt** scheme and an iPhone simulator, then press **Run**.
3. For a physical iPhone, open the app target’s **Signing & Capabilities**, choose your Apple development team and change `com.mattpinner.ScavengerHunt` if that bundle identifier is already taken. Connect your iPhone and run.

Requires **Xcode 15.4 or later** and **iOS 17 or later**. The project targets iPhone and supports portrait and landscape. A simulator does not need a signing team. No generator or package installation is needed.

## XCTest build fix

Open this included `.xcodeproj` directly from a newly extracted folder. If you previously copied files into another project, keep the test folder out of the app target. `CoreTests.swift` belongs only to the **ScavengerHuntTests** unit-test target.

The app target explicitly excludes `CoreTests.swift`. The test target enables **Enable Testing Search Paths** and defines `SCAVENGER_HUNT_TESTS` in **Active Compilation Conditions**. Test-only source is guarded by that condition so it cannot import XCTest or import the app into itself during a normal app build. The standalone macOS script defines its own `SCAVENGER_CORE_TESTS` condition.

For an existing project, select `CoreTests.swift`, open the File Inspector, uncheck **ScavengerHunt** under **Target Membership**, and leave **ScavengerHuntTests** checked. Match the test-target settings above, then choose **Product → Clean Build Folder** and build again. No XCTest framework should be added to the app target.

## Included

The launch screen uses a centred illustrated teal-and-orange compass with a leaf and gold sparkles, the app name and “Find. Explore. Discover.” on the app’s cream background. The transparent PNG artwork is included in `LaunchCompass.imageset`. It is a native launch screen with no artificial delay; iOS controls how briefly it appears. To check it, fully stop the app and launch it again rather than returning from the app switcher. See `LAUNCH_ICON_SETUP.md` to add these assets to an existing project.

Hunt cards now have colourful object artwork. Red, blue, green, yellow and orange prompts show a matching glossy object with a written colour label. Other prompts use coloured symbols. A separate checkmark shows completion without replacing the object’s colour. All artwork is bundled or drawn locally, so it works offline and existing progress remains compatible.

| Feature | Phase 1 behaviour |
| --- | --- |
| Quick Hunt | Five randomly selected, unique challenges; clues, manual check-offs and points |
| Photo Hunt | Playable visual prompts with manual check-offs; camera capture and photo checking are future work |
| Outdoor Hunt | Five random nature challenges with guidance for observing without disturbing wildlife |
| Create a Hunt | Name a hunt; add 1–20 challenges, optional clues and 5–100 points per challenge; start and resume it |
| Multiplayer | Honest preview with a link to create a shared, pass-the-phone hunt; no online play yet |
| Offline Mode | Shows the included challenge packs and explains on-device saves |
| Rewards | Eight automatic badges, total finds, total points, completed hunts and a level every 500 points |
| Bottom navigation | Home, My Hunts, Rewards and Settings, each with its own navigation stack |
| Settings | Explorer name, haptic feedback and confirmed progress reset |

## Play a Quick Hunt

Tap **Quick Hunt → Start Quick Hunt**. Find each object and tap **Mark found**. Each built-in challenge earns 15–30 points. Completing every challenge adds one **50-point bonus** and moves the hunt into completed history. A found challenge cannot award points twice. There is no timer.

Close the app at any point. Reopening restores the same hunt, the same random challenges and the same found items. Resume from Home or My Hunts. Only one hunt can be active at a time. Ending a hunt early removes that active hunt and its points after confirmation. Completed history is retained.

## Offline saving and privacy

All 34 built-in prompts and all artwork ship inside the app. No network requests are made. The app does not request camera, photo library or location permissions in Phase 1. There is no analytics, advertising or account system.

An atomic JSON file in Application Support stores the explorer name, settings, active hunt and completed history. Points, levels and badges are derived from that history. Changes are saved before they appear in the UI. A previous valid copy is kept for recovery. An unreadable save is not silently reset; the app explains recovery or offers an explicitly confirmed fresh start. Reset archives the old files inside the app’s data folder.

Saves are on this device; there is no cloud sync or in-app export yet. Deleting the app removes its data. Custom hunt drafts are temporary until started. Photo Hunt uses self-reported finds. Rewards have no monetary value.

## Project layout

- `ScavengerHunt/App`: entry point, shared observable store and tab navigation.
- `ScavengerHunt/Core`: Foundation-only models, challenge catalog, scoring and file persistence.
- `ScavengerHunt/Design`: colours, reusable components and native vector scenery.
- `ScavengerHunt/Features`: dashboard, hunt flow, custom editor, history, rewards and settings.
- `ScavengerHunt/Resources`: app icon, launch-screen storyboard, illustrated compass, colour assets, Info.plist and privacy manifest.
- `ScavengerHuntTests`: scoring and save/recovery tests.
- `Scripts/run-core-tests.sh`: run the same core tests on macOS without an iPhone simulator.

## Validation

Use **Product → Test** in Xcode with an iPhone simulator, or run `bash Scripts/run-core-tests.sh` on a Mac for the core scoring and persistence tests. See `VALIDATION.md` for the checks performed on this delivery.

## Next phases

Camera capture, a saved photo gallery, reusable custom-hunt templates, time limits, cloud backup and online multiplayer can be added on this foundation. They are not represented as working features in this version.
# ScavengerHunt
