=================
Christmas jokes
=================

.. image:: christmas_jokes/banner.svg
   :alt: A snowy Christmas night with fairy lights, a cottage and pine trees
   :width: 100%
   :class: xmas-banner

101 Christmas jokes to share with the class. Click a joke to reveal the punchline,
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
     @media print {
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
       <button type="button" class="xmas-btn plain" id="xmas-find">Find it below</button>
       <button type="button" class="xmas-btn plain" id="xmas-open">Open all</button>
       <button type="button" class="xmas-btn plain" id="xmas-close">Close all</button>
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
     function shuffle() {
       queue = jokes.slice();
       for (var i = queue.length - 1; i > 0; i--) {
         var j = Math.floor(Math.random() * (i + 1)); var t = queue[i]; queue[i] = queue[j]; queue[j] = t;
       }
     }
     document.getElementById("xmas-random").addEventListener("click", function () {
       if (!queue.length) { shuffle(); told = 0; }
       current = queue.pop(); told += 1;
       q.textContent = question(current);
       a.textContent = answer(current);
       a.classList.remove("shown");
       count.textContent = "Joke " + told + " of " + jokes.length;
     });
     document.getElementById("xmas-show").addEventListener("click", function () {
       if (current) { a.classList.remove("shown"); void a.offsetWidth; a.classList.add("shown"); }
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

      .. dropdown:: What do you call it when Santa takes a break from delivering presents?
         :class-container: xmas-joke

         Santa pause.

      .. dropdown:: What do you call it when Kris Kringle claps his hands?
         :class-container: xmas-joke

         Santapplause.

      .. dropdown:: What do you call a shark that delivers presents?
         :class-container: xmas-joke

         Santa Jaws.

      .. dropdown:: Who delivers presents to cats?
         :class-container: xmas-joke

         Santa Paws.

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
