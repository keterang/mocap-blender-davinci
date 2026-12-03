# Stage 2: Blender

Not started in this log. Everything here is **Plan**.

## Two routes

| Route | Good for |
|---|---|
| Live stream with Rokoko's add-on | Previewing on a character while moving |
| Export a file from Studio and import it | Final animation |

## Add-on

[rokoko-studio-live-blender](https://github.com/Rokoko/rokoko-studio-live-blender) (**Source**)

- Needs Blender 2.80 or later and Rokoko Studio 2.4.8 or later. No upper Blender version is stated.
- Install: download the ZIP, then Edit, Preferences, Add-ons, Install, and enable it.
- Live: in Studio turn on streaming to Blender with "Include Connection" (default port 14043). In Blender press N, open the Rokoko tab and press Start Receiver.

## Import and retarget

1. Import the FBX. Search summaries of Rokoko's guide say to tick Automatic Bone Orientation.
2. Check frame rate and scale before anything else.
3. In the add-on's Retargeting panel choose source and target, then Build Bone List.
4. Check every bone in the list.
5. Put both armatures in the same pose. Turn on Auto Scale if sizes differ.
6. Press Retarget Animation.

## Clean up

- [ ] Feet sliding or sinking
- [ ] Hands passing through the body
- [ ] Jitter in fingers and wrists
- [ ] Start and end poses

## Record in the log

Blender version, add-on version, export settings, bone list fixes.
