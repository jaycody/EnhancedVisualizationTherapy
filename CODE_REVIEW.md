# Code Review: Enhanced Visualization Therapy

**Author under review:** Jason Stephens
**Codebase:** Enhanced Visualization Therapy (ITP/NYU, Spring 2012)
**Scope:** ~51,000 lines across 433+ Processing (.pde) files, 50+ GLSL shaders, 150+ discrete projects
**Review date:** February 2026

---

## I. YOUR STYLE

### Signature: The Annotated Laboratory Notebook

Your code reads like a scientist's bench journal. You don't just write code; you narrate your thinking process *inside* the code itself. Every file is a timestamped artifact of where your mind was when you wrote it. This is your most distinctive trait.

**Learning-in-public comments.** You ask yourself questions and answer them inline:

```java
// can we divide here to make a repelling force?  ANS: NOPE (dividing with amplify
```

```java
// just send it to it's class.  why not?
```

You mark your progress like a checklist in the source:

```java
/* To-Do:
 __Setup threhold controls          DONE
 __Save as version 1 and lockit      DONE
 __Start version 2 with object      DONE
 __Add simple object              DONE
 __Drop Object   DONE
 __Stationary Object Rotates   DONE
```

**Versioning by duplication.** Rather than branching in git, you clone directories: `Asteroids_NOC_evT`, `Asteroids_NOC_evT_v2`, `Asteroids_NOC_evT_v3`. You snapshot working states by copying entire projects. The folder structure *is* your version history.

**Commented-out code as memory.** You almost never delete code. You comment it out, sometimes with annotations explaining what it was, sometimes with the original author's version preserved alongside your modification. Files like `well.pde` (the entire original Claudio Gonzales sketch, 100% commented out) function as embedded reference material.

**Emotional annotation.** Your comments have voice:

```java
//yeah buddy!! bounding box begins
//yeah buddy, get with those arrays!!
//thank you andrew!!
```

And your struggle is documented too, from `TODO_and_HISTORY.pde`:

> "By this time a solid 35 hours of programming had passed... An increase in mental malfunctions (like loosing my place in the code) prompted a rest, and when I awoke I saw only an undifferienciated mass of 1.5 and 2.0 code, mocking me."

> "delusions about time, complexity, and my coding abilities."

**Naming as taxonomy.** You developed a systematic namespace:
- `EV_` = Enhanced Visualization (production)
- `Acu_` = Acupressure-related
- `ex_` = Example/reference/learning
- `_USE` suffix = "this is the version to actually use"
- `_evT` suffix = "customized for EV Therapy"

This reveals someone who thinks about their own organization system, even if the system is informal.

### Formatting Habits

- Inconsistent indentation (mixed tabs and spaces, varies between files)
- Inconsistent brace placement (sometimes same-line, sometimes next-line)
- Variable declarations clustered at the top of files, often with inline comments explaining purpose
- Generous use of section separators: `//_______`, `//--------`, `//+++++++`
- Heavy use of `pushMatrix()/popMatrix()` and `pushStyle()/popStyle()` pairs (correctly)

---

## II. SKILL ASSESSMENT

### Overall Level: Advanced Intermediate (with pockets of genuine sophistication)

You sit at the intersection of several skill gradients. You're not a computer science student who learned massage; you're a bodyworker who taught himself to code in order to build something that didn't exist yet. That distinction matters, because the places where your code is strong and where it's weak follow directly from that motivation.

### What you demonstrably understand:

**Physics simulation (strong).** Your implementations of gravitational force, drag, friction, and steering behaviors are mathematically correct. You apply Newton's second law properly (`F = ma`, dividing force by mass before adding to acceleration). You clear acceleration each frame. You constrain distances to avoid division-by-zero singularities. The Asteroids project shows a firm grasp of the NOC force-accumulation pattern:

```java
float gravityStrength = (G * mass * love.getMass()) / (distance * distance);
force.normalize();
force.mult(gravityStrength);
```

**3D geometry (moderate to strong).** The Icosahedron class computes vertex positions from first principles using trigonometry and the Pythagorean theorem. You understand coordinate transformations, rotation matrices, and the relationship between polar and Cartesian coordinates. The icosahedron geometry is correct.

