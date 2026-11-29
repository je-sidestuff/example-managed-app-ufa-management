# Hello, world: pitch

**One line:** a short "hello world" for example-managed-app: a Go backend and a
small web page that together say hello.

**Audience:** someone who wants to see, in under a minute, a simple app being
managed and driven through UFA.

**The story:**
1. *Hello.* A title card: this is example-managed-app, a deliberately simple Go app
   used to show how UFA manages an app.
2. *The page.* The web page, "Example Managed App", with a single **Say Hello**
   button. One click and the page shows "Hello from the Go backend" with a
   greeting count.
3. *Goodbye.* A closing card: `make build && make run`, and the page is at
   port 3710.

**What we show:** two cards and one live recording. The page section is the
robot (ianar) actually operating the running app (frontend on :3710, backend on
:5710, per `ufa-management.yaml`): it opens the page, presses **Say Hello** and
sees the greeting.

**Tone:** warm, plain, quick.

**Becomes:** `script/script.md`, three sections: Opening, The page, Closing.
