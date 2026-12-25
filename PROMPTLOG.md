# Prompt and decision log

For the Agentic Workflow category: what the agent was asked, what it did and what went wrong, in order. "The person" is the author. Files named here (`scripts/...`) are in the private source repository.

## 2026-12-23, session 1 (Claude Code, Sonnet)

- Task given: take a second PICO entry for the Unity track (Godot allowed) through a feasibility gate, then to an
  idea and a first playable scene. Rules re-read from the official page first.
- Gate: Godot 4.7.2 + OpenXR vendors 5.2.1 built by Gradle; PICO's own runtime found by the Khronos loader in the
  emulator. Input proven with the emulator's local test server (controller drag, synthetic hand pinch).
- Ideas: five scored; a Claude Opus subagent was told to attack the ranking. It found the shadow-puzzle mechanic
  already shipped and proposed merging it with the viewpoint puzzle: one cloud, two creatures.
- The agent worked out the condition that makes the merge possible (both target points in one plane through the
  eye-lantern line), wrote the generator, and checked it with offline renders before any headset view.
- Found and fixed while testing on the emulator: trigger arriving before the aim pose (grab now waits a few
  frames), permission errors from the default action map (cut to aim and trigger), woken owl overflowing the
  screen, controller beam crossing the scene, screen cut off in the square recording.

## 2026-12-23, session 1, second round (Claude Code, Sonnet)

- Task given: keep the shadow on the paper and moving, teach in three steps, show what moves, hold 60 fps; build a
  pair pipeline and keep its real rejects; five levels that differ in what the player does; a paper look chosen by
  before/after screenshots; a blind recognition check. Controller only.
- Pipeline round 1: 13 proposed creatures, 212 runs, 1 passed. The agent looked at the reject sheet and saw why:
  from the lantern's side the cloud turns into the second creature (that is the geometry), so the side-view test
  was wrong, and level 1's start angle sat on that side. Also small eye holes filled in.
- Round 2, test and holes fixed: 83 passed. The agent vetoed the top-scoring turtle pairs: by eye they read as a
  dinosaur.
- Level openings: the pipeline picks start angles that give nothing away. Its first version missed a plainly
  visible whale (stray shards stretched the bounding box); a second case showed the shadow copying the first
  creature near the lantern's own angle. Both found in emulator screenshots, both fixed in the script.
- Frame rate 57-59 came from a GDScript loop over every shadow dot: moved the projection into a vertex shader,
  60 fps.
- Paper look: kept for the screen, lantern and figures; on the cloud it washed out against the room, so the chips
  were darkened before it was picked.
- All five levels played through on the emulator by scripted controller drags (`scripts/play.py`).
- Hands: the APK had never declared the hand-tracking permission. PICO's runtime then asks at every launch; the
  agent traced the trigger to the hand-interaction profile by turning settings off one build at a time. A test
  drag landed on a second permission dialog, so the play script now refuses to act while one is open. Refusal and
  no answer tested; the granted case waits for the person who may grant it.
- A probe app showed that joint tracking alone also raises the launch question, so it cannot wait for a choice in
  the game: the first screen and the testing instructions say it instead.
- Wake: the cut-outs are scored into seven panels and unfold like a concertina. Title over level 1; an ending
  where all ten open in an arc.
- Sound, measured from the game's own recorded mix since the agent cannot hear: pure sines a fifth apart did not
  beat and the lantern's tone beat even at the answer. New tones with shared harmonics, just intonation: beating
  11.9 and 13.2 a second in a wrong pose, none at the answer, peak -6.6 dBFS, no clipped samples.
- First-play test: two fresh subagents saw only eight stills of the first minute and said what they would do next.
  Both guessed the drags right and tripped on the same words: level 2 said "the light is right" over a half-empty
  "light" row; "eye", "touch" and "Hands stay off" misled; nothing said the goal or that letting go finishes.
  Rows renamed to cloud and shadow, goal and "let go" added, wording changed.
- The person heard the test runs as a hum from their speakers. The three tones now sound only while something is
  held and once for the chord at waking; test runs are muted inside the game, after the point where it records.
  The tones moved up an octave and 6 dB down, since a listener had heard them as humming; the beating was
  measured again at the new pitch.