**Real-time graphics pipeline (strong intuition).** You use PGraphics offscreen buffers, OpenGL blend modes, GLSL shaders, and vertex arrays. You understand the performance difference between immediate-mode rendering and vertex buffer objects. The MSAFluid code uses `FloatBuffer` for particle rendering, which is the correct optimization for Processing's OpenGL pipeline.

**Sensor integration (working knowledge).** You successfully integrated Kinect depth data via SimpleOpenNI, mapped depth-to-world coordinates, implemented hand tracking with gesture callbacks, and fed sensor data into your visualization pipeline. You handled the coordinate system mismatch (Kinect data arrives upside-down, hence `rotX = radians(180)`).

**System design thinking.** The overall architecture of the therapy system (Kinect -> hand tracking -> physics simulation -> visualization -> projection/AR display) is well-conceived. The separation into modular projects (FlowField, AR, TableMatrix, Projections) shows architectural thinking even if the implementations aren't cleanly abstracted.

### Quantitative skill markers:

| Domain | Level | Evidence |
|--------|-------|----------|
| Physics/Math | Strong intermediate | Correct force accumulation, gravitational equations, trigonometric vertex computation |
| OOP | Early intermediate | Uses classes and inheritance but doesn't leverage polymorphism, interfaces, or design patterns |
| Graphics/OpenGL | Intermediate | Uses shaders, blend modes, VBOs, but mostly adapted from others |
| Sensor integration | Working practitioner | Functional Kinect integration with hand tracking |
| Code organization | Novice-intermediate | File-per-class convention but no packages, no build system, no tests |
| Version control | Novice | Commits are README updates; code versioning done by folder duplication |

---

## III. PATTERNS THAT NEED IMPROVEMENT

### 1. God-Object Main Sketches

`AcuNetic_AR_BreathIcosahedron.pde` declares 40+ global variables:

```java
float zoomF = 0.5f;
float rotX = radians(180);
float rotY = radians(0);
float depthThreshold = 2300;
boolean handsTrackFlag = false;
boolean showDepthMap = true;
PVector handVec = new PVector();
ArrayList handVecList = new ArrayList();
int handVecListSize = 60;
String lastGesture = "";
float ico1Size = 75;
boolean ico1On = false;
boolean ico1Move = true;
float icoLocX;
float icoLocY;
float icoLocZ;
// ...and 20 more
```

The `draw()` function is ~150 lines of nested conditionals managing all of these. This makes the code fragile and hard to extend. A `TherapySession` class encapsulating state, or even just grouping related variables into small data classes, would dramatically improve readability.

### 2. Copy-Paste Duplication Instead of Abstraction

`ico1` and `ico2` are managed with nearly identical blocks:

```java
if ((ico1Move == true) && (ico1On == true)) {
    pushMatrix(); pushStyle();
    stroke(255, 255, 255, 255);
    fill(0, 0, 255, 255);
    translate(handVec.x, handVec.y, handVec.z - ico1Size);
    rotateX(handVec.y * PI / (ico1Size * 3.5));
    rotateY(handVec.x * PI / (ico1Size * 3.5));
    ico1.create();
    popStyle(); popMatrix();
}
// ...then the same thing again for ico2 with different colors
```

This should be a method: `renderIcosahedron(Icosahedron ico, color stroke, color fill, float size, boolean moving, PVector pos)`.

Similarly, the `Attractor` class has three nearly identical gravity calculation methods: `calcGravForce()`, `calcGravForceMouse()`, `calcGravForceKinect()`. The only difference is the source of the position vector. One method with a `PVector` parameter would replace all three.

### 3. Commented-Out Code Debt

Across the codebase, there are thousands of lines of commented-out code. `well.pde` is 100% comments. `iterator_Shape.pde` is a function whose entire body is commented out. `attractor_class.pde` has more commented lines than active lines. The `BEACON_evT.pde` `reset()` function contains the original version, two intermediate versions, and the current version, all in one function.

This makes it genuinely difficult to understand what the code *actually does* versus what it *used to do* or *might do someday*.

### 4. Boolean Flag Explosion

State management is done through independent boolean flags:

```java
boolean ico1On = false;
boolean ico1Move = true;
boolean ico2On = false;
boolean ico2Move = true;
boolean attractor = false;
boolean showVectors = false;
boolean repel = false;
boolean showMutualAttractions = false;
boolean permAttractor = true;
```

These interact in complex ways that are only visible by reading nested `if` statements. An enum-based state machine (e.g., `TRACKING`, `PLACED`, `HIDDEN`) or even a simple state class would make the logic explicit.

