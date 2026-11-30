# Hello, world

A short "hello world" for example-managed-app: a Go backend, a small web page, and
how to run them. Three sections, each a narration over a card or a recording.

## Opening

```audio
id: a-open
text: Hello, world. This is example-managed-app, a deliberately simple app written in Go. It exists to show how an app is managed and driven through the United Federation of Agents.
```

```visual
id: v-open
desc: A title card reading "Hello, world" on a deep green background.
```

```cue
id: c-open
align: v-open
with: a-open
transition: fade
```

## The page

```audio
id: a-page
text: The app is a small web page with one button, Say Hello. Press it and the page asks the Go backend for a greeting, then shows it, along with a count of how many greetings have been given.
```

```visual
id: v-page
desc: A live recording of the running app. The robot opens the Example Managed App page in a browser, presses Say Hello, and the greeting from the Go backend appears.
```

```cue
id: c-page
align: v-page
with: a-page
after: v-open
transition: fade
```

## Closing

```audio
id: a-close
text: To try it yourself, run make build, then make run, and open the page on port three thousand one hundred. Hello, world.
```

```visual
id: v-close
desc: A closing card reading "make build && make run" on a deep green background.
```

```cue
id: c-close
align: v-close
with: a-close
after: v-page
transition: fade
```
