# Saule Maker

A game maker in the style of GameMaker 8.0, written in Saule on top of
**uikit** (views) and **Shine2D** (window, drawing, input).

uikit is used **from the local checkout at `../saule-uikit`** (a path
dependency), so fixes made there while building this take effect right
away. Switch back with `saule remove ../saule-uikit` followed by
`saule install lauriszz123@saule-uikit:main` once they are pushed.

```sh
saule run
```

## What's there

The main window has the classic layout:

```
┌──────────────────────────────────────────────────────────────┐
│ File  Edit  Resources  Scripts  Run  Window  Help            │  menu bar
├──────────────────────────────────────────────────────────────┤
│ new open save │ exe publish │ ▶ 🐞 │ 9 × create │ info … │ ? │  tool strip
├──────────────┬───────────────────────────────────────────────┤
│ ▸ Sprites    │                                               │
│ ▸ Sounds     │   editor windows float here: drag, resize,    │
│ ▸ …          │   minimise, maximise, close, bring to front   │
│ Game Info    │                                               │
├──────────────┘                                               │
│  resource tree  ┃  draggable splitter  ┃  workspace          │
└──────────────────────────────────────────────────────────────┘
```

* **Menu bar**: click a title, then slide along the bar and each menu opens
  in turn. Click away or press Escape to close it.
* **Tool strip**: one button per command, with a tooltip showing the shortcut.
* **Resource tree**: a folder per kind. Double-click to open an item, and
  right-click for its menu.
* **Workspace**: each resource opens in its own child window. Only the
  focused window is drawn at full strength; the others are washed out but
  stay live where they are visible, so hovering over them still highlights
  things. Whatever a window covers ignores the pointer.

### The sprite editor

**Sprite Properties** (double-click a sprite, or Resources → Create Sprite):

* **Load Sprite** opens a file picker (there is no native one in Shine, so
  it's built in `widgets/dialogs`) with a preview of the selected PNG. A
  file named `something_stripN.png` is cut into N subimages side by side.
  `assets/samples/` has three to try: `coin_strip8.png`,
  `slime_strip4.png` and `ball.png`.
* The preview magnifies pixel art in whole steps with crisp sampling, and
  marks the origin with a red cross. Click or drag on the image to move the
  origin, type it into X and Y, or press **Center**.
* **Show** steps through the subimages and ▶ plays the animation.
* The two collision checkboxes are stored on the sprite.

**Edit Sprite** opens the Sprite Editor: every subimage as a thumbnail, with
buttons to add more from a file, duplicate, delete, and move one left or
right.

**The image editor** paints one subimage. Open it by double-clicking a
thumbnail in the Sprite Editor, or select one and press the pencil. Add an
empty subimage there to draw from scratch.

* **Tools:** pencil, eraser, line, rectangle, filled rectangle, flood fill
  and colour picker.
* **Two colours**, as in GameMaker: the left button paints with the left
  colour and the right button with the right one.
  * Click the front (left) or back (right) colour square to open the colour
    picker for that slot. **Choose colour...** opens it for the left one.
  * The picker has a saturation/brightness square, a hue strip, an opacity
    bar, hex and R/G/B/A fields, and old/new swatches (click "old" to go
    back).
  * Colours you pick appear under **Recent**, shared by every image editor.
  * You can also take colours from the palette (left or right click), type
    hex (`#RRGGBB`, or `#AARRGGBB` for transparency), or sample them with the
    picker tool. The ⇄ button swaps the two.
* **Undo and redo** with the buttons or Ctrl+Z / Ctrl+Y (Ctrl+Shift+Z also
  redoes), up to 64 steps.
* **Zoom** with the mouse wheel or the buttons. "Fit" picks the biggest
  whole magnification that fits the window. The pixel grid shows at 6× and
  up, and can be turned off.
* The status line shows the pixel under the pointer, the image size and the
  zoom.

Changes show in the thumbnails and the Sprite Properties preview as soon as a
stroke ends.

Each subimage owns its pixels (loading a strip cuts it into separate
images), so any one can be painted on without touching the others. Saving
writes each one out as its own PNG (see below).

### The object editor

**Object Properties** has three columns: the object's settings, its events,
and the selected event.

* **Settings:** the sprite (picked from a list, with a thumbnail; **New**
  makes a sprite for it, **Edit** opens it), Visible, Solid, Persistent,
  Depth, the **Parent** to inherit events from (objects that would make a
  loop are greyed out), and a collision **Mask** sprite.
  **Show Information** writes the whole object out as text.
* **Events:** **Add Event** offers Create, Destroy, Alarm, Step (begin,
  normal, end), Collision, Keyboard, Key Press, Key Release, Mouse, Other,
  User and Draw. **Change** turns an event into a different one, keeping
  its code. Right-click an event for Edit Script, Change and Delete. An
  object can't have the same event twice.
* **Alarm and User events are named**, for example Alarm (ShootRate) or
  User (OnHit). Scripts start alarms and fire user events by those names.
  An alarm also has a default time in steps or seconds, **Repeat**, and
  **Start on create**. These are the defaults the game's scripts start from;
  the timing itself is up to the scripts.
* **Inherited events** from the parent (and its parents) show greyed out,
  with the parent's name. Selecting one offers **Override** (copy it into
  this object to change) or opening the parent.