### 5. Assignment Bug in Conditional

In `AcuNetic_AR_BreathIcosahedron.pde`, there is an actual bug:

```java
if ((ico1Move == false) && (ico1On = true)) {
```

The single `=` in `ico1On = true` is an *assignment*, not a comparison. This silently sets `ico1On` to `true` every frame and always evaluates the condition as true. It should be `ico1On == true` (or just `ico1On`). This is a classic Java/Processing gotcha.

### 6. Raw Type Usage

```java
ArrayList handVecList = new ArrayList();
```

This uses raw types rather than parameterized generics (`ArrayList<PVector>`). While Processing 1.x had limited generics support, your later code (e.g., `ArrayList<Vehicle>` in VanGoghFlow) shows you learned this eventually. The inconsistency suggests earlier code was never revisited.

---

## IV. NOVICE PATTERNS

These are patterns that reveal someone still building foundational programming habits:

### 1. Comparing Booleans to `true`/`false`

```java
if (showDepthMap == true) {
if ((ico1Move == true) && (ico1On == true)) {
if ((ico2Move == false) && (ico2On == true)) {
```

Idiomatic Java/Processing: `if (showDepthMap)`, `if (ico1Move && ico1On)`, `if (!ico2Move && ico2On)`.

### 2. Orphaned Variables

```java
float topseed;  // declared but never used (also misspelled - should be 'topspeed')
```

The `Lover` class declares `topseed` (typo of `topspeed`) as a field, but uses the global `topspeed` variable instead. This compiles without error but reveals copy-paste without cleanup.

### 3. `println()` Debugging Left In Production

```java
println("depthThreshold = " + depthThreshold);
println("zoom = " + zoomF);
println("ico1On= " + ico1On);
```

These are scattered throughout the keyboard handler. In a performance-sensitive real-time graphics application, console output in the draw loop is measurable overhead. There's no logging framework or debug flag gating these.

### 4. Magic Numbers

```java
translate(width/2, height/2, -250);
rotateX(handVec.y * PI / (ico1Size * 3.5));  // why 3.5?
context.setSmoothingHands(-50);  // lower is smoother
int timer = 43;  // MATCH this up to heart rate
```

These values were arrived at empirically (which is fine for creative coding), but they're unexplained. The `3.5` divisor in the rotation calculation and the `-250` z-offset are tuning constants that should be named.

### 5. Single-Letter Variable Names in Non-Trivial Contexts

```java
particle[] Z = new particle[10000];
float G;
PVector f = attractors[0].calcGravForceKinect(lovers[i]);
```

`Z` as an array of 10,000 particles is opaque. `f` for a gravitational force vector in a physics simulation deserves `gravForce` or at minimum `force`.

---

## V. EXPERT PATTERNS

These are patterns that reveal real understanding, sophistication, or craft:

### 1. Correct Force Accumulation Architecture

Your particle systems correctly implement the NOC force accumulation pattern:

```java
void applyforce(PVector force) {
    PVector f = PVector.div(force, mass);  // F = ma, so a = F/m
    acceleration.add(f);
}

void update() {
    velocity.add(acceleration);
    location.add(velocity);
    acceleration.mult(0);  // reset each frame
}
```

This is textbook correct. You divide by mass, accumulate into acceleration, integrate velocity from acceleration, integrate position from velocity, and clear acceleration each frame. Many intermediate programmers get this wrong by forgetting the mass division or the acceleration reset.

### 2. Depth-Constrained Gravity

```java
distance = constrain(distance, 5.0, 25.0);
float gravityStrength = (G * mass * love.getMass()) / (distance * distance);
```

You constrain the distance before computing gravitational force. This prevents both the division-by-zero singularity (when objects overlap) and the unrealistic force explosion at close range. This is a standard game physics technique, but applying it correctly shows you understood *why* it's necessary, not just that someone told you to do it.

### 3. Abstract Base Class for 3D Shapes

```java
abstract class Shape3D {
    abstract void init();
    abstract void create();
    void rotX(float theta) {}  // default no-op, override if needed
    void rotY(float theta) {}
    void rotZ(float theta) {}
}
```

This is a clean abstraction. The abstract methods enforce a contract, and the default-empty rotation methods provide optional extensibility. `Icosahedron extends Shape3D` is the right use of inheritance for geometric primitives. The `Dimension3D` helper class is minimal but purposeful.

