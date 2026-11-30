---
name: 2d-qasasat-style
description: Turn a story/scenario (plus optional images or voice) into a 9:16 Arabic 2D cut-out storytelling video - one theatrical stage, jointed flat characters, symbols, kashida captions, grain, MP4. Use for قصاصات, حكاية, قصة, مَثَل, fable reels.
---

# 2D قصاصات استايل (cut-out storytelling)

A house style for Mahmoud's story reels: a short tale or parable told on **one fixed stage**, acted by flat characters cut into jointed pieces, with one short caption line on top, and a lesson at the end. No talking head. It is the coloured cousin of shadow-puppet theatre: side-profile characters, joints, a stage, and light that tells the story.

The video is one HTML page whose look depends only on time `t`. A headless browser steps through `t`, screenshots each frame, and ffmpeg encodes the MP4. Everything is drawn and animated by you in code. **Do not use image-generation tools (Higgsfield or any other) for this style** unless the user asks: he wants the art made here, or made from images he supplies.

Reply to the user in Egyptian Arabic, short messages.

---

## 1. Inputs and defaults

He gives a **scenario** (story, script, or just an idea) and sometimes **images** and/or a **voice recording**.

| Thing | Default |
|---|---|
| Format | 1080x1920, 30 fps. Length = the voice recording if given, else what he asks, else fit the story (usually 30-50 s) |
| Language | The dialect of his script, kept as written. If you write the script, Egyptian Arabic |
| Voice | He records it. Deliver a timed voice script (section 9) unless he already sent audio |
| Audio | Quiet synthesized SFX bed, no music |
| End card | Dark card, `@mahmoudkhidrai`, one line. Never copy another creator's logo or outro |

What an image can be. Look at each one (Read it) and decide, then say in one line how you used it:
- **A character or prop to use as-is** (clean subject, plain or transparent background): cut it out and animate it as a cut-out piece (section 5B).
- **A reference** (a sketch, a photo, a busy picture, a screenshot of a look he likes): redraw it as flat SVG in this style (section 5A). Say that you redrew it.
- **A background**: use it as the far layer of the set, darkened and graded to the palette, with the texture stack on top.

With no images, design every character and prop yourself in SVG.

Ask only if the scenario is missing. Otherwise decide, build, and state your choices.

---

## 2. Story structure

Break the scenario into beats before drawing anything. Each beat = one caption line = one thing happening on stage.

1. **Meet the hero** (2-4 s): hero alone under the spotlight, one line.
2. **The situation arrives**: the second character or the props enter from the sides.
3. **Escalation**: the hero's reactions, told with symbols and passing time. This is most of the video.
4. **Turn / ending**: the consequence. The light changes (dims, or warms up for a happy ending).
5. **Lesson** (6-10 s): the set fades back, and a simple infographic translates the story to the viewer's life (section 6, lesson chart).
6. **End card** (2-3 s).

Write a beat table first: `time | caption | what moves | symbols | light`. Something new should happen every 2-3 s; a beat with only a caption change is too static, so give the character at least a small reaction.

---

## 3. The look

**Stage layout (1080x1920)**
- Caption band: one line centred at y 300-470.
- Sky from y 0 to the horizon at y 1000. Ground from 1000 down.
- Actors stand on one line, feet at y 1500, centred, hero about 300-380 px tall. Props sit left and right of the hero on the same line.
- Symbols float in the gap between the caption and the actors (y 850-1150).
- Nothing important below y 1600 (platform UI). The floor fades to near-black there.

**Set.** One set for the whole story, chosen to fit it (desert sunset, night village, sea shore, market street, mountain dawn...). Whatever the place, build it the same way: a vertical sky gradient that glows at the horizon, one light source (sun or moon) with a soft halo, two or three flat clouds each with a thin cream line under them, a few thin horizontal streaks and tiny stars, **far objects as pure dark silhouettes** against the glow, a thin cream horizon line, and a ground gradient that goes dark at the bottom.

