```aura width=860 height=230
<div style={{
  width:'100%', height:'100%', display:'flex', alignItems:'center',
  background:'#05070d', fontFamily:'Inter', position:'relative',
  overflow:'hidden', borderRadius:20, border:'1px solid rgba(34,211,238,0.22)'
}}>
  <style>
    {`
      @keyframes driftA { 0%,100% { transform: translateX(0px); opacity:.7; } 50% { transform: translateX(280px); opacity:1; } }
      @keyframes driftB { 0%,100% { transform: translateX(0px); opacity:.8; } 50% { transform: translateX(-230px); opacity:.45; } }
      @keyframes pulse { 0%,100% { transform: scale(1); opacity:.7; } 50% { transform: scale(1.25); opacity:.35; } }
      @keyframes scan { 0% { transform: translateX(-160px); opacity:0; } 25% { opacity:.45; } 75% { opacity:.45; } 100% { transform: translateX(900px); opacity:0; } }
      #aura-cyan { animation: driftA 10s ease-in-out infinite; }
      #aura-violet { animation: driftB 13s ease-in-out infinite; }
      #aura-blue { animation: pulse 8s ease-in-out infinite; }
      #scan-line { animation: scan 7s linear infinite; }
    `}
  </style>
  <svg width="860" height="230" style={{position:'absolute', inset:0}}>
    <defs>
      <radialGradient id="cyanGlow"><stop offset="0%" stopColor="rgba(34,211,238,.55)"/><stop offset="70%" stopColor="rgba(34,211,238,0)"/></radialGradient>
      <radialGradient id="violetGlow"><stop offset="0%" stopColor="rgba(139,92,246,.55)"/><stop offset="70%" stopColor="rgba(139,92,246,0)"/></radialGradient>
      <radialGradient id="blueGlow"><stop offset="0%" stopColor="rgba(37,99,235,.45)"/><stop offset="70%" stopColor="rgba(37,99,235,0)"/></radialGradient>
      <linearGradient id="scanGradient"><stop offset="0%" stopColor="rgba(34,211,238,0)"/><stop offset="50%" stopColor="rgba(34,211,238,.75)"/><stop offset="100%" stopColor="rgba(34,211,238,0)"/></linearGradient>
    </defs>
    <ellipse id="aura-cyan" cx="120" cy="215" rx="270" ry="185" fill="url(#cyanGlow)"/>
    <ellipse id="aura-violet" cx="760" cy="215" rx="260" ry="180" fill="url(#violetGlow)"/>
    <ellipse id="aura-blue" cx="470" cy="235" rx="220" ry="150" fill="url(#blueGlow)"/>
    <rect id="scan-line" x="0" y="0" width="110" height="230" fill="url(#scanGradient)" opacity=".3"/>
  </svg>
  <div style={{
    position:'absolute', left:45, top:57, width:116, height:116, borderRadius:58,
    background:'linear-gradient(135deg,#22d3ee,#8b5cf6)',
    display:'flex', alignItems:'center', justifyContent:'center',
    boxShadow:'0 0 44px rgba(34,211,238,.25)'
  }}>
    <img src={github.user.avatarUrl} width={106} height={106} style={{borderRadius:53}}/>
  </div>
  <div style={{display:'flex', flexDirection:'column', marginLeft:190, zIndex:3, gap:10}}>
    <div style={{display:'flex', color:'#67e8f9', fontSize:11, fontWeight:800, letterSpacing:'3px'}}>HELLO, I BUILD THINGS</div>
    <div style={{display:'flex', color:'#f8fafc', fontSize:43, fontWeight:850, letterSpacing:'-1.5px', lineHeight:1}}>Girish Kumar</div>
    <div style={{display:'flex', color:'rgba(226,232,240,.78)', fontSize:16}}>CSE student · full-stack explorer · visual-search builder</div>
    <div style={{display:'flex', gap:8, marginTop:5}}>
      {['Python','JavaScript','Computer Vision','Web'].map(function(tag) {
        return <div key={tag} style={{
          display:'flex', padding:'5px 12px', borderRadius:20,
          background:'rgba(15,23,42,.68)', border:'1px solid rgba(103,232,249,.25)',
          color:'#c4b5fd', fontSize:11, fontWeight:700
        }}>{tag}</div>;
      })}
    </div>
  </div>
</div>
```