### 4. Optical Flow to Particle Force Pipeline

In `ex_NoiseInk`, the optical flow computation feeds into a particle force system:

```java
float mouseNormX = (x0+u) * invKWidth;
float mouseNormY = (y0+v) * invKHeight;
float mouseVelX  = ((x0+u) - x0) * invKWidth;
float mouseVelY  = ((y0+v) - y0) * invKHeight;
particleManager.addForce(1-mouseNormX, mouseNormY, -mouseVelX, mouseVelY);
```

The coordinate normalization, the inversion (`1-mouseNormX`) to mirror the Kinect image, and the velocity extraction from flow vectors all demonstrate understanding of how to bridge sensor data into simulation space. This is non-trivial integration work.

### 5. PGraphics Offscreen Buffer Strategy

```java
PG_RGB = createGraphics(640, 480, P2D);
// ...
PG_RGB.beginDraw();
PG_RGB.image(context.rgbImage(), 0, 0);
PG_RGB.endDraw();
image(PG_RGB, 0, 0);
```

Using a `PGraphics` buffer to composite the RGB image separately from the 3D scene shows understanding of the Processing rendering pipeline and the need to manage render targets for mixed 2D/3D content.

### 6. Pre-Computed Inverse Dimensions

```java
float invWidth = 1.0f / width;
float invHeight = 1.0f / height;
```

Then used as `mouseX * invWidth` instead of `mouseX / width` throughout the draw loop. Multiplying by a pre-computed inverse is faster than dividing every frame. This is a micro-optimization that signals awareness of real-time performance constraints, likely learned from Memo Akten's MSAFluid code but applied consistently.

### 7. Hand-Computed Icosahedron Geometry

Rather than loading a model file, you compute all 12 vertices of the icosahedron from the mathematical definition:

```java
c = dist(cos(0)*radius, sin(0)*radius, cos(radians(72))*radius, sin(radians(72))*radius);
b = radius;
a = (float)(Math.sqrt(((c*c) - (b*b))));
triHt = (float)(Math.sqrt((c*c) - ((c/2)*(c/2))));
```

The pentagon vertex spacing (72 degrees = 360/5) and the offset between top and bottom pentagons demonstrate understanding of the icosahedron's geometric construction. This isn't copy-paste; this is someone who worked through the geometry.

---

## VI. WEAKNESSES

### 1. No Tests, No Build System, No CI

There are zero test files. No JUnit, no assertions, no test harness. For a real-time interactive system involving sensor input and physics simulation, this means every change is verified by running the sketch and looking at the screen. This works for creative coding but is fragile for anything that needs to be maintained.

### 2. No Error Handling

There are no try/catch blocks in your code (the one in `Kinecter.pde` is from Trent Brooks). Kinect disconnection, camera failure, null depth frames -- none of these are handled. In a therapy session, a crash would be disruptive.

### 3. No Configuration Externalization

All tuning parameters are hardcoded:

```java
float depthThreshold = 2300;
int handVecListSize = 60;
float ico1Size = 75;
float ico2Size = 100;
```

These should be in a config file or at minimum a dedicated constants class. The ControlP5 integration in `SphereLightFollow_evTherapy` shows you knew about runtime parameter control, but it was never applied to the main therapy applications.

### 4. Tight Coupling Between Input and Visualization

The Kinect hand-tracking callbacks directly write to global variables that are read in `draw()`. There's no event system, no message queue, no abstraction layer between "sensor says hand is at position X" and "icosahedron renders at position X." This makes it impossible to swap in a different input method (Leap Motion, mouse emulation, recorded playback) without rewriting the visualization code.

### 5. Git Usage

18 commits total, almost all README updates. The actual code was added in two bulk commits. There are no feature branches, no meaningful commit messages for code changes. The real version history lives in the folder names (`_v2`, `_v3`) and commented-out code blocks.

---

## VII. THE NARRATIVE FROM THE COMMENTS

Reading your comments chronologically tells a story that the code alone cannot.

### Act 1: The Student Arrives

```
// jason stephens
// nature of code
// Using the FORCE
```

