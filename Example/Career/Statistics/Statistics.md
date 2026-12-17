---
cssclasses: [iris-writing, iris-career]
---

```dataviewjs
// iris-subsection-new
const vacancyFolder = 'Career/Vacancies';
const vacancyIndex = vacancyFolder + '/Vacancies.md';
const statsIndex = 'Career/Statistics/Statistics.md';
const statuses = [
  ['saved', 'Saved'], ['applied', 'Applied'],
  ['interview', 'Interview'], ['rejected', 'Rejected'],
  ['offer', 'Offer'], ['withdrawn', 'Withdrawn']
];
const milestones = statuses.slice(1, 5);
const todayKey = () => {
  const d = new Date();
  return [d.getFullYear(), String(d.getMonth() + 1).padStart(2, '0'), String(d.getDate()).padStart(2, '0')].join('-');
};
function vacancyLink(parent, path, text) {
  const link = parent.createEl('a', {text, cls:'internal-link'});
  link.href = path;
  link.dataset.href = path;
  link.onclick = event => {
    event.preventDefault();
    event.stopPropagation();
    app.workspace.openLinkText(path, dv.current().file.path, event.metaKey || event.ctrlKey);
  };
  return link;
}
function vacancyFiles() {
  const folder = app.vault.getAbstractFileByPath(vacancyFolder);
  return (folder?.children || []).filter(file => file.extension === 'md' && file.path !== vacancyIndex)
    .sort((a,b) => b.stat.ctime - a.stat.ctime || a.basename.localeCompare(b.basename, 'ru'));
}
function vacancyData(file) {
  return app.metadataCache.getFileCache(file)?.frontmatter || {};
}
function statusControl(container, initial, all = false) {
  const select = container.createEl('select');
  select.setAttribute('aria-label',all ? 'Filter by status' : 'Vacancy status');
  if (all) select.createEl('option',{value:'all',text:'All statuses'});
  for (const [value,text] of statuses) select.createEl('option',{value,text});
  select.value = initial;
  return select;
}
function milestoneCounts(cards, month) {
  return milestones.map(([stage,label]) => [label,cards.filter(card => {
    const date = card['vacancy_' + stage];
    return typeof date === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(date) && (!month || date.startsWith(month + '-'));
  }).length]);
}
function vacancyStatView(host) {
  const panel = host.createDiv({cls:'iris-career-panel'});
  vacancyLink(panel,vacancyIndex,'← Vacancies');
  const label = panel.createEl('label',{text:'Month '});
  const period = label.createEl('input',{type:'month'});
  period.value = todayKey().slice(0,7);
  const total = panel.createEl('button',{text:'All time',type:'button'});
  const metrics = panel.createDiv({cls:'iris-career-metrics'});
  const help = panel.createEl('p',{cls:'iris-subtle'});
  const draw = () => {
    const cards = vacancyFiles().map(vacancyData);
    metrics.empty();
    for (const [name,n] of milestoneCounts(cards,period.value)) {
      const tile = metrics.createDiv();
      tile.createEl('strong',{text:String(n)});
      tile.createEl('span',{text:name});
    }
    const waiting = cards.filter(c=>c.vacancy_status==='applied').length;
    help.setText('Each vacancy counts once per milestone in the month it occurred. Awaiting a reply: ' + waiting + '.');
  };
  period.onchange = draw;
  total.onclick = () => {period.value=''; draw()};
  draw();
}
function vacancyRoster(host) {
  const controls = host.createDiv({cls:'iris-career-toolbar'});
  const filter = statusControl(controls,'all',true);
  vacancyLink(controls,statsIndex,'Statistics ↗');
  const deck = host.createDiv({cls:'iris-vacancy-grid'});
  const changed = new Map();
  function draw() {
    deck.empty();
    const entries = vacancyFiles().map(f=>[f,changed.get(f.path)||vacancyData(f)]);
    for (const [file,props] of entries) {
      const state = statuses.some(([s])=>s===props.vacancy_status) ? props.vacancy_status : 'saved';
      if (filter.value !== 'all' && state !== filter.value) continue;
      const card = deck.createEl('article',{cls:'iris-vacancy'});
      vacancyLink(card,file.path,file.basename);
      if (props.vacancy_company) card.createEl('p',{text:String(props.vacancy_company)});
      const select = statusControl(card,state);
      select.setAttribute('aria-label','Status — '+file.basename);
      const activity = card.createDiv({cls:'iris-subtle'});
      const dated = statuses.filter(([value])=>props['vacancy_'+value]);
      activity.setText(dated.map(([value,name])=>name+' · '+props['vacancy_'+value]).join('  ·  '));
      select.onchange = async () => {
        select.disabled=true;
        const next=select.value;
        try {
          await app.fileManager.processFrontMatter(file, fm => {
            fm.vacancy_status=next;
            fm.vacancy_status_date=todayKey();
            fm['vacancy_'+next] ||= fm.vacancy_status_date;
            changed.set(file.path,{...fm});
          });
          draw();
        } catch (error) {
          changed.delete(file.path);
          select.disabled=false;
          select.value=state;
          activity.setText('Could not save status: '+error.message);
        }
      };
    }
    if (!deck.childElementCount) deck.createEl('p',{text:filter.value === 'all' ? 'No vacancies yet.' : 'No vacancies with this status yet.',cls:'iris-subtle'});
  }
  filter.onchange=draw;
  draw();
}
vacancyStatView(dv.container);
```