```aura width=860 height=132
(function() {
  var stats = [
    {label:'PUBLIC REPOS', value:String(github.stats.totalRepos), color:'#67e8f9'},
    {label:'TOTAL STARS', value:String(github.stats.totalStars), color:'#c4b5fd'},
    {label:'COMMITS', value:String(github.stats.totalCommits), color:'#60a5fa'}
  ];
  return <div style={{
    width:'100%', height:'100%', display:'flex', alignItems:'center',
    background:'#05070d', fontFamily:'Inter', borderRadius:18,
    border:'1px solid rgba(139,92,246,.20)', overflow:'hidden'
  }}>
    {stats.map(function(stat,index) {
      return <div key={stat.label} style={{
        flexGrow:1, height:'100%', display:'flex', flexDirection:'column',
        alignItems:'center', justifyContent:'center', gap:8,
        borderRight:index < 2 ? '1px solid rgba(148,163,184,.12)' : 'none',
        background:index === 1 ? 'rgba(139,92,246,.055)' : 'rgba(34,211,238,.025)'
      }}>
        <div style={{display:'flex', color:stat.color, fontSize:32, fontWeight:850}}>{stat.value}</div>
        <div style={{display:'flex', color:'rgba(203,213,225,.52)', fontSize:10, fontWeight:800, letterSpacing:'2px'}}>{stat.label}</div>
      </div>;
    })}
  </div>;
})()
```

<p align="center"><sub>FEATURED BUILDS</sub></p>

```aura width=270 height=176 link="https://github.com/girish-kumar-m/where_was" inline align=center
<div style={{
  width:'100%', height:'100%', padding:22, display:'flex', flexDirection:'column',
  justifyContent:'space-between', fontFamily:'Inter', background:'#071018',
  border:'1px solid rgba(34,211,238,.32)', borderRadius:16
}}>
  <div style={{display:'flex', color:'#67e8f9', fontSize:10, fontWeight:800, letterSpacing:'2px'}}>01 · COMPUTER VISION</div>
  <div style={{display:'flex', flexDirection:'column', gap:8}}>
    <div style={{display:'flex', color:'#f8fafc', fontSize:23, fontWeight:850}}>WhereWas</div>
    <div style={{display:'flex', color:'rgba(203,213,225,.68)', fontSize:12, lineHeight:1.45}}>Photo-to-place visual search with OCR, retrieval and geometric verification.</div>
  </div>
  <div style={{display:'flex', color:'#22d3ee', fontSize:11, fontWeight:700}}>Python · OpenCV · FastAPI  ↗</div>
</div>
```
```aura width=270 height=176 link="https://github.com/girish-kumar-m/girish-code-lab" inline
<div style={{
  width:'100%', height:'100%', padding:22, display:'flex', flexDirection:'column',
  justifyContent:'space-between', fontFamily:'Inter', background:'#0b0918',
  border:'1px solid rgba(139,92,246,.34)', borderRadius:16
}}>
  <div style={{display:'flex', color:'#c4b5fd', fontSize:10, fontWeight:800, letterSpacing:'2px'}}>02 · INTERACTIVE WEB</div>
  <div style={{display:'flex', flexDirection:'column', gap:8}}>
    <div style={{display:'flex', color:'#f8fafc', fontSize:23, fontWeight:850}}>Code Lab</div>
    <div style={{display:'flex', color:'rgba(203,213,225,.68)', fontSize:12, lineHeight:1.45}}>An interactive engineering portfolio with a hands-on learning experience.</div>
  </div>
  <div style={{display:'flex', color:'#a78bfa', fontSize:11, fontWeight:700}}>HTML · CSS · JavaScript  ↗</div>
</div>
```
```aura width=270 height=176 link="https://github.com/girish-kumar-m/kcet-the-final-call" inline
<div style={{
  width:'100%', height:'100%', padding:22, display:'flex', flexDirection:'column',
  justifyContent:'space-between', fontFamily:'Inter', background:'#07101a',
  border:'1px solid rgba(96,165,250,.32)', borderRadius:16
}}>
  <div style={{display:'flex', color:'#93c5fd', fontSize:10, fontWeight:800, letterSpacing:'2px'}}>03 · PRODUCT BUILD</div>
  <div style={{display:'flex', flexDirection:'column', gap:8}}>
    <div style={{display:'flex', color:'#f8fafc', fontSize:22, fontWeight:850}}>KCET Final Call</div>
    <div style={{display:'flex', color:'rgba(203,213,225,.68)', fontSize:12, lineHeight:1.45}}>A focused Vite-powered web experience built with modern JavaScript.</div>
  </div>
  <div style={{display:'flex', color:'#60a5fa', fontSize:11, fontWeight:700}}>Vite · JavaScript · CSS  ↗</div>
</div>
```

