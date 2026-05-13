import { useState, useEffect, useRef } from "react";

/* ── Fonts ───────────────────────────────────────────────────────────── */
const initFonts = () => {
  if (document.getElementById("gf_pjs")) return;
  const l = document.createElement("link"); l.id="gf_pjs"; l.rel="stylesheet";
  l.href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap";
  document.head.appendChild(l);
};

/* ── CSS ─────────────────────────────────────────────────────────────── */
const initCSS = () => {
  if (document.getElementById("emscss")) return;
  const s = document.createElement("style"); s.id="emscss";
  s.textContent = `
    *,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
    html,body{background:#111111;font-family:'Plus Jakarta Sans',-apple-system,BlinkMacSystemFont,sans-serif;color:#F0EDE8;min-height:100vh;-webkit-font-smoothing:antialiased;}
    ::-webkit-scrollbar{display:none;}
    input,textarea,select{font-family:inherit;background:transparent;border:none;outline:none;color:#F0EDE8;width:100%;line-height:1.5;}
    input::placeholder,textarea::placeholder{color:#48484A;}
    textarea{resize:none;}
    button{font-family:inherit;cursor:pointer;border:none;background:none;-webkit-tap-highlight-color:transparent;}
    @keyframes fadeUp  {from{opacity:0;transform:translateY(20px);}to{opacity:1;transform:translateY(0);}}
    @keyframes slideR  {from{opacity:0;transform:translateX(28px);}to{opacity:1;transform:translateX(0);}}
    @keyframes scaleUp {from{opacity:0;transform:scale(.94);}to{opacity:1;transform:scale(1);}}
    @keyframes spin    {to{transform:rotate(360deg);}}
    @keyframes breathe {0%,100%{opacity:1;}50%{opacity:.35;}}
    @keyframes tabIn   {from{opacity:0;transform:translateY(8px);}to{opacity:1;transform:translateY(0);}}
    @keyframes slideUp {from{opacity:0;transform:translateY(100%);}to{opacity:1;transform:translateY(0);}}
    .fu {animation:fadeUp  .42s cubic-bezier(.22,1,.36,1) both;}
    .fu1{animation:fadeUp  .42s .08s cubic-bezier(.22,1,.36,1) both;}
    .fu2{animation:fadeUp  .42s .16s cubic-bezier(.22,1,.36,1) both;}
    .fu3{animation:fadeUp  .42s .24s cubic-bezier(.22,1,.36,1) both;}
    .fu4{animation:fadeUp  .42s .32s cubic-bezier(.22,1,.36,1) both;}
    .sl {animation:slideR  .34s cubic-bezier(.22,1,.36,1) both;}
    .sc {animation:scaleUp .28s cubic-bezier(.22,1,.36,1) both;}
    .ti {animation:tabIn   .28s cubic-bezier(.22,1,.36,1) both;}
    .tap{transition:transform .12s,opacity .12s;}
    .tap:active{transform:scale(.95);opacity:.72;}
    .hov:hover{background:rgba(255,255,255,.04)!important;}
    .rt {transition:stroke-dashoffset .72s cubic-bezier(.22,1,.36,1);}
    option{background:#1C1C1E;color:#F0EDE8;}
    @keyframes pulseGlow {0%,100%{box-shadow:0 0 0 0 rgba(232,99,26,0);}50%{box-shadow:0 0 32px 4px rgba(232,99,26,.18);}}
    @keyframes orangeFlow {0%{background-position:0% 50%;}50%{background-position:100% 50%;}100%{background-position:0% 50%;}}
    .code-input:focus-within{border-color:#E8631A !important;box-shadow:0 0 0 1px #E8631A, 0 0 32px rgba(232,99,26,.2) !important;}
    .feature-chip:hover{background:rgba(232,99,26,.12) !important;border-color:rgba(232,99,26,.3) !important;}
  `;
  document.head.appendChild(s);
};

/* ── Tokens ──────────────────────────────────────────────────────────── */
const C = {
  bg:"#111111", card:"#1C1C1E", card2:"#242424",
  stroke:"rgba(255,255,255,.07)", strokeMid:"rgba(255,255,255,.12)",
  ink:"#F0EDE8", ink2:"#8A8A8E", ink3:"#48484A",
  orange:"#E8631A", orangeSoft:"rgba(232,99,26,.18)", orangeMid:"rgba(232,99,26,.30)",
  green:"#30D158",  greenSoft:"rgba(48,209,88,.15)",
  amber:"#FF9F0A",  amberSoft:"rgba(255,159,10,.15)",
  red:"#FF453A",    redSoft:"rgba(255,69,58,.15)",
  fill:"rgba(255,255,255,.06)", fill2:"rgba(255,255,255,.1)",
};
const ST = {
  done:   {label:"Complete",   color:C.green, bg:C.greenSoft},
  active: {label:"In Progress",color:C.amber, bg:C.amberSoft},
  pending:{label:"Upcoming",   color:C.ink3,  bg:C.fill},
};

/* ── Storage ─────────────────────────────────────────────────────────── */
const SK  = "ems_prod_v1";
const ONB = "ems_onb_v1";
const loadData = async () => {
  try { const r=await window.storage.get(SK); return r?JSON.parse(r.value):null; } catch { return null; }
};
const saveData = async d => { try { await window.storage.set(SK,JSON.stringify(d)); } catch {} };
const getOnb  = async () => { try { const r=await window.storage.get(ONB); return !!r; } catch { return false; } };
const setOnb  = async () => { try { await window.storage.set(ONB,"1"); } catch {} };

const defaultData = () => ({ adminPass:"ems2024", projects:[] });

/* ── Helpers ─────────────────────────────────────────────────────────── */
const uid   = () => Date.now().toString(36)+Math.random().toString(36).slice(2,5);
const fmt   = d => d?new Date(d+"T00:00:00").toLocaleDateString("en-GB",{day:"numeric",month:"short",year:"numeric"}):"—";
const fmtS  = d => d?new Date(d+"T00:00:00").toLocaleDateString("en-GB",{day:"numeric",month:"short"}):"—";
const pct   = ph => ph.length?Math.round(ph.filter(p=>p.status==="done").length/ph.length*100):0;
const dLeft = d => Math.ceil((new Date(d+"T00:00:00")-new Date())/86400000);

/* ── EMS Logo Mark ───────────────────────────────────────────────────── */
const EMSMark = ({size=48}) => (
  <svg width={size} height={size} viewBox="0 0 120 120" fill="none">
    <rect width="120" height="120" rx="26" fill="#0D0D0D"/>
    {/* Bold "e" shape */}
    <path d="M18 62C18 40 34 24 56 24C78 24 92 38 92 56C92 62 90 67 87 71H32C34 80 43 88 56 88C65 88 72 84 77 78L88 88C80 97 69 103 56 103C34 103 18 85 18 62Z" fill="#F0EDE8"/>
    <path d="M33 50H87C84 42 71 35 56 35C43 35 35 41 33 50Z" fill="#0D0D0D"/>
    {/* Crossbar extension */}
    <rect x="87" y="61" width="20" height="9" rx="0" fill="#0D0D0D"/>
    {/* Orange square dot */}
    <rect x="93" y="74" width="20" height="20" rx="5" fill="#E8631A"/>
  </svg>
);

/* EMS Wordmark */
const EMSWordmark = ({light=false}) => (
  <div style={{display:"flex",flexDirection:"column",alignItems:"flex-start",gap:0}}>
    <div style={{display:"flex",alignItems:"baseline",gap:1}}>
      <span style={{fontSize:28,fontWeight:800,color:light?"#F0EDE8":"#0D0D0D",letterSpacing:-1,lineHeight:1,fontFamily:"'Plus Jakarta Sans',sans-serif"}}>ems</span>
      <span style={{display:"inline-flex",alignItems:"center",justifyContent:"center",width:8,height:8,borderRadius:2,background:"#E8631A",marginLeft:2,marginBottom:2,flexShrink:0}}/>
    </div>
    <span style={{fontSize:9,fontWeight:600,color:light?"rgba(240,237,232,.5)":"rgba(0,0,0,.4)",letterSpacing:2.5,textTransform:"uppercase",marginTop:1}}>Home Improvements</span>
  </div>
);

/* ── Icons ───────────────────────────────────────────────────────────── */
const Ic = ({d,size=20,color="currentColor",sw=1.65,fill="none"}) => (
  <svg width={size} height={size} viewBox="0 0 24 24" fill={fill} stroke={color} strokeWidth={sw} strokeLinecap="round" strokeLinejoin="round">
    {Array.isArray(d)?d.map((p,i)=><path key={i} d={p}/>):<path d={d}/>}
  </svg>
);
const D = {
  house: ["M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z","M9 22V12h6v10"],
  chevL: "M15 18l-6-6 6-6", chevR: "M9 18l6-6-6-6",
  check: "M20 6L9 17l-5-5",
  plus:  "M12 5v14M5 12h14",
  trash: ["M3 6h18","M19 6v14a2 2 0 01-2 2H7a2 2 0 01-2-2V6","M8 6V4a2 2 0 012-2h4a2 2 0 012 2v2"],
  copy:  ["M8 17.929H6c-1.105 0-2-.912-2-2.036V5.036C4 3.91 4.895 3 6 3h8c1.105 0 2 .911 2 2.036v1.866m-6 .17h8c1.105 0 2 .91 2 2.035v10.857C20 21.09 19.105 22 18 22h-8c-1.105 0-2-.911-2-2.036V9.107c0-1.124.895-2.036 2-2.036z"],
  lock:  ["M19 11H5a2 2 0 00-2 2v7a2 2 0 002 2h14a2 2 0 002-2v-7a2 2 0 00-2-2z","M7 11V7a5 5 0 0110 0v4"],
  cam:   ["M23 19a2 2 0 01-2 2H3a2 2 0 01-2-2V8a2 2 0 012-2h4l2-3h6l2 3h4a2 2 0 012 2z","M12 17a4 4 0 100-8 4 4 0 000 8z"],
  arrow: "M5 12h14M12 5l7 7-7 7",
  zap:   "M13 2L3 14h9l-1 8 10-12h-9l1-8",
  clock: ["M12 2a10 10 0 100 20 10 10 0 000-20","M12 6v6l4 2"],
  set:   ["M12 15a3 3 0 100-6 3 3 0 000 6z","M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-4 0v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 010-4h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 014 0v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 010 4h-.09a1.65 1.65 0 00-1.51 1z"],
  out:   ["M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4","M16 17l5-5-5-5","M21 12H9"],
  layers:["M12 2L2 7l10 5 10-5-10-5z","M2 17l10 5 10-5","M2 12l10 5 10-5"],
  msg:   ["M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"],
  img:   ["M21 19V5a2 2 0 00-2-2H5a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2z","M8.5 10a1.5 1.5 0 100-3 1.5 1.5 0 000 3z","M21 15l-5-5L5 21"],
  key:   ["M21 2l-2 2m-7.61 7.61a5.5 5.5 0 11-7.778 7.778 5.5 5.5 0 017.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"],
  info:  ["M12 2a10 10 0 100 20A10 10 0 0012 2z","M12 8h.01","M11 12h1v4h1"],
};

