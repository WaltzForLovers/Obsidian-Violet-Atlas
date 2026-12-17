---
cssclasses: [iris-writing, iris-language]
---

```dataviewjs
// iris-subsection-new
const folder = dv.current().file.folder;
const host = dv.container.createDiv({cls:'iris-capture'});
const toggle = host.createEl('button',{text:'＋ New note',cls:'iris-capture-toggle'});
const form = host.createEl('form');
form.hidden = true;
const title = form.createEl('input',{type:'text',placeholder:'Note title'});
title.setAttribute('aria-label','Note title');
title.required = true;
const create = form.createEl('button',{text:'Create',type:'submit'});
const cancel = form.createEl('button',{text:'Cancel',type:'button'});
const status = form.createDiv({cls:'iris-capture-status'});
status.setAttribute('role','status');
function show(open) {
  toggle.setAttribute('aria-expanded',String(open));
  form.hidden = !open;
  toggle.hidden = open;
  if (open) title.focus();
  else { form.reset(); status.setText(''); toggle.focus(); }
}
toggle.setAttribute('aria-expanded','false');
toggle.onclick = () => show(true);
cancel.onclick = () => show(false);
title.onkeydown = e => { if (e.key === 'Escape') { e.stopPropagation(); show(false); } };
form.onsubmit = async e => {
  e.preventDefault();
  if (create.disabled) return;
  const name = title.value.trim().replace(/\.md$/i,'').trim();
  if (!name || name.startsWith('.') || /[\\/:*?"<>|#^\[\]\x00-\x1f]/.test(name)) {
    status.setText('Enter a title without reserved characters or slashes.');
    title.focus(); return;
  }
  const path = folder + '/' + name + '.md';
  if (app.vault.getAbstractFileByPath(path) || app.vault.getMarkdownFiles().some(f => f.path.normalize().toLowerCase() === path.normalize().toLowerCase())) {
    status.setText('A note with this title already exists here.');
    title.focus(); return;
  }
  create.disabled = true;
  let file;
  try {
    file = await app.vault.create(path,'[['+folder+'/'+folder.split('/').pop()+'|← Back to section]]\n\n');
    await app.workspace.getLeaf(false).openFile(file,{state:{mode:'source'}});
    app.workspace.activeEditor?.editor?.setCursor({line:2,ch:0});
    app.workspace.activeEditor?.editor?.focus();
  } catch (error) {
    status.setText(file ? 'Note created. Open it in this section.' : 'Could not create note: ' + error.message);
  } finally { create.disabled = false; }
};
const indexPath = dv.current().file.path;
const listing = host.createEl('section', {cls:'iris-entries'});
listing.createEl('h3', {text:'Notes'});
const rows = listing.createDiv({cls:'iris-entry-rows'});
const dateFormat = new Intl.DateTimeFormat('en-US', {day:'numeric', month:'short', year:'numeric'});
function renderEntries() {
  const section = app.vault.getAbstractFileByPath(folder);
  const notes = (section?.children || [])
    .filter(f => f.extension === 'md' && f.path !== indexPath)
    .sort((a, b) => b.stat.ctime - a.stat.ctime || a.basename.localeCompare(b.basename, 'ru'));
  rows.empty();
  if (!notes.length) {
    rows.createEl('p', {text:'No notes yet.', cls:'iris-entries-empty'});
    return;
  }
  for (const note of notes) {
    const row = rows.createDiv({cls:'iris-entry-row'});
    const link = row.createEl('a', {text:note.basename, cls:'internal-link'});
    link.dataset.href = note.path;
    link.href = note.path;
    link.onclick = event => {
      event.preventDefault();
      event.stopPropagation();
      app.workspace.getLeaf(event.metaKey || event.ctrlKey).openFile(note);
    };
    const time = row.createEl('time', {text:dateFormat.format(note.stat.ctime)});
    time.dateTime = new Date(note.stat.ctime).toISOString();
  }
}
renderEntries();
function refreshEntries(file, oldPath) {
  if (file.parent?.path === folder || oldPath?.slice(0, oldPath.lastIndexOf('/')) === folder) renderEntries();
}
for (const event of ['create', 'delete', 'rename']) {
  dv.component.registerEvent(app.vault.on(event, refreshEntries));
}
```

