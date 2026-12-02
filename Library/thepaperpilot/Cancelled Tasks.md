---
description: "Render done tasks tagged #cancelled with a red X instead of a checkmark."
---
Tasks marked done and tagged `#cancelled` now show a red X instead of the usual checkmark, in the editor and in rendered queries.

Run **Task: Cancel** with the cursor on a task line to set it to `[x]`, add `#cancelled`, and stamp `[completed: ...]`.

```space-style
/* Done tasks tagged #cancelled: red X instead of a checkmark. */
.sb-line-task:has(.sb-hashtag[data-tag-name="cancelled"]) input[type="checkbox"]:checked,
.sb-task:has(.sb-hashtag[data-tag-name="cancelled"]) input[type="checkbox"]:checked {
  background: var(--root-background-color);
  border-color: var(--tone-danger);
}

.sb-line-task:has(.sb-hashtag[data-tag-name="cancelled"]) input[type="checkbox"]:checked::after,
.sb-task:has(.sb-hashtag[data-tag-name="cancelled"]) input[type="checkbox"]:checked::after {
  content: "";
  left: 18%;
  top: 18%;
  width: 64%;
  height: 64%;
  border: 0;
  transform: none;
  background:
    linear-gradient(45deg, transparent 43%, var(--tone-danger) 43%, var(--tone-danger) 57%, transparent 57%),
    linear-gradient(-45deg, transparent 43%, var(--tone-danger) 43%, var(--tone-danger) 57%, transparent 57%);
}
```

```space-lua
-- priority: 9
-- Keep the concise taskItem rendering, but preserve the #cancelled tag so the
-- style above can draw a red X in rendered query results too.
templates.taskItem = template.new([==[
* [${state}] ${templates.refLink(ref)}: ${name}${table.includes(itags or {}, "cancelled") and " #cancelled" or ""}
]==])

command.define {
  name = "Task: Cancel",
  run = function()
    local line = editor.getCurrentLine()
    local prefix, state, rest = string.match(line.text, "^(%s*[%*%+%-]%s+)%[(.-)%](.*)$")
    if not prefix then
      prefix, state, rest = string.match(line.text, "^(%s*%d+[.)]%s+)%[(.-)%](.*)$")
    end

    if not prefix then
      editor.flashNotification("Put the cursor on a task line.", "error")
      return
    end

    rest = string.gsub(rest, "%s+$", "")
    if not string.find(rest, "#cancelled", 1, true) then
      rest = rest .. " #cancelled"
    end

    local timestamp = os.date("%Y-%m-%dT%H:%M:%S")
    if string.find(rest, "%[completed:") then
      rest = string.gsub(rest, "%[completed: [^%]]+%]", "[completed: " .. timestamp .. "]")
    else
      rest = rest .. " [completed: " .. timestamp .. "]"
    end

    editor.dispatch({
      changes = {
        from = line.from,
        to = line.to,
        insert = prefix .. "[x]" .. rest,
      },
    })
    editor.flashNotification("Task cancelled.", "info")
  end,
}
```