/* ── Pill ────────────────────────────────────────────────────────────── */
const Pill = ({status,sm}) => {
  const s=ST[status]||ST.pending;
  return (
    <span style={{display:"inline-flex",alignItems:"center",gap:5,background:s.bg,color:s.color,borderRadius:100,padding:sm?"3px 9px":"4px 11px",fontSize:sm?11:12,fontWeight:700}}>
      {status==="done"    && <Ic d={D.check} size={9} color={s.color} sw={2.8}/>}
      {status==="active"  && <span style={{width:6,height:6,borderRadius:"50%",background:s.color,animation:"breathe 1.8s ease-in-out infinite",display:"inline-block"}}/>}
      {status==="pending" && <span style={{width:5,height:5,borderRadius:"50%",border:`1.5px solid ${s.color}`,display:"inline-block"}}/>}
      {s.label}
    </span>
  );
};

/* ── Ring ────────────────────────────────────────────────────────────── */
const Ring = ({p,size=76,sw=7,color=C.orange,track="rgba(255,255,255,.1)"}) => {
  const r=(size-sw)/2, c=2*Math.PI*r;
  return (
    <svg width={size} height={size} viewBox={`0 0 ${size} ${size}`} style={{transform:"rotate(-90deg)"}}>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={track} strokeWidth={sw}/>
      <circle cx={size/2} cy={size/2} r={r} fill="none" stroke={color} strokeWidth={sw} strokeDasharray={c} strokeDashoffset={c*(1-p/100)} strokeLinecap="round" className="rt"/>
    </svg>
  );
};

/* ── NavBar ──────────────────────────────────────────────────────────── */
const NavBar = ({title,large,left,right}) => (
  <div style={{background:"rgba(17,17,17,.92)",backdropFilter:"blur(20px) saturate(180%)",WebkitBackdropFilter:"blur(20px) saturate(180%)",borderBottom:`1px solid ${C.stroke}`,position:"sticky",top:0,zIndex:50}}>
    <div style={{display:"flex",alignItems:"center",justifyContent:"space-between",height:52,padding:"0 20px"}}>
      <div style={{minWidth:80}}>{left}</div>
      {!large && <span style={{fontSize:16,fontWeight:700,letterSpacing:-.3,color:C.ink}}>{title}</span>}
      <div style={{minWidth:80,display:"flex",justifyContent:"flex-end"}}>{right}</div>
    </div>
    {large && <div style={{padding:"2px 20px 16px"}}><h1 style={{fontSize:32,fontWeight:800,letterSpacing:-.6,color:C.ink}}>{title}</h1></div>}
  </div>
);

const TBtn = ({label,onPress,color=C.orange,bold,icon}) => (
  <button className="tap" onClick={onPress} style={{display:"flex",alignItems:"center",gap:5,color,fontSize:15,fontWeight:bold?700:500,letterSpacing:-.2,padding:"4px 0"}}>
    {icon && <Ic d={D[icon]} size={16} color={color} sw={2}/>}{label}
  </button>
);