**Palette.** Dark and warm. Reference sunset: sky `#150c1d -> #2d1530 -> #6b2430 -> #b9461f -> #e2762a`, ground `#5a4130 -> #3a2a20 -> #150d0a`, silhouettes `#0d070b`, outline cream `rgba(255,233,196,.7)`. One accent, **gold `#F2B632`**, for the keyword in each caption, the symbols and the chart. **Red `#d2392b`** only for loss or danger. For another mood shift the sky hues (deep blue night, teal dawn) but keep it dark, keep one accent, keep the red rule.

**Drawing.** Flat vector shapes, simple and geometric, characters in **side profile**. Each shape gets a soft radial gradient (light top-left, darker edge) and a thin cream outline (`.ol`, 2.5 px). Legs are plain rounded rectangles. The face is almost nothing: one big white eye with a dark pupil and a tiny highlight, a small mouth curve, an optional brow line. Emotion comes from pose and symbols, not facial detail.

**Captions.** One short line, never two. Font **Lalezar** (heavy Arabic display), white with a soft glow, keyword in gold inside `<b>`. Add **kashida** by typing tatweel characters `ـــ` inside one word of the line, in a joining position (`جعـــان`, `عنـــب`, `أصـــلاً`); it is the signature of the look. Size follows length: <=9 chars 130 px, <=16 108, <=24 88, longer 70. If a line would pass about 28 characters, split it into two beats. Captions fade in with a little blur and rise, and fade out before the next.

**Texture and light (the stack on top of the set, in this order):** spotlight cone on the hero, gold glow on whatever the line is about, soft drifting horizontal bands, floor fade, vignette, story dim layer, caption, film grain, 2-3 faint vertical scratches.

---

## 4. Engine (tested skeleton, copy it)

Fonts: the cloud shell has no Arabic fonts and usually cannot reach Google Fonts, but npm works. In the project folder run `npm init -y && npm i @fontsource/lalezar @fontsource/alexandria` and load the files with `@font-face` (Alexandria 900 is the fallback caption font and the font for small labels).

