# Menu Tour

A short tour of the example managed app's main menu: a narration over a card, a live recording of the robot working the menu, and a closing card.

## Opening

```audio
id: a-open
text: This is example-managed-app, a small app written in Go. It has a main menu with three entries. Here is a quick tour.
```

```visual
id: v-open
desc: A title card reading "Menu Tour" on a deep green background.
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
text: The Greetings page shows first, and its entry in the menu is marked as the current one. Press Pictures: only the gallery shows, and the mark moves. Press Settings: the theme page replaces it. Press Greetings to come back, and the page is just as it was left.
```

```visual
id: v-page
desc: A live recording of the running app. The robot opens the Example Managed App page in a browser, then works the main menu: Pictures, Settings, and back to Greetings.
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
text: One menu, three pages, one shown at a time. That is the main menu.
```

```visual
id: v-close
desc: A closing card reading "Greetings. Pictures. Settings." on a deep green background.
```

```cue
id: c-close
align: v-close
with: a-close
after: v-page
transition: fade
```
