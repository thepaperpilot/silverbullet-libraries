---
description: "Collection of utilites for journaling based on CBT and BuJo"
tags: meta/library
files:
- Affirmations Section.md
- Check-Ins Section.md
- Cognitive Distortions Section.md
- Completed Tasks Section.md
- Feelings Section.md
- Goals Section.md
- Navigation Section.md
- Pixel Tracker Section.md
- Temperature Section.md
- Tracker Section.md
- Journal Page.md
- Journal Check-In.md
---
A set of utilities to implement a journal based on [Cognitive Behavioral Therapy (CBT)](https://www.apa.org/ptsd-guideline/patients-and-families/cognitive-behavioral) and/or [Bullet Journaling](https://bulletjournal.com/).

> **warning** Warning
> I'm not a therapist! This is really mostly a collection of tools I've seen various CBT journaling apps provide. A therapist can help you determine what things are beneficial for you specifically to track. There is a focus here on providing a bunch of tools or ideas to help you create the journaling system that works best for you; I'm not trying to impose any singular/universally “best” system.

The core of this library is the [[Library/thepaperpilot/CBT-Journal/Journal Page|Journal Page template]]. It’s a template for making each day’s journal page, which you can then make a button for either inline (${widgets.commandButton(date.today(), "CBT Journal: Daily Note")}) somewhere or as an [[Library/Std/APIs/Action Button|action button]] in the navigation bar.

You may also want to create pages for check-ins, which can happen as often as you’d like including more than once per day. They get their own [[Library/thepaperpilot/CBT-Journal/Journal Check-In|Journal Check-In template]] which can be made with its own button (${widgets.commandButton("Check-In", "CBT Journal: Check-In")}) or action.

You’ll want to customize these templates to make it include the sections you want (including ones you make yourself!). The included sections are:
- [[Library/thepaperpilot/CBT-Journal/Affirmations Section]]
- [[Library/thepaperpilot/CBT-Journal/Check-Ins Section]]
- [[Library/thepaperpilot/CBT-Journal/Cognitive Distortions Section]]
- [[Library/thepaperpilot/CBT-Journal/Feelings Section]]
- [[Library/thepaperpilot/CBT-Journal/Goals Section]]
- [[Library/thepaperpilot/CBT-Journal/Navigation Section]]
- [[Library/thepaperpilot/CBT-Journal/Pixel Tracker Section]]
- [[Library/thepaperpilot/CBT-Journal/Temperature Section]]
- [[Library/thepaperpilot/CBT-Journal/Tracker Section]]

A lot of these widgets don’t need to be edited on each page. Those live sections are now registered as **page-docked views**, so they appear automatically on matching journal pages, just like SilverBullet’s built-in Related Pages, Linked Mentions and Linked Tasks views. You can move, fold or close each section from its hover menu, and SilverBullet remembers your choice.

The live page-level sections are:
- [[Library/thepaperpilot/CBT-Journal/Navigation Section|Navigation]] (`cbt_journal.navigation`)
- [[Library/thepaperpilot/CBT-Journal/Feelings Section|Feelings]] (`cbt_journal.feelings`)
- [[Library/thepaperpilot/CBT-Journal/Cognitive Distortions Section|Cognitive Distortions]] (`cbt_journal.cognitive_distortions`)
- [[Library/thepaperpilot/CBT-Journal/Check-Ins Section|Check-Ins]] (`cbt_journal.checkins`)
- [[Library/thepaperpilot/CBT-Journal/Completed Tasks Section|Completed Tasks]] (`cbt_journal.completed_tasks`)

They only show on daily journal pages (`Journal/YYYY-MM-DD`) and hide themselves on pages that still use the old inline `${cbt_journal...}` form. The remaining sections (affirmations, temperature, tracker, goals and pixel trackers) stay inline because they are either static once rendered or meant to be edited in place.

### Turning sections on and off

Each section is a regular page-docked view, so it has a title bar with a close button, a fold control, and a dock menu. Closing it hides it on this device, and SilverBullet remembers that choice. Reopen it from the command palette with `CBT Journal: Show Navigation`, `CBT Journal: Show Feelings`, `CBT Journal: Show Cognitive Distortions`, `CBT Journal: Show Check-Ins` or `CBT Journal: Show Completed Tasks`. The dock menu moves a section between the top and bottom of the page, and that position is remembered too.

To turn sections off for the whole space, open **Workbench → Configuration → CBT Journal** and untick the section. The same settings live in `Library/Config` under `cbt_journal.sections`:

```lua
config.set("cbt_journal.sections", {
  navigation = true,
  feelings = true,
  cognitive_distortions = true,
  checkins = true,
  completed_tasks = true,
})
```

These toggles control the page-docked views. An inline copy you add to a custom template is controlled by that template instead.

For space-wide defaults of dock/open/folded state, use `view.defaults`:

```lua
config.set("view.defaults", {
  ["cbt_journal.cognitive_distortions"] = { dock = "page-bottom", open = true },
  ["cbt_journal.completed_tasks"] = { dock = "page-bottom", open = false },
})
```

Saved per-device choices override `view.defaults`. Use `Navigate: Reset All Views` to clear those saved choices.

To change what a section renders (its pattern, query, or options), edit its `view.define` block on the section page. If you want your own version to survive library updates, put a `view.define` with the same name (for example `cbt_journal.feelings`) on a Library page of your own; later definitions replace the library one.

If you want a section somewhere else, or want to use it in a custom template, call its function inline as before. To register your own page section, use `view.define`:

```lua
view.define {
  name = "my.section",
  title = "My Section",
  dock = "page-bottom",
  supportedDocks = { "page-top", "page-bottom" },
  frame = "minimal",
  refreshOn = { "editor:pageLoaded", "editor:documentLoaded", "editor:pageModified" },
  content = function()
    if not editor.getCurrentPage():match("^Journal/%d+%-%d+%-%d+$") then
      return ""
    end
    return widget.markdown("**My section**")
  end,
}
```

> **tip** Tip
> In addition to section widgets, consider adding any prompts you'd like to your page template. For example, if you're going for gratitude journaling, you could add a header and numbered list for “3 things you're grateful for today”.

> **tip** Tip
> The included page templates each have priority 10, so you can override them with your own while ensuring your changes won't get overwritten by updating this Library.

> **tip** Tip
> When adding a section to the page template, write `${"$"}` instead of just `$` to allow the Lua expression to be properly rendered once the page is created.

> **tip** Tip
> You may want different kinds of check-ins. I'd suggest always keeping the same name (time and date), but feel free to have multiple templates for stuff like temperature check-ins, gratitude check-ins, etc. You can pick which check-in to perform using the `Page: From Template` command or even designing your own command utilizing `editor.filterBox` to list the specific templates you want.

## Implementation
```space-lua
-- priority: 20
cbt_journal = {}

--- True for daily journal pages like Journal/2026-12-02.
function cbt_journal.is_daily_journal(page)
  page = page or editor.getCurrentPage()
  return string.match(page, "^Journal/%d+%-%d+%-%d+$") ~= nil
end

--- True for check-in pages like Journal/2026-12-02 10:30.
function cbt_journal.is_checkin(page)
  page = page or editor.getCurrentPage()
  return string.match(page, "^Journal/%d+%-%d+%-%d+ %d+:%d+$") ~= nil
end

--- True when a page still contains an inline call to a section function.
--- The section views use this so legacy pages don't render a section twice.
function cbt_journal.has_inline_section(name)
  return string.find(editor.getText(), "cbt_journal." .. name, 1, true) ~= nil
end

config.defineCategory {
  name = "CBT Journal",
  description = "Turn the CBT Journal page sections on or off.",
  priority = 46,
}

config.define("cbt_journal.sections", {
  type = "object",
  properties = {
    navigation = {
      type = "boolean",
      default = true,
      description = "Show the previous/next journal navigation.",
      ui = { category = "CBT Journal", label = "Navigation", priority = 1 },
    },
    feelings = {
      type = "boolean",
      default = true,
      description = "Show the feelings buttons.",
      ui = { category = "CBT Journal", label = "Feelings", priority = 2 },
    },
    cognitive_distortions = {
      type = "boolean",
      default = true,
      description = "Show the cognitive distortions section.",
      ui = { category = "CBT Journal", label = "Cognitive Distortions", priority = 3 },
    },
    checkins = {
      type = "boolean",
      default = true,
      description = "Show the day's check-ins.",
      ui = { category = "CBT Journal", label = "Check-Ins", priority = 4 },
    },
    completed_tasks = {
      type = "boolean",
      default = true,
      description = "Show tasks completed on this day.",
      ui = { category = "CBT Journal", label = "Completed Tasks", priority = 5 },
    },
  },
})

function cbt_journal.section_enabled(name)
  local sections = config.get("cbt_journal.sections", {})
  return sections[name] ~= false
end
```