```html
<!doctype html><html lang="ar" dir="rtl"><head><meta charset="utf-8"><style>
@font-face{font-family:Lalezar;src:url(node_modules/@fontsource/lalezar/files/lalezar-arabic-400-normal.woff2) format('woff2')}
@font-face{font-family:Lalezar;src:url(node_modules/@fontsource/lalezar/files/lalezar-latin-400-normal.woff2) format('woff2');unicode-range:U+0000-00FF}
:root{--gold:#F2B632}
html,body{margin:0;background:#000;height:100%;overflow:hidden}
#wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center}
#stage{position:relative;width:1080px;height:1920px;overflow:hidden;background:#120a12;flex:none}
.render #wrap{position:static;display:block}.render #stage{transform:none!important}
#stage>*{position:absolute;inset:0}
#stage>.glow{inset:auto}
svg{width:1080px;height:1920px;display:block}
.ol{stroke:rgba(255,233,196,.7);stroke-width:2.5;stroke-linejoin:round}
#spot{background:linear-gradient(180deg,rgba(255,236,200,.34),rgba(255,236,200,.10) 70%,rgba(255,236,200,0));filter:blur(22px);mix-blend-mode:screen}
.glow{border-radius:50%;background:radial-gradient(closest-side,rgba(255,200,90,.55),rgba(255,200,90,.18) 55%,rgba(255,200,90,0));mix-blend-mode:screen;opacity:0}
#bands{background:repeating-linear-gradient(180deg,rgba(0,0,0,0) 0 46px,rgba(0,0,0,.10) 60px 74px,rgba(0,0,0,0) 96px 130px);inset:-140px 0!important;filter:blur(7px)}
#floor{background:linear-gradient(180deg,rgba(0,0,0,0) 78%,rgba(4,2,3,.82) 96%)}
#vig{background:radial-gradient(ellipse 78% 62% at 50% 52%,rgba(0,0,0,0) 40%,rgba(8,3,6,.55) 78%,rgba(4,1,3,.9) 100%)}
#dim{background:#060305;opacity:0}
#grain{inset:-64px!important;opacity:.11;mix-blend-mode:overlay}
#scr i{position:absolute;top:0;bottom:0;width:2px;background:rgba(255,240,220,.07)}
#cap{inset:auto 60px auto 60px!important;top:300px!important;height:170px;line-height:170px;text-align:center;font-family:Lalezar,sans-serif;color:#fff;white-space:nowrap;
 text-shadow:0 0 22px rgba(255,255,255,.28),0 4px 14px rgba(0,0,0,.55)}
#cap b{color:var(--gold);font-weight:inherit;text-shadow:0 0 26px rgba(242,182,50,.45),0 4px 14px rgba(0,0,0,.55)}
</style></head><body><div id="wrap"><div id="stage">
<svg id="world" viewBox="0 0 1080 1920"><defs><!-- gradients --></defs>
  <!-- SET: sky rect, #stars, #streaks, halo, sun, clouds, #far silhouettes, ground rect, horizon line -->
  <!-- PROPS, then ACTORS (each: <g id="hero"> shadow + <g id="heroAll"> parts </g></g>), then <g id="syms"> -->
</svg>
<div id="spot"></div><div class="glow" id="glowA"></div><div id="bands"></div><div id="floor"></div><div id="vig"></div>
<div id="dim"></div><div id="cap"></div><canvas id="grain" width="604" height="1024"></canvas><div id="scr"><i></i><i></i><i></i></div>
</div></div><script>
const DUR=40,FPS=30,RENDER=/render=1/.test(location.search); if(RENDER)document.documentElement.classList.add('render');
const $=id=>document.getElementById(id),clamp=(x,a=0,b=1)=>Math.min(b,Math.max(a,x)),lerp=(a,b,k)=>a+(b-a)*k;
const E={lin:x=>x,o3:x=>1-(1-x)**3,io3:x=>x<.5?4*x*x*x:1-(-2*x+2)**3/2,i3:x=>x*x*x,ob:x=>1+2.9*(x-1)**3+1.9*(x-1)**2,
 el:x=>x<=0?0:x>=1?1:2**(-9*x)*Math.sin((x*8-.75)*2.094)+1};
const P=(t,t0,d,e=E.o3)=>e(clamp((t-t0)/d));                         // 0->1 ramp starting at t0 lasting d
const win=(t,a,b,fi=.3,fo=.3)=>clamp((t-a)/fi)*clamp((b-t)/fo);      // 0->1->0 window between a and b
function rng(s){return()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296}}
// THE cut-out primitive: move a part, rotate it around its joint (px,py), scale it around the joint
function T(el,{x=0,y=0,r=0,px=0,py=0,sx=1,sy=1}={}){el.setAttribute('transform',`translate(${x} ${y}) rotate(${r} ${px} ${py}) translate(${px} ${py}) scale(${sx} ${sy}) translate(${-px} ${-py})`);}
const op=(el,v)=>{el.style.opacity=v;el.style.visibility=v>.003?'visible':'hidden';};

// seeded set dressing + grain tile (built once)
{const R=rng(7);let s='';for(let i=0;i<46;i++)s+=`<circle cx="${R()*1080|0}" cy="${R()*760|0}" r="${(1+R()*1.8).toFixed(1)}" opacity="${(.25+R()*.6).toFixed(2)}"/>`;$('stars').innerHTML=s;
 s='';for(let i=0;i<9;i++){const x=R()*900,y=120+R()*640,w=140+R()*260;s+=`<path d="M${x},${y} q${w/2},${-10+R()*20} ${w},0"/>`;}$('streaks').innerHTML=s;}
{const c=$('grain'),g=c.getContext('2d'),im=g.createImageData(c.width,c.height),R=rng(99);
 for(let i=0;i<im.data.length;i+=4){const v=R()*255|0;im.data[i]=im.data[i+1]=im.data[i+2]=v;im.data[i+3]=255;}g.putImageData(im,0,0);c.style.width='1208px';c.style.height='2048px';}

// captions: a = start, b = end (seconds). ـ = kashida, <b> = gold keyword
const CAPS=[{a:.3,b:3.2,h:'كان فيه تعلب <b>جعـــان</b> ..'} /* ... */];
CAPS.forEach(c=>{const n=c.h.replace(/<[^>]+>/g,'').length;c.fs=n<=9?130:n<=16?108:n<=24?88:70;});
let capI=-1;
function caption(t){const cap=$('cap'),i=CAPS.findIndex(c=>t>=c.a&&t<c.b); if(i<0){cap.style.opacity=0;return;} const c=CAPS[i];
 if(i!==capI){cap.innerHTML=c.h;cap.style.fontSize=c.fs+'px';capI=i;}
 const kin=P(t,c.a,.32),kout=1-P(t,c.b-.25,.25,E.i3),k=Math.min(kin,kout);
 cap.style.opacity=k;cap.style.filter=k<.98?`blur(${(1-k)*14}px)`:'none';cap.style.transform=`translateY(${(1-kin)*18}px) scale(${lerp(.94,1,kin)})`;}

function render(t){ const fr=Math.floor(t*FPS);
 // 1) set life: clouds drift, fronds sway, stars twinkle
 // 2) props enter / react
 // 3) actors: compute pose numbers for this t, then apply them with T() (section 5)
 // 4) symbols (section 6)
 // 5) light
 const hx=540;                                                     // hero x (+ its current offset)
 $('spot').style.clipPath=`polygon(${hx-70}px 0,${hx+90}px 0,${hx+330}px 1560px,${hx-330}px 1560px)`;
 $('spot').style.opacity=(.85+.1*Math.sin(t*1.9))*P(t,.1,.9)*(1-P(t,DUR-1.4,1.2));
 $('dim').style.opacity=Math.max(1-P(t,0,.7),P(t,DUR-1.4,1.4,E.io3)*.92);   // open from black, close to black; add mid dips for beats
 // glow on the object the line is about: set left/top/width/height once, then opacity = win(...)*(.75+.2*Math.sin(t*3))
 // 6) texture
 const R=rng(fr+1);$('grain').style.transform=`translate(${(R()-.5)*120}px,${(R()-.5)*120}px)`;
 const R2=rng((fr/3|0)+500);document.querySelectorAll('#scr i').forEach(l=>{l.style.left=(R2()*1080|0)+'px';l.style.opacity=R2()<.55?1:0;});
 $('bands').style.transform=`translateY(${(t*11)%130}px)`;
 caption(t);
}
window.__seek=t=>render(t);window.__dur=DUR;
document.fonts.load("400 80px Lalezar",'كان Aa').catch(()=>{}).then(()=>document.fonts.ready).then(()=>setTimeout(()=>{render(0);window.__ready=true;
 if(!RENDER){const st=$('stage'),fit=()=>st.style.transform=`scale(${Math.min(innerWidth/1080,innerHeight/1920)})`;fit();onresize=fit;
  let t0=performance.now(),paused=false;onclick=()=>paused=!paused;(function loop(n){if(!paused)render(((n-t0)/1000)%DUR);else t0+=16.7;requestAnimationFrame(loop)})(t0);}},60));
</script></body></html>
```