/* ── Card / Row ──────────────────────────────────────────────────────── */
const CardShell = ({children,header,footer,margin="0 0 10px"}) => (
  <div style={{margin}}>
    {header && <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px 8px"}}>{header}</div>}
    <div style={{background:C.card,borderRadius:16,border:`1px solid ${C.stroke}`,overflow:"hidden"}}>{children}</div>
    {footer && <div style={{fontSize:12,color:C.ink3,padding:"6px 16px 0",lineHeight:1.55}}>{footer}</div>}
  </div>
);

const LRow = ({icon,iconBg,label,sub,value,last,onPress,chevron,red,bold}) => (
  <div className={onPress?"hov":""} onClick={onPress} style={{display:"flex",alignItems:"center",gap:12,padding:"13px 16px",borderBottom:last?"none":`1px solid ${C.stroke}`,cursor:onPress?"pointer":"default"}}>
    {icon && <div style={{width:36,height:36,borderRadius:10,background:iconBg||C.fill,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}><Ic d={D[icon]} size={17} color={iconBg?C.card:C.ink2} sw={1.8}/></div>}
    <div style={{flex:1,minWidth:0}}>
      <div style={{fontSize:16,fontWeight:bold?700:500,color:red?C.red:C.ink,letterSpacing:-.2,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{label}</div>
      {sub && <div style={{fontSize:12,color:C.ink3,marginTop:2,lineHeight:1.45}}>{sub}</div>}
    </div>
    {value && <span style={{fontSize:14,color:C.ink3,flexShrink:0}}>{value}</span>}
    {chevron && <Ic d={D.chevR} size={16} color={C.ink3} sw={2}/>}
  </div>
);

const PBtn = ({label,onPress,color=C.orange,full,icon,disabled}) => (
  <button className="tap" onClick={onPress} disabled={disabled} style={{display:"flex",alignItems:"center",justifyContent:"center",gap:8,width:full?"100%":"auto",background:disabled?C.fill2:color,color:disabled?C.ink3:"#fff",borderRadius:14,padding:"15px 24px",fontSize:16,fontWeight:700,letterSpacing:-.2}}>
    {icon && <Ic d={D[icon]} size={18} color={disabled?C.ink3:"#fff"} sw={2}/>}{label}
  </button>
);

const Field = ({label,value,onChange,placeholder,type="text",last,multi,hint}) => (
  <div style={{padding:"13px 16px",borderBottom:last?"none":`1px solid ${C.stroke}`}}>
    {label && <div style={{fontSize:11,fontWeight:700,color:C.ink3,letterSpacing:.4,marginBottom:6,textTransform:"uppercase"}}>{label}</div>}
    {multi
      ? <textarea value={value} onChange={e=>onChange(e.target.value)} placeholder={placeholder} style={{fontSize:15,lineHeight:1.65,minHeight:80}}/>
      : <input type={type} value={value} onChange={e=>onChange(e.target.value)} placeholder={placeholder} style={{fontSize:15}}/>
    }
    {hint && <div style={{fontSize:12,color:C.ink3,marginTop:6,lineHeight:1.45}}>{hint}</div>}
  </div>
);

const Toast = ({msg,onClose}) => {
  useEffect(()=>{ const t=setTimeout(onClose,2600); return()=>clearTimeout(t); },[]);
  return (
    <div className="fu" style={{position:"fixed",bottom:110,left:"50%",transform:"translateX(-50%)",background:C.card2,color:C.ink,borderRadius:14,padding:"12px 20px",fontSize:14,fontWeight:600,zIndex:999,whiteSpace:"nowrap",boxShadow:"0 8px 32px rgba(0,0,0,.5)",display:"flex",alignItems:"center",gap:8,border:`1px solid ${C.stroke}`}}>
      <Ic d={D.check} size={14} color={C.orange} sw={2.5}/>{msg}
    </div>
  );
};

const PhotoMgr = ({label,photos,onChange}) => {
  const [url,setUrl]=useState(""); const fRef=useRef();
  const add = () => { if(!url.trim())return; onChange([...photos,url.trim()]); setUrl(""); };
  const fromFile = e => {
    const f=e.target.files[0]; if(!f||f.size>3*1024*1024)return;
    const r=new FileReader(); r.onload=ev=>onChange([...photos,ev.target.result]); r.readAsDataURL(f); e.target.value="";
  };
  return (
    <div style={{padding:"13px 16px"}}>
      <div style={{fontSize:11,fontWeight:700,letterSpacing:.6,color:C.ink3,textTransform:"uppercase",marginBottom:10}}>{label}</div>
      <div style={{display:"flex",gap:8,marginBottom:photos.length?10:0}}>
        <input value={url} onChange={e=>setUrl(e.target.value)} onKeyDown={e=>e.key==="Enter"&&add()} placeholder="Paste image URL…" style={{background:C.fill,borderRadius:10,padding:"9px 12px",fontSize:14,flex:1}}/>
        <button className="tap" onClick={add} style={{background:C.orange,color:"#fff",borderRadius:10,padding:"9px 14px",fontSize:13,fontWeight:700}}>Add</button>
        <button className="tap" onClick={()=>fRef.current?.click()} style={{background:C.fill,borderRadius:10,padding:"9px 12px",display:"flex",alignItems:"center"}}><Ic d={D.cam} size={17} color={C.ink2} sw={1.8}/></button>
        <input ref={fRef} type="file" accept="image/*" onChange={fromFile} style={{display:"none"}}/>
      </div>
      {photos.length>0 && (
        <div style={{display:"flex",gap:8,flexWrap:"wrap"}}>
          {photos.map((src,i)=>(
            <div key={i} style={{position:"relative"}}>
              <img src={src} alt="" style={{width:76,height:56,objectFit:"cover",borderRadius:8,border:`1px solid ${C.stroke}`,display:"block"}} onError={e=>e.target.style.opacity=".15"}/>
              <button onClick={()=>onChange(photos.filter((_,j)=>j!==i))} style={{position:"absolute",top:-5,right:-5,width:18,height:18,borderRadius:"50%",background:C.red,display:"flex",alignItems:"center",justifyContent:"center"}}>
                <svg width="9" height="9" viewBox="0 0 24 24" stroke="white" strokeWidth="3" strokeLinecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg>
              </button>
            </div>
          ))}
        </div>
      )}
    </div>
  );
};

const BASlider = ({before,after}) => {
  const [pos,setPos]=useState(50); const ref=useRef(); const drag=useRef(false);
  const move = cx => { if(!ref.current)return; const r=ref.current.getBoundingClientRect(); setPos(Math.max(3,Math.min(97,(cx-r.left)/r.width*100))); };
  return (
    <div ref={ref} onMouseDown={e=>{drag.current=true;move(e.clientX);}} onMouseMove={e=>{drag.current&&move(e.clientX);}} onMouseUp={()=>{drag.current=false;}} onMouseLeave={()=>{drag.current=false;}} onTouchStart={e=>{drag.current=true;move(e.touches[0].clientX);}} onTouchMove={e=>{drag.current&&move(e.touches[0].clientX);}} onTouchEnd={()=>{drag.current=false;}} style={{position:"relative",cursor:"col-resize",borderRadius:16,overflow:"hidden",userSelect:"none",touchAction:"pan-y"}}>
      <img src={after}  alt="After"  style={{width:"100%",height:230,objectFit:"cover",display:"block"}}/>
      <div style={{position:"absolute",inset:0,clipPath:`inset(0 ${100-pos}% 0 0)`}}>
        <img src={before} alt="Before" style={{width:"100%",height:230,objectFit:"cover",display:"block"}}/>
      </div>
      <div style={{position:"absolute",top:0,bottom:0,left:`${pos}%`,transform:"translateX(-50%)",width:2,background:"rgba(255,255,255,.85)",pointerEvents:"none"}}>
        <div style={{position:"absolute",top:"50%",left:"50%",transform:"translate(-50%,-50%)",width:36,height:36,borderRadius:"50%",background:C.card,display:"flex",alignItems:"center",justifyContent:"center",boxShadow:"0 4px 20px rgba(0,0,0,.6)",border:`1px solid ${C.stroke}`}}>
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke={C.ink2} strokeWidth="2.3" strokeLinecap="round"><path d="M18 8l4 4-4 4M6 8l-4 4 4 4"/></svg>
        </div>
      </div>
      {[["BEFORE","left"],["AFTER","right"]].map(([l,s])=>(
        <span key={l} style={{position:"absolute",top:12,[s]:12,background:"rgba(0,0,0,.65)",backdropFilter:"blur(8px)",color:"#fff",fontSize:11,fontWeight:800,letterSpacing:1.2,padding:"4px 10px",borderRadius:8}}>{l}</span>
      ))}
    </div>
  );
};

/* ══════════════════════════════════════════════════════════════════════
   ONBOARDING — EMS branded, dark
══════════════════════════════════════════════════════════════════════ */
const IllDash = () => (
  <svg viewBox="0 0 300 290" width="100%" height="100%">
    <defs>
      <linearGradient id="og" x1="0" y1="0" x2="1" y2="1"><stop stopColor="#E8631A"/><stop offset="1" stopColor="#FF9F0A"/></linearGradient>
      <filter id="glow"><feGaussianBlur stdDeviation="8" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
    </defs>
    {/* Phone shell */}
    <rect x="60" y="18" width="178" height="256" rx="26" fill="#1C1C1E" stroke="rgba(255,255,255,.08)" strokeWidth="1"/>
    {/* Status bar */}
    <circle cx="110" cy="30" r="2" fill="#333"/><rect x="115" y="28" width="28" height="4" rx="2" fill="#333"/>
    <circle cx="171" cy="30" r="2" fill="#333"/>
    {/* Header bar */}
    <rect x="60" y="38" width="178" height="60" fill="#242424"/>
    {/* EMS mark in header */}
    <rect x="72" y="48" width="28" height="28" rx="7" fill="#0D0D0D"/>
    <text x="72" y="72" fontSize="22" fontWeight="800" fill="#F0EDE8" fontFamily="'Plus Jakarta Sans',sans-serif">e</text>
    <rect x="91" y="68" width="8" height="8" rx="2" fill="#E8631A"/>
    {/* Header label */}
    <rect x="108" y="51" width="52" height="7" rx="3.5" fill="rgba(255,255,255,.15)"/>
    <rect x="108" y="63" width="34" height="5" rx="2.5" fill="rgba(255,255,255,.08)"/>
    {/* Ring in header */}
    <circle cx="213" cy="63" r="20" fill="rgba(232,99,26,.12)"/>
    <circle cx="213" cy="63" r="15" fill="none" stroke="rgba(255,255,255,.1)" strokeWidth="3.5"/>
    <circle cx="213" cy="63" r="15" fill="none" stroke="#E8631A" strokeWidth="3.5" strokeDasharray="94" strokeDashoffset="28" strokeLinecap="round" transform="rotate(-90 213 63)" filter="url(#glow)"/>
    <text x="213" y="67" textAnchor="middle" fontSize="7.5" fontWeight="800" fill="#F0EDE8" fontFamily="'Plus Jakarta Sans',sans-serif">70%</text>
    {/* Progress label + bar */}
    <rect x="76" y="112" width="60" height="5" rx="2.5" fill="rgba(255,255,255,.06)"/>
    <rect x="76" y="122" width="148" height="5" rx="2.5" fill="rgba(255,255,255,.06)"/>
    <rect x="76" y="122" width="104" height="5" rx="2.5" fill="url(#og)"/>
    {/* Phase rows */}
    {[
      {y:142,dot:"#30D158",label:"Survey & Design",prog:1},
      {y:163,dot:"#30D158",label:"Strip Out",prog:1},
      {y:184,dot:"#FF9F0A",label:"First Fix",prog:.72},
      {y:205,dot:"#48484A",label:"Unit Installation",prog:0},
      {y:226,dot:"#48484A",label:"Worktops & Tiling",prog:0},
    ].map(({y,dot,label,prog})=>(
      <g key={y}>
        <rect x="76" y={y-7} width="148" height="18" rx="5" fill="rgba(255,255,255,.04)"/>
        <circle cx="87" cy={y+2} r="4.5" fill={dot}/>
        {dot==="#30D158" && <path d={`M84.5 ${y+2}l2 2 3.5-3.5`} stroke="#111" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round" fill="none"/>}
        <text x="97" y={y+6} fontSize="7" fill={dot==="#48484A"?"#48484A":"#F0EDE8"} fontFamily="'Plus Jakarta Sans',sans-serif" fontWeight={dot==="#FF9F0A"?"700":"500"}>{label}</text>
        <rect x="183" y={y} width="32" height="4" rx="2" fill="rgba(255,255,255,.06)"/>
        {prog>0 && <rect x="183" y={y} width={32*prog} height="4" rx="2" fill={dot}/>}
      </g>
    ))}
    {/* Home bar */}
    <rect x="122" y="262" width="56" height="4" rx="2" fill="rgba(255,255,255,.1)"/>
    {/* Active badge */}
    <rect x="157" y="176" width="74" height="22" rx="11" fill="#242424" stroke="#FF9F0A" strokeWidth="1"/>
    <circle cx="168" cy="187" r="4" fill="#FF9F0A"/>
    <text x="176" y="191" fontSize="7.5" fill="#FF9F0A" fontWeight="800" fontFamily="'Plus Jakarta Sans',sans-serif">In Progress</text>
    {/* Glow behind phone */}
    <ellipse cx="149" cy="200" rx="80" ry="60" fill="#E8631A" opacity=".04"/>
  </svg>
);

const IllPhases = () => (
  <svg viewBox="0 0 300 270" width="100%" height="100%">
    <defs><filter id="sh2"><feDropShadow dx="0" dy="6" stdDeviation="12" floodOpacity=".4"/></filter></defs>
    <ellipse cx="150" cy="145" rx="120" ry="100" fill="#E8631A" opacity=".05"/>
    {/* Back card */}
    <rect x="70" y="64" width="180" height="62" rx="15" fill="#1C1C1E" stroke="rgba(255,255,255,.06)" strokeWidth="1" opacity=".7"/>
    <rect x="82" y="78" width="4" height="34" rx="2" fill="#48484A"/>
    <rect x="92" y="82" width="76" height="7" rx="3.5" fill="rgba(255,255,255,.06)"/>
    <rect x="92" y="95" width="52" height="5" rx="2.5" fill="rgba(255,255,255,.04)"/>
    <rect x="196" y="84" width="40" height="14" rx="7" fill="rgba(255,255,255,.05)"/>
    <text x="206" y="95" fontSize="7" fill="#48484A" fontWeight="700" fontFamily="'Plus Jakarta Sans',sans-serif">Upcoming</text>
    {/* Mid card */}
    <rect x="62" y="98" width="184" height="66" rx="16" fill="#1C1C1E" stroke="rgba(255,255,255,.07)" strokeWidth="1" opacity=".85" filter="url(#sh2)"/>
    <rect x="76" y="113" width="4.5" height="36" rx="2.25" fill="#30D158"/>
    <rect x="88" y="117" width="84" height="7" rx="3.5" fill="rgba(48,209,88,.15)"/>
    <rect x="88" y="130" width="56" height="5" rx="2.5" fill="rgba(48,209,88,.08)"/>
    <rect x="196" y="118" width="40" height="16" rx="8" fill="rgba(48,209,88,.15)"/>
    <path d="M200 126l2.5 2.5 4.5-4.5" stroke="#30D158" strokeWidth="1.6" strokeLinecap="round" strokeLinejoin="round" fill="none"/>
    <text x="208" y="130" fontSize="7" fill="#30D158" fontWeight="800" fontFamily="'Plus Jakarta Sans',sans-serif">Done</text>
    {/* Front card — active */}
    <rect x="54" y="132" width="196" height="78" rx="18" fill="#1C1C1E" stroke="#E8631A" strokeWidth="1" filter="url(#sh2)"/>
    <rect x="70" y="149" width="5" height="42" rx="2.5" fill="#E8631A"/>
    <rect x="82" y="151" width="102" height="9" rx="4.5" fill="rgba(240,237,232,.85)"/>
    <rect x="82" y="166" width="68" height="6" rx="3" fill="rgba(255,255,255,.08)"/>
    <rect x="82" y="178" width="72" height="18" rx="9" fill="rgba(255,159,10,.15)"/>
    <circle cx="91" cy="187" r="3.5" fill="#FF9F0A"/>
    <text x="98" y="191" fontSize="7.5" fill="#FF9F0A" fontWeight="800" fontFamily="'Plus Jakarta Sans',sans-serif">In Progress</text>
    <path d="M234 185l5 5-5 5" stroke="#48484A" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" fill="none"/>
    <circle cx="46" cy="148" r="8" fill="#E8631A" opacity=".2"/>
    <circle cx="268" cy="104" r="5" fill="#E8631A" opacity=".15"/>
  </svg>
);

const IllBA = () => (
  <svg viewBox="0 0 300 270" width="100%" height="100%">
    <defs>
      <clipPath id="clf"><rect x="44" y="56" width="210" height="154" rx="22"/></clipPath>
      <clipPath id="clb"><rect x="44" y="56" width="103" height="154" rx="0"/></clipPath>
      <clipPath id="cla"><rect x="149" y="56" width="105" height="154" rx="0"/></clipPath>
      <filter id="sh3"><feDropShadow dx="0" dy="8" stdDeviation="14" floodOpacity=".5"/></filter>
    </defs>
    <ellipse cx="150" cy="138" rx="120" ry="106" fill="#E8631A" opacity=".05"/>
    <rect x="44" y="60" width="210" height="154" rx="22" fill="rgba(0,0,0,.3)" transform="translate(0,8)"/>
    <rect clipPath="url(#clb)" x="44" y="56" width="103" height="154" fill="#2A2A2A"/>
    <line x1="50" y1="88"  x2="140" y2="88"  stroke="rgba(255,255,255,.07)" strokeWidth="12" clipPath="url(#clb)"/>
    <line x1="50" y1="114" x2="140" y2="114" stroke="rgba(255,255,255,.05)" strokeWidth="9"  clipPath="url(#clb)"/>
    <line x1="50" y1="138" x2="140" y2="138" stroke="rgba(255,255,255,.04)" strokeWidth="7"  clipPath="url(#clb)"/>
    <rect clipPath="url(#clb)" x="54" y="190" width="48" height="11" rx="5.5" fill="rgba(0,0,0,.5)"/>
    <text clipPath="url(#clb)" x="57" y="199.5" fontSize="7.5" fontWeight="800" fill="rgba(255,255,255,.6)" letterSpacing="1" fontFamily="'Plus Jakarta Sans',sans-serif">BEFORE</text>
    <rect clipPath="url(#cla)" x="149" y="56" width="105" height="154" fill="#1C1C1E"/>
    <rect clipPath="url(#cla)" x="158" y="74" width="88" height="9" rx="4.5" fill="rgba(232,99,26,.25)"/>
    <rect clipPath="url(#cla)" x="158" y="89" width="68" height="7" rx="3.5" fill="rgba(232,99,26,.18)"/>
    <rect clipPath="url(#cla)" x="158" y="102" width="50" height="7" rx="3.5" fill="rgba(232,99,26,.12)"/>
    <rect clipPath="url(#cla)" x="158" y="122" width="80" height="44" rx="10" fill="rgba(232,99,26,.08)"/>
    <path d="M168 144l4 4 8-8" stroke="#E8631A" strokeWidth="2.2" strokeLinecap="round" strokeLinejoin="round" fill="none" clipPath="url(#cla)"/>
    <rect clipPath="url(#cla)" x="160" y="190" width="40" height="11" rx="5.5" fill="#E8631A" opacity=".8"/>
    <text clipPath="url(#cla)" x="163" y="199.5" fontSize="7.5" fontWeight="800" fill="white" letterSpacing="1" fontFamily="'Plus Jakarta Sans',sans-serif">AFTER</text>
    <rect clipPath="url(#clf)" x="44" y="56" width="210" height="154" rx="22" fill="none" stroke="rgba(255,255,255,.08)" strokeWidth="1.5"/>
    <rect x="146" y="56" width="4" height="154" fill="rgba(255,255,255,.15)" clipPath="url(#clf)"/>
    <circle cx="148" cy="132" r="16" fill="#1C1C1E" filter="url(#sh3)" stroke="rgba(255,255,255,.1)" strokeWidth="1"/>
    <svg x="140" y="124" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#E8631A" strokeWidth="2.6" strokeLinecap="round"><path d="M18 8l4 4-4 4M6 8l-4 4 4 4"/></svg>
    <circle cx="38" cy="78"  r="7" fill="#E8631A" opacity=".3"/>
    <circle cx="268" cy="188" r="9" fill="#E8631A" opacity=".2"/>
  </svg>
);

const SLIDES = [
  {bg:"#111111",      accent:C.orange,tag:"REAL-TIME UPDATES",title:"Your project,\nalways in view.",  body:"See exactly how far your home improvement has come — every phase, every update, live from the EMS team.",art:<IllDash/>},
  {bg:"#0F1410",      accent:C.green, tag:"PHASE TRACKING",   title:"Every step,\ncrystal clear.",      body:"Each phase has its own timeline, status, and latest update so you're never left wondering what's happening.",art:<IllPhases/>},
  {bg:"#130F0A",      accent:C.orange,tag:"BEFORE & AFTER",   title:"Watch your home\ntransform.",       body:"Drag to compare before and after photos for each completed phase and see the full transformation.",art:<IllBA/>},
];

const Onboarding = ({onDone}) => {
  const [idx,setIdx]=useState(0);
  const sl=SLIDES[idx];
  const next = () => { if(idx<SLIDES.length-1) setIdx(i=>i+1); else onDone(); };
  return (
    <div style={{minHeight:"100vh",background:sl.bg,display:"flex",flexDirection:"column",transition:"background .5s ease"}}>
      {/* EMS Mark + skip row */}
      <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"20px 24px"}}>
        <EMSMark size={36}/>
        <button className="tap" onClick={onDone} style={{color:C.ink3,fontSize:14,fontWeight:600}}>Skip</button>
      </div>
      <div key={idx} className="sc" style={{flex:1,padding:"0 20px",display:"flex",alignItems:"center",justifyContent:"center",minHeight:280}}>
        <div style={{width:"100%",maxWidth:320,height:290}}>{sl.art}</div>
      </div>
      <div key={idx+"t"} className="fu" style={{padding:"0 30px 12px"}}>
        <div style={{fontSize:11,fontWeight:800,letterSpacing:2,color:sl.accent,marginBottom:12,textTransform:"uppercase"}}>{sl.tag}</div>
        <h2 style={{fontSize:34,fontWeight:800,letterSpacing:-.8,lineHeight:1.1,whiteSpace:"pre-line",marginBottom:14,color:C.ink}}>{sl.title}</h2>
        <p style={{fontSize:16,color:C.ink2,lineHeight:1.72,letterSpacing:-.1}}>{sl.body}</p>
      </div>
      <div style={{padding:"20px 28px 52px",display:"flex",alignItems:"center",justifyContent:"space-between"}}>
        <div style={{display:"flex",gap:7}}>
          {SLIDES.map((_,i)=>(
            <div key={i} onClick={()=>setIdx(i)} style={{width:i===idx?22:7,height:7,borderRadius:100,background:sl.accent,opacity:i===idx?1:.2,transition:"all .35s cubic-bezier(.22,1,.36,1)",cursor:"pointer"}}/>
          ))}
        </div>
        <button className="tap" onClick={next} style={{background:C.orange,color:"#fff",borderRadius:16,padding:"14px 28px",fontSize:16,fontWeight:700,letterSpacing:-.2,display:"flex",alignItems:"center",gap:9}}>
          {idx===SLIDES.length-1?"Get Started":"Next"}<Ic d={D.arrow} size={16} color="#fff" sw={2.2}/>
        </button>
      </div>
    </div>
  );
};

/* ══════════════════════════════════════════════════════════════════════
   CUSTOMER WELCOME
══════════════════════════════════════════════════════════════════════ */
const CustomerWelcome = ({onTrack,onShowAdmin}) => {
  const [code,setCode]=useState(""); const [err,setErr]=useState(""); const [focused,setFocused]=useState(false);
  return (
    <div style={{minHeight:"100vh",background:"#0D0D0D",display:"flex",flexDirection:"column",position:"relative",overflow:"hidden"}}>
      <div style={{position:"fixed",inset:0,backgroundImage:"radial-gradient(rgba(255,255,255,.048) 1px,transparent 1px)",backgroundSize:"26px 26px",pointerEvents:"none",zIndex:0}}/>
      <div style={{position:"fixed",bottom:-140,left:"50%",transform:"translateX(-50%)",width:700,height:340,borderRadius:"50%",background:"radial-gradient(ellipse,rgba(232,99,26,.2) 0%,transparent 68%)",pointerEvents:"none",zIndex:0}}/>
      <div style={{position:"fixed",top:-100,right:-100,width:360,height:360,borderRadius:"50%",background:"radial-gradient(circle,rgba(232,99,26,.06) 0%,transparent 70%)",pointerEvents:"none",zIndex:0}}/>
      <div style={{position:"relative",zIndex:1,flex:1,display:"flex",flexDirection:"column",alignItems:"center",padding:"52px 24px 0"}}>
        <div className="fu" style={{marginBottom:12}}>
          <img src="https://ik.imagekit.io/6qwmct9eg/2.png" alt="EMS Home Improvements" style={{width:200,maxWidth:"75vw",display:"block",margin:"0 auto",objectFit:"contain"}}/>
        </div>
        <div className="fu1" style={{width:48,height:2,borderRadius:1,background:"linear-gradient(90deg,transparent,#E8631A,transparent)",marginBottom:36}}/>
        <div className="fu1" style={{textAlign:"center",marginBottom:36,maxWidth:440}}>
          <h1 style={{fontSize:34,fontWeight:800,color:"#F0EDE8",letterSpacing:-.7,lineHeight:1.1,marginBottom:12}}>Your project.<br/><span style={{color:C.orange}}>Live.</span></h1>
          <p style={{fontSize:15,color:C.ink2,lineHeight:1.7}}>Enter your project code to see real-time phase updates, timelines, and photos from the EMS team.</p>
        </div>
        <div className="fu2" style={{width:"100%",maxWidth:460}}>
          <div style={{fontSize:11,fontWeight:700,color:C.ink3,letterSpacing:2,textTransform:"uppercase",marginBottom:10,textAlign:"center"}}>Project Code</div>
          <div className="code-input" style={{background:"rgba(255,255,255,.05)",borderRadius:20,border:`2px solid ${err?C.red:focused?C.orange:"rgba(255,255,255,.1)"}`,padding:"8px 10px 8px 22px",display:"flex",alignItems:"center",gap:8,marginBottom:12,transition:"border-color .2s, box-shadow .2s",boxShadow:focused&&!err?`0 0 0 1px ${C.orange}, 0 0 40px rgba(232,99,26,.2)`:"none"}}>
            <div style={{width:4,height:44,borderRadius:2,flexShrink:0,background:focused||code?`linear-gradient(180deg,${C.orange},#FF8A3D)`:"rgba(255,255,255,.1)",transition:"background .2s"}}/>
            <input value={code} onChange={e=>{setCode(e.target.value.toUpperCase().replace(/[^A-Z0-9-]/g,""));setErr("");}} onKeyDown={e=>e.key==="Enter"&&onTrack(code.trim(),setErr)} onFocus={()=>setFocused(true)} onBlur={()=>setFocused(false)} placeholder="e.g. PRJ-001" style={{fontSize:30,fontWeight:800,letterSpacing:5,flex:1,color:"#F0EDE8",caretColor:C.orange,padding:"10px 0"}}/>
            {code&&<button onClick={()=>{setCode("");setErr("");}} style={{color:C.ink3,display:"flex",padding:"8px",flexShrink:0}}><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke={C.ink3} strokeWidth="2.2" strokeLinecap="round"><path d="M18 6L6 18M6 6l12 12"/></svg></button>}
          </div>
          {err&&<div className="sc" style={{background:C.redSoft,borderRadius:12,padding:"11px 16px",marginBottom:12,display:"flex",alignItems:"center",gap:8}}><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke={C.red} strokeWidth="2" strokeLinecap="round"><circle cx="12" cy="12" r="10"/><path d="M12 8v4M12 16h.01"/></svg><span style={{fontSize:14,color:C.red,fontWeight:500}}>{err}</span></div>}
          <button className="tap" onClick={()=>onTrack(code.trim(),setErr)} style={{width:"100%",background:code?`linear-gradient(135deg,${C.orange} 0%,#FF8A3D 100%)`:"rgba(255,255,255,.06)",color:code?"#fff":C.ink3,borderRadius:16,padding:"17px 24px",fontSize:17,fontWeight:800,letterSpacing:-.2,display:"flex",alignItems:"center",justifyContent:"center",gap:10,transition:"all .22s",boxShadow:code?"0 8px 36px rgba(232,99,26,.38)":"none",border:code?"none":"1px solid rgba(255,255,255,.07)"}}>
            View My Project
            <Ic d={D.arrow} size={18} color={code?"#fff":C.ink3} sw={2.2}/>
          </button>
        </div>
        <div className="fu3" style={{display:"flex",gap:10,flexWrap:"wrap",justifyContent:"center",marginTop:28,maxWidth:460,width:"100%"}}>
          {[{icon:"zap",label:"Live Updates"},{icon:"layers",label:"Phase Timeline"},{icon:"img",label:"Before & After"}].map(({icon,label})=>(
            <div key={label} className="feature-chip" style={{display:"flex",alignItems:"center",gap:7,background:"rgba(255,255,255,.04)",border:"1px solid rgba(255,255,255,.07)",borderRadius:100,padding:"8px 14px",cursor:"default",transition:"all .2s"}}>
              <Ic d={D[icon]} size={14} color={C.orange} sw={2}/>
              <span style={{fontSize:13,fontWeight:600,color:C.ink2}}>{label}</span>
            </div>
          ))}
        </div>
      </div>
      <div style={{position:"relative",zIndex:1,padding:"32px 0 40px",textAlign:"center"}}>
        <button onClick={onShowAdmin} style={{fontSize:12,color:"rgba(255,255,255,.1)",letterSpacing:.3,fontWeight:500,padding:"8px 16px"}}>Staff login</button>
      </div>
    </div>
  );
};

/* ══════════════════════════════════════════════════════════════════════
   ADMIN LOGIN
══════════════════════════════════════════════════════════════════════ */
const AdminLogin = ({onAdmin,onBack}) => {
  const [pass,setPass]=useState(""); const [err,setErr]=useState(""); const [vis,setVis]=useState(false);
  return (
    <div style={{minHeight:"100vh",background:"#0D0D0D",display:"flex",flexDirection:"column"}}>
      <NavBar title="" left={<TBtn label="Back" onPress={onBack} icon="chevL"/>}/>
      <div style={{flex:1,padding:"40px 24px",display:"flex",flexDirection:"column",alignItems:"center",justifyContent:"center"}}>
        <div className="fu" style={{width:"100%",maxWidth:400}}>
          <img src="https://ik.imagekit.io/6qwmct9eg/2.png" alt="EMS Home Improvements" style={{width:160,display:"block",margin:"0 auto 32px",objectFit:"contain"}}/>
          <h2 style={{fontSize:26,fontWeight:800,letterSpacing:-.5,textAlign:"center",marginBottom:6,color:C.ink}}>Staff Sign In</h2>
          <p style={{fontSize:15,color:C.ink2,textAlign:"center",lineHeight:1.65,marginBottom:28}}>EMS Home Improvements — staff access only.</p>
          <div style={{background:C.card,borderRadius:18,overflow:"hidden",border:`1px solid ${C.stroke}`,marginBottom:10}}>
            <div style={{padding:"14px 18px",display:"flex",alignItems:"center",gap:12}}>
              <Ic d={D.lock} size={18} color={C.ink3} sw={1.8}/>
              <input type={vis?"text":"password"} value={pass} onChange={e=>{setPass(e.target.value);setErr("");}} onKeyDown={e=>e.key==="Enter"&&onAdmin(pass,setErr)} placeholder="Password" style={{fontSize:16,flex:1}}/>
              <button onClick={()=>setVis(!vis)} style={{color:C.ink3,fontSize:13,fontWeight:600,flexShrink:0}}>{vis?"Hide":"Show"}</button>
            </div>
          </div>
          {err&&<div className="sc" style={{background:C.redSoft,borderRadius:10,padding:"10px 14px",marginBottom:12,display:"flex",alignItems:"center",gap:8}}><svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke={C.red} strokeWidth="2" strokeLinecap="round"><circle cx="12" cy="12" r="10"/><path d="M12 8v4M12 16h.01"/></svg><span style={{fontSize:14,color:C.red,fontWeight:500}}>{err}</span></div>}
          <PBtn label="Sign In" onPress={()=>onAdmin(pass,setErr)} full icon="set"/>
        </div>
      </div>
    </div>
  );
};


/* ══════════════════════════════════════════════════════════════════════
   CUSTOMER PORTAL — TABS
══════════════════════════════════════════════════════════════════════ */
const TabHome = ({project}) => {
  const p=pct(project.phases); const dl=dLeft(project.end);
  const done=project.phases.filter(ph=>ph.status==="done").length;
  const active=project.phases.find(ph=>ph.status==="active");
  return (
    <div style={{padding:"16px 20px 20px"}}>
      {/* Hero */}
      <div className="fu" style={{background:"#0D0D0D",borderRadius:24,padding:"24px 22px",marginBottom:14,position:"relative",overflow:"hidden",border:`1px solid ${C.stroke}`}}>
        <div style={{position:"absolute",bottom:-40,right:-40,width:160,height:160,borderRadius:"50%",background:"rgba(232,99,26,.1)",filter:"blur(30px)",pointerEvents:"none"}}/>
        <div style={{position:"absolute",top:-20,left:-20,width:100,height:100,borderRadius:"50%",background:"rgba(232,99,26,.05)",filter:"blur(20px)",pointerEvents:"none"}}/>
        <div style={{position:"relative"}}>
          <div style={{fontSize:11,color:C.ink3,fontWeight:600,letterSpacing:.5,marginBottom:14,textTransform:"uppercase"}}>Project {project.id}</div>
          <div style={{display:"flex",alignItems:"center",gap:18}}>
            <div style={{position:"relative",width:88,height:88,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
              <Ring p={p} size={88} sw={8} color={C.orange} track="rgba(255,255,255,.08)"/>
              <div style={{position:"absolute",textAlign:"center"}}>
                <div style={{fontSize:22,fontWeight:800,color:C.ink,lineHeight:1}}>{p}%</div>
                <div style={{fontSize:9,color:C.ink3,fontWeight:700,marginTop:2,letterSpacing:.5}}>DONE</div>
              </div>
            </div>
            <div style={{flex:1,minWidth:0}}>
              <div style={{fontSize:20,fontWeight:800,color:C.ink,letterSpacing:-.4,lineHeight:1.15,marginBottom:6}}>{project.name}</div>
              <div style={{display:"flex",alignItems:"center",gap:6,marginBottom:4}}><Ic d={D.house} size={12} color={C.ink3} sw={1.8}/><span style={{fontSize:13,color:C.ink3,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{project.address}</span></div>
              <div style={{fontSize:12,color:C.ink3}}>{done} of {project.phases.length} phases complete</div>
            </div>
          </div>
        </div>
      </div>

      {/* Stats */}
      <div className="fu1" style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",gap:10,marginBottom:14}}>
        {[
          {icon:"clock",val:Math.abs(dl),label:dl>=0?"Days Left":"Overrun",c:dl<0?C.red:C.orange},
          {icon:"check",val:done,         label:"Complete",  c:C.green},
          {icon:"zap",  val:project.phases.length-done,label:"Remaining",c:C.amber},
        ].map(({icon,val,label,c})=>(
          <div key={label} style={{background:C.card,borderRadius:16,padding:"14px 8px",textAlign:"center",border:`1px solid ${C.stroke}`}}>
            <div style={{display:"flex",justifyContent:"center",marginBottom:8}}><Ic d={D[icon]} size={17} color={c} sw={1.8}/></div>
            <div style={{fontSize:26,fontWeight:800,letterSpacing:-.5,color:c}}>{val}</div>
            <div style={{fontSize:11,color:C.ink3,marginTop:3,fontWeight:600}}>{label}</div>
          </div>
        ))}
      </div>

      {/* Active phase */}
      {active && (
        <div className="fu2" style={{marginBottom:14}}>
          <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px",marginBottom:8}}>Currently Active</div>
          <div style={{background:C.card,borderRadius:18,padding:"18px 20px",border:`1px solid ${C.orange}30`}}>
            <div style={{display:"flex",alignItems:"center",gap:14}}>
              <div style={{width:46,height:46,borderRadius:14,background:C.orangeSoft,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}><Ic d={D.zap} size={22} color={C.orange} sw={2}/></div>
              <div style={{flex:1}}>
                <div style={{fontSize:16,fontWeight:700,color:C.ink,letterSpacing:-.2,marginBottom:3}}>{active.name}</div>
                <div style={{fontSize:13,color:C.amber,fontWeight:500,marginBottom:active.note?5:0}}>{fmtS(active.start)} – {fmtS(active.end)}</div>
                {active.note && <div style={{fontSize:13,color:C.ink2,lineHeight:1.55}}>{active.note}</div>}
              </div>
            </div>
          </div>
        </div>
      )}

      {project.description && (
        <div className="fu3">
          <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px",marginBottom:8}}>About This Project</div>
          <div style={{background:C.card,borderRadius:16,padding:"16px 18px",border:`1px solid ${C.stroke}`}}>
            <p style={{fontSize:15,color:C.ink2,lineHeight:1.72,letterSpacing:-.1}}>{project.description}</p>
          </div>
        </div>
      )}
    </div>
  );
};

const TabJob = ({project,onPhase}) => {
  const p=pct(project.phases);
  return (
    <div style={{padding:"16px 20px 20px"}}>
      <div className="fu" style={{background:C.card,borderRadius:18,overflow:"hidden",border:`1px solid ${C.stroke}`,marginBottom:14}}>
        <div style={{padding:"16px 18px 14px"}}>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginBottom:10}}>
            <span style={{fontSize:15,fontWeight:700,letterSpacing:-.2,color:C.ink}}>Project Timeline</span>
            <span style={{fontSize:14,color:C.orange,fontWeight:700}}>{p}% done</span>
          </div>
          <div style={{background:C.fill,borderRadius:8,height:5,overflow:"hidden",marginBottom:10}}>
            <div style={{height:"100%",width:`${p}%`,background:`linear-gradient(90deg,${C.orange},#FF9F0A)`,borderRadius:8,transition:"width .7s cubic-bezier(.22,1,.36,1)"}}/>
          </div>
          <div style={{display:"flex",justifyContent:"space-between"}}>
            <span style={{fontSize:12,color:C.ink3,fontWeight:500}}>{fmtS(project.start)}</span>
            <span style={{fontSize:12,color:C.ink3,fontWeight:500}}>{fmtS(project.end)}</span>
          </div>
        </div>
        <div style={{height:1,background:C.stroke}}/>
        {project.phases.length===0 ? (
          <div style={{padding:"40px 24px",textAlign:"center",color:C.ink3}}>
            <div style={{fontSize:14}}>No phases have been added yet. Check back soon.</div>
          </div>
        ) : project.phases.map((ph,i)=>{
          const last=i===project.phases.length-1; const s=ST[ph.status];
          return (
            <div key={ph.id} className="hov" onClick={()=>onPhase(ph)} style={{display:"flex",cursor:"pointer"}}>
              <div style={{width:54,display:"flex",flexDirection:"column",alignItems:"center",padding:"14px 0"}}>
                <div style={{width:30,height:30,borderRadius:"50%",background:ph.status==="done"?C.green:ph.status==="active"?C.orange:C.fill2,border:`2px solid ${ph.status==="done"?C.green:ph.status==="active"?C.orange:C.strokeMid}`,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0,boxShadow:ph.status==="active"?`0 0 0 5px ${C.orangeSoft}`:"none"}}>
                  {ph.status==="done"?<Ic d={D.check} size={13} color="#fff" sw={2.5}/>:<span style={{fontSize:11,fontWeight:700,color:ph.status==="active"?C.orange:C.ink3}}>{i+1}</span>}
                </div>
                {!last && <div style={{width:2,flex:1,marginTop:4,borderRadius:2,background:ph.status==="done"?C.green:C.fill2}}/>}
              </div>
              <div style={{flex:1,padding:"14px 16px 14px 0",borderBottom:last?"none":`1px solid ${C.stroke}`,display:"flex",alignItems:"center",justifyContent:"space-between",gap:10}}>
                <div style={{flex:1,minWidth:0}}>
                  <div style={{fontSize:15,fontWeight:ph.status==="active"?700:500,letterSpacing:-.2,color:C.ink,marginBottom:3}}>{ph.name}</div>
                  <div style={{fontSize:12,color:C.ink3,fontWeight:500,marginBottom:ph.status==="active"&&ph.note?4:0}}>{fmtS(ph.start)} – {fmtS(ph.end)}</div>
                  {ph.status==="active"&&ph.note&&<div style={{fontSize:12,color:s.color,fontWeight:500,lineHeight:1.4,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap",maxWidth:180}}>{ph.note}</div>}
                </div>
                <div style={{display:"flex",alignItems:"center",gap:8,flexShrink:0}}>
                  <Pill status={ph.status} sm/><Ic d={D.chevR} size={15} color={C.ink3} sw={2}/>
                </div>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
};

const TabUpdates = ({project}) => {
  const notes=project.phases.filter(ph=>ph.note).map(ph=>({phase:ph.name,note:ph.note,status:ph.status,end:ph.end}));
  return (
    <div style={{padding:"16px 20px 20px"}}>
      {notes.length===0 ? (
        <div style={{textAlign:"center",padding:"72px 0",color:C.ink3}}>
          <div style={{width:68,height:68,borderRadius:20,background:C.fill,margin:"0 auto 18px",display:"flex",alignItems:"center",justifyContent:"center"}}><Ic d={D.msg} size={30} color={C.ink3} sw={1.5}/></div>
          <div style={{fontSize:17,fontWeight:700,letterSpacing:-.3,marginBottom:6,color:C.ink}}>No updates yet</div>
          <div style={{fontSize:14,lineHeight:1.65}}>The EMS team will post updates here<br/>as work progresses on your project.</div>
        </div>
      ) : (
        <div className="fu">
          <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px",marginBottom:10}}>From the EMS team</div>
          <div style={{display:"flex",flexDirection:"column",gap:10}}>
            {[...notes].reverse().map((n,i)=>{
              const s=ST[n.status];
              return (
                <div key={i} style={{background:C.card,borderRadius:18,overflow:"hidden",border:`1px solid ${C.stroke}`}}>
                  <div style={{padding:"13px 18px",borderBottom:`1px solid ${C.stroke}`,display:"flex",alignItems:"center",justifyContent:"space-between"}}>
                    <div style={{display:"flex",alignItems:"center",gap:10}}>
                      <div style={{width:34,height:34,borderRadius:10,background:s.bg,display:"flex",alignItems:"center",justifyContent:"center"}}>
                        {n.status==="done"   &&<Ic d={D.check} size={16} color={s.color} sw={2.2}/>}
                        {n.status==="active" &&<Ic d={D.zap}   size={16} color={s.color} sw={2}/>}
                        {n.status==="pending"&&<Ic d={D.clock}  size={16} color={s.color} sw={1.8}/>}
                      </div>
                      <div><div style={{fontSize:14,fontWeight:700,color:C.ink,letterSpacing:-.2}}>{n.phase}</div><Pill status={n.status} sm/></div>
                    </div>
                    <div style={{fontSize:12,color:C.ink3,fontWeight:500}}>{fmtS(n.end)}</div>
                  </div>
                  <div style={{padding:"14px 18px",borderLeft:`4px solid ${C.orange}`}}>
                    <p style={{fontSize:15,color:C.ink,lineHeight:1.72}}>{n.note}</p>
                  </div>
                </div>
              );
            })}
          </div>
        </div>
      )}
    </div>
  );
};

const TABS = [
  {id:"home",   label:"Home",       icon:"house"},
  {id:"job",    label:"Current Job",icon:"layers"},
  {id:"updates",label:"Updates",    icon:"msg"},
];

const CustomerPortal = ({project,onPhase,onBack}) => {
  const [tab,setTab]=useState("home");
  const updates=project.phases.filter(ph=>ph.note).length;
  return (
    <div style={{minHeight:"100vh",background:C.bg,display:"flex",flexDirection:"column"}}>
      <NavBar left={<TBtn label="Back" onPress={onBack} icon="chevL"/>} title={project.name}/>
      <div style={{flex:1,overflowY:"auto",paddingBottom:88}}>
        <div key={tab} className="ti">
          {tab==="home"    && <TabHome    project={project}/>}
          {tab==="job"     && <TabJob     project={project} onPhase={onPhase}/>}
          {tab==="updates" && <TabUpdates project={project}/>}
        </div>
      </div>
      {/* Tab Bar */}
      <div style={{position:"fixed",bottom:0,left:0,right:0,zIndex:60,background:"rgba(17,17,17,.95)",backdropFilter:"blur(20px) saturate(180%)",WebkitBackdropFilter:"blur(20px) saturate(180%)",borderTop:`1px solid ${C.stroke}`,paddingBottom:"env(safe-area-inset-bottom,0px)"}}>
        <div style={{display:"grid",gridTemplateColumns:"repeat(3,1fr)",padding:"6px 0 2px"}}>
          {TABS.map(t=>{
            const active=tab===t.id; const badge=t.id==="updates"&&updates>0;
            return (
              <button key={t.id} onClick={()=>setTab(t.id)} style={{display:"flex",flexDirection:"column",alignItems:"center",gap:3,padding:"8px 0 6px",opacity:active?1:.38}}>
                <div style={{position:"relative"}}>
                  <Ic d={D[t.icon]} size={24} color={active?C.orange:C.ink2} sw={active?2.2:1.8}/>
                  {badge && <span style={{position:"absolute",top:-3,right:-5,width:8,height:8,borderRadius:"50%",background:C.red,border:`1.5px solid ${C.bg}`}}/>}
                </div>
                <span style={{fontSize:10,fontWeight:active?700:500,color:active?C.orange:C.ink2}}>{t.label}</span>
                {active && <div style={{width:18,height:3,borderRadius:2,background:C.orange,marginTop:1}}/>}
              </button>
            );
          })}
        </div>
      </div>
    </div>
  );
};

const PhaseDetail = ({phase,onBack}) => {
  const s=ST[phase.status]; const hasBoth=phase.before?.length&&phase.after?.length; const hasAny=phase.before?.length||phase.after?.length;
  return (
    <div style={{minHeight:"100vh",background:C.bg}}>
      <NavBar left={<TBtn label="Back" onPress={onBack} icon="chevL"/>} title={phase.name}/>
      <div style={{padding:"16px 20px 80px"}} className="sl">
        <div style={{background:C.card,borderRadius:18,padding:"18px 20px",marginBottom:14,display:"flex",alignItems:"center",gap:16,border:`1px solid ${s.color}28`}}>
          <div style={{width:48,height:48,borderRadius:14,background:s.bg,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
            {phase.status==="done"   &&<Ic d={D.check} size={22} color={C.green} sw={2.2}/>}
            {phase.status==="active" &&<Ic d={D.zap}   size={22} color={C.amber} sw={2}/>}
            {phase.status==="pending"&&<Ic d={D.clock}  size={22} color={C.ink3}  sw={1.8}/>}
          </div>
          <div><Pill status={phase.status}/><div style={{fontSize:13,color:s.color,marginTop:6,fontWeight:500}}>{fmt(phase.start)} → {fmt(phase.end)}</div></div>
        </div>
        {phase.description && <CardShell header="About This Phase" margin="0 0 14px"><div style={{padding:"16px 18px"}}><p style={{fontSize:15,color:C.ink2,lineHeight:1.72}}>{phase.description}</p></div></CardShell>}
        {phase.note && (
          <div style={{marginBottom:14}}>
            <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px",marginBottom:8}}>Latest Update</div>
            <div style={{background:C.card,borderRadius:16,padding:"16px 18px",borderLeft:`4px solid ${C.orange}`,border:`1px solid ${C.stroke}`}}>
              <div style={{display:"flex",alignItems:"center",gap:7,marginBottom:8}}><Ic d={D.zap} size={13} color={C.orange} sw={2}/><span style={{fontSize:11,fontWeight:700,color:C.orange,letterSpacing:.5,textTransform:"uppercase"}}>From the EMS team</span></div>
              <p style={{fontSize:15,color:C.ink,lineHeight:1.72}}>{phase.note}</p>
            </div>
          </div>
        )}
        {hasBoth && (<div style={{marginBottom:14}}><div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase",padding:"0 4px",marginBottom:8}}>Before & After — Drag to Compare</div><BASlider before={phase.before[0]} after={phase.after[0]}/></div>)}
        {!hasBoth&&hasAny && (<CardShell header={phase.before?.length?"Before Photos":"After Photos"} margin="0 0 14px"><div style={{padding:"12px 16px",display:"flex",gap:8,flexWrap:"wrap"}}>{[...(phase.before||[]),...(phase.after||[])].map((src,i)=><img key={i} src={src} alt="" style={{width:100,height:76,objectFit:"cover",borderRadius:10,border:`1px solid ${C.stroke}`}} onError={e=>e.target.style.opacity=".15"}/>)}</div></CardShell>)}
        {!phase.note&&!hasAny&&phase.status==="pending" && (
          <div style={{textAlign:"center",padding:"56px 0",color:C.ink3}}>
            <div style={{width:64,height:64,borderRadius:18,background:C.fill,margin:"0 auto 16px",display:"flex",alignItems:"center",justifyContent:"center"}}><Ic d={D.clock} size={28} color={C.ink3} sw={1.5}/></div>
            <div style={{fontSize:17,fontWeight:700,letterSpacing:-.3,marginBottom:6,color:C.ink}}>Not started yet</div>
            <div style={{fontSize:14,lineHeight:1.65}}>Updates and photos will appear<br/>once this phase begins.</div>
          </div>
        )}
      </div>
    </div>
  );
};

/* ══════════════════════════════════════════════════════════════════════
   ADMIN SCREENS
══════════════════════════════════════════════════════════════════════ */
const AdminHome = ({data,setData,onProject,onSettings,onLogout}) => {
  const [showNew,setShowNew]=useState(false);
  const [f,setF]=useState({name:"",address:"",description:"",start:"",end:""});
  const upd=(k,v)=>setF(p=>({...p,[k]:v}));
  const nextId=`PRJ-${String(data.projects.length+1).padStart(3,"0")}`;
  const create=()=>{
    if(!f.name.trim())return;
    const np={id:nextId,...f,phases:[]};
    const nd={...data,projects:[...data.projects,np]};
    setData(nd);saveData(nd);setShowNew(false);setF({name:"",address:"",description:"",start:"",end:""});onProject(np.id);
  };
  return (
    <div style={{minHeight:"100vh",background:C.bg}}>
      <NavBar title="EMS Admin" large right={
        <div style={{display:"flex",gap:16,alignItems:"center"}}>
          <button className="tap" onClick={onSettings}><Ic d={D.set} size={20} color={C.ink3} sw={1.8}/></button>
          <TBtn label="Sign Out" onPress={onLogout} icon="out" color={C.ink3}/>
        </div>
      }/>
      <div style={{padding:"8px 20px 80px"}}>
        <div className="fu" style={{display:"inline-flex",alignItems:"center",gap:8,background:C.orangeSoft,border:`1px solid ${C.orangeMid}`,borderRadius:10,padding:"8px 14px",marginBottom:20}}>
          <div style={{width:6,height:6,borderRadius:"50%",background:C.orange}}/><span style={{fontSize:13,color:C.orange,fontWeight:700}}>Admin Mode — EMS Home Improvements</span>
        </div>
        <div className="fu1">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"0 4px",marginBottom:10}}>
            <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase"}}>Client Projects ({data.projects.length})</div>
            <button className="tap" onClick={()=>setShowNew(!showNew)} style={{display:"flex",alignItems:"center",gap:5,color:C.orange,fontSize:14,fontWeight:700}}><Ic d={D.plus} size={16} color={C.orange} sw={2.5}/>New Project</button>
          </div>
          {showNew && (
            <div className="sc" style={{background:C.card,borderRadius:18,marginBottom:12,overflow:"hidden",border:`1px solid ${C.stroke}`,boxShadow:"0 8px 40px rgba(0,0,0,.5)"}}>
              <div style={{padding:"14px 18px",borderBottom:`1px solid ${C.stroke}`,display:"flex",alignItems:"center",justifyContent:"space-between"}}>
                <div style={{display:"flex",alignItems:"center",gap:10}}><Ic d={D.house} size={18} color={C.orange} sw={1.8}/><span style={{fontSize:16,fontWeight:700,color:C.ink}}>New Project</span></div>
                <span style={{fontSize:13,color:C.ink3}}>Code: <strong style={{color:C.orange}}>{nextId}</strong></span>
              </div>
              <Field label="Client / Property Name" value={f.name}        onChange={v=>upd("name",v)}        placeholder="e.g. Smith Kitchen Renovation"/>
              <Field label="Address"                value={f.address}     onChange={v=>upd("address",v)}     placeholder="Full property address"/>
              <Field label="Project Description"    value={f.description} onChange={v=>upd("description",v)} placeholder="Brief overview of the work…" multi/>
              <Field label="Start Date"             value={f.start}       onChange={v=>upd("start",v)}       type="date"/>
              <Field label="Completion Date"        value={f.end}         onChange={v=>upd("end",v)}         type="date" last/>
              <div style={{display:"flex",gap:10,padding:"14px 16px"}}>
                <button className="tap" onClick={()=>setShowNew(false)} style={{flex:1,background:C.fill,color:C.ink,borderRadius:13,padding:"14px",fontSize:15,fontWeight:700}}>Cancel</button>
                <button className="tap" onClick={create}                style={{flex:1,background:C.orange,color:"#fff",borderRadius:13,padding:"14px",fontSize:15,fontWeight:700}}>Create Project</button>
              </div>
            </div>
          )}
          <div style={{background:C.card,borderRadius:18,overflow:"hidden",border:`1px solid ${C.stroke}`}}>
            {data.projects.length===0 ? (
              <div style={{padding:"64px 24px",textAlign:"center"}}>
                <div style={{width:64,height:64,borderRadius:20,background:C.orangeSoft,margin:"0 auto 18px",display:"flex",alignItems:"center",justifyContent:"center"}}><Ic d={D.house} size={28} color={C.orange} sw={1.6}/></div>
                <div style={{fontSize:20,fontWeight:800,letterSpacing:-.4,marginBottom:8,color:C.ink}}>No projects yet</div>
                <div style={{fontSize:15,color:C.ink2,lineHeight:1.65,marginBottom:24}}>Create your first project to start sharing live progress with your clients.</div>
                <button className="tap" onClick={()=>setShowNew(true)} style={{background:C.orange,color:"#fff",borderRadius:14,padding:"14px 28px",fontSize:16,fontWeight:700}}>Create First Project</button>
              </div>
            ) : data.projects.map((p,i)=>(
              <LRow key={p.id} icon="house" iconBg={C.orange} label={p.name} sub={`${p.id} · ${pct(p.phases)}% complete · ${p.phases.length} phase${p.phases.length!==1?"s":""}`} last={i===data.projects.length-1} onPress={()=>onProject(p.id)} chevron/>
            ))}
          </div>
        </div>
      </div>
    </div>
  );
};

const AdminSettings = ({data,setData,onBack}) => {
  const [passMode,setPassMode]=useState(false);
  const [oldP,setOldP]=useState(""); const [newP,setNewP]=useState(""); const [confP,setConfP]=useState("");
  const [passErr,setPassErr]=useState(""); const [toast,setToast]=useState("");
  const changePass = () => {
    if(oldP!==data.adminPass){setPassErr("Current password is incorrect.");return;}
    if(newP.length<6){setPassErr("New password must be at least 6 characters.");return;}
    if(newP!==confP){setPassErr("Passwords don't match.");return;}
    const nd={...data,adminPass:newP}; setData(nd); saveData(nd);
    setPassMode(false);setOldP("");setNewP("");setConfP("");setPassErr("");setToast("Password updated");
  };
  return (
    <div style={{minHeight:"100vh",background:C.bg}}>
      {toast && <Toast msg={toast} onClose={()=>setToast("")}/>}
      <NavBar title="Settings" left={<TBtn label="Back" onPress={onBack} icon="chevL"/>}/>
      <div style={{padding:"16px 20px 80px"}}>
        <CardShell header="Security" margin="0 0 20px">
          {passMode ? (
            <>
              <Field label="Current Password" value={oldP} onChange={v=>{setOldP(v);setPassErr("");}} type="password"/>
              <Field label="New Password"     value={newP} onChange={v=>{setNewP(v);setPassErr("");}} type="password" hint="Minimum 6 characters"/>
              <Field label="Confirm Password" value={confP} onChange={v=>{setConfP(v);setPassErr("");}} type="password" last/>
              {passErr && <div style={{padding:"0 16px 12px",color:C.red,fontSize:13,fontWeight:500}}>{passErr}</div>}
              <div style={{display:"flex",gap:10,padding:"14px 16px"}}>
                <button className="tap" onClick={()=>{setPassMode(false);setOldP("");setNewP("");setConfP("");setPassErr("");}} style={{flex:1,background:C.fill,color:C.ink,borderRadius:13,padding:"13px",fontSize:15,fontWeight:700}}>Cancel</button>
                <button className="tap" onClick={changePass} style={{flex:1,background:C.orange,color:"#fff",borderRadius:13,padding:"13px",fontSize:15,fontWeight:700}}>Update</button>
              </div>
            </>
          ) : (
            <LRow icon="key" iconBg={C.orange} label="Change Admin Password" sub="Update your staff login password" onPress={()=>setPassMode(true)} chevron last/>
          )}
        </CardShell>
        <CardShell header="About" margin="0 0 20px">
          <LRow icon="house" iconBg={C.orange} label="EMS Home Improvements" sub="Client project portal" value="v1.0" last/>
        </CardShell>
      </div>
    </div>
  );
};

const AdminProject = ({project,data,setData,onBack,onPhaseEdit}) => {
  const [editing,setEditing]=useState(false);
  const [f,setF]=useState({name:project.name,address:project.address,description:project.description,start:project.start,end:project.end});
  const upd=(k,v)=>setF(p=>({...p,[k]:v}));
  const p=pct(project.phases);
  const [toast,setToast]=useState("");
  const commit=u=>{const nd={...data,projects:data.projects.map(pr=>pr.id===project.id?u:pr)};setData(nd);saveData(nd);};
  const saveInfo=()=>{commit({...project,...f});setEditing(false);setToast("Saved");};
  const del=()=>{ if(!window.confirm(`Delete "${project.name}"?`))return; const nd={...data,projects:data.projects.filter(pr=>pr.id!==project.id)};setData(nd);saveData(nd);onBack(); };
  const quickStatus=(phId,status)=>commit({...project,phases:project.phases.map(ph=>ph.id===phId?{...ph,status}:ph)});
  const copy=()=>{ navigator.clipboard?.writeText(project.id).catch(()=>{}); setToast("Code copied!"); };
  return (
    <div style={{minHeight:"100vh",background:C.bg}}>
      {toast && <Toast msg={toast} onClose={()=>setToast("")}/>}
      <NavBar left={<TBtn label="Back" onPress={onBack} icon="chevL"/>} title={project.name} right={<TBtn label={editing?"Done":"Edit"} onPress={()=>setEditing(!editing)} bold={editing}/>}/>
      <div style={{padding:"16px 20px 80px"}}>
        {editing && (
          <div className="sc" style={{background:C.card,borderRadius:18,marginBottom:14,overflow:"hidden",border:`1px solid ${C.stroke}`,boxShadow:"0 8px 40px rgba(0,0,0,.5)"}}>
            <Field label="Name" value={f.name} onChange={v=>upd("name",v)}/><Field label="Address" value={f.address} onChange={v=>upd("address",v)}/><Field label="Description" value={f.description} onChange={v=>upd("description",v)} multi/><Field label="Start Date" value={f.start} onChange={v=>upd("start",v)} type="date"/><Field label="End Date" value={f.end} onChange={v=>upd("end",v)} type="date" last/>
            <div style={{display:"flex",gap:10,padding:"14px 16px"}}>
              <button className="tap" onClick={()=>setEditing(false)} style={{flex:1,background:C.fill,color:C.ink,borderRadius:13,padding:"14px",fontSize:15,fontWeight:700}}>Cancel</button>
              <button className="tap" onClick={saveInfo}              style={{flex:1,background:C.orange,color:"#fff",borderRadius:13,padding:"14px",fontSize:15,fontWeight:700}}>Save</button>
            </div>
          </div>
        )}
        {/* Hero */}
        <div className="fu" style={{background:"#0D0D0D",borderRadius:22,padding:"20px 22px",marginBottom:14,display:"flex",alignItems:"center",gap:18,position:"relative",overflow:"hidden",border:`1px solid ${C.stroke}`}}>
          <div style={{position:"absolute",bottom:-30,right:-30,width:120,height:120,borderRadius:"50%",background:"rgba(232,99,26,.1)",filter:"blur(20px)",pointerEvents:"none"}}/>
          <div style={{position:"relative",width:68,height:68,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
            <Ring p={p} size={68} sw={6} color={C.orange} track="rgba(255,255,255,.08)"/>
            <div style={{position:"absolute"}}><span style={{fontSize:16,fontWeight:800,color:C.ink}}>{p}%</span></div>
          </div>
          <div style={{position:"relative"}}>
            <div style={{fontSize:18,fontWeight:800,color:C.ink,letterSpacing:-.4,marginBottom:3}}>{project.name}</div>
            <div style={{fontSize:13,color:C.ink2,marginBottom:3}}>{project.address}</div>
            <div style={{fontSize:12,color:C.ink3}}>{fmt(project.start)} – {fmt(project.end)}</div>
          </div>
        </div>
        {/* Share code */}
        <div className="fu1" style={{background:C.card,borderRadius:16,padding:"16px 18px",marginBottom:14,display:"flex",alignItems:"center",justifyContent:"space-between",border:`1px solid ${C.stroke}`}}>
          <div>
            <div style={{fontSize:11,fontWeight:700,color:C.ink3,letterSpacing:.5,textTransform:"uppercase",marginBottom:4}}>Share with Client</div>
            <div style={{fontSize:24,fontWeight:800,color:C.orange,letterSpacing:2}}>{project.id}</div>
            <div style={{fontSize:12,color:C.ink3,marginTop:2}}>Give this code to your client to access their portal</div>
          </div>
          <button className="tap" onClick={copy} style={{display:"flex",alignItems:"center",gap:7,background:C.orangeSoft,color:C.orange,borderRadius:12,padding:"10px 16px",fontSize:14,fontWeight:700,flexShrink:0}}>
            <Ic d={D.copy} size={15} color={C.orange} sw={1.8}/>Copy
          </button>
        </div>
        {/* Phases */}
        <div className="fu2">
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",padding:"0 4px",marginBottom:10}}>
            <div style={{fontSize:11,fontWeight:700,letterSpacing:.8,color:C.ink3,textTransform:"uppercase"}}>Phases ({project.phases.length})</div>
            <button className="tap" onClick={()=>onPhaseEdit(null)} style={{display:"flex",alignItems:"center",gap:5,color:C.orange,fontSize:14,fontWeight:700}}><Ic d={D.plus} size={15} color={C.orange} sw={2.5}/>Add Phase</button>
          </div>
          {project.phases.length===0 ? (
            <div style={{background:C.card,borderRadius:18,padding:"44px 24px",textAlign:"center",border:`1px solid ${C.stroke}`}}>
              <div style={{width:56,height:56,borderRadius:16,background:C.fill,margin:"0 auto 14px",display:"flex",alignItems:"center",justifyContent:"center"}}><Ic d={D.layers} size={24} color={C.ink3} sw={1.6}/></div>
              <div style={{fontSize:16,fontWeight:700,marginBottom:6,color:C.ink}}>No phases yet</div>
              <div style={{fontSize:14,color:C.ink3,marginBottom:18,lineHeight:1.6}}>Add phases to break the project into trackable steps for your client.</div>
              <button className="tap" onClick={()=>onPhaseEdit(null)} style={{background:C.orange,color:"#fff",borderRadius:12,padding:"12px 22px",fontSize:14,fontWeight:700}}>Add First Phase</button>
            </div>
          ) : (
            <div style={{background:C.card,borderRadius:18,overflow:"hidden",border:`1px solid ${C.stroke}`}}>
              {project.phases.map((ph,i)=>(
                <div key={ph.id} style={{display:"flex",alignItems:"center",gap:10,padding:"11px 14px",borderBottom:i===project.phases.length-1?"none":`1px solid ${C.stroke}`}}>
                  <div style={{width:30,height:30,borderRadius:"50%",background:ph.status==="done"?C.green:ph.status==="active"?C.orange:C.fill2,display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>
                    {ph.status==="done"?<Ic d={D.check} size={13} color="#fff" sw={2.5}/>:<span style={{fontSize:11,fontWeight:700,color:ph.status==="active"?C.bg:C.ink3}}>{i+1}</span>}
                  </div>
                  <div style={{flex:1,minWidth:0}}>
                    <div style={{fontSize:14,fontWeight:600,color:C.ink,letterSpacing:-.2,overflow:"hidden",textOverflow:"ellipsis",whiteSpace:"nowrap"}}>{ph.name}</div>
                    <div style={{fontSize:12,color:C.ink3,marginTop:1}}>{fmtS(ph.start)} – {fmtS(ph.end)}</div>
                  </div>
                  <select value={ph.status} onChange={e=>quickStatus(ph.id,e.target.value)} style={{background:C.fill,borderRadius:9,padding:"5px 8px",fontSize:12,fontWeight:600,flexShrink:0,maxWidth:100,color:C.ink}}>
                    <option value="pending">Upcoming</option><option value="active">Active</option><option value="done">Done</option>
                  </select>
                  <button className="tap" onClick={()=>onPhaseEdit(ph.id)} style={{color:C.orange,fontSize:13,fontWeight:700,flexShrink:0}}>Edit</button>
                </div>
              ))}
            </div>
          )}
        </div>
        <div className="fu3" style={{marginTop:28}}>
          <CardShell><LRow label="Delete Project" red onPress={del} last icon="trash"/></CardShell>
        </div>
      </div>
    </div>
  );
};

const PhaseEditor = ({phase,projectId,data,setData,onBack}) => {
  const isNew=!phase;
  const [f,setF]=useState(phase?{...phase}:{name:"",description:"",status:"pending",start:"",end:"",note:"",before:[],after:[]});
  const upd=(k,v)=>setF(p=>({...p,[k]:v}));
  const project=data.projects.find(p=>p.id===projectId);
  const localSave=()=>{
    if(!f.name.trim())return;
    const ph=isNew?{...f,id:uid()}:f;
    const phases=isNew?[...project.phases,ph]:project.phases.map(p=>p.id===ph.id?ph:p);
    const nd={...data,projects:data.projects.map(p=>p.id===projectId?{...project,phases}:p)};
    setData(nd);saveData(nd);onBack();
  };
  const localDel=()=>{
    if(!window.confirm("Delete this phase?"))return;
    const phases=project.phases.filter(p=>p.id!==f.id);
    const nd={...data,projects:data.projects.map(p=>p.id===projectId?{...project,phases}:p)};
    setData(nd);saveData(nd);onBack();
  };
  return (
    <div style={{minHeight:"100vh",background:C.bg}}>
      <NavBar title={isNew?"New Phase":"Edit Phase"} left={<TBtn label="Cancel" onPress={onBack}/>} right={<TBtn label="Save" onPress={localSave} bold/>}/>
      <div style={{padding:"16px 20px 80px"}} className="sl">
        <CardShell header="Phase Details" margin="0 0 14px">
          <Field label="Phase Name" value={f.name} onChange={v=>upd("name",v)} placeholder="e.g. Kitchen Unit Installation"/>
          <div style={{padding:"13px 16px",borderBottom:`1px solid ${C.stroke}`}}>
            <div style={{fontSize:11,fontWeight:700,color:C.ink3,letterSpacing:.4,marginBottom:10,textTransform:"uppercase"}}>Status</div>
            <div style={{display:"flex",gap:8}}>
              {[["pending","Upcoming",C.ink3],["active","In Progress",C.amber],["done","Complete",C.green]].map(([val,lbl,col])=>(
                <button key={val} className="tap" onClick={()=>upd("status",val)} style={{flex:1,padding:"11px 4px",borderRadius:13,fontSize:13,fontWeight:700,background:f.status===val?col:C.fill,color:f.status===val?"#fff":C.ink3,border:`1px solid ${f.status===val?col:C.stroke}`,transition:"all .15s"}}>{lbl}</button>
              ))}
            </div>
          </div>
          <Field label="Start Date" value={f.start} onChange={v=>upd("start",v)} type="date"/>
          <Field label="End Date"   value={f.end}   onChange={v=>upd("end",v)}   type="date" last/>
        </CardShell>
        <CardShell header="Description" margin="0 0 14px">
          <div style={{padding:"13px 16px"}}><textarea value={f.description} onChange={e=>upd("description",e.target.value)} placeholder="What work is carried out in this phase…" style={{fontSize:15,lineHeight:1.7,minHeight:88,width:"100%",border:"none",outline:"none",background:"transparent",color:C.ink}}/></div>
        </CardShell>
        <CardShell header="Client Update Note" margin="0 0 14px" footer="This note appears on the client's Updates tab and phase detail page.">
          <div style={{padding:"13px 18px",borderLeft:`4px solid ${C.orange}`}}>
            <div style={{fontSize:11,fontWeight:700,color:C.orange,letterSpacing:.5,marginBottom:8,textTransform:"uppercase"}}>Visible to your client</div>
            <textarea value={f.note} onChange={e=>upd("note",e.target.value)} placeholder="Share what's happening, what was found, or what's coming next…" style={{fontSize:15,lineHeight:1.65,minHeight:80,width:"100%",border:"none",outline:"none",background:"transparent",color:C.ink}}/>
          </div>
        </CardShell>
        <CardShell header="Before & After Photos" margin="0 0 14px" footer="When both before and after are added, clients get a drag-to-compare slider.">
          <div style={{borderBottom:`1px solid ${C.stroke}`}}><PhotoMgr label="Before" photos={f.before||[]} onChange={v=>upd("before",v)}/></div>
          <PhotoMgr label="After" photos={f.after||[]} onChange={v=>upd("after",v)}/>
        </CardShell>
        {!isNew && <CardShell><LRow label="Delete Phase" red onPress={localDel} last icon="trash"/></CardShell>}
      </div>
    </div>
  );
};

/* ══════════════════════════════════════════════════════════════════════
   APP ROOT
══════════════════════════════════════════════════════════════════════ */
export default function App() {
  const [data,setData]             = useState(null);
  const [screen,setScreen]         = useState("boot");
  const [selProject,setSelProject] = useState(null);
  const [selPhase,setSelPhase]     = useState(null);

  useEffect(()=>{
    initFonts(); initCSS();
    Promise.all([loadData(),getOnb()]).then(([d,seenOnb])=>{
      const finalData = d || defaultData();
      setData(finalData);
      if(!d) saveData(finalData); // first time — persist default
      setScreen(seenOnb ? "customer" : "onboarding");
    });
  },[]);

  const doneOnboarding = () => { setOnb(); setScreen("customer"); };

  if(screen==="boot") return (
    <div style={{minHeight:"100vh",display:"flex",alignItems:"center",justifyContent:"center",background:C.bg}}>
      <div style={{width:28,height:28,border:`3px solid ${C.fill2}`,borderTopColor:C.orange,borderRadius:"50%",animation:"spin .8s linear infinite"}}/>
    </div>
  );
  if(screen==="onboarding") return <Onboarding onDone={doneOnboarding}/>;

  const project = data?.projects?.find(p=>p.id===selProject);
  const phase   = project?.phases?.find(ph=>ph.id===selPhase);

  const go=(scr,opts={})=>{
    if(opts.project!==undefined) setSelProject(opts.project);
    if(opts.phase!==undefined)   setSelPhase(opts.phase);
    setScreen(scr);
  };

  const handleTrack=(code,setErr)=>{
    const p=data.projects.find(pr=>pr.id.toUpperCase()===code.toUpperCase());
    if(p) go("c-portal",{project:p.id});
    else setErr("No project found with that code. Please check with your EMS project manager.");
  };
  const handleAdmin=(pass,setErr)=>{
    if(pass===data.adminPass) go("a-home");
    else setErr("Incorrect password. Please try again.");
  };

  if(screen==="customer")    return <CustomerWelcome onTrack={handleTrack} onShowAdmin={()=>go("admin-login")}/>;
  if(screen==="admin-login") return <AdminLogin onAdmin={handleAdmin} onBack={()=>go("customer")}/>;
  if(screen==="c-portal")    return <CustomerPortal project={project} onPhase={ph=>go("c-phase",{phase:ph.id})} onBack={()=>go("customer")}/>;
  if(screen==="c-phase")     return <PhaseDetail phase={phase} onBack={()=>go("c-portal")}/>;
  if(screen==="a-home")      return <AdminHome data={data} setData={setData} onProject={id=>go("a-project",{project:id})} onSettings={()=>go("a-settings")} onLogout={()=>go("customer")}/>;
  if(screen==="a-settings")  return <AdminSettings data={data} setData={setData} onBack={()=>go("a-home")}/>;
  if(screen==="a-project")   return <AdminProject project={project} data={data} setData={setData} onBack={()=>go("a-home")} onPhaseEdit={id=>go("a-phase",{phase:id})}/>;
  if(screen==="a-phase")     return <PhaseEditor phase={phase||null} projectId={selProject} data={data} setData={setData} onBack={()=>go("a-project")}/>;
  return null;
}
