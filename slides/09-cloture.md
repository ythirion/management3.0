---
layout: section
number: 9
part: Clôture
---

# Et demain, tu fais quoi ?

Un regard vers l'avant, un point sur ton organisation, un retour sur l'atelier.

---

<div class="side" style="--side: 420px">
<div>

<span class="kicker">Feedforward · seul · 5 minutes</span>

# Un conseil pour ton futur toi

<p>Le <strong>feedback</strong> regarde une situation passée. Le <strong>feedforward</strong> formule une proposition tournée vers l'avenir.</p>

<blockquote class="quote mt-4"><p>« Pour ta prochaine décision d'équipe, je t'invite à <span class="mark">annoncer le mode de décision dès le début</span>, pour que… »</p></blockquote>

<p class="ask mt-6">Pour ta prochaine… je t'invite à… pour que…</p>

<p>Si tu le souhaites, partage-le avec le groupe.</p>

<Timer :minutes="5" label="Feedforward" />

</div>
<div>
  <img class="side__img" src="/feedforward.webp" alt="Affiche de Retour vers le futur : la voiture qui voyage dans le temps" width="621" height="277">
  <span class="side__caption">Retour vers le futur</span>
</div>
</div>

<!--
Exemple de feedforward : « Pour ton prochain rapport, je te suggère de découper le résumé par date ou par fonction (budget, planning, opérations), pour qu'il soit plus facile à lire, à parcourir et à retrouver plus tard. »
Ici, on se l'adresse à soi-même, sur la prise de décision dans son équipe.
-->

---

<div class="echelle">

<div class="sheet" aria-label="Canevas de l'échelle de coaching">
  <div class="sheet__name">Mon prénom :</div>
  <div class="sheet__top">
    <svg v-click="1" class="sheet__ladder" viewBox="0 0 140 300" role="img" aria-label="Échelle de 1 à 10, sans barreau 5, une croix sur le 7">
      <path d="M30 290 50 20M90 290 110 20"/>
      <path d="M31.5 270h60M33.5 243h60M35.5 216h60M37.5 189h60M41.5 135h60M43.5 108h60M45.5 81h60M47.5 54h60M49.5 27h60"/>
      <text x="8" y="276">1</text>
      <text x="14" y="33">10</text>
      <rect class="sheet__mark-bg" x="60" y="94" width="28" height="28"/>
      <path class="sheet__mark" d="M64 98l20 20M84 98l-20 20"/>
    </svg>
    <div v-click="2" class="sheet__zone">
      <strong>10 faits qui montrent qu'on y est déjà</strong>
      <span class="sheet__lines"></span>
    </div>
  </div>
  <div class="sheet__bottom">
    <div v-click="3" class="sheet__zone">
      <div class="sheet__icons">
        <svg viewBox="0 0 64 64" aria-hidden="true"><circle cx="26" cy="26" r="18"/><path d="M39 39l18 18"/><text x="26" y="32" text-anchor="middle">+1</text></svg>
        <svg viewBox="0 0 64 64" aria-hidden="true"><circle cx="16" cy="24" r="6"/><circle cx="32" cy="20" r="6"/><circle cx="48" cy="24" r="6"/><path d="M6 44c4-10 16-10 20 0M22 40c4-10 16-10 20 0M38 44c4-10 16-10 20 0"/><ellipse cx="32" cy="48" rx="28" ry="8"/></svg>
      </div>
      <strong>Un point plus haut : qu'est-ce qui est différent ? Qui le remarque ?</strong>
    </div>
    <div v-click="4" class="sheet__zone">
      <div class="sheet__icons">
        <svg class="sheet__feet" viewBox="0 0 64 64" aria-hidden="true"><ellipse cx="22" cy="26" rx="8" ry="13" transform="rotate(-15 22 26)"/><ellipse cx="44" cy="40" rx="8" ry="13" transform="rotate(-15 44 40)"/></svg>
      </div>
      <strong>Petits pas : dans les 10 prochains jours</strong>
    </div>
  </div>
</div>

<div>

