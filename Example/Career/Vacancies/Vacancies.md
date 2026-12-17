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
const host = dv.container.createDiv({cls:'iris-capture iris-career-panel'});
const launch = host.createEl('button',{text:'＋ New vacancy',type:'button',cls:'iris-capture-toggle'});
const form = host.createEl('form');
form.hidden=true;
const role = form.createEl('input',{placeholder:'Vacancy title',type:'text'});
role.required=true;
role.setAttribute('aria-label','Vacancy title');
const company = form.createEl('input',{placeholder:'Company',type:'text'});
company.setAttribute('aria-label','Company');
const url = form.createEl('input',{placeholder:'Vacancy URL',type:'url'});
url.setAttribute('aria-label','Vacancy URL');
const status = statusControl(form,'saved');
const submit = form.createEl('button',{text:'Create vacancy',type:'submit'});
const close = form.createEl('button',{text:'Cancel',type:'button'});
const message = form.createEl('p',{cls:'iris-capture-status'});
message.setAttribute('role','status');
launch.onclick=()=>{launch.hidden=true;form.hidden=false;role.focus()};
close.onclick=()=>{form.hidden=true;launch.hidden=false;form.reset();message.empty();launch.focus()};
form.onsubmit=async event=>{
  event.preventDefault();
  if (submit.disabled) return;
  const name=[role.value.trim(),company.value.trim()].filter(Boolean).join(' — ');
  if (!role.value.trim() || name.startsWith('.') || /[\\/:*?"<>|#^\[\]\x00-\x1f]/.test(name)) {
    message.setText('Enter a title without reserved characters or slashes.');role.focus();return;
  }
  const path=vacancyFolder+'/'+name+'.md';
  if (vacancyFiles().some(f=>f.path.normalize().toLowerCase()===path.normalize().toLowerCase()) ||
      app.vault.getAbstractFileByPath(path)) {message.setText('A vacancy with this title already exists.');return}
  const picked=status.value,date=todayKey();
  const values={vacancy_status:picked,vacancy_status_date:date,vacancy_saved:date};
  values['vacancy_'+picked]=date;
  if (company.value.trim()) values.vacancy_company=company.value.trim();
  if (url.value.trim()) values.vacancy_url=url.value.trim();
  const properties=Object.entries(values).map(([k,v])=>k+': '+JSON.stringify(v)).join('\n');
  submit.disabled=true;
  let file;
  try {
    file=await app.vault.create(path,'---\n'+properties+'\n---\n\n[[Career/Vacancies/Vacancies|← Vacancies]]\n\n');
    await app.workspace.getLeaf(false).openFile(file,{state:{mode:'source'}});
  } catch (error) {
    message.setText(file?'Vacancy created in «Vacancies».':'Could not create vacancy: '+error.message);
  } finally {submit.disabled=false}
};
vacancyRoster(host);
```

