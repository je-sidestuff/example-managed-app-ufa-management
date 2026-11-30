# ufa-demo

Demo projects for example-managed-app, in the layout the UFA Demo Studio
(demo-studio in AI-evo1-spiral) uses: one directory per demo, each with
`pitch/`, `script/`, `interpretations/`, `renditions/` and `renders/`.

- `hello-world`: a "hello world" for the Go app. Pitch, script and a first
  interpretation: narration clips, title cards, and a live recording in which
  the robot (ianar) opens the running app on port 3710 and presses **Say
  Hello**. That capture needs local-representative with this app managed, the
  robot, and Chrome on the node (`capture.dtt.yaml`).
- `say-goodbye`: a demo of the **Say Goodbye** button. Pitch, script and a first
  interpretation (narration, title cards and a robot capture of the page, as
  in `hello-world`). Moved here from example-managed-app.

The page's button and text are dark on a light ground because the robot reads
the screen and can't read white text on a coloured button.

## Using it from the Demo Studio

In the v2 sub-tab's sidebar, under **project directory from another repo**,
enter this directory: its absolute path, or
`example-managed-app-ufa-management/ufa-demo` relative to a directory holding
your checkouts. It appears in its own section and `hello-world` is listed in
it. Then press **rendition** on interpretation #1, **evaluate**, and
**render**. Renditions and renders are gitignored.
