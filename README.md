# Floor Plan

Stand in a room, tap its corners through your phone's camera, and get a floor plan with sizes. Or scan it with a Meta Quest 3, furniture included. Then put new furniture in it and see what fits.

**[Open the app](https://burnware-three.vercel.app/floorplan/)** on your phone. On a computer you can type the sizes of a room instead of measuring it.

<p>
  <img src="docs/measure.jpg" width="31%" alt="Measuring: the camera points at a corner of the room, and a label says 3.99 metres">
  <img src="docs/plan.png" width="31%" alt="The finished plan of a flat with two rooms, all walls with their lengths, and furniture">
  <img src="docs/3d.png" width="31%" alt="The same flat in 3D">
</p>

The room and the flat in these pictures are made up.

## What it does

- **Measures.** Put the phone on the floor, pick it up, then tap every corner. Doors and windows too, if you want them.
- **Scans.** On a Quest 3 the walls, doors, windows and furniture light up in the real room with their sizes, and one button makes them the plan.
- **Gets exact.** Type the real length of one wall, and the whole room is worked out again.
- **Furnishes.** There are 35 pieces in the usual sizes, or any size you type. They click against walls, and the app says when something doesn't fit and by how much.
- **Shows it.** The plan in 3D, and the furniture standing in the real room through the camera.
- **Goes with you.** As a picture, as a PDF to scale, as a link that holds the whole plan, or with a code of five letters.

There is no account. The camera picture never leaves your phone, and neither do rooms and plans, unless you share them.

## Measure a room

1. Open the app on your phone, tap **Measure a room**, and allow motion and the camera.
2. Put the phone flat on the floor, then pick it up. That's how it learns how high you hold it.
3. Stand near the middle of the room. Turn to each corner, one after the other, put it in the red circle and tap.
4. If you know the length of one wall, type it in. Everything else gets better with it.

To keep it as an app on an iPhone, open it in Safari, tap **Share**, then **Add to Home Screen**. It works without internet after the first time.

## Scan a room with a Quest 3

<img src="docs/quest.jpg" width="75%" alt="The view in the headset: red lines along the walls, a blue frame around the window, boxes around a bookshelf and tables, all with their sizes, and a panel with the button Use this room">

1. Open the app in the headset's browser, press **Scan this room**, and allow spatial data.
2. Look around. If the room is new to your Quest, it shows you how to scan it first.
3. Press **Use this room**. You get five letters. On your phone, tap **Type a code from another device** and type them.

Rooms you scan later land next to the first one, where they really are. The picture comes from Meta's simulator, with a real scanned room. So far this was only tried there, not yet with a real headset.

## How exact is it?

Web pages can't use the phone's own measuring tools (ARKit, LiDAR), so this only uses what every page may use: the motion sensors and the camera picture.

| | Typical wall | 9 out of 10 walls |
| --- | --- | --- |
| Only the corners tapped | 1.7% off | within 4% |
| One real length typed in | 0.5 to 0.8% off | within about 2% |

For a 4 m wall, 1.7% is 7 cm. These numbers come from made-up people in made-up rooms, with sensors as bad as real ones (`tests/person.mjs`). Real phones and real floors can be worse.

With a headset, the sizes are the ones that the headset measured.

## Run it on your computer

You need [Node.js](https://nodejs.org) 22 or newer. There is nothing to install.

```
git clone https://github.com/franzxsu/floor-planner.git
cd floor-planner
node tests/serve.mjs
```

Then open http://localhost:8793/ in your browser.

To try the measuring without a phone, there's a pretend one in a pretend room. Open the browser's developer tools, switch on the phone view, and type this in the console before you tap "Measure a room":

```js
const { pretend } = await import('/tests/pretend.mjs');
window.P = pretend({ room: { pts: [[0, 0], [3.42, 0], [3.42, 4.1], [0, 4.1]], stand0: [1.7, 2], roof: 2.6 } });
// then: await P.lift(), and before every tap: await P.aim([0, 0])
```

To try the scanning without a headset, open http://localhost:8793/tests/quest.html. There the app runs on a pretend Quest 3 that stands in a real scanned room.

## Put your own copy online

It's only plain files, so any web host with https will do. Phones only give a page the camera and the motion sensors over https.

On GitHub Pages: open your copy's **Settings**, then **Pages**. Under "Branch" pick **main** and **/ (root)**, and press **Save**.

The five-letter codes need one small server function, `api/plan.mjs`. Vercel runs it without any setup. On a host for plain files everything else works, and a link does the same job as a code.

## How it works

Tapping corners:

1. Lifting the phone off the floor tells how high it's held, from the acceleration on the way up (`js/feel.js`).
2. A tap on a corner gives a direction. From a known height, one direction down to the floor is one spot on the floor.
3. The phone isn't a point that turns on the spot. It swings around the body and dips when you look down, and people take small steps. All of that is worked out together for the whole room, with walls that are usually square to each other (`js/solve.js`).

Scanning with a headset:

1. A Quest keeps its own model of a room: flat pieces with a name on each (wall, door, window) and boxes (table, couch, bed). A web page may ask for these shapes, but never gets to see the camera picture (`js/headset.js`).
2. The pieces come in any order. So the app finds out which ends of which walls make a corner, makes nearly straight walls straight without touching slanted ones, puts doors and windows into their walls, and turns boxes into furniture with its back to the wall (`js/known.js`).
3. All five real scanned rooms in `tests/scans.json` come out right, and about 99 in 100 made-up homes with five rooms, thin walls and corners that are 1 to 2 cm off.

A code is both the name of a plan and its key. The plan is scrambled with it before it leaves the device, and the server keeps it for 15 minutes without ever seeing the letters. Five letters are 2.5 million possibilities: plenty for a quarter of an hour, but don't take it for a safe.

| Part | Where |
| --- | --- |
| Turns motion readings into directions, movement and height | `js/feel.js` |
| Corners from taps, and where you stand in a known room | `js/solve.js` |
| The measuring screen | `js/scan.js`, `js/phone.js`, `js/camera.js` |
| How wide the camera sees, worked out on the way | `js/lens.js` |
| Scanning with a headset | `js/headset.js`, `js/room.js` |
| Makes rooms and furniture out of what the headset knows | `js/known.js` |
| Rooms, doors, furniture: what touches, fits and clicks together | `js/shape.js`, `js/things.js` |
| Draws the plan, for the screen, previews, pictures and the PDF | `js/draw.js` |
| Editing the plan | `js/plan.js` |
| 3D, and furniture in the real room | `js/build.js`, `js/gl.js`, `js/room3d.js` |
| Picture, PDF and link | `js/share.js` |
| Codes for another device | `js/carry.js`, `api/plan.mjs` |
| List of plans, settings, what is kept | `js/app.js`, `js/store.js` |

## Working on it

No framework and no build step. What you see in the repo is what runs.

```
node --test tests/*.test.mjs     # the tests
node tools/build-files.mjs       # after every change to the app, so that phones notice the update
```

The icon is `tools/icon.html`, photographed at 64, 180, 192 and 512 pixels.

## Thanks

The typeface is [Wix Madefor](https://github.com/wix-incubator/wixmadefor), under the SIL Open Font License ([full text](fonts/OFL.txt)). The pretend headset and the scanned rooms come from [Meta's simulator](https://github.com/meta-quest/immersive-web-emulation-runtime), under the MIT license ([full text](tests/scans-license.txt)).