Rules that bit during testing. Keep them:
- Pure functions of `t` only: no `Math.random()` (use `rng(seed)`), no CSS transitions or animations, no timers. Idle motion is `Math.sin(t*...)`. The renderer seeks to arbitrary frames, so anything stateful breaks.
- The caption box must be a plain block (`line-height` + `text-align:center`), **not flex**: a flex box drops the space between the text and the `<b>` keyword and the words glue together.
- `#stage>*{inset:0}` applies to every layer. A layer that needs its own left/top (the glows) must reset it with a normal rule like `#stage>.glow{inset:auto}`; an `!important` there silently beats the inline left/top you set from JS and the glow lands in a corner.
- A reveal path uses `pathLength="1"` with `stroke-dasharray:1` and offset `1-k`; hide it at k=0 or the round cap leaves a dot.
- ESM ignores NODE_PATH: `ln -sfn "$(npm root -g)/playwright" node_modules/playwright` once. Never reinstall Playwright.

---

## 5. Characters

### 5A. Drawn in SVG (default)

Build each actor as nested groups with its **origin at the feet centre**, so placing it on the ground line is one translate:

```html
<g id="fox">                                   <!-- placed with T($('fox'),{x:FX+dx,y:1500}) -->
  <ellipse id="foxSh" cx="0" cy="4" rx="190" ry="20" fill="url(#gShadow)"/>     <!-- ground shadow, stays down -->
  <g id="foxAll">                              <!-- jump, squash, flip happen here -->
    <g id="tail">...</g>  <g id="legB2">far back leg</g> <g id="legF2">far front leg</g>
    <path id="body" class="ol" .../>
    <g id="legB">near back leg</g> <g id="legF">near front leg</g>
    <g id="head"> ear, head shape, snout, <g id="eye">white + <circle id="pupil"/> + highlight</g>, brow, mouth </g>
  </g>
</g>
```
- Draw order is back to front: tail, far legs (darker, no outline), body, near legs, head. The overlaps hide the joints.
- Write down each part's pivot (the joint) in the actor's own coordinates: neck, tail root, top of each leg, eye centre.
- A person: robe or body as one tall rounded shape, head, one near arm with its pivot at the shoulder, optional beard as its own shape. No walking legs needed; slide the figure in with a small bob.