<span class="kicker">Échelle · seul, sur une feuille · 8 minutes</span>

# Où se situe ton organisation, de 1 à 10 ?

<p class="echelle__def"><strong>10</strong> : on applique ces concepts et on les incarne au quotidien.<br><strong>1</strong> : tout l'inverse.</p>

<ol class="steps">
  <li v-click="1">Place ton organisation sur l'échelle</li>
  <li v-click="2"><span>Énumère <strong>10 faits</strong> qui montrent que vous en êtes déjà là.</span></li>
  <li v-click="3"><span><strong>Un point plus haut</strong> : qu'est-ce qui est différent ? Qui d'autre le remarque ?</span></li>
  <li v-click="4"><span><strong>Petits pas</strong> : que peux-tu faire dans les <span class="mark">10 prochains jours</span> pour aller vers ce +1 ?</span></li>
</ol>

<Timer :minutes="8" label="Échelle" />

</div>

</div>

<!--
Faire apparaître le canevas zone par zone. Chacun le recopie sur sa feuille.
Le barreau 5 a disparu, pour éviter la réponse tiède.
On part des ressources (ce qui existe déjà) plutôt que des manques.
Un point plus haut, pas 10 : on cherche un petit progrès, visible par les autres.
-->

---

<span class="kicker">Feedback · un post-it chacun</span>

# Qu'est-ce que tu as appris, et qu'en feras-tu ?

<div class="side mt-4" style="--side: 380px">
<div class="feedback-grid">
  <div class="axis-y">Connaissances acquises →</div>
  <div class="cell">J'ai appris beaucoup, mais ça ne s'applique pas pour moi</div>
  <div class="cell is-key">J'ai appris beaucoup, et je peux l'appliquer</div>
  <div class="cell">Je n'ai pas appris grand-chose, et ça ne s'applique pas pour moi</div>
  <div class="cell">Je peux appliquer le peu que j'ai appris</div>
  <div class="axis-x">Applicabilité →</div>
</div>
<div>

<ol class="steps">
  <li>Colle ton post-it dans la grille, là où tu te situes</li>
  <li>Écris dessus une chose à garder, ou une chose à changer</li>
</ol>

<p class="ask mt-6">De quoi aurais-tu eu besoin pour aller une case plus haut, ou plus à droite ?</p>

</div>
</div>

<!--
Tracer la grille au paperboard avant la séquence. Vote en même temps pour éviter le suivisme.
Remercier chaque retour sans se justifier : c'est de l'information pour la prochaine fois.
-->

---

<span class="kicker">Pour aller plus loin</span>

# Ressources

<div class="refs mt-4">
  <div>
    <h3>Management 3.0</h3>
    <ul>
      <li><a href="https://management30.com/practice/">Toutes les pratiques</a><small>Personal Maps, Moving Motivators, Delegation Poker… · management30.com</small></li>
      <li><em>Management 3.0</em><small>Jurgen Appelo · le livre fondateur</small></li>
      <li><em>Managing for Happiness</em><small>Jurgen Appelo · les pratiques, en version accessible</small></li>
    </ul>
  </div>
  <div>
    <h3>Décider ensemble</h3>
    <ul>
      <li><a href="https://leanpub.com/decision-making-principles">Decision-Making Principles &amp; Practices</a><small>Jimmy Janlén · Leanpub</small></li>
      <li><a href="https://patterns.sociocracy30.org/consent-decision-making.html">Sociocracy 3.0</a><small>La décision par consentement</small></li>
      <li><a href="https://yoan-thirion.gitbook.io/knowledge-base/agile-coaching/how-to-improve-team-decision-making">How to improve team decision making</a><small>Synthèse · Yoan Thirion</small></li>
    </ul>
  </div>
  <div>
    <h3>Infographies</h3>
    <ul>
      <li><Pdf name="culture-is-everything">Culture is everything</Pdf><small>Tristan White · partie 06</small></li>
      <li><Pdf name="who-does-what-by-how-much">Who does what by how much?</Pdf><small>Gothelf &amp; Seiden · partie 06</small></li>
      <li><Pdf name="leadership-is-language">Leadership is language</Pdf><small>L. David Marquet · partie 08</small></li>
      <li><Pdf name="leadership-strategy-and-tactics">Leadership Strategy and Tactics</Pdf><small>Jocko Willink · ci-après</small></li>
    </ul>
  </div>
