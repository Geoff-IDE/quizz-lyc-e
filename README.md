[quiz-addictions-version-html-autonome-à-héberger.html](https://github.com/user-attachments/files/36044807/quiz-addictions-version-html-autonome-a-heberger.html)
# quizz-lyc-e<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz addictions 15-25 ans</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body { font-family: system-ui, -apple-system, sans-serif; min-height:100vh;
    background: linear-gradient(135deg, #0f172a, #1e293b, #1e1b4b); color:#fff;
    display:flex; align-items:center; justify-content:center; padding:16px; }
  .wrap { max-width:560px; width:100%; }
  .center { text-align:center; }
  h1 { font-size:2rem; font-weight:700; margin-bottom:8px; }
  .icons { font-size:2.6rem; margin-bottom:16px; }
  .sub { color:#94a3b8; margin-bottom:28px; line-height:1.5; }
  .btn { display:inline-block; width:100%; padding:16px; border:none; border-radius:16px;
    background:#6366f1; color:#fff; font-size:1.15rem; font-weight:600; cursor:pointer; transition:background .2s; }
  .btn:hover { background:#818cf8; }
  .card { background:rgba(30,41,59,.75); border:1px solid #334155; border-radius:20px; padding:24px; }
  .q { font-size:1.2rem; font-weight:600; margin-bottom:20px; }
  .opt { display:block; width:100%; text-align:left; padding:14px 16px; margin-bottom:10px;
    border-radius:14px; border:1px solid #475569; background:rgba(51,65,85,.4); color:#fff;
    font-size:1rem; cursor:pointer; transition:all .15s; }
  .opt:hover:not(:disabled) { background:rgba(71,85,105,.6); }
  .opt:disabled { cursor:default; }
  .opt.correct { border-color:#10b981; background:rgba(6,78,59,.55); }
  .opt.wrong { border-color:#f43f5e; background:rgba(76,5,25,.55); }
  .opt.dim { opacity:.45; }
  .feedback { border-radius:14px; padding:14px; font-size:.92rem; line-height:1.5; margin-top:16px; }
  .fb-ok { background:rgba(6,78,59,.4); border:1px solid rgba(16,185,129,.4); }
  .fb-no { background:rgba(2,6,23,.5); border:1px solid #334155; }
  .progress { display:flex; align-items:center; gap:12px; margin-bottom:18px; }
  .bar { flex:1; height:8px; border-radius:99px; background:#334155; overflow:hidden; }
  .bar > div { height:100%; background:#6366f1; transition:width .3s; }
  .count { color:#94a3b8; font-size:.85rem; white-space:nowrap; }
  .next { margin-top:16px; width:100%; padding:14px; border:none; border-radius:14px;
    background:#6366f1; color:#fff; font-size:1.05rem; font-weight:600; cursor:pointer; }
  .score { font-size:3.6rem; font-weight:800; }
  .verdict { font-size:1.5rem; font-weight:700; margin:8px 0; }
  .rev { border-radius:14px; padding:14px; margin-bottom:10px; font-size:.92rem; line-height:1.5; }
  .rev-ok { background:rgba(6,78,59,.3); border:1px solid rgba(16,185,129,.35); }
  .rev-no { background:rgba(76,5,25,.3); border:1px solid rgba(244,63,94,.35); }
  .rev p.qr { font-weight:600; }
  .rev p.ex { color:#94a3b8; margin-top:6px; }
  .src { color:#64748b; font-size:.8rem; margin-top:20px; line-height:1.5; }
  .hidden { display:none; }
  .letter { font-weight:700; margin-right:8px; }
</style>
</head>
<body>
<div class="wrap" id="app"></div>
<script>
const QUESTIONS = [
  { q:"Une addiction, c'est avant tout…", o:["Un manque de volonté","Une perte de contrôle du cerveau","Une mode des jeunes","Une question de mauvaise éducation"], c:1,
    e:"L'addiction est une perte de contrôle, une perte de liberté de s'abstenir. Le circuit de la récompense court-circuite le cortex préfrontal, la zone qui réfléchit. Ce n'est pas un défaut de caractère, c'est une maladie chronique qui se soigne." },
  { q:"On peut être dépendant…", o:["Seulement aux drogues interdites","Seulement à l'alcool et au tabac","À un produit OU à un comportement (jeux, écrans, sport…)","Seulement si on consomme tous les jours"], c:2,
    e:"Il existe des addictions sans produit, dites comportementales : jeux vidéo, paris, réseaux sociaux, sport, alimentation… Le mécanisme cérébral est le même que pour les substances : le circuit de la récompense." },
  { q:"En France, quelles sont les deux drogues les plus meurtrières ?", o:["Cocaïne et héroïne","Cannabis et ecstasy","Tabac et alcool","Cannabis et cocaïne"], c:2,
    e:"Tabac : 75 000 morts par an. Alcool : 50 000 morts par an. Bien plus que toutes les drogues interdites réunies." },
  { q:"Un « big bang » un samedi soir, c'est…", o:["Sans conséquence si c'est rare","Défini par 5 verres ou plus en une occasion (chez l'ado)","Uniquement dangereux pour les mineurs","Mieux que boire un peu tous les jours"], c:1,
    e:"L'alcoolisation ponctuelle importante (API) : 5 verres ou plus en une seule occasion chez l'ado, 6 chez l'adulte. Et l'alternance « gros délire / abstinence » abîme le cerveau de façon spécifique, jusqu'à 20 ans. Ce n'est PAS mieux qu'une consommation régulière modérée." },
  { q:"Le cortex préfrontal, la zone qui freine et anticipe…", o:["Est mature dès la naissance","Arrive à maturité vers 20-25 ans","Est mature à 13 ans","Ne joue aucun rôle dans l'addiction"], c:1,
    e:"Chez les 15-25 ans, le striatum (plaisir, immédiateté) est déjà mature mais le cortex préfrontal ne l'est pas encore : le « free-boost » l'emporte sur la réflexion. Consommer avant la fin de la maturation peut endommager son développement de manière irréversible." },
  { q:"Une puff à 2 % de nicotine équivaut environ à…", o:["5 cigarettes","10 cigarettes","40 cigarettes (600 bouffées)","0 cigarette, il n'y a pas de tabac dedans"], c:2,
    e:"600 bouffées, soit l'équivalent de 40 cigarettes. Et la puff contient souvent 5 % de nicotine alors que la limite légale européenne est de 1,8 %. Le goût fraise-mangue est un produit d'appel, la dépendance est bien réelle." },
  { q:"Une séance de chicha entre amis, c'est l'équivalent de…", o:["1 à 2 cigarettes","Une dizaine de cigarettes","40 cigarettes","Rien, la fumée passe dans l'eau"], c:2,
    e:"Une séance = impact équivalent à 40 cigarettes. Les goudrons sont aussi cancérigènes et la combustion produit encore plus de monoxyde de carbone. L'eau ne filtre presque rien." },
  { q:"Le gaz hilarant (proto), quand on répète le ballon « on vide, on remplit »…", o:["Permet de mieux doser","Fait un fou rire plus long, sans danger","Peut provoquer une asphyxie","N'est dangereux que pour les mineurs"], c:2,
    e:"Répéter l'inhalation sur le même ballon = manque d'oxygène, asphyxie. S'ajoutent les brûlures (le gaz sort glacé du cracker), les chutes, et en usage régulier une carence en vitamine B12 qui peut causer des dommages neurologiques parfois définitifs. Des jeunes de 18-25 ans sont déjà en rééducation, en fauteuil." },
  { q:"Un·e ami·e fait un coma éthylique, la première chose à faire…", o:["Le·la laisser dormir, ça passera","Le·la doucher à l'eau froide","Appeler le 15 et le·la mettre en position latérale de sécurité","Attendre que ses parents rentrent"], c:2,
    e:"Le coma éthylique est toujours une urgence : arrêt cardiaque, étouffement dans son vomi, hypothermie. On appelle le 15, on met en position latérale de sécurité, on reste avec la personne. Ne jamais avoir peur d'appeler : une vie passe avant une punition." },
  { q:"Le cannabis consommé régulièrement pendant l'adolescence…", o:["Aide à se concentrer","N'a pas d'effet durable après le défoncement","Perturbe le développement cérébral et augmente le risque de dépendance","Est moins risqué que l'alcool, donc sans inquiétude"], c:2,
    e:"Plus c'est consommé jeune, plus les perturbations du raisonnement et du jugement sont importantes, et plus le risque de dépendance est élevé : baisse de la mémorisation et de l'apprentissage, isolement, humeur dépressive, risque de révéler des troubles psychiques (dont la schizophrénie)." },
  { q:"Un produit étiqueté « CBD » vendu en boutique…", o:["Est garanti sans THC","Peut parfois contenir des cannabinoïdes de synthèse (HHC, PTC…)","Est interdit partout en France","Fumeux mais totalement inoffensif"], c:1,
    e:"Légal seulement sous 0,3 % de THC, mais les contrôles sont aléatoires : des produits « CBD » contenaient déjà du HHC, du PTC ou d'autres cannabinoïdes de synthèse, beaucoup plus puissants et imprévisibles. « C'est du CBD » est une étiquette, pas une garantie." },
  { q:"Pourquoi est-il si dur de se déconnecter des réseaux sociaux ?", o:["Parce qu'on est tous faibles","Parce que les likes activent le même circuit de récompense que les addictions","Parce que c'est écrit dans les conditions d'utilisation","Parce que c'est une mode passagère"], c:1,
    e:"Chaque like active le circuit de la récompense. Les algorithmes proposent exactement ce qui te retient, les notifications créent des interruptions constantes, le scrolling infini rend toute limite difficile. Ce n'est pas une question de volonté : c'est une économie de l'attention." },
  { q:"Où peut-on aller en parler gratuitement et de façon confidentielle ?", o:["Nulle part, tant qu'on n'est pas « accro »","Aux Consultations Jeunes Consommateurs (CJC), de 14 à 25 ans","Uniquement aux urgences","Seulement si les parents sont d'accord"], c:1,
    e:"Les CJC accueillent gratuitement et confidentiellement les 14-25 ans, avec ou sans les parents, même pour une simple question. Autres ressources : médecin traitant, service de santé étudiante, Drogues Info Service 0 800 23 13 13 (anonyme et gratuit)." },
  { q:"Quand on refuse un défi de groupe (boire, fumer, tester…), la bonne réponse…", o:["N'existe pas, on ne peut pas dire non","C'est mentir en disant qu'on est sous traitement","Est de s'affirmer : dire non sans être ringard","Est de changer d'amis immédiatement"], c:2,
    e:"On peut être jeune et s'affirmer en refusant un comportement moutonnier, sans passer pour un ringard ou un premier de la classe. Refuser un défi, c'est décider par soi-même : c'est exactement l'inverse de ce que la pub et la pression du groupe attendent." },
];

function shuffle(a){a=[...a];for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]];}return a;}
const app=document.getElementById('app');
let quiz=[],idx=0,score=0,selected=null,answers=[];

function verdict(p){
  if(p>=90) return ["Champion·ne ! 🏆","text color:#34d399","Tu maîtrises le sujet. À toi de faire tourner l'info autour de toi."];
  if(p>=70) return ["Bien joué 👏","color:#818cf8","Tu as les bons réflexes. Quelques zones à revoir, les explications sont en dessous."];
  if(p>=40) return ["Ça mérite un petit débrief 💬","color:#fbbf24","Beaucoup d'idées reçues ont la vie dure. Relis les explications, elles valent le coup."];
  return ["Le quiz a servi à quelque chose 😉","color:#fb7185","Pas de honte : c'est justement ce qu'on vient apprendre. Regarde les explications ci-dessous."];
}

function intro(){
  app.innerHTML=`
  <div class="center">
    <div class="icons">🎉 🚭 🍷 🧠 💨 📱</div>
    <h1>Quiz addictions</h1>
    <p class="sub">Vrai ou faux, chiffres et idées reçues.<br>10 questions tirées au hasard, une explication après chaque réponse.<br>Pas de piège, pas de sermon.</p>
    <button class="btn" onclick="start()">C'est parti →</button>
    <p class="src">D'après CPTS 12 · KEPS (kepsmag.fr) · Drogues Info Service</p>
  </div>`;
}

function start(){
  quiz=shuffle(QUESTIONS).slice(0,10);
  idx=0;score=0;selected=null;answers=[];
  play();
}

function play(){
  const q=quiz[idx];
  let opts=q.o.map((o,i)=>{
    let cls='';
    if(selected!==null){
      if(i===q.c) cls='correct';
      else if(i===selected) cls='wrong';
      else cls='dim';
    }
    return `<button class="opt ${cls}" ${selected!==null?'disabled':''} onclick="pick(${i})"><span class="letter">${'ABCD'[i]}.</span>${o}</button>`;
  }).join('');
  let fb='';
  if(selected!==null){
    fb=`<div class="feedback ${selected===q.c?'fb-ok':'fb-no'}">
      <p style="font-weight:600;margin-bottom:6px">${selected===q.c?'✅ Exact !':'❌ Pas tout à fait. La bonne réponse était « '+q.o[q.c]+' ».'}</p>
      <p style="color:#cbd5e1">${q.e}</p>
    </div>
    <button class="next" onclick="next()">${idx+1<quiz.length?'Question suivante →':'Voir mon score 🎯'}</button>`;
  }
  app.innerHTML=`
  <div class="progress"><div class="bar"><div style="width:${((idx+(selected!==null?1:0))/quiz.length*100)}%"></div></div><span class="count">${idx+1} / ${quiz.length}</span></div>
  <div class="card">
    <p class="q">${q.q}</p>
    ${opts}
    ${fb}
  </div>`;
}

function pick(i){
  if(selected!==null)return;
  selected=i;
  if(i===quiz[idx].c)score++;
  answers.push({q:quiz[idx],ok:i===quiz[idx].c,chosen:i});
  play();
}

function next(){
  if(idx+1<quiz.length){idx++;selected=null;play();}
  else end();
}

function end(){
  const p=Math.round(score/quiz.length*100);
  const v=verdict(p);
  const rev=answers.map(a=>`
    <div class="rev ${a.ok?'rev-ok':'rev-no'}">
      <p class="qr">${a.ok?'✅':'❌'} ${a.q.q}</p>
      ${!a.ok?`<p style="margin-top:4px">Bonne réponse : <b>${a.q.o[a.q.c]}</b></p>`:''}
      <p class="ex">${a.q.e}</p>
    </div>`).join('');
  app.innerHTML=`
  <div class="center" style="margin-bottom:24px">
    <p class="score">${score}<span style="font-size:1.4rem;color:#94a3b8">/${quiz.length}</span></p>
    <p class="verdict" style="${v[1]==='text color:#34d399'?'color:#34d399':v[1]}">${v[0]}</p>
    <p class="sub">${v[2]}</p>
  </div>
  ${rev}
  <button class="btn" style="margin-top:12px" onclick="start()">↻ Rejouer (nouvelles questions)</button>
  <p class="src center">Pour en parler, gratuitement et sans jugement :<br>CJC (14-25 ans) · Drogues Info Service 0 800 23 13 13 · KEPS mag</p>`;
}

intro();
</script>
</body>
</html>