Pose it per frame from plain numbers, then apply:

```js
let jx=0,jy=0,sq=1,headR=Math.sin(t*1.3)*2,tailR=Math.sin(t*2.2)*7,legF=0,legB=0,face=1,eyeY=1,pupX=0,pupY=0;
const breath=1+Math.sin(t*2.4)*.012;
if(t>3.7){const k=P(t,3.7,.5,E.ob);headR=-26*k;pupY=-4*k;}                 // looks up at something
for(const j0 of[6.7,8.5]){const u=(t-j0)/1.0;                               // a jump: anticipate, fly, land
 if(u>-.22&&u<=0){sq=1-.16*E.o3((u+.22)/.22);}
 if(u>0&&u<1){jy=-260*4*u*(1-u);sq=1+.12*Math.sin(Math.PI*u);legF=-34*Math.sin(Math.PI*u);legB=30*Math.sin(Math.PI*u);}
 if(u>=1&&u<1.3){sq=1-.14*(1-E.o3((u-1)/.3));}}
const bt=(t+.4)%2.9;if(bt<.14)eyeY=Math.abs(bt-.07)/.07*.9+.1;             // blink
T($('fox'),{x:FX+jx,y:FY});
T($('foxAll'),{y:jy,sx:face*(2-sq),sy:sq*breath});                          // squash keeps volume; face=-1 turns around
const air=clamp(1+jy/320,.35,1);T($('foxSh'),{px:0,py:4,sx:air,sy:air});$('foxSh').style.opacity=air;
T($('head'),{r:headR,px:104,py:-206});T($('tail'),{r:tailR,px:-104,py:-176});
T($('legF'),{r:legF,px:92,py:-118});T($('legB'),{r:legB,px:-108,py:-118});
T($('eye'),{px:176,py:-276,sy:eyeY});T($('pupil'),{x:pupX,y:pupY});
```

Acting vocabulary (few, clear moves; this style never needs a full walk cycle):
| Meaning | Move |
|---|---|
| alive | breathing scale 1.2%, tail/ear sway, blink every ~3 s |
| notices | head tilts 20-25 deg toward it with back-ease, pupil shifts, "!" pops |
| hesitates | head swings between two targets, pupils follow, "?" on each side |
| tries | anticipation squash, parabola jump, landing squash, legs swing |
| tired / sad | ears and head droop, brow line fades in, mouth curve flips, eyelid half closed (eye sy .5) |
| gives up / leaves | flip `face` to -1 with io3, slow slide with small leg swing and 6 px bob |
| falls / dies | rotate the whole `All` group 90 deg around the feet, dim the scene; keep it gentle |
| enters | slides in from the side with bob, or fades up from the dim |

### 5B. From the user's images

