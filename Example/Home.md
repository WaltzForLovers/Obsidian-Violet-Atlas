---
cssclasses: [iris-home, iris-index]
---

```dataviewjs
const root = dv.container.createDiv({cls:'iris-library'});
const sections = [
  {name:'Career',icon:'↗',detail:'Resumes · Vacancies · Statistics'},
  {name:'Languages',icon:'Aa',detail:'English · Words and practice'},
  {name:'Programming',icon:'{ }',detail:'Go · Topics, practice and resources'}
];
const areas = ['Career/Resumes','Career/Vacancies','Career/Statistics',...['Words and phrases','Spelling','Grammar','Speaking','Listening','Reading','Writing'].map(s=>'Languages/English/'+s),...['Topics','Practice','Resources'].map(s=>'Programming/Go/'+s)];
const nav = new Set([...sections.map(s=>s.name),'Languages/English','Programming/Go'].map(p=>p+'/'+p.split('/').pop()+'.md'));
const starters=new Set(areas.map(p=>p+'/'+p.split('/').pop()+'.md'));
const belongs=p=>sections.some(s=>p.startsWith(s.name+'/'))&&!nav.has(p);
const candidates=app.vault.getMarkdownFiles().filter(f=>belongs(f.path));
const populated=await Promise.all(candidates.map(async f=>!starters.has(f.path)||Boolean((await app.vault.cachedRead(f)).replace(/^---\r?\n[\s\S]*?\r?\n---(?:\r?\n|$)/,'').replace(/^\s*```dataviewjs\r?\n\/\/ iris-subsection-new\r?\n[\s\S]*?\r?\n```(?:\r?\n|$)/,'').trim())));
const files=candidates.filter((f,i)=>populated[i]);
const cache=f=>app.metadataCache.getFileCache(f)?.frontmatter||{};
const key=d=>[d.getFullYear(),String(d.getMonth()+1).padStart(2,'0'),String(d.getDate()).padStart(2,'0')].join('-');
const today=new Date(), now=key(today);
const events=new Map();
for(const f of files){const dates=cache(f).sessions;for(const date of new Set(Array.isArray(dates)?dates:dates?[dates]:[])){if(typeof date!=='string') continue;if(!events.has(date))events.set(date,[]);events.get(date).push(f)}}
function button(parent,label,fn,cls=''){const b=parent.createEl('button',{text:label,cls});b.type='button';b.onclick=fn;return b;}
function link(parent,path,label,cls=''){const a=parent.createEl('a',{text:label,cls:'internal-link '+cls});a.dataset.href=path;a.href=path;a.onclick=e=>{e.preventDefault();e.stopPropagation();app.workspace.openLinkText(path,'Home.md',e.ctrlKey||e.metaKey)};return a;}
const bar=root.createDiv({cls:'il-bar'});bar.createSpan({text:'◇  Example'});const search=bar.createEl('input');search.type='search';search.placeholder='Search the library…';search.setAttribute('aria-label',search.placeholder);
const results=root.createDiv({cls:'il-results'});results.hidden=true;
search.oninput=()=>{results.empty();const q=search.value.trim().toLocaleLowerCase();results.hidden=!q;if(!q)return;const hits=app.vault.getMarkdownFiles().filter(f=>sections.some(s=>f.path.startsWith(s.name+'/'))&&f.path.toLocaleLowerCase().includes(q)).slice(0,20);if(!hits.length)results.setText('No matches');for(const f of hits)link(results,f.path,f.path.slice(0,-3).split('/').filter((s,i,a)=>s!==a[i-1]).join(' › '))};
const hero=root.createDiv({cls:'il-hero'});hero.createDiv({cls:'il-date',text:today.toLocaleDateString('en-US',{weekday:'long',day:'numeric',month:'long'})});hero.createEl('h1',{text:'My library'});
const form=root.createEl('form',{cls:'il-form'});form.hidden=true;
button(hero,'＋ New note',()=>{form.hidden=!form.hidden;if(!form.hidden)title.focus()},'il-primary');
const chosen=form.createEl('select');chosen.setAttribute('aria-label','Section');for(const a of areas.filter(path=>!['Career/Vacancies','Career/Statistics'].includes(path))){chosen.createEl('option',{text:a.replaceAll('/',' › '),value:a})}
const title=form.createEl('input');title.placeholder='Note title';title.required=true;title.setAttribute('aria-label',title.placeholder);
link(form,'Career/Vacancies/Vacancies.md','New vacancy ↗');
const save=form.createEl('button',{text:'Create'});save.type='submit';const msg=form.createDiv();msg.setAttribute('role','status');
form.onsubmit=async e=>{e.preventDefault();const name=title.value.trim();if(!name||name.startsWith('.')||/[\\/:*?"<>|#^[\]]/.test(name)){msg.setText('Enter a title without reserved characters.');return}const path=chosen.value+'/'+name+'.md';if(app.vault.getAbstractFileByPath(path)){msg.setText('A note with this title already exists here.');return}save.disabled=true;try{const parent=chosen.value+'/'+chosen.value.split('/').pop();const file=await app.vault.create(path,'[['+parent+'|← Back to section]]\n\n');await app.workspace.getLeaf(false).openFile(file,{state:{mode:'source'}});app.workspace.activeEditor?.editor?.setCursor({line:2,ch:0});app.workspace.activeEditor?.editor?.focus()}catch(err){msg.setText(String(err))}finally{save.disabled=false}};
const shelf=root.createDiv({cls:'il-shelf'});
for(const [i,s] of sections.entries()){const a=link(shelf,s.name+'/'+s.name,'','il-book b'+i);a.createSpan({cls:'il-glyph',text:s.icon});a.createEl('strong',{text:s.name});a.createEl('small',{text:s.detail})}
const desk=root.createDiv({cls:'il-desk'}),left=desk.createDiv({cls:'il-stack'});
const resume=left.createDiv({cls:'il-panel'});resume.createEl('h3',{text:'Continue reading'});
const recent=app.workspace.getLastOpenFiles().filter(p=>files.some(f=>f.path===p)).slice(0,3);
if(recent.length)for(const p of recent)link(resume,p,p.split('/').pop().slice(0,-3)+' →');else resume.createEl('p',{text:'Your recent notes will appear here.'});
const stats=left.createDiv({cls:'il-panel'});
stats.createEl('h3',{text:'My journey'});
const filter=stats.createEl('select');
filter.setAttribute('aria-label','Statistics section');
filter.createEl('option',{text:'All sections',value:''});
for(const section of sections) filter.createEl('option',{text:section.name,value:section.name});
const figures=stats.createDiv({cls:'il-figures'});
const chart=stats.createDiv({cls:'il-week-chart'});
button(stats,'Open knowledge graph ↗',()=>app.commands.executeCommandById('graph:open'));
const cal=desk.createDiv({cls:'il-panel'});
let viewed=new Date(today.getFullYear(),today.getMonth(),1),sel=now;
function matching(file,section=filter.value){return !section || file.path.startsWith(section+'/')}
function monthSummary(month,noteFiles,eventMap,section=''){
  const inSection=file=>matching(file,section);
  const started=noteFiles.filter(f=>inSection(f)&&key(new Date(f.stat.ctime)).startsWith(month)).length;
  const active=new Map([...eventMap].filter(([date])=>date.startsWith(month))
    .map(([date,list])=>[date,list.filter(inSection)]).filter(([,list])=>list.length));
  return {started,active,sessions:[...active.values()].reduce((sum,list)=>sum+list.length,0)};
}
function weekBuckets(year,month,active){
  const first=new Date(year,month,1),offset=(first.getDay()+6)%7;
  const last=new Date(year,month+1,0).getDate(),buckets=[];
  for(let day=1;day<=last;day++){
    const i=Math.floor((offset+day-1)/7),d=new Date(year,month,day);
    if(!buckets[i])buckets[i]={first:day,last:day,count:0};
    buckets[i].last=day;
    buckets[i].count+=active.get(key(d))?.length||0;
  }
  return buckets;
}
function draw(){
  cal.empty();figures.empty();chart.empty();
  const year=viewed.getFullYear(),month=viewed.getMonth();
  const prefix=key(viewed).slice(0,7);
  const summary=monthSummary(prefix,files,events,filter.value);
  const label=viewed.toLocaleDateString('en-US',{month:'long',year:'numeric'});
  figures.createEl('small',{text:label,cls:'il-period-label'});
  for(const [number,caption] of [[summary.started,'New notes'],[summary.active.size,'Practice days'],[summary.sessions,'Practice sessions']]){
    const n=figures.createDiv();n.createEl('b',{text:String(number)});n.createEl('small',{text:caption});
  }
  chart.createEl('h4',{text:'Practice by week'});
  const weeks=weekBuckets(year,month,summary.active);
  const max=Math.max(1,...weeks.map(w=>w.count));
  for(const week of weeks){
    const row=chart.createDiv({cls:'il-week'});
    row.createEl('span',{text:week.first===week.last?String(week.first):week.first+'–'+week.last});
    const track=row.createDiv({cls:'il-week-track'});
    track.createDiv().style.width=(week.count/max*100)+'%';
    row.createEl('strong',{text:String(week.count)});
  }
  const header=cal.createDiv({cls:'il-month'});
  button(header,'‹',()=>shift(-1)).setAttribute('aria-label','Previous month');
  header.createEl('strong',{text:label});
  const next=button(header,'›',()=>shift(1));
  next.setAttribute('aria-label','Next month');
  next.disabled=prefix===now.slice(0,7);
  const grid=cal.createDiv({cls:'il-days'});
  for(const d of ['Mon','Tue','Wed','Thu','Fri','Sat','Sun'])grid.createEl('small',{text:d});
  for(let i=0;i<(viewed.getDay()+6)%7;i++)grid.createSpan();
  const end=new Date(year,month+1,0).getDate();
  for(let i=1;i<=end;i++){
    const date=key(new Date(year,month,i)),count=summary.active.get(date)?.length||0;
    const b=button(grid,String(i),()=>{sel=date;draw()},count?'il-active':'');
    b.disabled=date>now;
    b.setAttribute('aria-pressed',String(date===sel));
    b.setAttribute('aria-label',date+' · sessions: '+count);
  }
  const daily=summary.active.get(sel)||[];
  cal.createEl('small',{text:sel.split('-').reverse().join('.')+' · '+(daily.length?'Notes: '+daily.length:'No sessions yet')});
  for(const f of daily)link(cal,f.path,f.basename);
  const eligible=files.filter(f=>matching(f)).sort((a,b)=>a.basename.localeCompare(b.basename,'ru'));
  if(!eligible.length)return;
  const details=cal.createEl('details');
  details.createEl('summary',{text:'Log a session'});
  const choose=details.createEl('select');
  choose.setAttribute('aria-label','Practice note');
  for(const f of eligible)choose.createEl('option',{text:f.basename+' · '+f.parent.name,value:f.path});
  const toggle=button(details,'Log session',async()=>{
    const file=app.vault.getAbstractFileByPath(choose.value);
    if(!file)return;
    const date=sel,remove=(events.get(date)||[]).some(f=>f.path===file.path);
    toggle.disabled=true;
    try{
      await app.fileManager.processFrontMatter(file,fm=>{
        const old=fm.sessions;
        const dates=new Set(Array.isArray(old)?old:old?[old]:[]);
        if(remove)dates.delete(date);else dates.add(date);
        if(dates.size)fm.sessions=[...dates].sort();else delete fm.sessions;
      });
      const remaining=(events.get(date)||[]).filter(f=>f.path!==file.path);
      if(!remove)remaining.push(file);
      if(remaining.length)events.set(date,remaining);else events.delete(date);
      draw();
    }catch(error){details.createEl('small',{text:String(error)});toggle.disabled=false}
  });
  const buttonLabel=()=>{toggle.textContent=daily.some(f=>f.path===choose.value)?'Remove session':'Log session'};
  choose.onchange=buttonLabel;
  buttonLabel();
}
function shift(n){
  viewed=new Date(viewed.getFullYear(),viewed.getMonth()+n,1);
  sel=key(viewed).slice(0,7)===now.slice(0,7)?now:key(viewed);
  draw();
}
filter.onchange=draw;
draw();
```