```aura width=860 height=190
(function() {
  var langs = github.languages.slice(0,5).map(function(item){ return item.name; });
  var rows = [
    {label:'LANGUAGES', items:langs, color:'#67e8f9'},
    {label:'BUILDING WITH', items:['FastAPI','OpenCV','Vite','GitHub Actions'], color:'#c4b5fd'},
    {label:'INTERESTS', items:['Visual Search','Full Stack','Useful Products'], color:'#60a5fa'}
  ];
  return <div style={{
    width:'100%', height:'100%', padding:'22px 30px', display:'flex',
    flexDirection:'column', gap:14, fontFamily:'Inter', background:'#05070d',
    border:'1px solid rgba(34,211,238,.20)', borderRadius:18
  }}>
    <div style={{display:'flex', color:'rgba(203,213,225,.42)', fontSize:10, fontWeight:800, letterSpacing:'3px'}}>TOOLKIT & DIRECTION</div>
    {rows.map(function(row) {
      return <div key={row.label} style={{display:'flex', alignItems:'center', gap:16}}>
        <div style={{display:'flex', width:100, color:row.color, fontSize:9, fontWeight:800, letterSpacing:'1.5px'}}>{row.label}</div>
        <div style={{display:'flex', gap:7, flexWrap:'wrap'}}>
          {row.items.map(function(item) {
            return <div key={item} style={{
              display:'flex', padding:'5px 11px', borderRadius:7,
              background:row.color+'12', border:'1px solid '+row.color+'32',
              color:'rgba(241,245,249,.82)', fontSize:11, fontWeight:650
            }}>{item}</div>;
          })}
        </div>
      </div>;
    })}
  </div>;
})()
```

```aura width=170 height=46 link="https://github.com/girish-kumar-m" inline align=center
<div style={{
  width:'100%', height:'100%', display:'flex', alignItems:'center', justifyContent:'center',
  gap:9, fontFamily:'Inter', background:'#05070d', borderRadius:23,
  border:'1px solid rgba(34,211,238,.38)', color:'#e2e8f0', fontSize:12, fontWeight:800
}}>GitHub Profile  ↗</div>
```
```aura width=190 height=46 link="https://wherewas.onrender.com/" inline
<div style={{
  width:'100%', height:'100%', display:'flex', alignItems:'center', justifyContent:'center',
  gap:9, fontFamily:'Inter', background:'#080617', borderRadius:23,
  border:'1px solid rgba(139,92,246,.42)', color:'#e2e8f0', fontSize:12, fontWeight:800
}}>Try WhereWas  ↗</div>
```
```aura width=190 height=46 link="https://github.com/girish-kumar-m/girish-code-lab" inline
<div style={{
  width:'100%', height:'100%', display:'flex', alignItems:'center', justifyContent:'center',
  gap:9, fontFamily:'Inter', background:'#06101a', borderRadius:23,
  border:'1px solid rgba(96,165,250,.40)', color:'#e2e8f0', fontSize:12, fontWeight:800
}}>Explore Code Lab  ↗</div>
```

<p align="center"><sub>BMSCE CSE · CLASS OF 2030 · BUILT WITH <a href="https://github.com/collectioneur/readme-aura">README-AURA</a></sub></p>
