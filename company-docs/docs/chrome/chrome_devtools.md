# Overview
Chrome DevTools is a set of web developer tools built directly into the [Google Chrome](https://www.google.com/chrome/) browser. DevTools can help you edit pages on-the-fly and diagnose problems quickly, which ultimately helps you build better websites, faster.
[Youtube video](https://www.youtube.com/watch?v=t1c5tNPpXjs)
Check out the video for live demonstrations of core DevTools workflows, including debugging CSS, prototyping CSS, debugging JavaScript, and analyzing load performance.
## Open DevTools
There are many ways to open DevTools, because different users want quick access to different parts of the DevTools UI.
- To work with the DOM or CSS, right-click an element on the page and select **Inspect** to jump into the **Elements** panel. Or press `Command+Option+C` (Mac) or `Control+Shift+C` (Windows, Linux, ChromeOS).
- To see logged messages or run JavaScript, press `Command+Option+J` (Mac) or `Control+Shift+J` (Windows, Linux, ChromeOS) to jump straight into the Console panel.
See [Open Chrome DevTools](https://developer.chrome.com/docs/devtools/open) for more details and workflows.
### Get started
If you're a more experienced web developer, here are the recommended starting points for learning how DevTools can improve your productivity:
- [View and change the DOM](/Chrome/view_and_change_the_dom.md)
- [Overview](#overview)

### Discover Dev Tools
The DevTools UI can be a little overwhelming... there are so many tabs! But, if you take some time to get familiar with each tab to understand what's possible, you may discover that DevTools can seriously boost your productivity.
>**Note:** 
>In the DevTools docs, the top-level tabs are called panels.

### Device Mode
![Alternate text](/company-docs/docs/chrome/device-mode-turned-in-vi.png )

## Shortcuts
If you prefer keyboard, press a shortcut in Chrome depending on your operating system:
|OS|Elements|Console|Your last panel|
|---|---|---|---|
|Windows or Linux|`Ctrl + Shift + C`|`Ctrl + Shift + J`|`F12 Ctrl + Shift + I`|
|Mac|`Cmd + Option + C`|`Cmd + Option + J`|`Fn + F12 Cmd + Option + I`|

Here's an easy way to memorize the shortcuts:
1. C stands for CSS.
   a. Normal reload
   b. Hard reload
   c. Empty cache and hard reload 
2. J for JavaScript.
3. I designates your choice.
### Commands
Depending on your operating system, run the following command:
- macOS:
  `open -a "Google Chrome" --args --auto-open-devtools-for-tabs`
- Windows:
  `start chrome --auto-open-devtools-for-tabs`
- Linux:
  `google-chrome --auto-open-devtools-for-tabs`