You arrive at ITP having already practiced massage therapy. Daniel Shiffman's Nature of Code course becomes your entry point into programming. The early files (`Asteroids_NOC_evT`) are homework assignments -- you're learning forces, vectors, and particle systems. But even here, you're already thinking about your thesis. The class names aren't just academic: you call your particles `Lover` (objects that are attracted to each other) and your forces `Attractor`. The metaphors are deliberate.

Your TODO lists read like someone who is surprised by how tractable the problems are:

```
// 3. everything attracts everything [except itself]   DONE
// 4. create repeling force between objects but attraction to mouse controlled mass DONE!!!
//        [#4 by adding a -1 multiplier to the gravitatinal formula!!!]
```

The triple exclamation marks on `DONE!!!` -- that's the excitement of someone discovering they can make a computer do what they imagined.

### Act 2: The Vision Expands

The README reveals the ambition:

> "AcuNetic objects are introduced into a session and are allowed to determine their own course of action based on the unique circumstances of the healing session."

You're not just building visualizations. You're describing autonomous therapeutic agents -- objects with "situational awareness, awareness of their own goals, and equipped with their own abilities to take appropriate action." The language is closer to an AI research proposal than a Processing sketch.

The gap between the vision (self-aware healing agents) and the implementation (hand-tracked icosahedrons with boolean flags) is vast. But the vision is genuine and ahead of its time. In 2012, you were describing what would later be called agent-based systems -- just without the vocabulary or the tools to build them.

### Act 3: The Integration Struggle

The most revealing document in the entire codebase is `TODO_and_HISTORY.pde`:

> "Tempted fate:: attempted integration of keystoning library... By this time a solid 35 hours of programming had passed... An increase in mental malfunctions (like loosing my place in the code) prompted a rest, and when I awoke I saw only an undifferienciated mass of 1.5 and 2.0 code, mocking me."

> "delusions about time, complexity, and my coding abilities."

This is someone hitting the wall that every self-taught programmer hits: the moment when the system's complexity exceeds your ability to hold it in your head. The solution you reached for -- copying the project and starting a new version -- is the instinct of someone who hasn't yet learned about version control branches, but who correctly understands the need to preserve a working state before experimenting.

### Act 4: The Community

```
// Thanks Shiffman!!!
// To quote Andrew Lazarow from his own code:
//   // this was more of a pain than I tought!
// thank you andrew!!
```

ITP isn't just a school. It's a community of people building things together. Andrew Lazarow's mesh code appears in your `examples/` folder. Shiffman's patterns are the skeleton of half your projects. Memo Akten's MSAFluid lives alongside your modifications. Trent Brooks' NoiseInk is adapted for Kinect depth. You credit everyone. You keep the original code alongside your modifications so the lineage is visible.

This is the open-source ethos at its most personal: not just using others' code, but treating it with enough respect to preserve the attribution, the original comments, and even the original author's style.

### Act 5: The Name Changes

```
// keeping the Intelligent Healing Space folder as a place holder for possible
// A.I. era (when 'intelligent space' won't inspire as many inquisitive looks).
```

This commit message, from the final commit, is prescient. In 2012, calling something an "Intelligent Healing Space" raised eyebrows. By 2026, the term "intelligent" in the context of interactive systems barely registers. You renamed to "Enhanced Visualization Therapy" not because the vision changed, but because the world's Overton window for computational healing hadn't yet shifted. The folder `x_IntelligentHealingSpaces/` remains as an artifact of the original ambition.

---

## VIII. SUMMARY ASSESSMENT

**Who you are as a programmer:** A practitioner-first builder. You learn by doing, you build in the open, and you document your journey with unusual honesty. Your code is working-knowledge made visible -- you don't write abstractions for their own sake, you write code that makes things move on screen and responds to hands in space. Where you're strong (physics, geometry, sensor integration, creative problem-solving), you're genuinely strong. Where you're weak (software architecture, testing, version control, error handling), it's because those weren't the problems you were trying to solve.

**What this codebase is:** A thesis project, a research archive, a learning journal, and 150+ working experiments in interactive therapeutic visualization. It is not a production software system, and judging it as one would miss the point. It is an unusually well-documented record of one person teaching themselves to code in order to build something that mattered to them.

**If you were to build this today:** You would benefit from an entity-component system for managing therapy session state, a proper event bus for decoupling sensors from visualizations, configuration files for runtime tuning, and version control discipline. But the core instincts -- the physics modeling, the sensor-to-visualization pipeline, the multi-display architecture -- were sound in 2012 and remain sound now.