Save this as `cutout.py`. It removes a flat background and splits the picture into jointed pieces:

```python
# python3 cutout.py IMAGE OUTDIR NAME [--tol 14] [--part name:PX,PY,R:x1,y1,x2,y2,...]...
# PX,PY = the joint, R = joint-cap radius: the base keeps the original pixels inside that disc so no hole opens when the part turns.
import sys,json,os,argparse,numpy as np,cv2
from PIL import Image,ImageDraw,ImageFilter
ap=argparse.ArgumentParser(); ap.add_argument('img'); ap.add_argument('out'); ap.add_argument('name'); ap.add_argument('--tol',type=int,default=14); ap.add_argument('--part',action='append',default=[])
a=ap.parse_args(); os.makedirs(a.out,exist_ok=True); im=Image.open(a.img).convert('RGBA'); A=np.array(im)
if A[...,3].min()>250:                                   # opaque: key out the flat background from the 4 corners
    bgr=cv2.cvtColor(A[...,:3],cv2.COLOR_RGB2BGR); h,w=bgr.shape[:2]; mask=np.zeros((h+2,w+2),np.uint8)
    for x,y in[(0,0),(w-1,0),(0,h-1),(w-1,h-1)]: cv2.floodFill(bgr.copy(),mask,(x,y),0,(a.tol,)*3,(a.tol,)*3,4|cv2.FLOODFILL_MASK_ONLY|(255<<8)|cv2.FLOODFILL_FIXED_RANGE)
    alpha=255-mask[1:-1,1:-1]; alpha=cv2.erode(alpha,np.ones((3,3),np.uint8)); alpha=cv2.GaussianBlur(alpha,(0,0),.8); A[...,3]=alpha
im=Image.fromarray(A); meta={}
def save(img,key):
    bb=img.getchannel('A').point(lambda v:255 if v>8 else 0).getbbox()
    if not bb: return
    img.crop(bb).save(f'{a.out}/{key}.png'); meta[key]={'x':bb[0],'y':bb[1],'w':bb[2]-bb[0],'h':bb[3]-bb[1]}
save(im,a.name); claimed=Image.new('L',im.size,0)
for p in a.part:
    nm,pv,pts=p.split(':'); px,py,r=map(float,pv.split(',')); pts=list(map(float,pts.split(','))); poly=list(zip(pts[0::2],pts[1::2]))
    m=Image.new('L',im.size,0); ImageDraw.Draw(m).polygon(poly,fill=255); m=m.filter(ImageFilter.GaussianBlur(.7))
    piece=im.copy(); piece.putalpha(Image.fromarray((np.array(im.getchannel('A')).astype(float)*np.array(m)/255).astype('uint8'))); save(piece,f'{a.name}_{nm}')
    ImageDraw.Draw(claimed).polygon(poly,fill=255); ImageDraw.Draw(claimed).ellipse((px-r,py-r,px+r,py+r),fill=0); meta[f'{a.name}_{nm}'].update(px=px,py=py)
if a.part:
    base=im.copy(); base.putalpha(Image.fromarray((np.array(im.getchannel('A')).astype(float)*(255-np.array(claimed))/255).astype('uint8'))); save(base,f'{a.name}_base')
json.dump(meta,open(f'{a.out}/{a.name}.json','w'),indent=1); print(json.dumps(meta))
```

How to use it:
1. Read the image, note pixel coordinates of the seams. Run once with no `--part` and look at `NAME.png` on a dark background to check the cut-out.
2. Run again with one `--part` per moving piece (head, tail, arm): a polygon that follows the natural seam, the joint point, and a cap radius of about a third of the seam width.
3. Place the pieces in the SVG with the x,y,w,h from the JSON, inside a group scaled to stage size, and rotate each with `T()` around its px,py: `<image href="assets/NAME_head.png" x=".." y=".." width=".." height=".."/>`. Pieces that attach behind the body (tail, far arm) go before the base in draw order.