</div>

---

<span class="kicker">Infographie · Jocko Willink</span>

# Leadership Strategy and Tactics

<div class="infographic mt-2">
  <Pdf name="leadership-strategy-and-tactics"><img src="/infographies/leadership-strategy-and-tactics.webp" alt="Aperçu de l'infographie Leadership Strategy and Tactics" width="360" height="900"></Pdf>
  <div>
    <p>« Un bon leader n'a rien à prouver, mais tout à prouver. »</p>
    <ul>
      <li><strong>Stratégies</strong> : se détacher du problème, rester humble, dire la vérité, se maîtriser, gagner l'influence et le respect, éviter les « béni-oui-oui »</li>
      <li><strong>Compétences</strong> : la relation est la base de tout, une communication simple, lire les personnes</li>
      <li><strong>Comportements</strong> : assumer les échecs, faire remonter et redescendre les mérites, traiter les personnes avec respect, écouter, demander conseil</li>
      <li><strong>Faire grandir</strong> : rebâtir la confiance, enseigner l'humilité, confier des responsabilités aux juniors</li>
    </ul>
    <Pdf name="leadership-strategy-and-tactics" cta>Ouvrir l'infographie (PDF)</Pdf>
  </div>
</div>

---

<span class="kicker">Pour aller plus loin</span>

# La bibliothèque

<div class="shelf mt-4">
  <img src="/livre-15.webp" alt="Management 3.0, Jurgen Appelo" width="222" height="289">
  <img src="/livre-13.webp" alt="Managing for Happiness, Jurgen Appelo" width="400" height="316">
  <img src="/livre-16.webp" alt="Agile People, Pia-Maria Thorén" width="223" height="344">
  <img src="/livre-8.webp" alt="La vérité sur ce qui nous motive, Daniel Pink" width="203" height="333">
  <img src="/livre-7.webp" alt="Start with Why, Simon Sinek" width="226" height="341">
  <img src="/livre-9.webp" alt="Culture is Everything, Tristan White" width="227" height="339">
  <img src="/livre-5.webp" alt="The Culture Code, Daniel Coyle" width="226" height="344">
  <img src="/livre-12.webp" alt="Reinventing Organizations, Frédéric Laloux" width="299" height="374">
  <img src="/livre-11.webp" alt="Sociocracy 3.0, the novel, Jef Cumps" width="242" height="341">
  <img src="/livre-10.webp" alt="Corporate Rebels" width="261" height="400">
  <img src="/livre-3.webp" alt="Leadership is Language, L. David Marquet" width="234" height="355">
  <img src="/livre-6.webp" alt="Turn the Ship Around!, L. David Marquet" width="257" height="388">
  <img src="/livre-4.webp" alt="Extreme Ownership, Jocko Willink et Leif Babin" width="156" height="235">
  <img src="/livre-1.webp" alt="Leadership Strategy and Tactics, Jocko Willink" width="248" height="313">
  <img src="/livre-2.webp" alt="Legacy, James Kerr" width="231" height="369">
</div>

<p class="mt-4">Et pour vivre tout ça en vrai : le <a href="https://www.rupture21.com/mgt3">Management 3.0 Bootcamp</a>.</p>

<p class="license"><a href="https://creativecommons.org/licenses/by-sa/4.0/deed.fr"><img src="/cc-by-sa.svg" alt="Licence Creative Commons BY-SA" width="88" height="31"></a> Ce support est sous licence <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.fr">CC BY-SA 4.0</a> · Yoan Thirion</p>

<!--
Laisser cette slide affichée pendant que les gens partent : ils prennent souvent une photo.
-->

---
layout: statement
---

# Merci.<br><mark>Et bonne expérimentation demain.</mark>