* **Scripts only, no drag and drop:** each event holds Saule code. The right
  column previews it, and **Edit Script** (or double-clicking the event)
  opens it in its own window. It's saved as you type.

Objects refer to sprites and other objects by id, so renaming never breaks
anything. Deleting a sprite clears it from objects that used it. Deleting an
object clears it as a parent, and removes collision events with it.

### The room editor

**Room Properties** has three tabs on the left and the room on the right.

* **Objects:** pick the object to place (with its sprite as a thumbnail).
  * Left-click on an empty spot adds an instance there, snapped to the grid,
    and you can keep the button down to drag it into place.
  * Left-click on an instance picks it up and drags it.
  * Right-click deletes the instance under the pointer; keep the button down
    and drag to erase several.
  * Hold **Alt** to place or drag off the grid.
  * **Clear All** deletes every instance (after asking).
* **Settings:** caption, width, height, speed, persistent, **Start room**
  (the game begins here; ticking it unticks the others), and the background
  colour (opens the colour picker).
* **Code:** the room's creation code.

Instances are drawn with their object's sprite at the sprite's origin, in
depth order (higher depth further back). Objects with no sprite show as a
blue "?" box. The toolbar sets the snap grid and whether it's drawn, and
zooms in whole steps (also Ctrl+wheel). The wheel scrolls, Shift+wheel
scrolls sideways, and the middle button pans. The status line shows the
position under the pointer in room pixels. Deleting an object removes its
instances from every room. Rooms and their instances are saved in the
project file.

### Saving and opening

**File → Save** (Ctrl+S), **Save As...** and **Open...** (Ctrl+O). A project
is a folder:

```
mygame/
├── mygame.smproj     the project: resources, objects, events, scripts, info
└── sprites/
    ├── 1_1.png       resource 1, subimage 1
    └── 1_2.png
```

* **Save As** asks for a name and creates the folder, or overwrites an
  existing `.smproj` you pick. **Save** on a project that was never saved
  does Save As.
* `.smproj` is plain text, one record per line with tab-separated fields
  (tabs, newlines and backslashes in names and code are escaped), so it
  diffs well in git. Sprite PNGs are named by resource id, so renaming a
  sprite doesn't touch its files.
* The file is written to a temporary file first and then renamed over the
  old one. Leftover `<id>_<n>.png` files from deleted sprites or subimages
  are removed on save. Other files in the folder are left alone.