- Hands with the permission, on the emulator: the agent found that the synthetic hand aims by its palm (it
  rotates all 26 joints to point), that the emulator starts in a mode that gives the game no pointer, and that
  the runtime then reports a tracker whose pose is not a number. The first two versions of the on-screen hint
  did not show for that reason; a log of the raw pose found it.
- A click in the boot mode does arrive, without a pointer. So the view centre aims: click, turn the head,
  click. All five levels were then solved that way by script.
- A second pair of fresh subagents, who could not see the project, played from eight stills: "drag" against
  "click", no way named to turn the cloud, the paper sliding out of view while the head carried the lantern.
  Changed: one set of words, stronger head drag, a click anywhere where only one thing moves, "skip" hidden.
- The video takes exposed a bug the earlier runs missed by their order: after a synthetic-hand session, boot
  mode let go of everything at once (a tracker with a leftover pose at the head). Logged both controllers,
  fixed, and the replay now runs boot mode right after hands.
- Package: release APK, clean-install run on a read-only (throwaway) emulator boot so the everyday device keeps its
  hand-tracking grant, and a demo video cut by script from takes of the scripted players, its sound synced by the
  frame where the creatures turn gold.

## Rework after the first person watched it (12-24)
- The first person to see the video could not tell where the light was or what was being turned. The agent rebuilt
  the stage from plain shapes: lantern left, paper scraps in the middle, sheet right, one post to slide along.
- The shadow became real. Each scrap lays a blot into a small picture where the lantern would throw it; the sheet cuts
  the sum into one clean shadow and the beam reads the same picture, so the light in the air carries the shadow.
- A lesson before the puzzle: a paper star, its shadow, a dashed outline. Then the star bursts into the first puzzle.
- Loop: play by script, film the emulator, show stills to three fresh subagents who had not seen the code and the clip's
  frames to a fourth told to be a strict judge, change what they named, repeat. Five rounds in a day; the judge's scores
  stayed between 5 and 7.
- What they caught that the agent had missed: a second puzzle with no target, a sentence that read the wrong way
  round, an empty sheet at the best moment, a cloud lit like gravel instead of like a body.
- Jagged edges turned out to be the emulator ignoring MSAA in the eye buffer: rendering at 1.6 times the size fixed it
  and a calmer Mac still ran it at 60 frames a second.
- The cloud stopped being a cloud. The agent replaced thousands of scraps with one paper surface that is exactly the
  elephant to the eye and exactly the owl to the lantern: row by row, a line through the crossings of the two sets of
  rays. Cut along a grid it is about 140 sheets. A headless check compares both pictures with the drawings (over 0.99).
- With that, two crutches went: the drawn outline that used to clean the shadow at the last moment, and the swap from
  scraps to a folded elephant. The same sheets now close up and become its skin, then burst into the next puzzle.
- Judges came in threes from here on, in parallel, and the middle score counted. It did not reach the mark the agent
  had been given; after two rounds it stopped polishing the first level and went on to the others.

## All five levels (12-24)
- The sculpture learned to hide: the agent cut every row into five columns and hung them at mixed depths. Both pictures
  are still exact from their two places (a headless check: 0.987 or better), and from anywhere else it is a heap.
- Each level got its own move: slide the light, turn the paper, move the light away, lean, turn two halves.
- The same loop again, now for the whole game: three newcomers on wordless stills, three judges on forty frames.
  Newcomers named what they would do and where they hesitated; from here on the picture changed, not the text. A dashed mark
  that everybody took for a cursor became an eye that looks out of the cloth.
- All judges missed a goal in the scrambled shadow. Instead of giving the answer away, the outline now draws itself
  as the player comes nearer, and the shadow is dark only where it belongs.
- The ending came out of a judge's remark that ten animals throwing their own shadows forget what the game is about: now
  each throws its partner's, and they swap.
- The scores hardly moved. Middle scores for clarity, beauty, feel and originality: 6/7/6/7, 6/7/6/7, 6/7/6/6; after the room
  took part (below) 6/7/6/7, then 7/7/6/7. The mark was 8. Nothing built later was scored.

