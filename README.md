# Martial Arts Creator Kit

Create a fighting style or add moves to an existing style in Project Zomboid Build 42. Import an animation, mark its hits and export a separate mod ZIP.

**[Open the editor](https://senatorcrafty-cloud.github.io/martial-arts-creator-kit/)** · [Download the offline kit](https://senatorcrafty-cloud.github.io/martial-arts-creator-kit/Martial-Arts-Creator-Kit.zip)

## First time here?

For precise hit timing, use a desktop or laptop. On a phone, scroll below the preview to reach the editing controls.

1. Open the editor and choose **Tutorial → Ground Pound** to practise marking hits with the included example.
2. For a playable style, exit the tutorial and choose **Martial Arts → New martial art**. Add a name, author and a standing attack you have permission to use.
3. Review the contact frames, save an editable project and choose **Export mod**. Test the add-on in a separate save.

Your animation files stay in your browser. A saved `.makit` project includes the source files, so check its contents before sharing. The editor works without installing Project Zomboid. To play a style, enable [Martial Arts Core](https://steamcommunity.com/sharedfiles/filedetails/?id=3812456765). Weapon projects also need [Martial Arms](https://steamcommunity.com/sharedfiles/filedetails/?id=3823941212).

## Offline setup

**Extract the entire ZIP first.** In the extracted folder, double-click **Martial Arts Creator Kit.html**. On Windows, **Start Creator Kit.cmd** also opens the editor in your default browser. You can move the folder anywhere. Keep the launcher beside the HTML file.

If a link shows `ERR_FILE_NOT_FOUND`, press **Ctrl+O** in your browser and select **Martial Arts Creator Kit.html** from the extracted folder. The source file `page.html` is a build template.

You can also give a creator just **Martial Arts Creator Kit.html**. It includes one example animation and works offline without a server, Blender or Python.

To play a generated mod, use **Martial Arts Core 0.5.0 or later**. Weapon styles and weapon move packs also require **Martial Arms 0.6.0 or later**. The kit exports a separate add-on.

## Preview your installed PZ models

1. Select **PZ models… → Add folder** above the preview. In a browser with a native folder picker, choose your `steamapps/common/ProjectZomboid` folder. The kit looks for the two body meshes, their textures and vanilla weapons. If prompted for `models_X`, select `ProjectZomboid/media/models_X` instead.
2. Add the Martial Arms folder `SenatorMartialArms/42/media/models_X` for the Jian, staff and other mod weapons. In Steam Workshop installations, look under `steamapps/workshop/content/108600/3823941212/mods`.
3. **Choose files** also works. Select `MaleBody.x` and `FemaleBody.x` in `media/models_X/Skinned`, optional `MaleBody02a.png` and `FemaleBody02.png` in `media/textures/Body`, and any held .x meshes from `models_X/weapons`. Bodies without textures use neutral shading.
4. Import an animation or start Ground Pound. Switch between **Male**, **Female** and **Mannequin**. Toggle **Skeleton** for the PZ joints in blue and **Source motion** for the original rig in gold. Drag to orbit and scroll to zoom.
5. For Martial Arms, the kit picks representative meshes for each style and follows the selected equipment for new styles. Click the weapon name to override either hand or hide the weapons. Orange marks the primary weapon and blue the off hand. A two-handed grip has one weapon. Check that the other hand meets the handle. Yellow marks a contact.

Native PZ clips use their Prop1 and Prop2 tracks when available. **Hand guide** estimates a grip for a missing track or when you select Follow hands. It cannot create a weapon track or correct an imported grip. Flexible weapons show a rigid reference, with nunchaku folded. Check alignment, reach and any model-specific offsets in game.

Model selection lasts for this tab. Use **Clear models** to release the files, or select them again after a reload. The kit works offline and leaves models and textures out of the project, mod ZIP and poster.

## Learn with your own animation

Choose **Tutorial** in the toolbar or **Choose a tutorial** on the opening screen. Each walkthrough uses a separate project. Exit to return to your previous work. Files stay on your computer.

- **Martial Arts move pack** adds a normal attack, a special or both to one of 18 styles. Pick the parent, name the pack and enter your author name. Import a standing attack. Check the proposed contacts, choose mastery and confirm the hits. In game, select the style in **K** and enable automatic combos for normal attacks.
- **Martial Arms move pack** adds a switchable sequence to one of 19 weapon styles. Pick a swing that fits the parent’s grip. Mark one impact with **H**. Enable the sequence in **K → Weapons** with the parent weapons equipped. Use **PZ models** to check both bodies with the weapon, then verify in game.
- **Retarget my animation** starts with your own baked humanoid clip. Include any external .bin files with a .gltf. Open **Bone map & take**, choose the take and match the starred joints. Each source bone can only be used once. Choose **Retarget & review**, play through the take and compare the gold source motion with the PZ skeleton. Adjust axes or hip travel if needed. A native PZ .x already has the right skeleton and goes straight to motion review after the explanation.

After retargeting you can **Save project** for later or continue into either move pack. Each walkthrough covers one clip. Use **Save project** at the end, exit the tutorial and open the downloaded .makit to add more clips, trim or adjust speed. **Export move pack** creates a playable add-on ZIP. Keep the .makit file to edit the source project. Test with the required mod versions before sharing.

## Try Ground Pound

Choose **Tutorial → Ground Pound** to practise without supplying a file. Your open project stays in memory. **Restart** resets the exercise. **Exit tutorial**, **Escape** and **Finish** return you to your project.

1. Name the practice style and enter the author, or keep the example values. The kit loads Core’s MMA Ground Pound for you.
2. Press **Play**. Watch all four punches in the same 2.60-second clip. Try half speed or drag to change the view.
3. Select a strike to jump to its frame. Look for the gold ring around the fist. Press **Mark hit** or **H** for each impact. Marking the same frame again removes the marker.
4. Choose **Check hits**. Compare the automatic suggestions with Core’s timing. At 30 fps the left fist lands at frames 26 and 44, the right at 34 and 54. Tick **Hit frames confirmed**.
5. In **Stance**, choose **Use current frame** at frame 0. Rotate the left forearm a few degrees on one axis. Choose **Play transition** and watch the fighter return to the edited guard.
6. In **Speed**, click **Apply speed** twice. The first range doubles the entry speed from 0 to 26. The second halves the recovery speed from 54 to 78. **Play edited move**, then confirm the retimed hits. The clip now runs for 2.97 seconds at 30 fps. Its four impacts move to frames 13, 21, 31 and 41.
7. **Save project** optionally downloads `ground_pound_practice.makit`. Open it in the kit to revisit the final step with your name, markers, stance and speed edits. Older practice saves resume at the stance step. **Preview export** lists the attack and the separate guard made from that one source. Choose **Finish** to return to the editor.

Ground Pound needs a downed opponent and Core’s mount logic. The tutorial shows the attacker and previews the file list only. To build a playable add-on, start with your own standing attack and follow the steps below.

## Choose a project

**Martial Arts** has two project types.

- **New martial art** creates an unarmed style with its own progression, attacks, specials, chains and guard. Existing unarmed projects reopen in this mode.
- **Existing style · move pack** adds attacks to one of Core’s 18 unarmed styles. Its original attacks, guard, unlocks, mastery and combat speed stay in place. The pack needs the Core build that includes `SMA_StyleAPI.registerPack`.

**Martial Arms** needs Core 0.5.0+ and Martial Arms 0.6.0+. Their Workshop item IDs are 3812456765 and 3823941212.

- **New weapon style** gives you separate mastery. Choose a preset or type a weapon’s exact full item type, such as Base.Katana. Choose an empty off hand, both hands holding the same item, or two separate weapons. For a pair, enter the off-hand item type. These items must already exist in the game or in an enabled equipment mod. Both must be usable hand weapons. A preset selects exact items, not every weapon in a category.
- **Existing style · move pack** shares one of the 19 parent arts’ equipment checks, learning requirement and mastery. It adds a selectable sequence to Weapons. Players can enable the pack or switch back to the original sequence. The pack does not splice attacks randomly into stock combos.

## Add moves to an existing martial art

1. Select **Martial Arts → Existing style · move pack**. Choose the parent, for example **Boxing**. Give the pack a unique name and author. Keep its ID stable when updating it.
2. Import a standing attack. Choose **Normal attack**, **Special** or **Normal + special**. Set the required parent mastery from 0 to 5. You can make an advanced-only pack. For several impacts in one take, mark all hits. To combine separate single-hit attacks from this pack, use **Build a chain**.
3. Adjust **Speed** if needed. Return to **Move** to check and confirm the impacts. The parent supplies the guard. To switch an existing project to a move pack, save a copy before removing any imported guard or captured stance.
4. Save the project. **Export mod** creates a ZIP containing `Contents/mods/MAP_<id>`. Extract that folder to `Zomboid/mods` and enable it alongside the matching Core build. Install matching versions on server and clients.
5. Learn the parent art and select it in **K**. Added attacks appear alongside its original moves. Use the existing attack controls to toggle moves individually or select a special. Normal strikes join automatic combos. Manual branch paths stay as supplied by Core. Each pack targets one art. Use a different pack ID for another art.

## Import an animation

Drop the animation onto the preview, or use **Choose animations**. The converter runs locally. No model or texture upload is needed.

| Files | What to include |
| --- | --- |
| FBX, including Mixamo | A baked humanoid rig and animation. The mesh is optional. |
| BVH, COLLADA (.dae) | The joint hierarchy and motion. Check the source overlay against the retargeted pose. |
| GLB, glTF 2.0, VRMA | Use a self-contained file or select the .gltf and its .bin buffers together. Remote buffers are disabled. Use float joint tracks without sparse accessors. |
| SMD | Include the skeleton and poses. **Bone map & take → Source FPS** defaults to 30. Set it to the recording rate before editing hits. |
| MD5Anim, ActorX PSA | Supply the animation with its bone hierarchy. Use the take selector for a multi-sequence PSA. |
| PZ DirectX (.x) | Use a single named Bip01 take in text or MSZIP text format. |

**Bone map & take** lets you change takes, fix joint matches and adjust rig axes. When the first frame is the only pose reference, a turned torso can affect facing. Compare both hands and feet using **Source motion**. Try **Follow reference pose**, **Y up · X left** or **Z up · Y left** if the automatic choice faces the wrong way.

Other scene files such as animated VRM, B3D, MS3D, IQM, 3DS, LWS and Blender files are best-effort imports. A scene must expose usable animated joints. Static meshes, unbaked constraints and animation curves that require a missing character rig cannot supply a move on their own. If the reader cannot find the take, bake the action to FBX or GLB in the source program.

## Edit the stance and timing

After importing a clip, use **Move**, **Stance** and **Speed** on the right. All projects have speed controls. Stance editing is available for new unarmed styles, weapon styles and weapon move packs. Save a .makit project to keep the original clips and editable settings.

### Stance

1. Scrub to a balanced frame with both feet on the ground. Open **Stance** and choose **Use current frame**. This captures one guard for the entire project.
2. Pick a joint. Its pivot is circled in gold. Rotate around its local X, Y or Z axis using the sliders or arrow keys. Each rotation carries the attached limb with it. **Reset joint** clears that joint’s adjustments.
3. Choose an attack, return to **Stance** and press **Play transition**. The editor previews a short blend from the guard into that move and back. Use **Show stance** to see the held pose again. The game controls its own blending.
4. The exported guard holds your pose in a one-second loop. An imported guard stays in your project while the captured stance takes priority. **Clear stance** restores the imported loop or the default guard. Check planted feet and weapon grips in the game. Check the hand positions against the weapon. There is no automatic foot locking.

### Speed

1. Select a clip and open **Speed**. Type the first and last source frames, or scrub and choose **Use playhead** under each field. Leave the full trim selected to change the whole move.
2. Enter a speed between 0.25× and 3× and choose **Apply speed**. An orange band means faster, a blue band means slower. Adjacent ranges can share an endpoint. A new range replaces only the overlap. Apply 1× to clear part, use × to remove a row, or choose **Reset speed** for the entire clip.
3. **Play edited move** uses the same 30 fps samples as the export. Check the new duration and source-to-export hit numbers. The scrubber and gold ticks stay on the original frames so you can keep editing. The playback menu only changes your preview. **Combat speed** is a separate style-wide attack multiplier.
4. Return to **Move** to confirm the hits again. The kit keeps each original contact pose, updates the animation, duration and collision events, and checks the result fits 0.1–30 seconds. Keep contacts inside the trim and at least three frames apart after retiming. Each clip can hold up to 64 speed ranges.

## Build a weapon sequence

1. Choose **Martial Arms** and a project type. Select the equipment or parent art, then enter the project name and author.
2. Drop one file per swing. Use **Move up** and **Move down** to order attacks. Capture a **Stance** or add one **Guard loop** if needed. Without either, the game uses its normal equipped stance. Select the weapon above the preview to check the grip. Verify the equipped prop and weapon reach in game.
3. Scrub to the impact frame and press **H** or **Mark hit**. Each weapon swing needs exactly one confirmed contact inside the trim. Limb extension cannot determine blade contact. If you change weapon settings, confirm the timing again. Weapon stats come from the item and Martial Arms.
4. Choose mastery 0–5 per swing. New styles need a starting attack at 0. Packs can start higher. The sequence skips attacks that are still locked. Each follow-up takes another attack press.
5. Save the .makit project. Export and extract the **MAW_** folder under Contents/mods to Zomboid/mods. Enable Core, Arms, the add-on and any required equipment mod. Match versions on clients and server.
6. Meet the skill or parent requirement, equip the weapons, open **K → Weapons**, select the generated entry and choose **Enable**. One creator sequence can be enabled at a time. Disable it to restore the original attacks. Test movement, facing, contact, both body types and multiplayer before distribution.

## Make your first unarmed style

1. Enter a style name and author. The kit derives a stable ID. Check it under **Unlocks & settings**, especially for non-Latin names. Use level 0 to learn the style immediately. Keep the same ID for updates.
2. Drop a short supported humanoid animation onto the editor. For a first attempt, use a standing jab. Leave **Use as** on Normal attack and **Mastery** at 0.
3. Turn the preview by dragging. Scroll to zoom. On the mannequin, the orange limbs are the fighter's left side. Blue is the right side. **Source motion** overlays the FBX skeleton in gold. Check the guard, shoulder rotation, wrist alignment, feet and direction from the front and side. Use **Bone map & take** if needed.
4. Scrub the timeline. A suggested hit is an estimate based on limb extension. Click its number to jump to it. Use **×** to remove unwanted hits and **Mark hit** to mark the actual contact. Use the trim buttons to remove lead-in or dead time. Confirm the hit frames after reviewing them.
5. Add more attacks, specials or a guard loop. Set damage and stamina multipliers, reach, push, knockdown and mastery per attack. Core uses its own guard, directional footwork and dodges when you supply only attacks.
6. **Save project** downloads a .makit file containing the original files and editable settings. Keep it private unless you have permission to redistribute the sources. **Open project** reloads it.
7. **Export mod** downloads a ZIP. Copy the folder directly inside `Contents/mods` into your local `Zomboid/mods` directory. That folder should contain `42` and `common`. Enable the add-on and Core in an isolated test world. Open **K**, select your style, aim with empty hands and attack.
8. Test against targets and check interrupts, stamina, recovery, both body types and movement. For multiplayer, test with the same Core and add-on versions on all machines. If distributing a mod, check your animation rights and list Core (Workshop item 3812456765) as a dependency. Exporting does not upload anything.

### Multiple strikes

A performance with two impacts, such as a jab and cross, uses two hit markers in one clip. Mark up to eight impacts at least three frames apart, inside the trim. All contacts in that clip share its combat settings. **Build a chain** instead combines two to eight single-hit normal attacks into separate swings. The chain can unlock at or above the highest constituent mastery. For new styles, retain at least one normal attack at mastery 0.

### Animation preparation

- FBX needs an animated humanoid armature with baked transforms and a neutral bind pose. On Mixamo, use FBX with or without skin, a single action and preferably an in-place take. Avoid control rigs with unbaked constraints. Imported FBX meshes and textures are ignored.
- The kit matches common Mixamo, Bip01 and humanoid joint names. For another rig select the corresponding source joints in **Bone map & take**. Check hips, spine, head and both arm and leg chains. Fingers, toes, clavicles, upper spine and neck are optional. Missing joints inherit the target rest transforms. Mismatched axes, unusual bind poses and twist chains need inspection. Some rigs require preparation in a DCC tool.
- Retargeting scales by leg length, aligns joint directions and applies the source's rotation changes. It removes initial horizontal placement and uses one floor adjustment across the take. **Lock horizontal hip travel** holds the hips in place and can cause sliding. It does not add gameplay displacement or solve planted feet with inverse kinematics.
- PZ .x input accepts a single named Bip01 take in text or MSZIP text format with rotation, position and unit scale tracks. Export samples at 30 fps. The timeline starts at frame 0. Review the resampled timing even if the source has another frame rate.
- Use 0.1–30 second takes, up to 50 MB per source and 240 MB across up to 48 clips. Choose only one guard loop. Save frequently with large files.
- The preview uses the selected body’s skin weights. The game determines clothing, collision, animation blending and actual hit reach. Both modes cover standing combat. Paired throws, grapples, floor attacks, custom footwork sets, prop modelling and manual branching are outside this version.

## Recover a project

When browser storage is available, the editor keeps one recovery copy at this location in this browser profile. Wait for **Recovery copy saved** before closing the editor. On reopening, choose **Recover project** to restore the clips and settings or discard the copy. Tutorials keep their own work in the practice save.

Use **Save project** for a portable backup. Moving the HTML, clearing browser data or using a private window can make a recovery copy unavailable. If another tab updates the recovery copy first, save your open work to a file before reloading.