* The window title shows the project name, with `*` while there are unsaved
  changes. **New**, **Open**, **Exit** and the window's × button ask to
  save them first (the × on Linux, under X11 or Saule's own window manager;
  on Windows and macOS Shine can't hold the window open yet).
* Script code and Game Information are saved too. Global Game Settings has
  nothing to save yet.

Commands that aren't built yet (Run in Debug mode, Create Executable, …) are greyed out
everywhere. Each one lights up once its action exists in
`editor/Commands.sau`.

## Running the game (F5)

**Run → Run normally** (F5, or ▶ on the tool strip) turns the project into a
Saule program and runs it in its own window. A project that was never saved
is saved first, because the build goes next to it:

```
mygame/
├── mygame.smproj
├── sprites/
└── .build/               made by F5, safe to delete
    ├── saule.config      depends on Shine only
    ├── assets/           a copy of the project: game.smproj + sprites
    └── src/
        ├── main.sau      registers the objects, starts the start room
        ├── runtime/      the engine, copied from assets/runtime
        └── game.sau      sprite and room constants, the scripts, one class
                          per object (extending its parent's) and a typed
                          object value for each, room creation code
```

The editor first runs `saule check` on the build. If it fails, the error is
mapped back to the object, event and line you wrote ("obj_coin, Step event,
line 2") and **Open** takes you to that event. Errors the game hits while
running are shown the same way. The title bar says `[checking]` or
`[running]` while it works. F5 again stops the running game and starts it
fresh.

**Writing event code.** Each event becomes a method of the object's class,
so `self` is the instance. Fields are always written with `self.`:

```saule
-- Create
self.hspeed = 3.0
self.imageSpeed = 0.25

-- Step
if keyboardCheck(vkLeft) then
    self.x -= 4.0
end

-- Draw
drawSelf()
drawSetColor(cNavy)
drawText(self.x, self.y + 10.0, "coin")
```

The functions follow GameMaker's, in Saule style: `keyboard_check(vk_left)`
is `keyboardCheck(vkLeft)`, `instance_create(x, y, obj_bullet)` is
`instanceCreate(x, y, obj_bullet)`. Numbers aren't converted for you:
positions and speeds are `float`, so write `4.0` or `(n as float)`. Script
resources hold ordinary Saule code (functions, classes), which every event
can use.

**Objects are typed.** `obj_bullet` is a value of type
`ObjectType<obj_bullet_instance>`, so what comes back is the object's own
class: `instanceCreate(x, y, obj_bullet)` returns an `obj_bullet_instance`,
`instancesOf(obj_enemy)` returns every instance of `obj_enemy` *and its
children*, and in a Collision event `other` already has the other object's
type. GameMaker's `with (obj_enemy) { … }` is a loop:

```saule
for enemy in instancesOf(obj_enemy) do
    enemy.hspeed = 0.0
end
```

**`inherited()`** in an event runs the parent object's version of the same
event (GameMaker's `event_inherited()`); with no parent version it does
nothing.

What runs:

* **Events:** all of them. Create, Destroy, Step (begin, normal, end),
  Alarm, Keyboard, Key Press, Key Release, Mouse (buttons, pressed,
  released, enter, leave, wheel, and the global ones), Collision, User,
  Draw, and Other: Game Start, Game End, Room Start, Room End, Outside
  Room, Intersect Boundary, Animation End. Each step runs them in
  GameMaker's order: begin step, alarms, keyboard, mouse, step, movement,
  collisions, end step, room boundary checks, animation, draw.
* **Alarms are named.** `alarmSet("ShootRate", 30)` starts one;
  `alarmSet("ShootRate")` uses the time set in the object editor (seconds
  are converted with the room speed). `alarmGet`, `alarmStop`. An alarm
  marked *Repeat* restarts itself, and *Start on create* starts it before
  the Create event.
* **Collisions** use bounding boxes from the sprite, or the mask sprite
  when one is set, scaled by `imageXscale` and `imageYscale`. When the other
  instance is solid, the instance is put back where it was before the
  event runs.
* **Instance fields:** `id`, `objectIndex`, `x`, `y`, `xstart`, `ystart`,
  `xprevious`, `yprevious`, `hspeed`, `vspeed`, `speed`, `direction`,
  `friction`, `gravity`, `gravityDirection`, `spriteIndex`, `maskIndex`,
  `imageIndex`, `imageSpeed`, `imageXscale`, `imageYscale`, `imageAngle`,
  `imageAlpha`, `depth`, `visible`, `solid`, `alarms`. Speed and direction
  stay in step with `hspeed` and `vspeed`, as in GameMaker.
* **Instances:** `instanceCreate`, `instanceDestroy` (the current one, or
  the one given), `instancesOf`, `instanceNumber`, `instanceExists`,
  `instanceFind`, `instanceNearest`, `instancePlace`, `instancesTouching`.
* **Collision checks:** `placeFree`, `placeEmpty`, `placeMeeting`,
  `positionMeeting`.
* **Motion:** `motionSet`, `moveTowardsPoint`.
* **Events from code:** `eventUser("Name")`.
* **Input:** `keyboardCheck`, `keyboardCheckPressed`,
  `keyboardCheckReleased`, `mouseX`, `mouseY`, `mouseCheckButton`,
  `mouseCheckButtonPressed`, `mouseCheckButtonReleased`.
* **Drawing:** `drawSelf`, `drawSprite`, `drawSpriteExt`, `drawSetColor`,
  `drawSetAlpha`, `drawText`, `drawRectangle`, `drawCircle`,
  `makeColorRgb`.
* **Rooms and the game:** `roomGoto(room_two)`, `roomGotoNext`,
  `roomGotoPrevious`, `roomRestart`, `roomCurrent`, `roomFirst`,
  `roomLast`, `roomWidth`, `roomHeight`, `roomSpeed`, `gameEnd`,
  `showDebugMessage`. Rooms go in tree order. The game starts in the room
  ticked **Start room**, or else the first one; a room's creation code
  runs after its instances' Create events and before Room Start. Escape
  quits.
* **Maths:** `random`, `irandom`, `randomRange`, `irandomRange`,
  `pointDistance`, `pointDirection`, `lengthdirX`, `lengthdirY`.
* **Constants:** `vkLeft` … `vkF12`, `vkAnykey`, `vkNokey`, colours
  `cBlack` … `cOrange` as `0xRRGGBB`, `mbLeft`, `mbRight`, `mbMiddle`.

Known limits: the window keeps the size of the first room (Shine can't
resize a window yet), so a bigger room is cut off; persistent objects and
rooms aren't kept between rooms yet.

Sprite, object and room names become names in the code, so they have to be
valid identifiers (letters, digits and `_`), unique, and not a Saule keyword
or a name the runtime uses. An object also takes the name `<name>_instance`
for its class. F5 says which one is wrong.

## Layout of the source

Each folder is one layer. A layer only imports the layers listed above it,
never the ones below:

```
src/
├── main.sau              entry point: EditorApp().run()
│
├── util/                 HELPERS THE STDLIB LACKS
│   └── Parse             text → integer, decimal, hex
│
├── model/                WHAT A GAME IS (no UI)
│   ├── Signal            tiny observer: connect / emit / disconnect
│   ├── ResourceKind      Sprite, Sound, Background, Path, Script, Font, TimeLine, Object, Room
│   ├── Resource          one resource: id, kind, name, plus `sprite` / `object`
│   ├── SpriteData        frames, origin, collision settings
│   ├── SpriteFrame       one subimage: its own image (pixels), size, id
│   ├── EventKind         Create, Destroy, Alarm, Step, Collision, Keyboard, …
│   ├── EventCatalog      step phases, keys, mouse and other events
│   ├── ObjectEvent       one event: kind + detail/target, code, AlarmSettings
│   ├── ObjectData        sprite, mask, parent, flags, depth, sorted events
│   ├── RoomData          size, speed, background, snap grid, RoomInstances
│   ├── ResourceGroup     a folder of resources (nests)
│   └── GameProject       the whole game, inheritance, event titles; emits `changed`
│
├── editor/               THE EDITING SESSION (no UI)
│   ├── Document          one open editor window: what it edits, where it is
│   ├── Workspace         open documents in z-order: open, focus, move, resize, cascade…
│   ├── Editor            project + workspace + tree selection; the views call this
│   ├── SpriteImporter    PNG (or _stripN.png) → sprite frames, blank frames
│   ├── ObjectReport      an object as plain text ("Show Information")
│   ├── ProjectFile       saving and loading a project: .smproj text + sprite PNGs
│   ├── FilePrompts       the dialogs commands need, filled in by the views
│   ├── GameBuilder       the project → a Saule program in .build/, with a line map
│   ├── GameRunner        saule check, then saule run; errors mapped to events
│   ├── ImageSession      painting one image: tools, colours, undo/redo
│   ├── Shortcut          Ctrl+S and friends
│   ├── Command           one user action, shared by menu, tool strip and keyboard
│   └── Commands          every command, built once
│
├── theme/                HOW IT LOOKS
│   ├── Palette           every colour, named by use, plus a uikit ThemeData
│   ├── Metrics           shared sizes
│   ├── Glyphs            Material Icons codepoints
│   ├── ResourceStyle     glyph + accent per resource kind
│   └── EventStyle        glyph + accent per event kind
│
├── widgets/              REUSABLE UI COMPONENTS (know nothing about games)
│   ├── common/           Label, Rule, Edges, DropShadow, PressWatcher
│   ├── menu/             MenuBar, Menu, MenuEntry, MenuPanel, openMenuPopup
│   ├── toolstrip/        ToolStrip, ToolButton, ToolSeparator
│   ├── tree/             TreeView, TreeRow, TreeNode
│   ├── split/            SplitPane, Splitter
│   ├── mdi/              MdiArea, MdiWindow, MdiTitleBar, MdiFrame, ResizeGrip
│   ├── form/             Field, NumberField, TextArea, PushButton, ListBox, FormRow,
│                         Dropdown, ChoiceList
│   ├── preview/          SpritePreview, ImageRegion, Checkerboard, GridCanvas
│   ├── paint/            PixelCanvas, Swatch, ColorPair, PixelReadout, Argb, Hsv,
│                         ColorFields (square / hue / alpha), openColorPicker
│   ├── placement/        PlacementCanvas, PlacedItem (items on a scrolling grid)
│   └── dialogs/          openFileDialog (open and save), openTextDialog,
│                         openChoiceDialog, DialogFrame, Paths
│
├── views/                THE EDITOR'S SCREENS (widgets + editor)
│   ├── MainWindow        the whole screen; the one view that listens for changes
│   ├── shell/            MainMenu, MainToolStrip, WorkspaceView, commandEntry
│   ├── resources/        ResourceTreePanel
│   └── editors/          ResourceEditor (base) → Sprite/Object/Room/Script/Pending editors,
│                         SpriteFramesEditor ("Edit Sprite"), ImageEditor
│                         (painting a subimage), EventPanel, AddEventDialog,
│                         EventScriptEditor (one event's code), GameInfoEditor,
│                         GameSettingsEditor, DocumentContent (picks one)
│
└── app/                  THE APPLICATION
    ├── AppInfo           name, version, asset paths
    └── EditorApp         the window, the theme, the Editor instance

assets/runtime/           THE GAME ENGINE (copied into every build, not part of the editor)
├── Engine                Instance, ObjectType, Runtime (the loop), the GameMaker-style functions
├── GameData              reads game.smproj: sprites, objects, rooms
└── Constants             vk*, c*, mb*
```

### How data flows

```
 user clicks ──► view calls Editor / Workspace / Command
                        │
                        ▼
                 model or workspace changes ──► `changed` signal
                                                      │
 MainWindow rebuilds ◄────────────────────────────────┘
        │
        └─► every panel redraws from the editor's current state
```

No panel keeps its own copy of anything, so no panel can go stale. Widgets
are *controlled*: they take data and callbacks and report what the user did.
The owner decides what happens next.

## Conventions

* One class per file, and the file is named after the class.
* Every folder has an `init.sau` that re-exports its files, so code imports
  a folder (`from widgets import *`) instead of reaching into it.
* Widgets read colours and sizes from `theme`, never as literals.
* 4-space indentation (`saule fmt -w <files>` follows `saule.config`).

### Saule gotchas found while setting this up

* Don't name a folder `core`, `io`, `math`, `os`, `project`, `string`,
  `table`, `iter`, `ops`, `bytes`, `coroutine` or `saule`. Those are stdlib
  packages, and an import of that name resolves to the stdlib before it
  looks at your folder. That's why the data layer is `model/`, not `core/`.
* Don't start a statement with `(`. As in Lua, it continues the line above,
  so `(a ?? b).apply()` turns into a call on the previous expression. Bind it
  to a `local` first.
* A file that calls an inherited method has to import the type that declares
  it. For example, `main.sau` imports `App` to call `EditorApp().run()`.
* uikit exports a *view* called `Image`, and shine has a native `Image`. A
  file that imports both should get sizes through `Images.size(path)`.
  Saule 26.30 compiled `image.getDimensions()` against the wrong `Image`;
  that's fixed after 26.30.
* In 26.30, `info.kind == FsKind.Dir` is always false. Use
  `match info.kind case FsKind.Dir …` instead (also fixed after 26.30).
