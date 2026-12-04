=================
Christmas jokes
=================

.. image:: christmas_jokes/banner.svg
   :alt: A snowy Christmas night with fairy lights, a cottage and pine trees
   :width: 100%
   :class: xmas-banner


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
     .xmas-picker-q { font-size: clamp(1.6rem, 3vw, 2.4rem); color: #c62828; font-weight: 800; line-height: 1.25; min-height: 2.5em; display: flex; align-items: center; justify-content: center; }
     .xmas-picker-a { font-size: clamp(1.5rem, 2.8vw, 2.2rem); color: #2e8b47; font-weight: 800; line-height: 1.25; min-height: 1.4em; margin-top: .6rem; visibility: hidden; }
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
     .xmas-btn.gold { background: #2f6fd0; color: #fff; }
     .xmas-fs {
       position: fixed; inset: 0; z-index: 9999; display: none;
       flex-direction: column; align-items: center; justify-content: center;
       padding: 3vh 4vw 20vh; text-align: center; color: #fff; overflow: hidden;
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
     .xmas-fs-pic { width: min(26vh, 30vw); height: auto; filter: drop-shadow(0 8px 18px rgba(0,0,0,.45)); margin-bottom: 2vh; }
     .xmas-fs-q { font-size: clamp(2rem, 5.2vw, 5rem); color: #ff4a4a; font-weight: 800; line-height: 1.15; max-width: 90vw; text-shadow: 0 4px 12px rgba(0,0,0,.6); }
     .xmas-fs-a {
       font-size: clamp(2rem, 5.6vw, 5.5rem); font-weight: 800; line-height: 1.15; color: #3fdc6e; margin-top: 3vh;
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
     .xmas-btn.xmas-fav-btn { background: transparent; color: #b38600; border: 2px solid #f5b700; }
     .xmas-btn.xmas-fav-btn.on { background: #f5b700; color: #3a2a00; }
     .xmas-btn:disabled { opacity: .45; cursor: default; filter: none; }
     .xmas-picker .xmas-btns { display: grid; grid-template-columns: repeat(4, max-content); justify-content: center; }
     .xmas-btns .xmas-btn { font-size: clamp(.72rem, 1.05vw, .84rem); padding: .38rem .65rem; white-space: nowrap; }
     .xmas-fs-bar .xmas-btn.xmas-fs-fav { background: transparent; color: #ffd84d; border: 2px solid #ffd84d; }
     .xmas-fs-bar .xmas-btn.xmas-fs-fav.on { background: #ffd84d; color: #3a2a00; }
     .xmas-picker { position: relative; overflow: hidden; }
     .xmas-picker > *:not(.xmas-scene) { position: relative; z-index: 1; }
     .xmas-scene { position: absolute; bottom: 0; pointer-events: none; z-index: 0; line-height: 0; }
     .xmas-scene svg { width: 100%; height: auto; display: block; }
     .xmas-picker .xmas-scene { width: 106px; }
     .xmas-picker .xmas-scene-l { left: 4px; }
     .xmas-picker .xmas-scene-r { right: 4px; }
     .xmas-picker .xmas-btns { padding: 0 92px; gap: .4rem; }
     .xmas-picker { container-type: inline-size; }
     @container (max-width: 700px) {
       .xmas-picker .xmas-scene { display: none; }
       .xmas-picker .xmas-btns { padding: 0; }
     }
     @container (max-width: 430px) {
       .xmas-picker .xmas-btns { grid-template-columns: repeat(2, max-content); }
     }
     .xmas-fs .xmas-scene { width: min(18vw, 40vh); bottom: 0; z-index: 1; }
     .xmas-fs .xmas-scene-l { left: 1vw; }
     .xmas-fs .xmas-scene-r { right: 1vw; }
     .xmas-fs .xmas-fs-bar { z-index: 3; }
     .xmas-fs .xmas-fs-q, .xmas-fs .xmas-fs-a { max-width: 84vw; z-index: 2;
       text-shadow: 0 0 2px #0b1d3a, 0 3px 0 rgba(0,0,0,.55), 0 6px 18px rgba(0,0,0,.7); }
     .xmas-start { display: inline-flex; flex-direction: column; align-items: center; gap: .3em; }
     .xmas-start-row { display: inline-flex; align-items: center; justify-content: center; gap: .5em; }
     .xmas-start-row > span { min-width: 0; font-size: .82em; white-space: nowrap; }
     @container (max-width: 600px) {
       .xmas-start-row > span { white-space: normal; text-wrap: balance; }
     }
     .xmas-sleigh { height: 2.6em; width: auto; flex: 0 0 auto; }
     .xmas-mini-tree { height: 2em; width: auto; flex: 0 0 auto; }
     @media print {
       .xmas-star { display: none; }
       .xmas-picker { display: none; }
       details.xmas-joke .sd-summary-content { display: block !important; }
     }
   </style>

   <div class="xmas-picker" id="xmas-picker">
     <div class="xmas-scene xmas-scene-l"><svg class="xmas-scene-svg" viewBox="0 0 340 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Decorated Christmas tree, presents and a snowman"><ellipse cx="170" cy="286" rx="165" ry="14" fill="#fff" opacity=".95"/><rect x="108" y="244" width="24" height="30" fill="#8b5a2b"/><path d="M120,40 L160,112 Q120,126 80,112 Z" fill="#2e8b47"/><path d="M120,40 L160,112 Q140.0,122 120,124 Z" fill="#1b5e30" opacity=".35"/><path d="M80,112 Q120,126 160,112" fill="none" stroke="#fff" stroke-width="4" opacity=".85" stroke-linecap="round"/><path d="M120,78 L180,170 Q120,184 60,170 Z" fill="#2e8b47"/><path d="M120,78 L180,170 Q150.0,180 120,182 Z" fill="#1b5e30" opacity=".35"/><path d="M60,170 Q120,184 180,170" fill="none" stroke="#fff" stroke-width="4" opacity=".85" stroke-linecap="round"/><path d="M120,118 L200,214 Q120,228 40,214 Z" fill="#2e8b47"/><path d="M120,118 L200,214 Q160.0,224 120,226 Z" fill="#1b5e30" opacity=".35"/><path d="M40,214 Q120,228 200,214" fill="none" stroke="#fff" stroke-width="4" opacity=".85" stroke-linecap="round"/><path d="M120,160 L220,256 Q120,270 20,256 Z" fill="#2e8b47"/><path d="M120,160 L220,256 Q170.0,266 120,268 Z" fill="#1b5e30" opacity=".35"/><path d="M20,256 Q120,270 220,256" fill="none" stroke="#fff" stroke-width="4" opacity=".85" stroke-linecap="round"/><path d="M92,96 Q120,104 150,88" fill="none" stroke="#f5b700" stroke-width="3.5" stroke-dasharray="1 6" stroke-linecap="round"/><path d="M76,140 Q120,152 166,128" fill="none" stroke="#f5b700" stroke-width="3.5" stroke-dasharray="1 6" stroke-linecap="round"/><path d="M60,184 Q120,198 182,170" fill="none" stroke="#f5b700" stroke-width="3.5" stroke-dasharray="1 6" stroke-linecap="round"/><path d="M44,228 Q120,244 196,214" fill="none" stroke="#f5b700" stroke-width="3.5" stroke-dasharray="1 6" stroke-linecap="round"/><circle cx="108" cy="82" r="7" fill="#d42a2a"/><circle cx="106" cy="80" r="2" fill="#fff" opacity=".8"/><circle cx="134" cy="100" r="7" fill="#f5b700"/><circle cx="132" cy="98" r="2" fill="#fff" opacity=".8"/><circle cx="98" cy="124" r="7" fill="#3d7bd9"/><circle cx="96" cy="122" r="2" fill="#fff" opacity=".8"/><circle cx="146" cy="140" r="7" fill="#c04fd1"/><circle cx="144" cy="138" r="2" fill="#fff" opacity=".8"/><circle cx="116" cy="150" r="7" fill="#d42a2a"/><circle cx="114" cy="148" r="2" fill="#fff" opacity=".8"/><circle cx="84" cy="170" r="7" fill="#3d7bd9"/><circle cx="82" cy="168" r="2" fill="#fff" opacity=".8"/><circle cx="156" cy="182" r="7" fill="#f5b700"/><circle cx="154" cy="180" r="2" fill="#fff" opacity=".8"/><circle cx="124" cy="194" r="7" fill="#d42a2a"/><circle cx="122" cy="192" r="2" fill="#fff" opacity=".8"/><circle cx="70" cy="214" r="7" fill="#c04fd1"/><circle cx="68" cy="212" r="2" fill="#fff" opacity=".8"/><circle cx="104" cy="226" r="7" fill="#f5b700"/><circle cx="102" cy="224" r="2" fill="#fff" opacity=".8"/><circle cx="170" cy="222" r="7" fill="#3d7bd9"/><circle cx="168" cy="220" r="2" fill="#fff" opacity=".8"/><circle cx="140" cy="240" r="7" fill="#d42a2a"/><circle cx="138" cy="238" r="2" fill="#fff" opacity=".8"/><circle cx="120" cy="64" r="3" fill="#fff3a0"/><circle cx="120" cy="64" r="7" fill="#fff3a0" opacity=".35"/><circle cx="100" cy="108" r="3" fill="#ffb3d9"/><circle cx="100" cy="108" r="7" fill="#ffb3d9" opacity=".35"/><circle cx="140" cy="116" r="3" fill="#a8e6ff"/><circle cx="140" cy="116" r="7" fill="#a8e6ff" opacity=".35"/><circle cx="90" cy="156" r="3" fill="#fff3a0"/><circle cx="90" cy="156" r="7" fill="#fff3a0" opacity=".35"/><circle cx="152" cy="160" r="3" fill="#ffb3d9"/><circle cx="152" cy="160" r="7" fill="#ffb3d9" opacity=".35"/><circle cx="76" cy="200" r="3" fill="#a8e6ff"/><circle cx="76" cy="200" r="7" fill="#a8e6ff" opacity=".35"/><circle cx="164" cy="204" r="3" fill="#fff3a0"/><circle cx="164" cy="204" r="7" fill="#fff3a0" opacity=".35"/><circle cx="60" cy="246" r="3" fill="#ffb3d9"/><circle cx="60" cy="246" r="7" fill="#ffb3d9" opacity=".35"/><circle cx="180" cy="248" r="3" fill="#a8e6ff"/><circle cx="180" cy="248" r="7" fill="#a8e6ff" opacity=".35"/><path d="M120,10 L127,25 L143,27 L131,38 L134,54 L120,46 L106,54 L109,38 L97,27 L113,25 Z" fill="#f5b700" stroke="#d29a00" stroke-width="2" stroke-linejoin="round"/><circle cx="120" cy="34" r="22" fill="#fff3a0" opacity=".25"/><rect x="60" y="254" width="40" height="30" rx="3" fill="#d42a2a"/><rect x="76" y="254" width="8" height="30" fill="#f5b700"/><rect x="58" y="250" width="44" height="9" rx="2" fill="#a31b1b"/><path d="M80,250 q-14,-14 -18,-4 q2,6 18,4 q14,-14 18,-4 q-2,6 -18,4" fill="#f5b700"/><rect x="138" y="262" width="34" height="22" rx="3" fill="#3d7bd9"/><rect x="151" y="262" width="7" height="22" fill="#fff"/><rect x="174" y="268" width="24" height="16" rx="2" fill="#f5b700"/><rect x="183" y="268" width="6" height="16" fill="#2e8b47"/><line x1="240" y1="196" x2="212" y2="172" stroke="#8b5a2b" stroke-width="4" stroke-linecap="round"/><line x1="220" y1="179" x2="212" y2="164" stroke="#8b5a2b" stroke-width="3" stroke-linecap="round"/><line x1="284" y1="196" x2="310" y2="176" stroke="#8b5a2b" stroke-width="4" stroke-linecap="round"/><circle cx="262" cy="250" r="36" fill="#fff" stroke="#cfe0ee" stroke-width="3"/><circle cx="262" cy="196" r="27" fill="#fff" stroke="#cfe0ee" stroke-width="3"/><circle cx="262" cy="150" r="22" fill="#fff" stroke="#cfe0ee" stroke-width="3"/><circle cx="262" cy="186" r="3.5" fill="#333"/><circle cx="262" cy="200" r="3.5" fill="#333"/><circle cx="262" cy="214" r="3.5" fill="#333"/><circle cx="262" cy="240" r="3.5" fill="#333"/><circle cx="262" cy="258" r="3.5" fill="#333"/><rect x="238" y="166" width="48" height="10" rx="5" fill="#d42a2a"/><rect x="268" y="170" width="10" height="28" rx="3" fill="#d42a2a" transform="rotate(12 273 170)"/><circle cx="254" cy="145" r="3" fill="#333"/><circle cx="270" cy="145" r="3" fill="#333"/><path d="M262,151 L240,155 L262,157 Z" fill="#f28c28"/><path d="M252,160 q10,7 20,0" stroke="#333" stroke-width="2.5" fill="none" stroke-linecap="round"/><rect x="240" y="126" width="44" height="7" rx="3" fill="#222"/><rect x="248" y="98" width="28" height="30" rx="2" fill="#222"/><rect x="248" y="118" width="28" height="6" fill="#d42a2a"/></svg></div>
     <div class="xmas-scene xmas-scene-r"><svg class="xmas-scene-svg" viewBox="0 0 380 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A reindeer and two elves"><ellipse cx="190" cy="286" rx="170" ry="14" fill="#fff" opacity=".95"/><rect x="120" y="196" width="12" height="74" rx="5" fill="#7a4f2a"/><rect x="119" y="264" width="14" height="10" rx="3" fill="#3b2412"/><rect x="196" y="196" width="12" height="74" rx="5" fill="#7a4f2a"/><rect x="195" y="264" width="14" height="10" rx="3" fill="#3b2412"/><path d="M206,180 q22,-6 22,-24 q-8,6 -16,6" fill="#9c6b3f"/><path d="M220,160 q10,-4 12,-12 q2,10 -8,16 Z" fill="#fff"/><ellipse cx="170" cy="188" rx="64" ry="34" fill="#9c6b3f"/><ellipse cx="166" cy="204" rx="40" ry="14" fill="#c89b6d" opacity=".7"/><rect x="136" y="196" width="13" height="78" rx="5" fill="#9c6b3f"/><rect x="135" y="266" width="15" height="10" rx="3" fill="#3b2412"/><rect x="212" y="196" width="13" height="78" rx="5" fill="#9c6b3f"/><rect x="211" y="266" width="15" height="10" rx="3" fill="#3b2412"/><path d="M150,156 Q140,190 152,222" stroke="#d42a2a" stroke-width="10" fill="none"/><circle cx="146" cy="170" r="5" fill="#f5b700" stroke="#c99300" stroke-width="1.5"/><circle cx="144" cy="186" r="5" fill="#f5b700" stroke="#c99300" stroke-width="1.5"/><circle cx="146" cy="202" r="5" fill="#f5b700" stroke="#c99300" stroke-width="1.5"/><path d="M118,176 Q100,140 96,110 L122,104 Q128,140 148,168 Z" fill="#9c6b3f"/><ellipse cx="98" cy="100" rx="26" ry="20" fill="#9c6b3f" transform="rotate(-10 98 100)"/><ellipse cx="72" cy="110" rx="18" ry="12" fill="#c89b6d"/><circle cx="58" cy="108" r="9" fill="#e3242b"/><circle cx="55" cy="105" r="3" fill="#fff" opacity=".7"/><circle cx="58" cy="108" r="16" fill="#ff4d4d" opacity=".18"/><circle cx="94" cy="94" r="5.5" fill="#fff"/><circle cx="92.5" cy="95" r="3.2" fill="#2b1a10"/><circle cx="91.6" cy="93.8" r="1" fill="#fff"/><path d="M68,120 q8,6 16,2" stroke="#6b4423" stroke-width="2.5" fill="none" stroke-linecap="round"/><ellipse cx="118" cy="88" rx="13" ry="6" fill="#9c6b3f" transform="rotate(-30 118 88)"/><ellipse cx="119" cy="88" rx="7" ry="3" fill="#e8b98d" transform="rotate(-30 119 88)"/><g stroke="#6b4423" stroke-width="6" stroke-linecap="round" fill="none"><path d="M100,82 Q96,58 82,40 M92,62 Q78,62 70,54 M86,50 Q88,36 84,26"/><path d="M110,82 Q114,58 128,44 M118,62 Q132,60 138,50 M124,50 Q122,36 128,28"/></g><g transform="translate(268,282)"><rect x="-11" y="-34" width="8" height="30" fill="#fff"/><rect x="-11" y="-32" width="8" height="5" fill="#d42a2a"/><rect x="-11" y="-22" width="8" height="5" fill="#d42a2a"/><rect x="-11" y="-12" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-34" width="8" height="30" fill="#fff"/><rect x="3" y="-32" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-22" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-12" width="8" height="5" fill="#d42a2a"/><path d="M-13,-4 h12 q2,6 -4,6 h-12 q-6,0 -6,-6 q-2,-4 2,-6 Z" fill="#1b5e30"/><path d="M1,-4 h12 q8,-2 10,-8 q2,8 -6,14 h-14 Z" fill="#1b5e30"/><path d="M-14,-74 L14,-74 L22,-32 L-22,-32 Z" fill="#2e8b47"/><path d="M-22,-32 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 Z" fill="#2e8b47"/><rect x="-19" y="-50" width="38" height="7" fill="#3b2412"/><rect x="-5" y="-51" width="10" height="9" fill="none" stroke="#f5b700" stroke-width="2.5"/><path d="M-12,-70 Q-24,-58 -16,-46" stroke="#2e8b47" stroke-width="9" fill="none" stroke-linecap="round"/><path d="M12,-70 Q24,-58 16,-46" stroke="#2e8b47" stroke-width="9" fill="none" stroke-linecap="round"/><rect x="-18" y="-58" width="36" height="26" rx="3" fill="#d42a2a"/><rect x="-3" y="-58" width="6" height="26" fill="#f5b700"/><path d="M0,-58 q-10,-10 -13,-3 q2,5 13,3 q10,-10 13,-3 q-2,5 -13,3" fill="#f5b700"/><circle cx="-18" cy="-44" r="5" fill="#f7cba6"/><circle cx="18" cy="-44" r="5" fill="#f7cba6"/><path d="M-16,-76 l5,8 l5,-8 l5,8 l5,-8 l5,8 l5,-8 l5,8 Z" fill="#f5b700"/><path d="M-15,-92 L-28,-102 L-14,-86 Z" fill="#f7cba6"/><path d="M15,-92 L28,-102 L14,-86 Z" fill="#f7cba6"/><circle cx="0" cy="-90" r="16" fill="#f7cba6"/><circle cx="-6" cy="-91" r="2.4" fill="#3b2a20"/><circle cx="6" cy="-91" r="2.4" fill="#3b2a20"/><circle cx="-10" cy="-84" r="3.5" fill="#f3958a" opacity=".6"/><circle cx="10" cy="-84" r="3.5" fill="#f3958a" opacity=".6"/><path d="M-6,-83 q6,6 12,0" stroke="#a5452f" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M-17,-98 Q-6,-140 18,-136 Q30,-134 32,-122 L26,-120 Q22,-128 14,-126 Q20,-112 17,-98 Z" fill="#d42a2a"/><circle cx="30" cy="-117" r="5.5" fill="#f5b700"/><rect x="-19" y="-102" width="38" height="8" rx="4" fill="#2e8b47"/></g><g transform="translate(330,282) scale(-1,1)"><rect x="-11" y="-34" width="8" height="30" fill="#fff"/><rect x="-11" y="-32" width="8" height="5" fill="#d42a2a"/><rect x="-11" y="-22" width="8" height="5" fill="#d42a2a"/><rect x="-11" y="-12" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-34" width="8" height="30" fill="#fff"/><rect x="3" y="-32" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-22" width="8" height="5" fill="#d42a2a"/><rect x="3" y="-12" width="8" height="5" fill="#d42a2a"/><path d="M-13,-4 h12 q2,6 -4,6 h-12 q-6,0 -6,-6 q-2,-4 2,-6 Z" fill="#a31b1b"/><path d="M1,-4 h12 q8,-2 10,-8 q2,8 -6,14 h-14 Z" fill="#a31b1b"/><path d="M-14,-74 L14,-74 L22,-32 L-22,-32 Z" fill="#d42a2a"/><path d="M-22,-32 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 l5.5,6 l5.5,-6 Z" fill="#d42a2a"/><rect x="-19" y="-50" width="38" height="7" fill="#3b2412"/><rect x="-5" y="-51" width="10" height="9" fill="none" stroke="#f5b700" stroke-width="2.5"/><path d="M-12,-70 Q-26,-60 -30,-80" stroke="#d42a2a" stroke-width="9" fill="none" stroke-linecap="round"/><circle cx="-31" cy="-84" r="5.5" fill="#f7cba6"/><path d="M12,-70 Q24,-56 20,-44" stroke="#d42a2a" stroke-width="9" fill="none" stroke-linecap="round"/><circle cx="20" cy="-41" r="5" fill="#f7cba6"/><path d="M-16,-76 l5,8 l5,-8 l5,8 l5,-8 l5,8 l5,-8 l5,8 Z" fill="#f5b700"/><path d="M-15,-92 L-28,-102 L-14,-86 Z" fill="#f7cba6"/><path d="M15,-92 L28,-102 L14,-86 Z" fill="#f7cba6"/><circle cx="0" cy="-90" r="16" fill="#f7cba6"/><circle cx="-6" cy="-91" r="2.4" fill="#3b2a20"/><circle cx="6" cy="-91" r="2.4" fill="#3b2a20"/><circle cx="-10" cy="-84" r="3.5" fill="#f3958a" opacity=".6"/><circle cx="10" cy="-84" r="3.5" fill="#f3958a" opacity=".6"/><path d="M-6,-83 q6,6 12,0" stroke="#a5452f" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M-17,-98 Q-6,-140 18,-136 Q30,-134 32,-122 L26,-120 Q22,-128 14,-126 Q20,-112 17,-98 Z" fill="#2e8b47"/><circle cx="30" cy="-117" r="5.5" fill="#f5b700"/><rect x="-19" y="-102" width="38" height="8" rx="4" fill="#d42a2a"/></g></svg></div>
     <div class="xmas-picker-q" id="xmas-q"><span class="xmas-start"><svg class="xmas-sleigh" viewBox="0 -6 222 92" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Santa in his sleigh pulled by a reindeer"><circle cx="6" cy="62" r="2" fill="#f5b700" opacity=".8"/><circle cx="16" cy="54" r="3" fill="#f5b700" opacity=".8"/><circle cx="24" cy="66" r="2" fill="#f5b700" opacity=".8"/><circle cx="34" cy="58" r="2.5" fill="#f5b700" opacity=".8"/><circle cx="12" cy="72" r="1.8" fill="#f5b700" opacity=".8"/><path d="M20,46 l2,5 5,1 -4,3 1,5 -4,-3 -4,3 1,-5 -4,-3 5,-1 Z" fill="#f5b700"/><path d="M50,58 Q44,30 60,22 Q70,18 76,26 Q82,40 78,58 Z" fill="#8b5a2b"/><path d="M58,24 q6,-6 12,0" stroke="#5e3b1a" stroke-width="3" fill="none"/><rect x="56" y="14" width="12" height="12" rx="1.5" fill="#2e8b47" transform="rotate(-12 62 20)"/><rect x="61" y="13" width="3" height="13" fill="#f5b700" transform="rotate(-12 62 20)"/><rect x="68" y="18" width="11" height="10" rx="1.5" fill="#3d7bd9" transform="rotate(10 73 23)"/><path d="M80,60 Q78,36 92,32 Q106,30 108,60 Z" fill="#d42a2a"/><rect x="80" y="48" width="28" height="5" fill="#222"/><rect x="91" y="47" width="6" height="7" fill="none" stroke="#f5b700" stroke-width="1.6"/><path d="M106,42 q10,-2 12,-10" stroke="#d42a2a" stroke-width="7" fill="none" stroke-linecap="round"/><circle cx="119" cy="30" r="4" fill="#fff"/><circle cx="96" cy="24" r="10" fill="#f7cba6"/><path d="M86,24 Q86,42 96,44 Q106,42 106,24 Q101,32 96,32 Q91,32 86,24 Z" fill="#fff"/><circle cx="100" cy="21" r="1.6" fill="#333"/><circle cx="104" cy="25" r="2.2" fill="#f3958a"/><path d="M84,18 Q90,0 106,4 Q112,6 110,14 L104,16 Q104,10 98,10 Z" fill="#d42a2a"/><circle cx="110" cy="15" r="3.5" fill="#fff"/><rect x="83" y="15" width="24" height="5" rx="2.5" fill="#fff"/><path d="M42,52 L118,52 Q130,52 132,40 L140,40 Q140,70 112,72 L54,72 Q40,72 42,52 Z" fill="#d42a2a"/><path d="M48,56 L120,56" stroke="#f5b700" stroke-width="2.5"/><path d="M46,64 q6,-5 12,0 q6,-5 12,0 q6,-5 12,0 q6,-5 12,0 q6,-5 12,0" stroke="#f5b700" stroke-width="2" fill="none"/><path d="M58,72 v8 M110,72 v8" stroke="#f5b700" stroke-width="3"/><path d="M36,80 L126,80 Q146,80 148,66 Q150,58 142,58" stroke="#f5b700" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M116,40 Q150,46 172,40" stroke="#5e3b1a" stroke-width="2" fill="none"/><path d="M158,54 q-6,10 -16,12 M166,56 q-2,12 -12,16" stroke="#9c6b3f" stroke-width="5" fill="none" stroke-linecap="round"/><ellipse cx="176" cy="46" rx="22" ry="11" fill="#9c6b3f"/><ellipse cx="174" cy="51" rx="13" ry="5" fill="#c89b6d" opacity=".7"/><path d="M188,52 q10,6 18,0 M192,48 q12,0 18,-8" stroke="#9c6b3f" stroke-width="5" fill="none" stroke-linecap="round"/><path d="M152,42 q-6,-4 -4,-10" stroke="#9c6b3f" stroke-width="4" fill="none" stroke-linecap="round"/><path d="M186,40 Q192,26 198,20 L206,26 Q200,34 194,46 Z" fill="#9c6b3f"/><ellipse cx="204" cy="20" rx="10" ry="7" fill="#9c6b3f" transform="rotate(20 204 20)"/><circle cx="213" cy="23" r="4" fill="#e3242b"/><circle cx="213" cy="23" r="7" fill="#ff4d4d" opacity=".25"/><circle cx="204" cy="17" r="1.8" fill="#2b1a10"/><g stroke="#6b4423" stroke-width="2.6" stroke-linecap="round" fill="none"><path d="M198,14 Q194,4 186,0 M194,7 Q188,8 184,6"/><path d="M202,13 Q204,4 210,0 M204,6 Q210,6 214,4"/></g><path d="M186,42 q6,4 12,2" stroke="#d42a2a" stroke-width="3" fill="none"/><circle cx="192" cy="45" r="2" fill="#f5b700"/></svg><span class="xmas-start-row"><svg class="xmas-mini-tree" viewBox="0 0 80 100" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Christmas tree"><rect x="34" y="82" width="12" height="14" fill="#8b5a2b"/><path d="M40,14 L70,84 L10,84 Z" fill="#2e8b47"/><path d="M40,14 L70,84 L40,84 Z" fill="#1b5e30" opacity=".35"/><path d="M22,52 Q40,62 58,50 M16,70 Q40,82 64,68" fill="none" stroke="#f5b700" stroke-width="2.5" stroke-dasharray="1 4" stroke-linecap="round"/><circle cx="36" cy="42" r="4" fill="#d42a2a"/><circle cx="48" cy="58" r="4.5" fill="#3d7bd9"/><circle cx="30" cy="64" r="4.5" fill="#f5b700"/><circle cx="54" cy="76" r="4.5" fill="#d42a2a"/><circle cx="24" cy="78" r="4" fill="#c04fd1"/><circle cx="42" cy="72" r="3.5" fill="#f5b700"/><path d="M40,2 L43.5,10 L52,11 L45.5,16.5 L47.5,25 L40,20.5 L32.5,25 L34.5,16.5 L28,11 L36.5,10 Z" fill="#f5b700" stroke="#d29a00" stroke-width="1.2" stroke-linejoin="round"/></svg><span>Press <b>Random joke</b> to pick a joke</span><svg class="xmas-mini-tree" viewBox="0 0 80 100" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Christmas tree"><rect x="34" y="82" width="12" height="14" fill="#8b5a2b"/><path d="M40,14 L70,84 L10,84 Z" fill="#2e8b47"/><path d="M40,14 L70,84 L40,84 Z" fill="#1b5e30" opacity=".35"/><path d="M22,52 Q40,62 58,50 M16,70 Q40,82 64,68" fill="none" stroke="#f5b700" stroke-width="2.5" stroke-dasharray="1 4" stroke-linecap="round"/><circle cx="36" cy="42" r="4" fill="#d42a2a"/><circle cx="48" cy="58" r="4.5" fill="#3d7bd9"/><circle cx="30" cy="64" r="4.5" fill="#f5b700"/><circle cx="54" cy="76" r="4.5" fill="#d42a2a"/><circle cx="24" cy="78" r="4" fill="#c04fd1"/><circle cx="42" cy="72" r="3.5" fill="#f5b700"/><path d="M40,2 L43.5,10 L52,11 L45.5,16.5 L47.5,25 L40,20.5 L32.5,25 L34.5,16.5 L28,11 L36.5,10 Z" fill="#f5b700" stroke="#d29a00" stroke-width="1.2" stroke-linejoin="round"/></svg></span></span></div>
     <div class="xmas-picker-a" id="xmas-a"></div>
     <div class="xmas-picker-count" id="xmas-count"></div>
     <div class="xmas-btns">
       <button type="button" class="xmas-btn" id="xmas-random">🎁 Random joke</button>
       <button type="button" class="xmas-btn green" id="xmas-show">⭐ Show answer</button>
       <button type="button" class="xmas-btn xmas-fav-btn" id="xmas-fav-cur" title="Add this joke to favourites" disabled>☆ Favourite</button>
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
       ["xmas-fs-fav", "xmas-fav-cur"].forEach(function (id) {
         var fb = document.getElementById(id);
         if (!fb) { return; }
         var on2 = !!(current && isFav(current));
         fb.classList.toggle("on", on2); fb.textContent = on2 ? "★ Favourite" : "☆ Favourite";
         fb.title = on2 ? "Remove this joke from favourites" : "Add this joke to favourites";
         fb.disabled = !current;
       });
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
     Array.prototype.forEach.call(document.querySelectorAll("#xmas-picker .xmas-scene"), function (sc) {
       fs.insertBefore(sc.cloneNode(true), fs.firstChild);
     });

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
     document.getElementById("xmas-fav-cur").addEventListener("click", function () { if (current) { toggleFav(current); } });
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

What's the difference?
----------------------

.. grid:: 1 1 12 12
   :gutter: 3
   :class-container: xmas-section

   .. grid-item::
      :columns: 12 12 3 3
      :class: xmas-pic

      .. image:: christmas_jokes/present.svg
         :alt: Wrapped present
         :width: 170px
         :align: center

   .. grid-item::
      :columns: 12 12 9 9

      .. dropdown:: What's the difference between Santa's reindeer and a knight?
         :class-container: xmas-joke

         One slays the dragon, and the other's draggin' the sleigh.

      .. dropdown:: What's the difference between a sailor and a Boxing Day shopper?
         :class-container: xmas-joke

         One goes to sea to sail, and the other goes to the sales to see.

      .. dropdown:: What's the difference between a Boxing Day boxer and someone with a Christmas cold?
         :class-container: xmas-joke

         One knows his blows, and the other blows his nose.

      .. dropdown:: What's the difference between a hungry kid on Christmas morning and Uncle at Christmas lunch?
         :class-container: xmas-joke

         One longs to eat, and the other eats too long.

      .. dropdown:: What's the difference between Santa and a dentist?
         :class-container: xmas-joke

         One fills stockings, and the other stocks fillings.

      .. dropdown:: What's the difference between a busy elf and a lazy elf?
         :class-container: xmas-joke

         One works on the toys, and the other toys with the work.

      .. dropdown:: What's the difference between an elf and a rapper?
         :class-container: xmas-joke

         One wraps the presents, and the other presents the raps.

      .. dropdown:: What's the difference between a Christmas tree and an elf?
         :class-container: xmas-joke

         One is green and covered in lights, and the other is light and covered in green.

      .. dropdown:: What's the difference between a gingerbread man and a baker's product?
         :class-container: xmas-joke

         One is a man made of bread, and the other is bread made by a man.

      .. dropdown:: What's the difference between snow and a learner skier?
         :class-container: xmas-joke

         Snow falls on the skier, and the skier falls in the snow.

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

      .. dropdown:: What did the calculator say to the student at Christmas?
         :class-container: xmas-joke

         "You can count on me."

      .. dropdown:: What did one plate say to the other at Christmas lunch?
         :class-container: xmas-joke

         "Lunch is on me."

      .. dropdown:: What's red, white and blue at Christmas?
         :class-container: xmas-joke

         A sad candy cane.
