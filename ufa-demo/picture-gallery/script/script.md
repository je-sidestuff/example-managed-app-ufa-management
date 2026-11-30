# Picture Gallery

A short demo of the example managed app's Pictures page: a narration over a card, a live recording of the gallery, and a closing card.

## Opening

```audio
id: a-open
text: This is example-managed-app, a small app written in Go. It has a Pictures page. Here is the gallery.
```

```visual
id: v-open
desc: A title card reading "Picture Gallery" on a deep green background.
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
text: From the Greetings page, choose Pictures in the main menu. The gallery shows three pictures, each with its caption: Hills, Boat and Lighthouse. Take a moment on each. Then choose Greetings to go back.
```

```visual
id: v-page
desc: A live recording of the running app. The robot opens the Example Managed App page in a browser, chooses Pictures in the menu so the gallery with Hills, Boat and Lighthouse shows, lingers, and goes back to Greetings.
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
text: Three pictures, each with a caption. That is the gallery.
```

```visual
id: v-close
desc: A closing card reading "Hills. Boat. Lighthouse." on a deep green background.
```

```cue
id: c-close
align: v-close
with: a-close
after: v-page
transition: fade
```
