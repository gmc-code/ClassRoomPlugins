=================
Christmas jokes
=================

.. image:: christmas_jokes/banner.svg
   :alt: A snowy Christmas night with fairy lights, a cottage and pine trees
   :width: 100%
   :class: xmas-banner


200 Christmas jokes to share with the class. Click a joke to reveal the punchline,
or press **Random joke** for a surprise.

.. raw:: html

   <style>
     .xmas-picker {
       border: 3px solid #d42a2a;
       border-radius: 16px;
       padding: 1.2rem 1.4rem;
       margin: 1rem 0 1.5rem;
       background: repeating-linear-gradient(135deg, rgba(212,42,42,.06) 0 14px, rgba(46,139,71,.06) 14px 28px);
       text-align: center;
     }
     .xmas-picker-q { font-size: 1.6rem; font-weight: 700; line-height: 1.3; min-height: 2.2em; }
     .xmas-picker-a { font-size: 1.45rem; color: #2e8b47; font-weight: 700; min-height: 1.6em; margin-top: .5rem; visibility: hidden; }
     .xmas-picker-a.shown { visibility: visible; animation: xmas-pop .35s ease-out; }
     .xmas-picker-count { font-size: .85rem; opacity: .7; margin-top: .3rem; }
     .xmas-btns { display: flex; flex-wrap: wrap; gap: .5rem; justify-content: center; margin-top: 1rem; }
     .xmas-btn {
       border: none; border-radius: 999px; padding: .45rem .9rem; font-size: .95rem; font-weight: 600;
       cursor: pointer; color: #fff; background: #d42a2a;
     }
     .xmas-btn:hover { filter: brightness(1.1); }
     .xmas-btn.green { background: #2e8b47; }
     .xmas-btn.plain { background: transparent; color: inherit; border: 2px solid currentColor; opacity: .75; }
     @keyframes xmas-pop { from { transform: scale(.85); opacity: 0; } to { transform: scale(1); opacity: 1; } }
     .xmas-banner { border-radius: 18px; margin-bottom: .5rem; }
     .xmas-pic img { filter: drop-shadow(0 4px 6px rgba(0,0,0,.15)); }
     details.xmas-joke { border-left: 5px solid #d42a2a !important; }
     .xmas-section .sd-col:nth-child(2) details.xmas-joke:nth-of-type(even) { border-left-color: #2e8b47 !important; }
     details.xmas-joke .sd-summary-content p { font-size: 1.15rem; font-weight: 700; color: #2e8b47; }
     details.xmas-joke.xmas-flash { animation: xmas-flash 1.6s ease-out; }
     @keyframes xmas-flash { 0%, 40% { box-shadow: 0 0 0 4px #f5b700; } 100% { box-shadow: 0 0 0 0 transparent; } }
     .xmas-btn.gold { background: #f5b700; color: #3a2a00; }
     .xmas-fs {
       position: fixed; inset: 0; z-index: 9999; display: none;
       flex-direction: column; align-items: center; justify-content: center;
       padding: 4vh 6vw; text-align: center; color: #fff; overflow: hidden;
       background-color: #0b1d3a; background-size: cover; background-position: center bottom;
     }
     .xmas-fs.open { display: flex; }
     .xmas-fs::before {
       content: ""; position: absolute; inset: 0; z-index: 0;
       background: radial-gradient(ellipse at center, rgba(11,29,58,.7) 0%, rgba(11,29,58,.92) 75%);
     }
     .xmas-fs::after {
       content: ""; position: absolute; inset: -100% 0 0 0; z-index: 0; pointer-events: none; opacity: .7;
       background-image:
         radial-gradient(3px 3px at 10% 20%, #fff 50%, transparent 51%),
         radial-gradient(2px 2px at 30% 60%, #fff 50%, transparent 51%),
         radial-gradient(4px 4px at 55% 30%, #fff 50%, transparent 51%),
         radial-gradient(2px 2px at 75% 75%, #fff 50%, transparent 51%),
         radial-gradient(3px 3px at 90% 40%, #fff 50%, transparent 51%),
         radial-gradient(2px 2px at 45% 90%, #fff 50%, transparent 51%);
       background-size: 320px 320px; animation: xmas-snow 14s linear infinite;
     }
     @keyframes xmas-snow { from { transform: translateY(0); } to { transform: translateY(50%); } }
     .xmas-fs > * { position: relative; z-index: 1; }
     .xmas-fs-pic { width: min(30vh, 34vw); height: auto; filter: drop-shadow(0 8px 18px rgba(0,0,0,.45)); margin-bottom: 2vh; }
     .xmas-fs-q { font-size: clamp(2rem, 5.2vw, 5rem); font-weight: 800; line-height: 1.15; max-width: 90vw; text-shadow: 0 4px 12px rgba(0,0,0,.6); }
     .xmas-fs-a {
       font-size: clamp(2rem, 5.6vw, 5.5rem); font-weight: 800; line-height: 1.15; color: #ffd84d; margin-top: 3vh;
       min-height: 1.2em; max-width: 90vw; visibility: hidden; text-shadow: 0 4px 12px rgba(0,0,0,.6);
     }
     .xmas-fs-a.shown { visibility: visible; animation: xmas-pop .4s ease-out; }
     .xmas-fs-bar { position: absolute; bottom: 3vh; left: 2vw; right: 2vw; display: flex; gap: clamp(.3rem, .8vw, .7rem); justify-content: center; flex-wrap: nowrap; }
     .xmas-fs-bar .xmas-btn { font-size: clamp(.75rem, 1.35vw, 1.15rem); padding: .55em 1.1em; white-space: nowrap; flex: 0 1 auto; min-width: 0; }
     .xmas-fs-bar .xmas-btn.plain { color: #fff; }
     .xmas-fs-count { position: absolute; top: 2.5vh; right: 3vw; font-size: 1.1rem; opacity: .8; }
     .xmas-fs-hint { position: absolute; top: 2.5vh; left: 3vw; font-size: .95rem; opacity: .6; }
     .xmas-star {
       border: none; background: none; cursor: pointer; font-size: 1.6rem; line-height: 1;
       padding: 0 .6rem 0 0; color: #d9a400; vertical-align: middle; flex: 0 0 auto;
     }
     .xmas-star:hover { color: #f5b700; transform: scale(1.15); }
     .xmas-star.on { color: #f5b700; }
     details.xmas-joke.xmas-fav { background: rgba(245,183,0,.08); }
     .xmas-btn.xmas-toggle { background: transparent; color: inherit; border: 2px solid #f5b700; }
     .xmas-btn.xmas-toggle.on { background: #f5b700; color: #3a2a00; }
     .xmas-fs-bar .xmas-btn.xmas-toggle { color: #fff; }
     .xmas-fs-bar .xmas-btn.xmas-toggle.on { color: #3a2a00; }
     .xmas-fs-bar .xmas-btn.xmas-fs-fav { background: transparent; color: #ffd84d; border: 2px solid #ffd84d; }
     .xmas-fs-bar .xmas-btn.xmas-fs-fav.on { background: #ffd84d; color: #3a2a00; }
     @media print {
       .xmas-star { display: none; }
       .xmas-picker { display: none; }
       details.xmas-joke .sd-summary-content { display: block !important; }
     }
   </style>

   <div class="xmas-picker" id="xmas-picker">
     <div class="xmas-picker-q" id="xmas-q">Press <b>Random joke</b> to pick a joke 🎄</div>
     <div class="xmas-picker-a" id="xmas-a"></div>
     <div class="xmas-picker-count" id="xmas-count"></div>
     <div class="xmas-btns">
       <button type="button" class="xmas-btn" id="xmas-random">🎁 Random joke</button>
       <button type="button" class="xmas-btn green" id="xmas-show">⭐ Show answer</button>
       <button type="button" class="xmas-btn gold" id="xmas-full">⛶ Full screen</button>
       <button type="button" class="xmas-btn xmas-toggle" id="xmas-favonly" aria-pressed="false">★ Favourites only <span class="xmas-favn">(0)</span></button>
       <button type="button" class="xmas-btn plain" id="xmas-find">Find it below</button>
       <button type="button" class="xmas-btn plain" id="xmas-open">Open all</button>
       <button type="button" class="xmas-btn plain" id="xmas-close">Close all</button>
     </div>
   </div>

   <div class="xmas-fs" id="xmas-fs" role="dialog" aria-label="Christmas jokes full screen">
     <div class="xmas-fs-hint">Space: answer / next joke &nbsp;·&nbsp; F: favourite &nbsp;·&nbsp; Esc: exit</div>
     <div class="xmas-fs-count" id="xmas-fs-count"></div>
     <img class="xmas-fs-pic" id="xmas-fs-pic" alt="">
     <div class="xmas-fs-q" id="xmas-fs-q"></div>
     <div class="xmas-fs-a" id="xmas-fs-a"></div>
     <div class="xmas-fs-bar">
       <button type="button" class="xmas-btn green" id="xmas-fs-show">⭐ Show answer</button>
       <button type="button" class="xmas-btn" id="xmas-fs-next">🎁 Next joke</button>
       <button type="button" class="xmas-btn xmas-fs-fav" id="xmas-fs-fav" title="Add to favourites">☆ Favourite</button>
       <button type="button" class="xmas-btn xmas-toggle" id="xmas-fs-favonly" aria-pressed="false">★ Favourites only</button>
       <button type="button" class="xmas-btn plain" id="xmas-fs-exit">✕ Exit</button>
     </div>
   </div>

   <script>
   document.addEventListener("DOMContentLoaded", function () {
     var jokes = Array.prototype.slice.call(document.querySelectorAll("details.xmas-joke"));
     var q = document.getElementById("xmas-q"), a = document.getElementById("xmas-a");
     var count = document.getElementById("xmas-count");
     var queue = [], current = null, told = 0;
     if (!jokes.length) { return; }

     function textOf(el) { return el ? el.textContent.replace(/\s+/g, " ").trim() : ""; }
     function question(d) { return textOf(d.querySelector(".sd-summary-text") || d.querySelector("summary")); }
     function answer(d) {
       var c = d.querySelector(".sd-summary-content");
       return textOf(c || d.lastElementChild);
     }
     var KEY = "xmasJokesFavourites", favs = {}, favOnly = false;
     try { (JSON.parse(localStorage.getItem(KEY) || "[]") || []).forEach(function (k) { favs[k] = true; }); } catch (e) {}
     try { favOnly = localStorage.getItem(KEY + "Only") === "1"; } catch (e) {}
     function saveFavs() {
       try { localStorage.setItem(KEY, JSON.stringify(Object.keys(favs))); } catch (e) {}
     }
     function isFav(d) { return !!favs[question(d)]; }
     function favList() { return jokes.filter(isFav); }
     function pool() { return favOnly ? favList() : jokes; }

     jokes.forEach(function (d) {
       var sum = d.querySelector("summary");
       var star = document.createElement("button");
       star.type = "button"; star.className = "xmas-star";
       star.addEventListener("click", function (e) {
         e.preventDefault(); e.stopPropagation(); toggleFav(d);
       });
       var txt = sum.querySelector(".sd-summary-text");
       sum.insertBefore(star, txt || sum.firstChild);
       d._star = star;
     });
     function paintStars() {
       var n = 0;
       jokes.forEach(function (d) {
         var on = isFav(d); if (on) { n++; }
         d._star.classList.toggle("on", on);
         d._star.textContent = on ? "★" : "☆";
         d._star.title = on ? "Remove from favourites" : "Add to favourites";
         d._star.setAttribute("aria-label", d._star.title);
         d.classList.toggle("xmas-fav", on);
       });
       Array.prototype.forEach.call(document.querySelectorAll(".xmas-favn"), function (s) { s.textContent = "(" + n + ")"; });
       ["xmas-favonly", "xmas-fs-favonly"].forEach(function (id) {
         var b = document.getElementById(id);
         if (b) { b.classList.toggle("on", favOnly); b.setAttribute("aria-pressed", favOnly ? "true" : "false"); }
       });
       var fb = document.getElementById("xmas-fs-fav");
       if (fb) {
         var on2 = current && isFav(current);
         fb.classList.toggle("on", !!on2); fb.textContent = on2 ? "★ Favourite" : "☆ Favourite";
         fb.title = on2 ? "Remove from favourites" : "Add to favourites";
       }
     }
     function toggleFav(d) {
       var k = question(d);
       if (favs[k]) { delete favs[k]; } else { favs[k] = true; }
       saveFavs(); paintStars();
     }
     function setFavOnly(on) {
       favOnly = on;
       try { localStorage.setItem(KEY + "Only", on ? "1" : "0"); } catch (e) {}
       queue = []; told = 0; paintStars(); nextJoke();
     }

     function shuffle() {
       queue = pool().slice();
       for (var i = queue.length - 1; i > 0; i--) {
         var j = Math.floor(Math.random() * (i + 1)); var t = queue[i]; queue[i] = queue[j]; queue[j] = t;
       }
     }
     var fs = document.getElementById("xmas-fs");
     var fsQ = document.getElementById("xmas-fs-q"), fsA = document.getElementById("xmas-fs-a");
     var fsPic = document.getElementById("xmas-fs-pic"), fsCount = document.getElementById("xmas-fs-count");
     var banner = document.querySelector("img.xmas-banner");
     if (banner) { fs.style.backgroundImage = "url('" + banner.src + "')"; }
     if (fs.parentNode !== document.body) { document.body.appendChild(fs); }

     function picFor(d) {
       var sec = d.closest(".xmas-section");
       var img = sec ? sec.querySelector(".xmas-pic img") : null;
       return img ? img : null;
     }
     function nextJoke() {
       var p = pool();
       if (!p.length) {
         current = null;
         q.textContent = "No favourites yet – click the ☆ next to a joke to add it.";
         a.textContent = ""; a.classList.remove("shown"); count.textContent = "";
         fsQ.textContent = q.textContent; fsA.textContent = ""; fsA.classList.remove("shown");
         fsCount.textContent = ""; fsPic.style.display = "none"; paintStars();
         return;
       }
       queue = queue.filter(function (d) { return p.indexOf(d) !== -1; });
       if (!queue.length) { shuffle(); told = 0; }
       current = queue.pop(); told += 1;
       q.textContent = question(current);
       a.textContent = answer(current);
       a.classList.remove("shown");
       count.textContent = "Joke " + told + " of " + p.length + (favOnly ? " favourites" : "");
       fsQ.textContent = q.textContent; fsA.textContent = a.textContent;
       fsA.classList.remove("shown"); fsCount.textContent = count.textContent;
       var img = picFor(current);
       if (img) { fsPic.src = img.src; fsPic.alt = img.alt; fsPic.style.display = ""; } else { fsPic.style.display = "none"; }
       paintStars();
     }
     function reveal(el) { el.classList.remove("shown"); void el.offsetWidth; el.classList.add("shown"); }
     function openFs() {
       if (!current) { nextJoke(); }
       fs.classList.add("open");
       if (fs.requestFullscreen) { fs.requestFullscreen().catch(function () {}); }
     }
     function closeFs() {
       fs.classList.remove("open");
       if (document.fullscreenElement && document.exitFullscreen) { document.exitFullscreen().catch(function () {}); }
     }
     document.addEventListener("fullscreenchange", function () {
       if (!document.fullscreenElement) { fs.classList.remove("open"); }
     });
     document.getElementById("xmas-random").addEventListener("click", nextJoke);
     document.getElementById("xmas-full").addEventListener("click", openFs);
     document.getElementById("xmas-fs-next").addEventListener("click", nextJoke);
     document.getElementById("xmas-fs-show").addEventListener("click", function () { reveal(fsA); reveal(a); });
     document.getElementById("xmas-fs-exit").addEventListener("click", closeFs);
     document.getElementById("xmas-favonly").addEventListener("click", function () { setFavOnly(!favOnly); });
     document.getElementById("xmas-fs-favonly").addEventListener("click", function () { setFavOnly(!favOnly); });
     document.getElementById("xmas-fs-fav").addEventListener("click", function () { if (current) { toggleFav(current); } });
     paintStars();
     document.addEventListener("keydown", function (e) {
       if (!fs.classList.contains("open")) { return; }
       if (e.key === " " || e.key === "Enter") {
         e.preventDefault();
         if (fsA.classList.contains("shown")) { nextJoke(); } else { reveal(fsA); reveal(a); }
       } else if (e.key === "ArrowRight" || e.key === "n" || e.key === "N") { nextJoke(); }
       else if ((e.key === "f" || e.key === "F") && current) { toggleFav(current); }
       else if (e.key === "Escape") { closeFs(); }
     });
     document.getElementById("xmas-show").addEventListener("click", function () {
       if (current) { reveal(a); }
     });
     document.getElementById("xmas-find").addEventListener("click", function () {
       if (!current) { return; }
       current.open = true;
       current.scrollIntoView({ behavior: "smooth", block: "center" });
       current.classList.remove("xmas-flash"); void current.offsetWidth; current.classList.add("xmas-flash");
     });
     document.getElementById("xmas-open").addEventListener("click", function () {
       jokes.forEach(function (d) { d.open = true; });
     });
     document.getElementById("xmas-close").addEventListener("click", function () {
       jokes.forEach(function (d) { d.open = false; });
     });
   });
   </script>

----

Santa
---------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/santa.svg
         :alt: Santa
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What's Santa's favourite kind of music?
         :class-container: xmas-joke

         Wrap music.

      .. dropdown:: What does Santa eat for breakfast?
         :class-container: xmas-joke

         Ho-ho-ho-tcakes.

      .. dropdown:: How does Santa keep his suits wrinkle-free?
         :class-container: xmas-joke

         He uses Claus-et space.

      .. dropdown:: Why did Santa get stuck in the chimney?
         :class-container: xmas-joke

         He was Claus-trophobic.

      .. dropdown:: Why does Santa go down the chimney on Christmas Eve?
         :class-container: xmas-joke

         Because it soots him.

      .. dropdown:: What wears a red suit and goes "Oh, oh, oh"?
         :class-container: xmas-joke

         Santa walking backwards.

      .. dropdown:: What goes ho-ho whoosh, ho-ho whoosh?
         :class-container: xmas-joke

         Santa caught in a revolving door.

      .. dropdown:: What do you get if you cross Santa with a detective?
         :class-container: xmas-joke

         Santa Clues.

      .. dropdown:: What do you get if you cross Santa with a duck?
         :class-container: xmas-joke

         A Christmas Quacker.

      .. dropdown:: Why does Santa have three gardens?
         :class-container: xmas-joke

         So he can hoe, hoe, hoe.

      .. dropdown:: Why is Santa so good at karate?
         :class-container: xmas-joke

         Because he has a black belt.

      .. dropdown:: How much did Santa pay for his sleigh?
         :class-container: xmas-joke

         Nothing, it was on the house.

      .. dropdown:: What kind of motorbike does Santa ride?
         :class-container: xmas-joke

         A Holly Davidson.

      .. dropdown:: How does Santa take pictures?
         :class-container: xmas-joke

         With his North Pole-aroid.

      .. dropdown:: What is Santa's favourite Olympic event?
         :class-container: xmas-joke

         The North Pole vault.

      .. dropdown:: What type of potato chip is Santa's favourite?
         :class-container: xmas-joke

         Crisp Pringles.

      .. dropdown:: What does Santa use to measure?
         :class-container: xmas-joke

         Santameters.

      .. dropdown:: What does Santa put on his head when he has a headache?
         :class-container: xmas-joke

         A polar ice cap.

      .. dropdown:: Why don't you ever see Santa in a public hospital?
         :class-container: xmas-joke

         Because he has private elf care.

      .. dropdown:: What is invisible and smells like milk and cookies?
         :class-container: xmas-joke

         Santa's burps.

      .. dropdown:: How does Santa's sleigh go so fast?
         :class-container: xmas-joke

         It has lots of ho-ho-horsepower.

      .. dropdown:: What do you call it when Kris Kringle claps his hands?
         :class-container: xmas-joke

         Santapplause.

      .. dropdown:: What do you call a shark that delivers presents?
         :class-container: xmas-joke

         Santa Jaws.

      .. dropdown:: Who delivers presents to cats?
         :class-container: xmas-joke

         Santa Paws.

      .. dropdown:: What do you call Santa when he lives at the South Pole?
         :class-container: xmas-joke

         A lost Claus.

      .. dropdown:: What does Santa say at the start of a race?
         :class-container: xmas-joke

         "Ready, set, ho!"

      .. dropdown:: What do you call Santa when he's run out of money?
         :class-container: xmas-joke

         Saint Nickel-less.

      .. dropdown:: What's Santa's favourite sandwich?
         :class-container: xmas-joke

         Peanut butter and jolly.

      .. dropdown:: What does Santa do when his elves misbehave?
         :class-container: xmas-joke

         He gives them the sack.

      .. dropdown:: What do you get if you cross Santa with a flying saucer?
         :class-container: xmas-joke

         A U-F-ho-ho-ho.

      .. dropdown:: What's Santa's favourite pizza?
         :class-container: xmas-joke

         One that's deep-pan, crisp and even.

      .. dropdown:: What soft drink does Santa like best?
         :class-container: xmas-joke

         Fanta Claus.

      .. dropdown:: How does Santa remember all the fireplaces he's visited?
         :class-container: xmas-joke

         He keeps a log.

      .. dropdown:: What's red and white and goes up and down?
         :class-container: xmas-joke

         Santa stuck in a lift.

      .. dropdown:: What did Santa say when he couldn't find his reindeer?
         :class-container: xmas-joke

         "Oh, deer!"

      .. dropdown:: What's Santa's favourite subject at school?
         :class-container: xmas-joke

         Chimney-stry.

      .. dropdown:: What's the difference between Santa and a dog?
         :class-container: xmas-joke

         Santa wears a whole suit, but a dog just pants.

      .. dropdown:: Why did Santa put a clock on his sleigh?
         :class-container: xmas-joke

         He wanted to see time fly.

----

Snowmen
---------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/snowman.svg
         :alt: Snowman
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What do you call an old snowman?
         :class-container: xmas-joke

         Water.

      .. dropdown:: What do you call a snowman with a sunburn?
         :class-container: xmas-joke

         A puddle.

      .. dropdown:: What do you call a snowman with a temper tantrum?
         :class-container: xmas-joke

         A meltdown.

      .. dropdown:: What do you call a snowman with a six-pack?
         :class-container: xmas-joke

         An abdominal snowman.

      .. dropdown:: What do you call a snowman party?
         :class-container: xmas-joke

         A snowball.

      .. dropdown:: What do you get if you cross a snowman and a vampire?
         :class-container: xmas-joke

         Frostbite.

      .. dropdown:: What do you get when you mix a snowman with a baker?
         :class-container: xmas-joke

         Frosting.

      .. dropdown:: How do snowmen travel around?
         :class-container: xmas-joke

         By riding an icicle.

      .. dropdown:: What did one snowman say to the other snowman?
         :class-container: xmas-joke

         "Do you smell carrots?"

      .. dropdown:: Why was the snowman looking through the carrots?
         :class-container: xmas-joke

         He was picking his nose.

      .. dropdown:: What do snowmen eat for breakfast?
         :class-container: xmas-joke

         Frosted flakes.

      .. dropdown:: What do snowmen like to do on the weekend?
         :class-container: xmas-joke

         Chill out.

      .. dropdown:: What do snowmen take when the sun gets too hot?
         :class-container: xmas-joke

         A chill pill.

      .. dropdown:: What do snowmen wear on their heads?
         :class-container: xmas-joke

         Ice caps.

      .. dropdown:: What do you sing at a snowman's birthday party?
         :class-container: xmas-joke

         "Freeze a jolly good fellow."

      .. dropdown:: What do snowmen call their kids?
         :class-container: xmas-joke

         Chill-dren.

      .. dropdown:: Where do snowmen keep their money?
         :class-container: xmas-joke

         In a snowbank.

      .. dropdown:: What does a snowman eat for lunch?
         :class-container: xmas-joke

         An iceberger.

      .. dropdown:: How do snowmen say hello?
         :class-container: xmas-joke

         "Ice to meet you!"

      .. dropdown:: What's a snowman's favourite drink?
         :class-container: xmas-joke

         Iced tea.

      .. dropdown:: Why did the snowman call his dog Frost?
         :class-container: xmas-joke

         Because Frost bites.

      .. dropdown:: How can you tell when a snowman is cross with you?
         :class-container: xmas-joke

         He gives you the cold shoulder.

      .. dropdown:: What did the snowman say to the rude carrot?
         :class-container: xmas-joke

         "Get out of my face!"

      .. dropdown:: Why did the snowman go to the doctor?
         :class-container: xmas-joke

         He was feeling a bit flaky.

      .. dropdown:: What's a snowman's favourite Mexican food?
         :class-container: xmas-joke

         Brrr-itos.

      .. dropdown:: How do snowmen pay for things?
         :class-container: xmas-joke

         With cold, hard cash.

      .. dropdown:: What's a snowman's favourite day of the week?
         :class-container: xmas-joke

         Freeze-day.

      .. dropdown:: What do you call a really naughty snowman?
         :class-container: xmas-joke

         The abominable snowman.

----

Reindeer
---------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/reindeer.svg
         :alt: Reindeer
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What do you call a reindeer with no eyes?
         :class-container: xmas-joke

         No-eye-deer.

      .. dropdown:: What do you call a reindeer with bad manners?
         :class-container: xmas-joke

         Rude-olph.

      .. dropdown:: What did the reindeer say before telling a joke?
         :class-container: xmas-joke

         "This one's going to sleigh you."

      .. dropdown:: What did Santa say when Mrs Claus asked about the weather?
         :class-container: xmas-joke

         "Looks like rain, dear."

      .. dropdown:: Why do reindeer tell such good stories?
         :class-container: xmas-joke

         Because they all have tails.

      .. dropdown:: If a reindeer lost his tail, where would it go for a new one?
         :class-container: xmas-joke

         A re-tail shop.

      .. dropdown:: How do you make a slow reindeer fast?
         :class-container: xmas-joke

         You don't feed it.

      .. dropdown:: Where do you find reindeer?
         :class-container: xmas-joke

         Depends where you left them.

      .. dropdown:: What do reindeer have that no other animals have?
         :class-container: xmas-joke

         Baby reindeer.

      .. dropdown:: What did the reindeer say when he saw an elf?
         :class-container: xmas-joke

         Nothing, reindeer can't talk.

      .. dropdown:: What's the difference between Santa's reindeer and a knight?
         :class-container: xmas-joke

         One slays the dragon, and the other's draggin' the sleigh.

      .. dropdown:: How does Rudolph know when Christmas is coming?
         :class-container: xmas-joke

         He checks his calen-deer.

      .. dropdown:: What do reindeer hang on their Christmas trees?
         :class-container: xmas-joke

         Horn-aments.

      .. dropdown:: Why did Rudolph get a bad school report?
         :class-container: xmas-joke

         Because he went down in history.

      .. dropdown:: What do you call a reindeer wearing earmuffs?
         :class-container: xmas-joke

         Anything you like – he can't hear you.

      .. dropdown:: What do you call a reindeer with no eyes and no legs?
         :class-container: xmas-joke

         Still no-eye-deer.

      .. dropdown:: What's Rudolph's favourite day of the year?
         :class-container: xmas-joke

         Red Nose Day.

      .. dropdown:: What game do reindeer play at sleepovers?
         :class-container: xmas-joke

         Truth or deer.

      .. dropdown:: Why did the reindeer wear sunglasses at the beach?
         :class-container: xmas-joke

         He didn't want to be recognised.

      .. dropdown:: Which of Santa's reindeer is the best at dancing?
         :class-container: xmas-joke

         Dancer, of course.

      .. dropdown:: Why is Rudolph terrible at hide-and-seek?
         :class-container: xmas-joke

         His nose always gives him away.

      .. dropdown:: What do you call a reindeer ghost?
         :class-container: xmas-joke

         A cari-boo.

----

Elves
---------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/elf.svg
         :alt: Elf
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What do you call a greedy elf?
         :class-container: xmas-joke

         Elfish.

      .. dropdown:: Why did the elf go to school?
         :class-container: xmas-joke

         To learn the elf-abet.

      .. dropdown:: What do elves do after school?
         :class-container: xmas-joke

         Their gnome work.

      .. dropdown:: What kind of photos do elves take?
         :class-container: xmas-joke

         Elfies.

      .. dropdown:: What kind of cars do elves drive?
         :class-container: xmas-joke

         Toy-otas.

      .. dropdown:: Which elf was the best singer?
         :class-container: xmas-joke

         ELFis Presley.

      .. dropdown:: How do elves get to the top floor of Santa's workshop?
         :class-container: xmas-joke

         They use the elfevator.

      .. dropdown:: Why was Santa's little helper feeling sad?
         :class-container: xmas-joke

         Because he had low elf esteem.

      .. dropdown:: How did Santa describe the elf who refused to take a bath?
         :class-container: xmas-joke

         "He's elfully smelly."

      .. dropdown:: Why did the elf put his bed into the fireplace?
         :class-container: xmas-joke

         He wanted to sleep like a log.

      .. dropdown:: What do you call Santa's little helpers?
         :class-container: xmas-joke

         Subordinate clauses.

      .. dropdown:: What do you call an elf who sings?
         :class-container: xmas-joke

         A wrapper.

      .. dropdown:: How do elves greet each other?
         :class-container: xmas-joke

         "Small world, isn't it?"

      .. dropdown:: What do elves cook with in the kitchen?
         :class-container: xmas-joke

         Utinsels.

      .. dropdown:: Where do elves go to vote?
         :class-container: xmas-joke

         The North Poll.

      .. dropdown:: What kind of money do elves use?
         :class-container: xmas-joke

         Jingle bills.

      .. dropdown:: Why did the elf get sent to his room?
         :class-container: xmas-joke

         He had a bad elf-titude.

      .. dropdown:: Where do elves look for advice?
         :class-container: xmas-joke

         In elf-help books.

      .. dropdown:: What did the elf say when Santa asked for help?
         :class-container: xmas-joke

         "Elf-initely!"

      .. dropdown:: Where do elves sit after a long day in the workshop?
         :class-container: xmas-joke

         On the shelf.

      .. dropdown:: What do you call an elf who has won the lottery?
         :class-container: xmas-joke

         Welfy.

      .. dropdown:: What's an elf's favourite kind of story?
         :class-container: xmas-joke

         A short story.

      .. dropdown:: Who lives at the North Pole, makes toys and rides around in a pumpkin?
         :class-container: xmas-joke

         Cinder-elf-a.

----

Trees, decorations and carols
-----------------------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/tree.svg
         :alt: Christmas tree
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: Why did the Christmas tree go to the barber?
         :class-container: xmas-joke

         It needed a trim.

      .. dropdown:: Why don't Christmas trees sew?
         :class-container: xmas-joke

         They always drop their needles.

      .. dropdown:: What did the beaver say to the Christmas tree?
         :class-container: xmas-joke

         "Nice gnawing you."

      .. dropdown:: What do you get if you cross an iPad and a Christmas tree?
         :class-container: xmas-joke

         A pine-apple.

      .. dropdown:: What do you get if you eat Christmas decorations?
         :class-container: xmas-joke

         Tinsilitis.

      .. dropdown:: Why did the Christmas lights go to school?
         :class-container: xmas-joke

         They wanted to be brighter.

      .. dropdown:: Why did the Christmas ornament go to the doctor?
         :class-container: xmas-joke

         It was feeling a bit off-colour.

      .. dropdown:: What do you get when you cross a bell with a skunk?
         :class-container: xmas-joke

         Jingle smells.

      .. dropdown:: Which colour Christmas candle burns longer, a red candle or a green candle?
         :class-container: xmas-joke

         Neither – candles always burn shorter.

      .. dropdown:: Which Christmas carol do parents like the most?
         :class-container: xmas-joke

         "Silent Night."

      .. dropdown:: What carol is most often heard in the desert?
         :class-container: xmas-joke

         "Camel Ye Faithful."

      .. dropdown:: What do you call buying a piano for the holidays?
         :class-container: xmas-joke

         Christmas Chopin.

      .. dropdown:: Why is it getting harder to buy Advent calendars?
         :class-container: xmas-joke

         Their days are numbered.

      .. dropdown:: What happened to the man who stole an Advent calendar?
         :class-container: xmas-joke

         He got 25 days.

      .. dropdown:: How do Christmas trees get ready for a party?
         :class-container: xmas-joke

         They spruce themselves up.

      .. dropdown:: What did the Christmas tree say to the bauble?
         :class-container: xmas-joke

         "Quit hanging around!"

      .. dropdown:: What's a Christmas tree's favourite lolly?
         :class-container: xmas-joke

         Orna-mints.

      .. dropdown:: What do you call a Christmas tree that knows karate?
         :class-container: xmas-joke

         Spruce Lee.

      .. dropdown:: What did one Christmas light say to the other?
         :class-container: xmas-joke

         "Let's go out tonight."

      .. dropdown:: What did one Christmas tree say to the other?
         :class-container: xmas-joke

         "Lighten up!"

      .. dropdown:: Why was the Christmas tree sad?
         :class-container: xmas-joke

         It was pining for the forest.

      .. dropdown:: What's a Christmas tree's favourite drink?
         :class-container: xmas-joke

         Root beer.

      .. dropdown:: Why are Christmas trees so fond of the past?
         :class-container: xmas-joke

         Because the present is beneath them.

      .. dropdown:: What carol do dentists sing?
         :class-container: xmas-joke

         "O Come All Ye Toothful."

      .. dropdown:: What do you call a Christmas tree that tells bad jokes?
         :class-container: xmas-joke

         A cornifer.

      .. dropdown:: What did the Christmas tree say when it saw its price tag?
         :class-container: xmas-joke

         "Fir real?"

----

Animals at Christmas
--------------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/penguin.svg
         :alt: Penguin in a Santa hat
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What do you call a cat on the beach at Christmas time?
         :class-container: xmas-joke

         Sandy Claws.

      .. dropdown:: What's a sheep's favourite Christmas song?
         :class-container: xmas-joke

         "Fleece Navidad."

      .. dropdown:: What do sheep say to each other at Christmas?
         :class-container: xmas-joke

         "Merry Christmas to ewe."

      .. dropdown:: What did the cow say on Christmas morning?
         :class-container: xmas-joke

         "Mooooey Christmas."

      .. dropdown:: What do monkeys sing at Christmas?
         :class-container: xmas-joke

         "Jungle bells, jungle bells."

      .. dropdown:: What do fish sing when Santa comes?
         :class-container: xmas-joke

         Christmas corals.

      .. dropdown:: What do angry mice send to each other at Christmas?
         :class-container: xmas-joke

         Cross-mouse cards.

      .. dropdown:: What type of key do you need for a Nativity play?
         :class-container: xmas-joke

         A don-key.

      .. dropdown:: What kind of bug hates Christmas?
         :class-container: xmas-joke

         A humbug.

      .. dropdown:: Why did the turkey join the band?
         :class-container: xmas-joke

         Because it had the drumsticks.

      .. dropdown:: Why did the turkey cross the road?
         :class-container: xmas-joke

         Because it was the chicken's day off.

      .. dropdown:: Why are turkeys smarter than chickens?
         :class-container: xmas-joke

         Ever heard of Kentucky Fried Turkey?

      .. dropdown:: Who is never hungry at Christmas?
         :class-container: xmas-joke

         The turkey – he's always stuffed.

      .. dropdown:: What do penguins wish each other at Christmas?
         :class-container: xmas-joke

         "Have an ice day!"

      .. dropdown:: What do you call a kangaroo at the North Pole?
         :class-container: xmas-joke

         Lost.

      .. dropdown:: What do you call a turkey on Boxing Day?
         :class-container: xmas-joke

         Lucky.

      .. dropdown:: What do you get if you cross a turkey with a ghost?
         :class-container: xmas-joke

         A poultry-geist.

      .. dropdown:: What's a dog's favourite carol?
         :class-container: xmas-joke

         "Bark! The Herald Angels Sing."

      .. dropdown:: What do cats say on Christmas morning?
         :class-container: xmas-joke

         "Meowy Christmas!"

      .. dropdown:: What do owls sing at Christmas?
         :class-container: xmas-joke

         "Owl be home for Christmas."

      .. dropdown:: What do frogs drink on a cold Christmas Eve?
         :class-container: xmas-joke

         Hot croako.

      .. dropdown:: What do snakes send each other in December?
         :class-container: xmas-joke

         Hiss-mas cards.

      .. dropdown:: What did the dog get for Christmas?
         :class-container: xmas-joke

         A mobile bone.

      .. dropdown:: What does a cat leave out for Santa?
         :class-container: xmas-joke

         Mice pies.

      .. dropdown:: What does a cat want for Christmas?
         :class-container: xmas-joke

         A purr-sent.

      .. dropdown:: What do you call a dog that works for Santa?
         :class-container: xmas-joke

         Santa's little yelper.

----

Food and presents
-----------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/gingerbread.svg
         :alt: Gingerbread person
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: Why did the gingerbread man go to the doctor?
         :class-container: xmas-joke

         He was feeling crumby.

      .. dropdown:: What's the best thing to put into a Christmas pie?
         :class-container: xmas-joke

         Your teeth.

      .. dropdown:: What should you give your parents at Christmas?
         :class-container: xmas-joke

         A list of what you want.

      .. dropdown:: What is the best Christmas present in the world?
         :class-container: xmas-joke

         A broken drum – you just can't beat it.

      .. dropdown:: What did the bald man say when he got a comb for Christmas?
         :class-container: xmas-joke

         "Thanks, I'll never part with it."

      .. dropdown:: What's a child's favourite king at Christmas?
         :class-container: xmas-joke

         A stoc-king.

      .. dropdown:: What did the wrapping paper say to the present?
         :class-container: xmas-joke

         "I've got you covered."

      .. dropdown:: What did the stamp say to the Christmas card?
         :class-container: xmas-joke

         "Stick with me and we'll go places."

      .. dropdown:: Why do mummies love Christmas?
         :class-container: xmas-joke

         Because of all the wrapping.

      .. dropdown:: What did one Christmas cracker say to the other?
         :class-container: xmas-joke

         "My pop is bigger than your pop."

      .. dropdown:: What did the gingerbread man put on his bed?
         :class-container: xmas-joke

         A cookie sheet.

      .. dropdown:: What's the most common whine at Christmas lunch?
         :class-container: xmas-joke

         "Do I have to eat my Brussels sprouts?"

      .. dropdown:: Why did the cranberries turn red?
         :class-container: xmas-joke

         Because they saw the turkey dressing.

      .. dropdown:: Why did the gingerbread man go to school?
         :class-container: xmas-joke

         To become a smart cookie.

      .. dropdown:: Why are Christmas presents so good at keeping secrets?
         :class-container: xmas-joke

         They're always under wraps.

      .. dropdown:: What did the Christmas stocking say when it got a hole in it?
         :class-container: xmas-joke

         "Well, darn it!"

      .. dropdown:: Why did the boy wrap himself up in Christmas paper?
         :class-container: xmas-joke

         He wanted to live in the present.

      .. dropdown:: Why did the biscuit cry at Christmas?
         :class-container: xmas-joke

         Because its mother had been a wafer so long.

      .. dropdown:: Why did the mince pie go to the dentist?
         :class-container: xmas-joke

         It needed a filling.

----

Wordplay and riddles
--------------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/candycane.svg
         :alt: Candy cane and holly
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: When does Christmas come before Thanksgiving?
         :class-container: xmas-joke

         In the dictionary.

      .. dropdown:: How does Christmas Day end?
         :class-container: xmas-joke

         With the letter Y.

      .. dropdown:: What's the difference between the Christmas alphabet and the ordinary alphabet?
         :class-container: xmas-joke

         The Christmas one has no L (Noel).

      .. dropdown:: What did Adam say the day before Christmas?
         :class-container: xmas-joke

         "It's Christmas, Eve."

      .. dropdown:: What often falls at the North Pole but never gets hurt?
         :class-container: xmas-joke

         Snow.

      .. dropdown:: When is a boat just like snow?
         :class-container: xmas-joke

         When it's adrift.

      .. dropdown:: What athlete is warmest in winter?
         :class-container: xmas-joke

         A long jumper.

      .. dropdown:: What's the best key to get at Christmas?
         :class-container: xmas-joke

         A tur-key.

      .. dropdown:: If athletes get athlete's foot, what do astronauts get?
         :class-container: xmas-joke

         Missile-toe.

      .. dropdown:: What do you call a letter that's been sent up the chimney?
         :class-container: xmas-joke

         Black mail.

      .. dropdown:: What's green, covered in tinsel and goes "ribbit"?
         :class-container: xmas-joke

         A mistle-toad.

      .. dropdown:: Why didn't the skeleton go to the Christmas party?
         :class-container: xmas-joke

         He had no body to go with.

      .. dropdown:: What did the big candle say to the little candle?
         :class-container: xmas-joke

         "You're too young to go out."

      .. dropdown:: What do teachers want most for Christmas?
         :class-container: xmas-joke

         Six weeks off.

      .. dropdown:: What do you call a kid who doesn't believe in Santa?
         :class-container: xmas-joke

         A rebel without a Claus.

      .. dropdown:: What did the ocean say to Santa?
         :class-container: xmas-joke

         Nothing – it just waved.

      .. dropdown:: What did one plate say to the other at Christmas lunch?
         :class-container: xmas-joke

         "Lunch is on me."

      .. dropdown:: What's red, white and blue at Christmas?
         :class-container: xmas-joke

         A sad candy cane.