What testing showed:
- The key removes **anything close to the background colour that touches it**: a cream muzzle on a cream background vanished at tolerance 28 and survived at 14. Start at 14; if light parts still disappear, ask for a transparent PNG or a background in a contrasting colour. A busy photo background cannot be keyed this way, so treat that image as a reference and redraw.
- Without the joint cap a hole opens behind the part as soon as it turns. With it, rotations up to about 25 deg look clean.
- Image pieces are best for whole-body moves (slide, bob, tilt, hop, flip, squash) and 1-3 simple joints. Thin limbs and face changes do not survive cutting: overlay an SVG eye (for blinks) or redraw the character if the story needs more acting, and tell the user which you did.
- To make a photo-like image sit in the flat world, add the cream outline feel with `filter:drop-shadow(0 0 1.5px rgba(255,233,196,.8))` and let the grain cover it.

---

## 6. Symbols and the lesson chart

Symbols replace dialogue. Draw them in gold in `<g id="syms">`, pop them with `E.el` (elastic) scale from 0 around their base, hold, fade with `win()`:
- `!` and `?` (Lalezar, 200 px, tilted 8 deg), several at different sizes for confusion.
- **Thought bubble**: cream ellipse with two small trailing circles toward the head; inside goes a tiny copy of the prop, a bulb, or a choice. A red cross drawn over it (`pathLength` reveal) means refusal.
- **Sweat drops**: light-blue teardrops that arc off the head and fade.
- **Clock**: cream face, two hands, the minute hand spinning fast = time passing. Pair it with captions like "مرّت ساعات".
- **Hearts, Z's, stars, coins** in the same flat gold language when the story needs them.
- **Glow** on a prop = "he is looking at this one". Move the glow between props to show a choice.

**Lesson chart** (the closing beat): dim the set to about 75%, hide the actors, and draw in gold on the dark: two thin axes, a rising curve with a soft gold area under it, and 5-6 round icon badges sitting along the curve (money, work, heart, trophy, star, idea) popping one by one. For a loss lesson, lower the curve point by point until it is a flat **red** line and drop the badges as it passes them; for a gain lesson, grow it. Captions carry the moral in 2-4 short lines.

---

## 7. Voice sync and timing

- **Voice given:** duration = recording length rounded up + about 1 s. If a transcription tool with timestamps is available, use it. Otherwise run `ffmpeg -i voice -af silencedetect=n=-35dB:d=0.25 -f null -` to find phrase boundaries, map the script's lines onto them in order, and set each caption's `a`/`b` from them. Every action is timed relative to its caption's start. Say that the sync is by pauses, so he should check it by ear.
- **No voice:** time the beats at about 2.3 spoken words per second, plus half a second of air per beat for the action to read.

---

## 8. Check, render, sound

**Check (at least 2 rounds).** `shot.mjs` seeks to chosen times and saves JPEGs; tile them into a contact sheet and LOOK. Check 2-3 moments per beat and every pose extreme. Look for: glued or clipped caption words, a layer landing in a corner, joints opening, feet off the ground line, a symbol covering the caption, empty beats. Then crop one frame at full size to judge texture and outlines.

```js
// node shot.mjs index.html outdir t1 t2 ...
import {chromium} from 'playwright'; import path from 'path'; import fs from 'fs';
const [,,html,out,...ts]=process.argv; fs.mkdirSync(out,{recursive:true}); const b=await chromium.launch();
const p=await b.newPage({viewport:{width:1080,height:1920}}); const errs=[]; p.on('pageerror',e=>errs.push(String(e)));
await p.goto('file://'+path.resolve(html)+'?render=1'); await p.waitForFunction(()=>window.__ready===true,null,{timeout:30000});
for(const t of ts){await p.evaluate(x=>window.__seek(x),+t);await p.screenshot({path:`${out}/f_${(+t).toFixed(2).padStart(6,'0')}.jpg`,type:'jpeg',quality:82});}
console.log('errors:',errs.length?errs.join('\n'):'none'); await b.close();
```

