# Loading screen shot list

The pictures behind the loading screen are illustrations for now. They are placeholders for real
captures from our own server. This is what to capture once the map has a sky, dressed buildings
and the final guns. Only our server, our map and our players. Nothing from other servers or games.

## How to capture

- 1920x1080 or larger, 16:9. JPG, under 250 KB after export (quality about 80).
- Console before shooting: `cl_drawhud 0`, `r_drawviewmodel 0`, `net_graph 0`. Hide the next-step card and chat.
- Use the Camera tool (or `thirdperson` off and a free camera) and a low field of view (`fov_desired 54` to 60 through the camera's zoom) for a film look. No fisheye.
- **Keep the subject in the right two thirds.** The left third is covered by the logo and the notes, and the bottom fifth by the progress bar. Leave both dark or empty.
- Dusk, dawn or night. Midday looks flat. If StormFox is in, set the time rather than waiting.
- Stage it with 3 to 6 people in the right jobs and uniforms. Nobody jumping, nobody with a physgun or toolgun out.
- Hold still. The page adds its own slow pan and zoom, about 8 percent, so leave a little spare room at every edge.

## Shots

| File name | Scene | Framing |
| --- | --- | --- |
| 01_the_line.jpg | The fence at dusk | Low camera beside the patrol road, fence running from the right foreground to the horizon. One Border Patrol truck far down the road with headlights on. |
| 02_port_of_entry.jpg | Port inspection | From the back of the queue, eye height. Two or three cars with brake lights, booths lit, one CBP officer at a driver's window on the right. |
| 03_desert_run.jpg | Desert run at night | Camera low in the brush behind two runners crouching (right of centre). A patrol truck on the ridge beyond with lights on. |
| 04_river_crossing.jpg | River crossing at first light | From the near bank, reeds in the left foreground. Two people wading mid river on the right, the gated bridge behind. |
| 05_nuevo_arroyo.jpg | Cartel convoy | Street level in Nuevo Arroyo at blue hour. Three vehicles rolling out, headlights on, the church tower on the right. Two lookouts on a corner. |
| 06_highway_stop.jpg | Traffic stop | Roadside, 15 m back. Patrol SUV with light bar on behind a stopped car, officer at the window. Mesa on the horizon. |
| 07_secondary.jpg | Vehicle search | Secondary inspection bay. Trunk open, one officer searching, one watching the driver who has hands on the hood. |
| 08_booking.jpg | Booking | Inside the PD. Suspect in cuffs at the desk, officer at the terminal. Light from the desk lamp and windows only. |
| 09_freight.jpg | Freight at the port | A loaded truck in the cargo lane, CBP officer with a clipboard pose, depot behind. |
| 10_ems.jpg | Medics at work | Night street, ambulance lights, one medic kneeling over a downed player, one officer holding the scene. |
| 11_cartel_meet.jpg | The handover | Rancho or back lot. Two groups facing each other, a crate on the ground between them, one car's headlights as the only light. |
| 12_tower.jpg | Watching the line | Behind a Border Patrol agent with binoculars or a rifle lowered, looking out over the desert toward the fence. |

## Putting them in

1. Drop the JPG into `loading_screen/bg/` with the file name from the table (the first six replace the illustrations).
2. For a new file, add one line to `backgrounds` in the CONFIG block of `index.html`: `{ src: "bg/07_secondary.jpg", caption: "Secondary inspection" },`
3. Run `node branding/tests/test_loading.js branding/loading_screen/index.html branding/loading_screen` and publish.

## Short video loops

Not built on purpose. Video would add megabytes to every join while the player is already
downloading the server, and the game's loading browser plays video unreliably. If it is wanted
later, one muted 6 to 8 second 720p loop under 2 MB on top of the stills is the safe ceiling.
