The following are a list of frequently asked questions.

Also available in [[简体中文|常见问题]]

---

### Catalog
- [Why does text selection fails to function in certain apps](#why-does-text-selection-fails-to-function-in-certain-apps)
- [Why does my music in the background occasionally gets interrupted while I have Easydict on](#why-does-my-music-in-the-background-occasionally-gets-interrupted-while-i-have-easydict-on)
- [Why is there a system sound alert after selecting empty text](#why-is-there-a-system-sound-alert-after-selecting-empty-text)
- [Why does Easydict asks for my screen recording and accessibility permissions](#why-does-easydict-asks-for-my-screen-recording-and-accessibility-permissions)
- [What do I do when select text sometimes fails to work in some browsers](#what-do-i-do-when-select-text-sometimes-fails-to-work-in-some-browsers)
- [Why am I experiencing odd behaviors under some websites](#why-am-i-experiencing-odd-behaviors-under-some-websites)
- [What should I do if macOS prompts me to grant Easydict access when I already granted it](#what-should-i-do-if-macos-prompts-me-to-grant-easydict-access-when-i-already-granted-it)
---

### Why does text selection fails to function in certain apps

Certain apps on macOS don't support the native Accessibility text selection. Easydict provides a work around to simulate `⌘ C` to get the text, you can enable this feature in `Settings -> General -> Force get selected text when auto get selected text failed`.
While this feature is experimental and not guaranteed to work, it is what we can do at the moment.

### Why does my music in the background occasionally gets interrupted while I have Easydict on

In apps that don't support the native Accessibility text selection, when `Force get selected text` is enabled, Easydict will trigger a system alert sound when the user doesn't select any text. We introduced a `Disable Empty Copy Beep` option: It works when there is no sound/music playing in the background because we don't want to pause the music. However, we haven't found a perfect workaround for this problem.

### Why is there a system sound alert after selecting empty text

In apps that don't support the native Accessibility text selection, when `Force get selected text` is enabled, Easydict will trigger a system alert sound when the user doesn't select any text, so if `Disable Empty Copy Beep` is disabled, you will likely hear the beep when you select an empty text.

### Why does Easydict asks for my screen recording and accessibility permissions

Easydict needs screen recording permission for its Screenshot Translate and Silent Screenshot OCR features. The accessibility features are used for text selections. You can always check Easydict's source code and analyze the network traffic if you have any privacy concerns.

### What do I do when select text sometimes fails to work in some browsers

Under some browser, you need to enable `Allow JavaScripts from Apple Events` so that Easydict can work properly. You can find this option in the menubar for Chrome and `Settings -> Developer` for Safari.

### Why am I experiencing odd behaviors under some websites

Please make sure you enabled `Force select text` in Easydict and `Allow JavaScripts from Apple Events` in your browser. Note that certain websites seems to have unexpected behaviors due to their settings.

### What should I do if macOS prompts me to grant Easydict access when I already granted it

This may be caused by various reasons, you can try to go `System Settings` -> `Privacy abd Security` -> `Accessibility/Screen Recording` -> Remove Easydict from the list, and then re-add it