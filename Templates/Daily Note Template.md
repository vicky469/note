---
tags:
  - daily
---

## TODO
<%*
// Daily note filenames use YYYY-MM-DD, so parse today's title with that format.
const DATE_FORMAT = "YYYY-MM-DD";
const today = moment(tp.file.title, DATE_FORMAT);
let sourceFile = null;

// Find the closest previous daily note (up to 14 days back) to support skipped days.
for (let daysBack = 1; daysBack <= 14; daysBack++) {
  const candidateTitle = today.clone().subtract(daysBack, "day").format(DATE_FORMAT);
  const candidatePath = `Daily/${candidateTitle}.md`;
  const candidateFile = tp.file.find_tfile(candidatePath);
  if (candidateFile) {
    sourceFile = candidateFile;
    break;
  }
}

if (sourceFile) {
  const content = await app.vault.read(sourceFile);
  // Read only the TODO section so we don't carry bullets from other sections.
  const todoSplit = content.split(/^##\s+TODO\s*$/m);
  const todoSection =
    todoSplit.length > 1 ? todoSplit[1].split(/^##\s+/m)[0] : "";
  // Keep only unfinished items and normalize plain bullets into markdown checkboxes.
  const openTasks = todoSection
    .split("\n")
    .map((line) => line.trimEnd())
    .filter((line) => /^\s*[-*]\s+/.test(line))
    .map((line) => {
      if (/^\s*[-*]\s+\[x\]\s+/i.test(line)) return null;
      const existingOpenTask = line.match(/^\s*[-*]\s+\[ \]\s*(.+)$/);
      if (existingOpenTask) {
        const taskText = existingOpenTask[1].trim();
        if (!taskText || /^https?:\/\/\S+$/i.test(taskText)) return null;
        return `- [ ] ${taskText}`;
      }

      const plainBullet = line.match(/^\s*[-*]\s+(.+)$/);
      if (!plainBullet) return null;
      const taskText = plainBullet[1].trim();
      if (!taskText || /^https?:\/\/\S+$/i.test(taskText)) return null;
      return `- [ ] ${taskText}`;
    })
    .filter(Boolean);

  if (openTasks.length > 0) {
    // Pre-fill today's list with carried tasks only (no auto-added empty checkbox).
    tR += openTasks.join("\n");
  }
}
%>