## The room takes part (12-24)
- Judges had said the room was only a backdrop. Now the light runs out from the lantern over bed and walls when a pair
  wakes, and the leaving animal's great shadow crosses the wall. Before anything flies off, both animals are awake for
  two seconds together: that is the idea of the game, so it gets its own moment.
- The ending moves: the shadows leave the cloth one by one, the lantern turns to the wall, they walk round the room.
- The agent removed the small leaning figure on level 4 because judges disliked signs. Three newcomers then wanted to drag
  the paper. The figure came back, and three others leaned. Newcomers beat judges on questions of understanding.
- A start on a loaded machine showed the headset's own menu over the game. The agent found it by looking at the picture
  when a scripted play failed, not from a log; the start script now checks for it.

## The first person plays (12-24)
- The author solved the first three levels in under a minute together and got stuck on the fourth, "Lean left.". The log of this
  play showed why: about fifteen presses on the paper and the lantern that nothing answered, then a flight with the
  emulator's keys, up to 2.8 m high, that crossed the right place without being noticed.
- All three test scripts had always solved this level: they moved the head by exactly the right step, and reset the view
  before the next level. The same reset had hidden a second trap: after a flight, level 5 could not be solved at all.
- Now only the step aside counts; whoever passes the place has found it; the stage can be pulled, which turns it round
  the paper as a step would; and it comes after a player who has gone away. That flight is one of the cases in
  `scripts/test_lean.gd`.
- Playing the new way on the emulator showed two more: the emulator's controller stays behind when the head moves, and
  a stage taken while on its way stopped half out of view.

## "That is not really an owl" (12-24)
- The author watched a film of the game and did not believe that the elephant is the owl: from another side there was
  nothing to see. The synthesised paper noise was unpleasant, too.
- The agent first measured the obvious answer, turning the paper on the spot. From where the player stands it covers only
  54-66 % of the owl's shape: the picture is made for the lantern's distance. So the paper also comes nearer and grows in
  proportion, which gives the player exactly the lantern's view. The player's head is never moved.
- Three new viewers of the stills all told it right, and all said that the half-turned frames look torn.
- The noise is gone; soft wooden taps instead, checked by their spectrum, because the agent cannot listen.

## The lullaby (12-25)
- The author chose the sound by ear from three sets of short demos: a lullaby in four layers that join in as the
  answer comes nearer. The beating tones and the taps left; the layers now come from the lantern and the paper, the notes
  from the piece in the hand, the find from the shadow.
- The agent cannot listen, so a script plays the whole game without a headset and records its mix. The numbers showed two
  faults: on level 1 the lullaby was whole before the first move, and every layer that came in left small clicks, about
  two hundred in all, because the engine changes the volume inside a synchronised stream in steps. Each layer is now a
  source of its own: no clicks.
- The lullaby does not stop when nothing is held. It keeps the layers found so far; breaking off would be the restless thing.

## Filming finds a bug (12-25)
- For the film the head leaned slowly to the left on level 4, as the game asks. After that the mouse could take the paper
  on level 5 but not turn it, and the last lantern could not be tapped. The emulator's controller hangs three centimetres
  left of the head; the leaning head went through it, and the game took it for a pose left behind by another input mode.
- No script had seen this: they moved the head in one jump, over the controller. Now a pose counts as left behind only if
  it stays where it is while the head passes. `scripts/test_mouse.gd` leans at four speeds; the old code fails seven of
  its thirteen checks, the new code none.
- The laptop was busy with other work, so the game was filmed at a quarter of its speed and is shown at its own speed.
  The sound of the film is made by the game's own sound code, told what the filmed game told it.
- The first cut looked right on stills and was not: counting the different frames in every quarter of a second showed level 4 standing
  still for up to a second. The agent had rendered drafts while the recorder ran. Those scenes were filmed again with nothing beside them.
- Two fresh viewers saw nineteen stills with every word wiped out. Both said what gives the light, what moves on each level they were
  shown (level 3 was not among them) and when it is solved. Both stumbled where the elephant suddenly was a blue owl, so the film now says there "The same paper, seen from the lantern."