**Render.**
```js
// node render.mjs index.html out WORKERS   -> out/silent.mp4 (duration from window.__dur)
import {chromium} from 'playwright'; import path from 'path'; import fs from 'fs'; import {spawn,execSync} from 'child_process';
const [,,html,out,W='2']=process.argv; fs.mkdirSync(out,{recursive:true}); const FPS=30;
const b=await chromium.launch(); const url='file://'+path.resolve(html)+'?render=1';
const open=async()=>{const p=await b.newPage({viewport:{width:1080,height:1920}});await p.goto(url);await p.waitForFunction(()=>window.__ready===true,null,{timeout:30000});return p;};
const p0=await open(); const DUR=await p0.evaluate(()=>window.__dur); const N=Math.round(DUR*FPS); await p0.close();
let done=0; const per=Math.ceil(N/+W);
await Promise.all([...Array(+W)].map(async(_,w)=>{const a=w*per,z=Math.min(N,a+per); if(a>=z)return; const p=await open();
 const ff=spawn('ffmpeg',['-v','error','-y','-f','image2pipe','-framerate',''+FPS,'-c:v','png','-i','-','-c:v','libx264','-preset','slow','-crf','14','-pix_fmt','yuv420p','-profile:v','high','-color_primaries','bt709','-color_trc','bt709','-colorspace','bt709',`${out}/seg_${String(w).padStart(2,'0')}.mp4`]);
 const fin=new Promise(r=>ff.on('close',r));
 for(let f=a;f<z;f++){await p.evaluate(x=>window.__seek(x),f/FPS);const buf=await p.screenshot({type:'png'});if(!ff.stdin.write(buf))await new Promise(r=>ff.stdin.once('drain',r));
  if(++done%60===0)fs.writeFileSync(`${out}/progress.txt`,`${done}/${N}`);}
 ff.stdin.end();await fin;await p.close();}));
await b.close();
const segs=fs.readdirSync(out).filter(f=>/^seg_\d+\.mp4$/.test(f)).sort();
fs.writeFileSync(`${out}/list.txt`,segs.map(s=>`file '${s}'`).join('\n'));
execSync(`ffmpeg -v error -y -f concat -safe 0 -i ${out}/list.txt -c copy ${out}/silent.mp4`);
console.log('frames',N,'dur',DUR);
```
- Measured speed: about 0.4 s per frame with 2 workers, so a 45 s video takes about 9 minutes. Run the render as a background command and read `out/progress.txt`; a foreground command times out.
- Verify with `ffprobe -count_frames` that frames = DUR x 30, then make a tiled sheet of the MP4 and look at it.
- The grain makes the intermediate file huge (46 MB for 14 s at crf 14). The delivery encode fixes that: `ffmpeg -i out/silent.mp4 -i out/audio.wav -c:v libx264 -preset medium -crf 21 -maxrate 9M -bufsize 18M -pix_fmt yuv420p -c:a aac -b:a 192k -ar 48000 -movflags +faststart -t DUR final.mp4` (about 12 MB per 14 s).

**Sound.** Synthesize a quiet SFX bed with numpy (44.1 kHz stereo), each sound placed at its action's timestamp: soft **whoosh** for entrances and dims, **pop** for symbols, rising **boing** + low **thud** for a jump and landing, **ding** when a prop lights up, small **drop** blips for sweat, a falling sine for a sad turn, **tick** for the clock, plus a very low filtered-noise room tone so it is never dead silent. Fade out 1.5 s, then scale the peak to 0.32 (about -10 dBFS, mean near -30 dB) so his voice sits on top. If he sent a voice file, mix it over the bed at full level. No music unless he asks. You cannot hear audio: say so, and ask him to listen before publishing.

---

## 9. Deliver

1. Send the MP4 with SendUserFile (name it after the story, in Arabic).
2. If he has not recorded yet: the **voice script**, one block per beat with its time range, in his dialect, with the total word count and expected spoken length, and an offer to re-time the captions to his recording when he sends it.
3. One line each: the set you chose, how each supplied image was used, the audio caveat, and one next step.

Keep the story his: build his scenario with his characters. If he sends another creator's video as a reference, take the method and the mood, not their characters, wording or logo.
