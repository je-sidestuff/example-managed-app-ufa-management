# example-managed-app-ufa-management

This repository is a deliberately simple example of the UFA
(United Federation of Agents) management side of a managed app.

It is a smaller, Go-based counterpart to
[simple-flask-react-base-ufa-management](https://github.com/je-sidestuff/simple-flask-react-base-ufa-management):
fewer features, and Go instead of Python. Its purpose is only to
demonstrate how UFA interacts with a managed app; it is not meant
for production use.

The app being managed lives in
[example-managed-app](https://github.com/je-sidestuff/example-managed-app).

## Use

Give LR this repo, not the app: in the system tab's dev-repo panel, type
`../example-managed-app-ufa-management` and press **managed app**, or send
`__system:watch-external-app ../example-managed-app-ufa-management`.

LR clones this repo, reads `ufa-management.yaml`, clones the app it `manages`
at `../example-managed-app`, and registers it as a managed app (id
`example-managed-app`), pulling both on every poll.

## What it declares

`ufa-management.yaml`:

- **manages:** `https://github.com/je-sidestuff/example-managed-app.git`, branch
  `main`, checked out at `../example-managed-app`.
- **nature:** `web-ui`.
- **ports:** `frontend` on **3710** (the one to open) and `backend` on
  **5710**. These differ from simple-flask-react-base's 3000/5000, so both
  example apps can run on one node.

- **surface:** how the demo tab's content map reads the app. In the demo tab's
  map view, choose `example-managed-app` in the target selector (default
  `self`) to see the app's code volume; `about` is shown under the map and
  `roles` give paths a system role where the map's own rules would guess
  wrong (e.g. Go files under `frontend/` are service code, the static page is
  frontend).

LR starts the app with `make run` and waits for both ports to answer.

## Use cases

`ufa-usecases/` breaks the app's content surface out by what it is *for*,
orthogonal to the code-volume map. Mapping content to use cases takes
understanding, so it is written by hand (by a person or an agent that has read
the app), one YAML file per use case: `title`, `about`, `actor`, `steps`,
`notes`, and an optional `parent` (another file's name without `.yaml`) that
nests it under that use case. The demo tab's use-case map (below the code map,
same target selector) draws them as a mind map around the app; click a node
for its detail.

| use case | file | children |
|---|---|---|
| Say greetings | `say-greetings.yaml` | `say-hello`, `say-goodbye` |
| Navigate menus | `navigate-menus.yaml` | |
| View pictures | `view-pictures.yaml` | |
| Change theme | `change-theme.yaml` | `remember-theme` |

### Links to code and to demos (declared only)

- **Use case → code.** A use case file may carry a `code:` list of project
  paths (a file, or a directory with a trailing `/`) that implement it. Anyone,
  person or agent, may declare them; nothing confirms them yet. Selecting a
  use case (or an area) on the maps tab picks its code (and that of everything
  beneath it) out on the code map.
- **Demo → use case.** Declared in the demo alone, in
  `ufa-demo/<demo>/project.json`'s `"usecases"` array of use-case ids, for demo
  V2 projects of this same app. The maps tab's demo map lists the demos with
  their use cases, and the use cases no demo declares.

| demo | use cases it declares |
|---|---|
| `hello-world` | say-hello |
| `say-goodbye` | say-goodbye |
| `menu-tour` | navigate-menus |
| `picture-gallery` | navigate-menus, view-pictures |
| `dark-mode` | navigate-menus, change-theme, remember-theme |

`say-greetings` itself, a parent, has no demo of its own.

## Demo

`ufa-demo/hello-world` is a hello-world demo in the layout the UFA Demo Studio
uses: pitch, script and a first interpretation (narration clips, title cards,
and a live recording in which the robot opens the app and presses **Say
Hello**). See `ufa-demo/README.md` for loading it into Demo v2.
