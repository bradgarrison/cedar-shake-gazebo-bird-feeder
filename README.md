# Cedar-Shake Gazebo Bird Feeder

**An eight-sided, 3D-printed bird feeder with a cedar-shake roof that twists off for easy refills.**

![The tall feeder on a pole in the backyard](photos/12_tall_feeder_on_pole.jpg)

I wanted a feeder that looked good in the backyard, was easy to fill, and could handle Michigan weather. The other requirement was that it had to hold enough seed to last a few days. Getting there took a few more tries than I expected.

**Print files and print profiles:** [MakerWorld](https://makerworld.com/en/models/3885189-cedar-shake-gazebo-bird-feeder) (two Bambu Studio projects, 12 named plates each), or the same two 3MF files under [Releases](../../releases) here. Free to download and print for personal use.

## Ten versions and a few hungry squirrels
Over more than a year, I went through ten printed versions in my Michigan backyard. Wet seed sat in the bottom and set like concrete. Thin walls went brittle in the sun and cracked when I filled them. The top hook broke more than once, and squirrels tore up two feeders and chewed through the side of the tube.

So I started over and designed this one from scratch. It has a steep hopper so seed slides to the ports, a sloped tray that drains water, a solid 10 mm hanging loop, ASA throughout, and a pole mount with room for a squirrel baffle. And since I frequently refill it, the roof comes off with a quick twist.

| | | |
|---|---|---|
| ![Both sizes side by side](photos/01_both_sizes_low_angle.jpg) | ![The cedar-shake roof up close](photos/05_roof_closeup.jpg) | ![Refill kit and mounts](photos/07_refill_kit_and_mounts.jpg) |
| Standard and tall | Shingles, grain and hip caps | Refill kit, post mount, pole mount |

## Features
- **Two sizes:** the tall feeder holds about 5.7 US cups (1.35 liters) of seed, and the standard feeder holds about 4.7 cups (1.11 liters).
- **Twist-off roof:** a quarter-turn lock that snugs into place. No tools, nothing to pry.
- **Cedar-shake detail:** individual shingles with wood grain, uneven edges, and hip caps.
- **Eight feeding ports** with a continuous octagonal perch.
- **Built-in drainage:** a sloped tray with eight drain slots under a wide roof overhang.
- **Mount it your way:** hang it from the roof loop, or use one of the separate mounts for 3/4" EMT conduit, 3/4" steel pipe, or a square post (4×4, 100 mm, or 75 mm).
- **Optional seed-level indicator:** a red cage inside the tube shows the seed level through the windows.
- **Optional refill kit:** a funnel and a scoop sized for your feeder.

## What's in this repository
| Folder | What it is |
|---|---|
| [`cad/`](cad) | STEP files of all five mounts, plus the mount thread on its own on a plain disc, for designing your own mounts and add-ons |
| [`docs/`](docs) | [Assembly instructions](docs/instructions.md), the [ASA printing guide](docs/printing-in-asa.pdf), and the pole size guide |
| [`photos/`](photos) | Pictures of the printed feeders |
| [Releases](../../releases) | The two ready-to-print 3MF files (Tall and Standard), and the STEP files as one zip |

## What to print
- **Needed:** a body (tall or standard) and the roof.
- **Choose how to put it up:** hang it from the roof loop (no mount needed), or print one mount: conduit, pipe, or post. The conduit and pipe mounts include the thumb screw.
- **Optional:** seed-level indicator, refill kit, and two small fit-test plates.
- **Full build:** about 39 hours and 630 g of ASA on an X1C at 0.20 mm (tall body, roof, conduit mount and indicator; Bambu Studio estimates). Each print profile has 12 named plates. Just print the ones you need.

## Before you print
- **Start with a clean plate and glue stick.** Wash the textured PEI plate, let it dry, then add a thin, even layer of glue stick before each large ASA print.
- **Print the fit tests first (optional but recommended).** The roof lock and mount thread are tight-fitting, and the fit varies a little with your printer and filament. Better to find out on a short test than at the end of a 39-hour build. PLA is fine for a first check; your feeder filament is best.
- **Turn Flow Dynamics Calibration OFF** when you send the body and the roof. They cover the area where the printer draws its calibration lines.
- **No outer brim on the body or roof.** The body is 242 mm across, so a brim would run off the 256 mm bed.
- **Use normal supports, not tree supports,** under the perch and spokes. They're already set in the profile, but check the preview before you print. They take a little effort to remove but come off clean. Pull the small support post out of the pole socket, too.

## Printing in ASA
ASA shrinks as it cools, and a cold draft on one side of the printer can curl that side of the print. On one of my prints, the side of the perch facing the printer door came out rough and curled. I suspect the draft from a window four feet away.

- Use an **enclosed printer**, away from open windows, fans, and heating vents.
- **Warm it up:** heat the bed to 100 °C with the door closed for 20 to 30 minutes before you start.
- **In a cold room, insulate the outside of the door.** Keep the printer's vents clear.
- **Dry your ASA** before printing and keep the printer door closed until the print has cooled. Ventilate the room without blowing cold air across the printer.

The full guide, with photos of what went wrong and what fixed it: [Printing the Gazebo Bird Feeder in ASA - What Worked on My X1C](docs/printing-in-asa.pdf).

## Want to use PLA instead?
Go for it. It's easier to print than ASA and should look great, but it won't hold up as long in the sun and rain. I've only printed the full feeder in ASA. Make two changes in Bambu Studio before you slice:

1. **Change the filament to PLA** in the Filament list, so the temperatures and fans change with it.
2. **Give the body's supports a little more room,** or they may stick to the perch:
    - On the **Prepare** tab, find **Process** on the left and switch it from **Global** to **Objects**.
    - Click the **body** in the list.
    - Turn on **Advanced**, then open the **Support** tab.
    - Change **Top Z distance** from 0.1 to **0.2 mm**.

Make that change under Objects, not Global. The setting is saved on the body itself, so the Global one won't affect it.

## Mounting and hardware
![Which pole mount: measure across your pole](docs/pole_guide.png)

- **Which mount? Measure across your pole,** then print the one mount that matches. Both pole mounts are called "3/4 inch", but that is a trade size, not what a ruler shows. In the US, any big box or hardware store carries both kinds of pole.
- **About 23 mm (0.92") across: the conduit mount.** This is 3/4" EMT conduit, the light, thin-wall pipe from the electrical aisle, with smooth ends.
- **About 27 mm (1.05") across: the pipe mount.** This is 3/4" black or galvanized steel pipe, the heavy, thick-wall pipe from the plumbing aisle, usually with threaded ends. Outside the US it is sold as DN20 or 3/4" BSP pipe.
- The same thumb screw fits both pole mounts, and each mount has its size on the side.
- **4×4 wood post (89 to 90 mm or 3.5" square):** the post mount and 4 exterior deck screws, #8 or #10, 1¼" to 1⅝". There are also post mounts for 100 × 100 mm and 75 × 75 mm posts.
- **Squirrels:** put a dome baffle on the pole below the feeder, and keep the feeder 8 to 10 ft from anything a squirrel can jump from.
- **Hanging:** a hook or chain through the roof loop.

Step-by-step assembly: [docs/instructions.md](docs/instructions.md). A metric version of the pole guide is in [`docs/`](docs/pole_guide_metric.png).

| | | |
|---|---|---|
| ![Standard feeder hanging](photos/08_standard_feeder_hanging.jpg) | ![Hanging by the shed](photos/10_hanging_by_the_shed.jpg) | ![Tall feeder on the pole, from above](photos/13_tall_feeder_from_above.jpg) |

## Remix it
The [`cad/`](cad) folder has STEP files of all five mounts, plus the mount thread on its own on a plain disc. They open in almost any CAD program (Fusion, FreeCAD, Onshape, SolidWorks), so you can change a mount to fit your pole or design your own mounts and add-ons.

Made something for it? I'd love to see it. On MakerWorld, choose "Remix" when you upload and paste the [model page's link](https://makerworld.com/en/models/3885189-cedar-shake-gazebo-bird-feeder), and your version will show up there for everyone to find.

**Want to sell prints?** You're welcome to. Make an annual donation to one of these bird charities: [Bird Center of Michigan](https://birdcentermi.org/), [Cornell Lab of Ornithology](https://birds.cornell.edu/home/), [American Bird Conservancy](https://abcbirds.org/), or [BirdLife International](https://www.birdlife.org) (or its partner in your country). Then email the receipt to feeder@bradgarrison.com and tell me where you'll be selling, and I'll send you a written license to sell prints.

## License
Brad Garrison, 2026. Everything here (models, STEP files, pictures and text) is licensed [CC BY-NC-SA 4.0](LICENSE): share and remix it with credit, not for commercial use, under the same license. See above if you'd like to sell prints.

## Support the design
If you print it, please leave a comment on [MakerWorld](https://makerworld.com/en/models/3885189-cedar-shake-gazebo-bird-feeder). Questions about fit and printing are welcome there or in this repository's Issues.
