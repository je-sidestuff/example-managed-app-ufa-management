# Dark Mode

A short demo of the example managed app's theme control: a narration over a card, a live recording of the theme changing and surviving a reload, and a closing card.

## Opening

```audio
id: a-open
text: This is example-managed-app, a small app written in Go. It can change its theme, and it remembers your choice. Here is how.
```

```visual
id: v-open
desc: A title card reading "Dark Mode" on a deep green background.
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
text: Choose Settings in the main menu. The page names the current theme, light. Press Change Theme and the whole app turns dark, and the page now names dark. Reload the browser page, and the app opens dark, because the browser kept the choice. Press Change Theme again to restore the light theme.
```

```visual
id: v-page
desc: A live recording of the running app. The robot opens the Example Managed App page in a browser, chooses Settings, presses Change Theme so the app turns dark, reloads the page and it stays dark, then presses Change Theme again to restore the light theme.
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
text: Light, dark, and remembered across a reload. That is the theme control.
```

```visual
id: v-close
desc: A closing card reading "Light. Dark. Remembered." on a deep green background.
```

```cue
id: c-close
align: v-close
with: a-close
after: v-page
transition: fade
```
