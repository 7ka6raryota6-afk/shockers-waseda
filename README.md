<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SHOCKERS | 早稲田大学男子チアリーディングチーム</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Zen+Kaku+Gothic+New:wght@300;400;500;700;900&display=swap" rel="stylesheet">

<style>
  :root{
    --black:#000000;
    --black-2:#0b0b0b;
    --black-3:#151515;
    --white:#ffffff;
    --yellow:#FFCC00;
    --font:'Zen Kaku Gothic New','Hiragino Sans',sans-serif;
    --cursor:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='30' height='32' viewBox='0 0 30 32'%3E%3Ctext x='0' y='24' font-size='26'%3E%E2%9A%A1%3C/text%3E%3C/svg%3E") 4 26,auto;
  }

  *{
    margin:0;
    padding:0;
    box-sizing:border-box;
  }

  html{
    scroll-behavior:smooth;
  }

  body{
    background:var(--black);
    color:var(--white);
    font-family:var(--font);
    overflow-x:hidden;
    cursor:var(--cursor);
  }

  body.locked{
    overflow:hidden;
    height:100vh;
  }

  a{
    color:inherit;
    text-decoration:none;
    cursor:var(--cursor);
  }

  button{
    cursor:var(--cursor);
  }

  ul{
    list-style:none;
  }

  img{
    max-width:100%;
    display:block;
  }

  /* =========================
     OPENING
  ========================= */

  #opening{
    position:fixed;
    inset:0;
    background:radial-gradient(circle at center,#1a1a1a 0%,#000000 75%);
    z-index:9999;
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    text-align:center;
    transition:opacity 1s ease,visibility 1s ease;
  }

  #opening.hide{
    opacity:0;
    visibility:hidden;
    pointer-events:none;
  }

  .flash{
    position:absolute;
    inset:0;
    background:var(--white);
    opacity:0;
    animation:flashPop 1.4s steps(1) forwards;
    animation-delay:.1s;
    pointer-events:none;
    z-index:10;
  }

  @keyframes flashPop{
    0%{opacity:0;}
    3%{opacity:1;}
    7%{opacity:0;}
    13%{opacity:.85;}
    17%{opacity:0;}
    26%{opacity:1;}
    32%{opacity:0;}
    100%{opacity:0;}
  }

  .open-photos{
    position:absolute;
    inset:0;
    pointer-events:none;
    z-index:1;
    overflow:hidden;
  }

  .open-photo{
    position:absolute;
    top:50%;
    left:50%;
    width:28vmin;
    height:36vmin;
    margin-left:-14vmin;
    margin-top:-18vmin;
    background-color:#222;
    background-size:cover;
    background-position:center;
    background-repeat:no-repeat;
    border-radius:4px;
    box-shadow:
      0 10px 30px rgba(0,0,0,.6),
      0 0 10px rgba(255,204,0,.1);
    opacity:0;
    animation:gatherPhotos 4s ease-in-out forwards;
    border:1px solid rgba(255,255,255,.15);
  }

  .open-photo:nth-child(1){
    z-index:6;
    --startX:-32vw;
    --startY:-32vh;
    --startR:-15deg;
    --endR:0deg;
    animation-delay:.1s;
  }

  .open-photo:nth-child(2){
    z-index:5;
    --startX:0vw;
    --startY:-36vh;
    --startR:5deg;
    --endR:4deg;
    animation-delay:.3s;
  }

  .open-photo:nth-child(3){
    z-index:4;
    --startX:32vw;
    --startY:-28vh;
    --startR:18deg;
    --endR:-3deg;
    animation-delay:.15s;
  }

  .open-photo:nth-child(4){
    z-index:3;
    --startX:-34vw;
    --startY:28vh;
    --startR:10deg;
    --endR:6deg;
    animation-delay:.4s;
  }

  .open-photo:nth-child(5){
    z-index:2;
    --startX:0vw;
    --startY:34vh;
    --startR:-6deg;
    --endR:-5deg;
    animation-delay:.25s;
  }

  .open-photo:nth-child(6){
    z-index:1;
    --startX:34vw;
    --startY:26vh;
    --startR:-12deg;
    --endR:2deg;
    animation-delay:.2s;
  }

  @keyframes gatherPhotos{
    0%{
      transform:
        translate(
          calc(var(--startX) * 1.2),
          calc(var(--startY) * 1.2)
        )
        scale(1.2)
        rotate(var(--startR));
      opacity:0;
      filter:blur(10px);
    }

    10%{
      opacity:1;
      filter:blur(0);
      transform:
        translate(var(--startX),var(--startY))
        scale(1)
        rotate(var(--startR));
    }

    15%{
      opacity:1;
      transform:
        translate(var(--startX),var(--startY))
        scale(1)
        rotate(var(--startR));
    }

    100%{
      transform:
        translate(0,0)
        scale(.9)
        rotate(var(--endR));
      opacity:1;
      filter:blur(0);
    }
  }

  @keyframes fadeUp{
    0%{
      opacity:0;
      transform:translateY(15px);
    }

    100%{
      opacity:1;
      transform:translateY(0);
    }
  }

  .open-logo-wrap{
    position:relative;
    width:min(46vw,260px);
    opacity:0;
    z-index:20;
    transform:scale(.72);
    animation:logoIn 1.1s cubic-bezier(.2,.9,.25,1) forwards;
    animation-delay:2.6s;
  }

  @keyframes logoIn{
    0%{
      opacity:0;
      transform:scale(.6);
    }

    60%{
      opacity:1;
      transform:scale(1.06);
    }

    100%{
      opacity:1;
      transform:scale(1);
    }
  }

  .open-tagline{
    margin-top:28px;
    font-size:clamp(13px,1.7vw,18px);
    letter-spacing:.4em;
    color:var(--yellow);
    opacity:0;
    z-index:20;
    animation:fadeUp 1s ease forwards;
    animation-delay:3.2s;
    padding-left:.4em;
    text-shadow:0 2px 5px rgba(0,0,0,.8);
  }

  .open-sub{
    margin-top:18px;
    font-size:clamp(9px,1.2vw,13px);
    letter-spacing:.5em;
    color:rgba(255,255,255,.8);
    opacity:0;
    z-index:20;
    animation:fadeUp 1s ease forwards;
    animation-delay:3.4s;
    padding-left:.5em;
    font-weight:400;
    display:flex;
    align-items:center;
    gap:16px;
    text-shadow:0 2px 5px rgba(0,0,0,.8);
  }

  .open-sub::before,
  .open-sub::after{
    content:"";
    display:block;
    width:35px;
    height:1px;
    background:rgba(255,204,0,.6);
  }

  #enter-cue{
    margin-top:45px;
    padding:14px 42px;
    border:1px solid rgba(255,204,0,.6);
    background:rgba(0,0,0,.5);
    backdrop-filter:blur(4px);
    color:var(--yellow);
    font-size:13px;
    letter-spacing:.3em;
    text-indent:.3em;
    cursor:var(--cursor);
    opacity:0;
    z-index:20;
    animation:fadeUp 1s ease forwards;
    animation-delay:3.8s;
    transition:all .3s ease;
  }

  #enter-cue:hover{
    background:var(--yellow);
    color:var(--black);
    box-shadow:0 0 20px rgba(255,204,0,.4);
  }

  /* =========================
     HEADER
  ========================= */

  header{
    position:fixed;
    top:0;
    left:0;
    right:0;
    z-index:500;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 28px;
    height:68px;
    background:rgba(0,0,0,.7);
    backdrop-filter:blur(10px);
    border-bottom:1px solid rgba(255,204,0,.5);
    opacity:0;
    transform:translateY(-100%);
    transition:opacity .6s ease,transform .6s ease;
  }

  header.show{
    opacity:1;
    transform:translateY(0);
  }

  .head-left{
    display:flex;
    align-items:center;
    gap:22px;
  }

  .head-icon{
    width:38px;
    height:38px;
    border:1px solid var(--yellow);
    overflow:hidden;
    flex-shrink:0;
  }

  .head-icon img{
    width:100%;
    height:100%;
    object-fit:cover;
  }

  nav ul{
    display:flex;
    gap:26px;
    flex-wrap:wrap;
  }

  nav a{
    font-weight:700;
    font-size:13px;
    letter-spacing:.12em;
    position:relative;
    padding:4px 0;
  }

  nav a::after{
    content:"";
    position:absolute;
    left:0;
    bottom:0;
    width:0;
    height:2px;
    background:var(--yellow);
    transition:width .25s ease;
  }

  nav a:hover::after{
    width:100%;
  }

  .head-sns{
    display:flex;
    gap:16px;
    align-items:center;
  }

  .head-sns a{
    width:19px;
    height:19px;
    color:var(--white);
    transition:color .2s ease;
  }

  .head-sns a:hover{
    color:var(--yellow);
    filter:drop-shadow(0 0 5px var(--yellow));
  }

  .head-sns svg{
    width:100%;
    height:100%;
    fill:currentColor;
  }

  .nav-toggle{
    display:none;
    width:26px;
    height:20px;
    position:relative;
    cursor:var(--cursor);
    background:none;
    border:none;
  }

  .nav-toggle span{
    position:absolute;
    left:0;
    right:0;
    height:2px;
    background:var(--white);
    transition:all .25s ease;
  }

  .nav-toggle span:nth-child(1){top:0;}
  .nav-toggle span:nth-child(2){top:9px;}
  .nav-toggle span:nth-child(3){top:18px;}

  /* =========================
     SECTIONS
  ========================= */

  main{
    padding-top:68px;
  }

  section{
    position:relative;
    padding:110px 8vw 100px;
  }

  .section-head{
    display:flex;
    align-items:baseline;
    gap:18px;
    margin-bottom:56px;
  }

  .section-head .en{
    font-size:clamp(30px,4.6vw,52px);
    font-weight:900;
    letter-spacing:.02em;
  }

  .section-head .en span{
    color:var(--yellow);
  }

  .section-head .jp{
    font-size:13px;
    letter-spacing:.25em;
    color:rgba(255,255,255,.5);
  }

  /* =========================
     ABOUT
  ========================= */

  #about{
    background:var(--black);
  }

  .about-grid{
    display:grid;
    grid-template-columns:1fr 1.15fr;
    gap:64px;
    align-items:start;
  }

  .about-photos{
    aspect-ratio:4/5;
    border:1px solid rgba(255,255,255,.25);
    position:relative;
    transition:border .3s ease;
    display:grid;
    grid-template-columns:1fr 1fr;
    grid-template-rows:2fr 1fr;
    gap:0;
    background:var(--black-2);
  }

  .about-photos:hover{
    border:1px solid rgba(255,204,0,.5);
  }

  .about-photos::before,
  .about-photos::after{
    content:"";
    position:absolute;
    width:26px;
    height:26px;
    border:2px solid var(--yellow);
    z-index:2;
  }

  .about-photos::before{
    top:14px;
    left:14px;
    border-right:none;
    border-bottom:none;
  }

  .about-photos::after{
    bottom:14px;
    right:14px;
    border-left:none;
    border-top:none;
  }

  .about-photos .photo{
    width:100%;
    height:100%;
    overflow:hidden;
  }

  .about-photos .photo img{
    width:100%;
    height:100%;
    object-fit:cover;
    transition:transform .6s ease;
    display:block;
  }

  .about-photos:hover .photo img{
    transform:scale(1.05);
  }

  .photo-1{
    grid-column:1/3;
    grid-row:1/2;
  }

  .photo-2{
    grid-column:1/2;
    grid-row:2/3;
  }

  .photo-3{
    grid-column:2/3;
    grid-row:2/3;
  }

  .about-name{
    font-size:12px;
    letter-spacing:.2em;
    color:rgba(255,255,255,.55);
    margin-bottom:6px;
  }

  .about-title{
    font-size:clamp(24px,3vw,34px);
    font-weight:900;
    line-height:1.4;
    margin-bottom:28px;
  }

  .about-title em{
    color:var(--yellow);
    font-style:normal;
  }

  .about-body p{
    font-size:15px;
    line-height:2;
    color:rgba(255,255,255,.85);
    max-width:64ch;
    margin-bottom:1.6em;
  }

  .about-body strong{
    color:var(--yellow);
    font-weight:700;
  }

  .media-history{
    margin-top:40px;
    border-top:1px solid rgba(255,255,255,.2);
    padding-top:24px;
  }

  .media-history h4{
    font-size:12px;
    letter-spacing:.25em;
    color:rgba(255,255,255,.5);
    margin-bottom:16px;
  }

  .media-history ul li{
    display:flex;
    align-items:center;
    gap:14px;
    padding:10px 0;
    border-bottom:1px dashed rgba(255,255,255,.15);
    font-size:14px;
  }

  .media-history ul li::before{
    content:"⚡";
    color:var(--yellow);
    font-size:12px;
    flex-shrink:0;
  }

  .media-history .yr{
    color:var(--yellow);
    font-weight:700;
    width:56px;
    flex-shrink:0;
  }

  .about-cta{
    margin-top:34px;
    display:inline-flex;
    align-items:center;
    gap:10px;
    font-size:13px;
    letter-spacing:.15em;
    font-weight:700;
    border:1px solid var(--yellow);
    padding:14px 26px;
    color:var(--yellow);
    transition:all .25s ease;
  }

  .about-cta:hover{
    background:var(--yellow);
    color:var(--black);
    box-shadow:0 0 15px rgba(255,204,0,.3);
  }

  /* =========================
     MEMBERS
  ========================= */

  #members{
    background:var(--black-2);
  }

  .member-tabs{
    display:flex;
    gap:12px;
    margin-bottom:40px;
    flex-wrap:wrap;
  }

  .tab-btn{
    background:transparent;
    border:1px solid rgba(255,255,255,.2);
    color:rgba(255,255,255,.7);
    padding:10px 24px;
    font-size:13px;
    font-weight:700;
    letter-spacing:.15em;
    cursor:var(--cursor);
    transition:all .3s ease;
  }

  .tab-btn:hover{
    border-color:var(--yellow);
    color:var(--white);
  }

  .tab-btn.active{
    background:var(--yellow);
    border-color:var(--yellow);
    color:var(--black);
    box-shadow:0 0 15px rgba(255,204,0,.3);
  }

  .members-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:24px;
  }

  .member-card{
    position:relative;
    background:var(--black-3);
    border:1px solid rgba(255,255,255,.1);
    overflow:hidden;
    transition:all .4s cubic-bezier(.165,.84,.44,1);
  }

  .member-card:hover{
    border-color:var(--yellow);
    transform:translateY(-6px);
    box-shadow:
      0 12px 30px rgba(0,0,0,.7),
      0 0 15px rgba(255,204,0,.2);
  }

  .member-img-wrap{
    position:relative;
    aspect-ratio:3/4;
    overflow:hidden;
    background:#1a1a1a;
  }

  .member-img-wrap img{
    width:100%;
    height:100%;
    object-fit:cover;
    object-position:top center;
    transition:transform .5s ease;
  }

  .member-card:hover .member-img-wrap img{
    transform:scale(1.08);
  }

  .member-img-wrap::after{
    content:"";
    position:absolute;
    inset:0;
    background:
      linear-gradient(
        to top,
        rgba(11,11,11,1) 0%,
        rgba(11,11,11,.2) 40%,
        transparent 100%
      );
  }

  .member-bg-num{
    position:absolute;
    top:4px;
    right:8px;
    font-size:66px;
    font-weight:900;
    font-style:italic;
    color:rgba(255,255,255,.28);
    z-index:3;
    pointer-events:none;
    line-height:1;
    letter-spacing:-.06em;
    text-shadow:0 2px 10px rgba(0,0,0,.9);
    transition:
      color .3s ease,
      transform .3s ease,
      text-shadow .3s ease;
  }

  .member-card:hover .member-bg-num{
    color:rgba(255,204,0,.78);
    transform:translateY(-2px) scale(1.03);
    text-shadow:0 0 12px rgba(255,204,0,.35);
  }

  .member-pos{
    position:absolute;
    top:14px;
    left:14px;
    z-index:4;
    background:var(--yellow);
    color:var(--black);
    font-size:11px;
    font-weight:900;
    padding:3px 8px;
    letter-spacing:.1em;
  }

  .member-role{
    position:absolute;
    top:14px;
    right:14px;
    z-index:4;
    background:rgba(0,0,0,.7);
    border:1px solid var(--yellow);
    color:var(--yellow);
    font-size:10px;
    font-weight:700;
    padding:2px 6px;
    letter-spacing:.1em;
  }

  .member-info{
    position:absolute;
    bottom:0;
    left:0;
    right:0;
    padding:18px 16px;
    z-index:4;
  }

  .member-nickname{
    font-size:11px;
    color:var(--yellow);
    letter-spacing:.2em;
    font-weight:700;
    margin-bottom:2px;
  }

  .member-name{
    font-size:18px;
    font-weight:900;
    letter-spacing:.05em;
    line-height:1.2;
    margin-bottom:6px;
  }

  .member-faculty{
    font-size:11px;
    color:rgba(255,255,255,.5);
    letter-spacing:.05em;
  }

  /* =========================
     ARCHIVE
  ========================= */

  #stage-archive{
    background:
      radial-gradient(
        circle at 82% 18%,
        rgba(255,204,0,.07),
        transparent 24%
      ),
      linear-gradient(
        180deg,
        #050505 0%,
        #0b0b0b 100%
      );
    overflow:hidden;
  }

  .stage-intro{
    max-width:760px;
    margin:-18px 0 42px;
    color:rgba(255,255,255,.62);
    font-size:14px;
    line-height:1.9;
  }

  .stage-filters{
    display:flex;
    gap:8px;
    flex-wrap:wrap;
    margin-bottom:46px;
  }

  .stage-filter{
    border:1px solid rgba(255,255,255,.2);
    background:rgba(255,255,255,.02);
    color:rgba(255,255,255,.68);
    padding:10px 18px;
    font:700 11px var(--font);
    letter-spacing:.14em;
    transition:.25s ease;
  }

  .stage-filter:hover,
  .stage-filter.active{
    color:var(--black);
    background:var(--yellow);
    border-color:var(--yellow);
    box-shadow:0 0 18px rgba(255,204,0,.22);
  }

  .stage-year-block{
    margin-bottom:72px;
  }

  .stage-year-block.is-hidden{
    display:none;
  }

  .stage-year-head{
    display:flex;
    align-items:flex-end;
    justify-content:space-between;
    gap:20px;
    margin-bottom:20px;
    padding-bottom:14px;
    border-bottom:1px solid rgba(255,204,0,.45);
  }

  .stage-year-title{
    display:flex;
    align-items:baseline;
    gap:14px;
  }

  .stage-year-title .year{
    font-size:clamp(32px,5vw,58px);
    font-weight:900;
    line-height:1;
    letter-spacing:-.03em;
  }

  .stage-year-title .year span{
    color:var(--yellow);
  }

  .stage-year-title .stage-label{
    font-size:12px;
    color:rgba(255,255,255,.48);
    letter-spacing:.2em;
  }

  .stage-year-note{
    font-size:11px;
    color:rgba(255,255,255,.38);
    letter-spacing:.12em;
    white-space:nowrap;
  }

  .track-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:10px;
  }

  .track-card{
    position:relative;
    min-height:172px;
    padding:20px 18px 18px;
    background:linear-gradient(145deg,#151515,#080808);
    border:1px solid rgba(255,255,255,.13);
    overflow:hidden;
    transition:
      transform .3s ease,
      border-color .3s ease,
      box-shadow .3s ease;
  }

  .track-card::before{
    content:"";
    position:absolute;
    top:0;
    left:0;
    width:44px;
    height:3px;
    background:var(--yellow);
  }

  .track-card::after{
    content:"⚡";
    position:absolute;
    right:12px;
    bottom:-10px;
    font-size:62px;
    color:rgba(255,204,0,.035);
    transform:rotate(-10deg);
  }

  .track-card:hover{
    transform:translateY(-5px);
    border-color:rgba(255,204,0,.72);
    box-shadow:
      0 14px 30px rgba(0,0,0,.5),
      0 0 18px rgba(255,204,0,.08);
  }

  .track-no{
    display:inline-flex;
    align-items:center;
    justify-content:center;
    width:27px;
    height:27px;
    border:1px solid rgba(255,204,0,.5);
    color:var(--yellow);
    font-size:10px;
    font-weight:900;
    margin-bottom:22px;
  }

  .track-stage{
    display:block;
    font-size:10px;
    color:rgba(255,255,255,.45);
    letter-spacing:.14em;
    margin-bottom:5px;
  }

  .track-title{
    font-size:17px;
    font-weight:900;
    line-height:1.35;
    margin-bottom:8px;
  }

  .track-artist{
    font-size:11px;
    color:var(--yellow);
    letter-spacing:.05em;
  }

  .track-status{
    display:inline-block;
    margin-top:16px;
    padding:4px 7px;
    border:1px solid rgba(255,255,255,.15);
    color:rgba(255,255,255,.35);
    font-size:9px;
    letter-spacing:.12em;
  }

  .track-card.confirmed .track-status{
    color:var(--yellow);
    border-color:rgba(255,204,0,.3);
  }

  .archive-footnote{
    margin-top:8px;
    padding:18px 20px;
    border-left:2px solid var(--yellow);
    background:rgba(255,204,0,.035);
    color:rgba(255,255,255,.5);
    font-size:11px;
    line-height:1.8;
  }

  .archive-footnote strong{
    color:var(--yellow);
  }

  /* =========================
     NEWS
  ========================= */

  #news{
    background:var(--black-2);
  }

  .news-list{
    border-top:1px solid rgba(255,255,255,.2);
  }

  .news-item{
    display:grid;
    grid-template-columns:110px 90px 1fr 20px;
    align-items:center;
    gap:20px;
    padding:22px 0;
    border-bottom:1px solid rgba(255,255,255,.2);
    transition:
      padding-left .25s ease,
      background .25s ease;
  }

  .news-item:hover{
    padding-left:12px;
    background:rgba(255,204,0,.04);
  }

  .news-date{
    font-size:13px;
    color:rgba(255,255,255,.55);
    letter-spacing:.05em;
  }

  .news-tag{
    font-size:11px;
    letter-spacing:.1em;
    color:var(--black);
    background:var(--yellow);
    padding:5px 10px;
    justify-self:start;
    font-weight:700;
  }

  .news-title{
    font-size:15px;
    font-weight:500;
  }

  .news-arrow{
    font-size:16px;
    color:var(--yellow);
    transform:translateX(0);
    transition:transform .25s ease;
  }

  .news-item:hover .news-arrow{
    transform:translateX(6px);
  }

  /* =========================
     NEWS LIGHTBOX
  ========================= */

  .news-modal{
    position:fixed;
    inset:0;
    z-index:2000;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:6vh 4vw;
    background:rgba(0,0,0,.88);
    backdrop-filter:blur(10px);
    opacity:0;
    visibility:hidden;
    transition:opacity .35s ease,visibility .35s ease;
  }

  .news-modal.is-open{
    opacity:1;
    visibility:visible;
  }

  .news-modal-inner{
    position:relative;
    width:100%;
    max-width:980px;
    max-height:88vh;
    overflow-y:auto;
    background:linear-gradient(160deg,#111111 0%,#050505 100%);
    border:1px solid rgba(255,204,0,.35);
    box-shadow:
      0 30px 80px rgba(0,0,0,.7),
      0 0 40px rgba(255,204,0,.06);
    transform:translateY(24px) scale(.98);
    transition:transform .35s cubic-bezier(.2,.9,.25,1);
  }

  .news-modal.is-open .news-modal-inner{
    transform:translateY(0) scale(1);
  }

  .news-modal-inner::before,
  .news-modal-inner::after{
    content:"";
    position:absolute;
    width:30px;
    height:30px;
    border:2px solid var(--yellow);
    z-index:2;
    pointer-events:none;
  }

  .news-modal-inner::before{
    top:16px;
    left:16px;
    border-right:none;
    border-bottom:none;
  }

  .news-modal-inner::after{
    bottom:16px;
    right:16px;
    border-left:none;
    border-top:none;
  }

  .news-modal-head{
    position:sticky;
    top:0;
    z-index:3;
    display:flex;
    align-items:flex-start;
    justify-content:space-between;
    gap:20px;
    padding:34px 40px 24px;
    background:linear-gradient(180deg,rgba(5,5,5,.98) 55%,rgba(5,5,5,0) 100%);
  }

  .news-modal-meta{
    display:flex;
    align-items:center;
    gap:12px;
    margin-bottom:12px;
  }

  .news-modal-tag{
    font-size:11px;
    letter-spacing:.1em;
    color:var(--black);
    background:var(--yellow);
    padding:5px 10px;
    font-weight:700;
  }

  .news-modal-date{
    font-size:12px;
    color:rgba(255,255,255,.5);
    letter-spacing:.1em;
  }

  .news-modal-title{
    font-size:clamp(20px,2.6vw,28px);
    font-weight:900;
    line-height:1.4;
    padding-right:20px;
  }

  .news-modal-close{
    flex-shrink:0;
    width:42px;
    height:42px;
    border-radius:50%;
    border:1px solid rgba(255,204,0,.5);
    background:rgba(0,0,0,.4);
    color:var(--yellow);
    font-size:18px;
    line-height:1;
    display:flex;
    align-items:center;
    justify-content:center;
    transition:all .25s ease;
  }

  .news-modal-close:hover{
    background:var(--yellow);
    color:var(--black);
    box-shadow:0 0 15px rgba(255,204,0,.4);
    transform:rotate(90deg);
  }

  .news-modal-grid{
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(150px,1fr));
    gap:8px;
    padding:0 40px 40px;
  }

  .news-modal-photo{
    position:relative;
    aspect-ratio:4/3;
    overflow:hidden;
    background:var(--black-3);
    border:1px solid rgba(255,255,255,.12);
    cursor:var(--cursor);
    transition:border-color .25s ease;
  }

  .news-modal-photo:hover{
    border-color:rgba(255,204,0,.5);
  }

  .news-modal-photo img{
    width:100%;
    height:100%;
    object-fit:cover;
    transition:transform .5s ease;
    display:block;
  }

  .news-modal-photo:hover img{
    transform:scale(1.08);
  }

  .news-modal-photo::before{
    content:"";
    position:absolute;
    top:6px;
    left:6px;
    width:8px;
    height:8px;
    border-left:1px solid var(--yellow);
    border-top:1px solid var(--yellow);
    z-index:2;
  }

  .news-modal-photo-cap{
    position:absolute;
    left:0;
    right:0;
    bottom:0;
    padding:8px 10px 6px;
    font-size:10px;
    letter-spacing:.05em;
    color:rgba(255,255,255,.85);
    background:linear-gradient(to top,rgba(0,0,0,.85),transparent);
  }

  /* ---- large photo viewer ---- */

  .news-lightbox{
    position:fixed;
    inset:0;
    z-index:2100;
    display:flex;
    align-items:center;
    justify-content:center;
    background:rgba(0,0,0,.95);
    opacity:0;
    visibility:hidden;
    transition:opacity .3s ease,visibility .3s ease;
  }

  .news-lightbox.is-open{
    opacity:1;
    visibility:visible;
  }

  .news-lightbox-frame{
    position:relative;
    width:min(90vw,1000px);
  }

  .news-lightbox-frame img{
    width:100%;
    max-height:78vh;
    object-fit:contain;
    border:1px solid rgba(255,204,0,.3);
    background:#000;
    display:block;
  }

  .news-lightbox-cap{
    margin-top:14px;
    text-align:center;
    font-size:13px;
    letter-spacing:.08em;
    color:rgba(255,255,255,.7);
  }

  .news-lightbox-count{
    color:var(--yellow);
    font-weight:700;
    margin-right:8px;
  }

  .news-lightbox-close,
  .news-lightbox-prev,
  .news-lightbox-next{
    position:absolute;
    display:flex;
    align-items:center;
    justify-content:center;
    width:44px;
    height:44px;
    border-radius:50%;
    border:1px solid rgba(255,204,0,.5);
    background:rgba(0,0,0,.5);
    color:var(--yellow);
    font-size:18px;
    line-height:1;
    transition:all .25s ease;
  }

  .news-lightbox-close:hover,
  .news-lightbox-prev:hover,
  .news-lightbox-next:hover{
    background:var(--yellow);
    color:var(--black);
    box-shadow:0 0 15px rgba(255,204,0,.4);
  }

  .news-lightbox-close{
    top:-56px;
    right:0;
  }

  .news-lightbox-prev{
    left:-60px;
    top:50%;
    transform:translateY(-50%);
  }

  .news-lightbox-next{
    right:-60px;
    top:50%;
    transform:translateY(-50%);
  }

  @media(max-width:900px){
    .news-lightbox-prev{
      left:6px;
    }

    .news-lightbox-next{
      right:6px;
    }

    .news-lightbox-close{
      top:6px;
      right:6px;
    }
  }

  @media(max-width:760px){
    .news-modal-head{
      padding:26px 60px 18px 22px;
      flex-direction:column;
    }

    .news-modal-close{
      position:absolute;
      top:20px;
      right:20px;
    }

    .news-modal-title{
      padding-right:0;
    }

    .news-modal-grid{
      grid-template-columns:repeat(auto-fill,minmax(120px,1fr));
      padding:0 22px 30px;
    }
  }

  /* =========================
     GOODS
  ========================= */

  #goods{
    background:var(--black);
  }

  .goods-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    gap:2px;
    background:rgba(255,255,255,.2);
  }

  .goods-card{
    background:var(--black);
    aspect-ratio:1/1.1;
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    gap:14px;
    position:relative;
    padding:20px;
  }

  .goods-card .mark{
    width:34px;
    height:34px;
    border:2px solid var(--yellow);
    border-radius:50%;
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:11px;
    color:var(--yellow);
    font-weight:700;
  }

  .goods-card .g-name{
    font-size:14px;
    font-weight:700;
    letter-spacing:.05em;
  }

  .goods-card .g-status{
    font-size:11px;
    color:rgba(255,255,255,.4);
    letter-spacing:.15em;
  }

  /* =========================
     GALLERY
  ========================= */

  #gallery{
    background:var(--black-2);
  }

  .gen-block{
    margin-bottom:70px;
  }

  .gen-block:last-child{
    margin-bottom:0;
  }

  .gen-title{
    display:flex;
    align-items:baseline;
    gap:14px;
    margin-bottom:22px;
    padding-bottom:14px;
    border-bottom:2px solid var(--yellow);
  }

  .gen-title .num{
    font-size:34px;
    font-weight:900;
  }

  .gen-title .label{
    font-size:12px;
    letter-spacing:.25em;
    color:rgba(255,255,255,.5);
  }

  .gen-grid{
    display:grid;
    grid-template-columns:repeat(6,1fr);
    grid-template-rows:repeat(2,140px);
    gap:6px;
  }

  .gen-grid .g-item{
    background:var(--black-3);
    border:1px solid rgba(255,255,255,.12);
    display:flex;
    align-items:center;
    justify-content:center;
    color:rgba(255,255,255,.35);
    font-size:11px;
    letter-spacing:.2em;
    position:relative;
    overflow:hidden;
  }

  .gen-grid .g-item img{
    width:100%;
    height:100%;
    object-fit:cover;
    display:block;
    transition:transform .5s ease;
  }

  .gen-grid .g-item:hover img{
    transform:scale(1.05);
  }

  .gen-grid .g-item::before{
    content:"";
    position:absolute;
    top:8px;
    left:8px;
    width:8px;
    height:8px;
    border-left:1px solid var(--yellow);
    border-top:1px solid var(--yellow);
    z-index:2;
  }

  .gen-grid .i1{
    grid-column:1/4;
    grid-row:1/3;
  }

  .gen-grid .i2{
    grid-column:4/6;
    grid-row:1/2;
  }

  .gen-grid .i3{
    grid-column:6/7;
    grid-row:1/3;
  }

  .gen-grid .i4{
    grid-column:4/5;
    grid-row:2/3;
  }

  .gen-grid .i5{
    grid-column:5/6;
    grid-row:2/3;
  }

  /* =========================
     CONTACT
  ========================= */

  #contact{
    background:var(--black);
  }

  .contact-wrap{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:2px;
    background:rgba(255,255,255,.25);
    border:1px solid rgba(255,255,255,.25);
  }

  .contact-box{
    background:var(--black);
    padding:44px 38px;
  }

  .contact-box h3{
    font-size:12px;
    letter-spacing:.25em;
    color:var(--yellow);
    margin-bottom:14px;
  }

  .contact-box p{
    font-size:14px;
    line-height:1.9;
    color:rgba(255,255,255,.75);
    margin-bottom:22px;
  }

  .contact-mail{
    display:inline-flex;
    align-items:center;
    gap:10px;
    font-size:15px;
    font-weight:700;
    border-bottom:2px solid var(--yellow);
    padding-bottom:6px;
    word-break:break-all;
  }

  .contact-note{
    margin-top:60px;
    text-align:center;
  }

  .contact-note p{
    font-size:13px;
    color:rgba(255,255,255,.5);
    margin-bottom:20px;
    letter-spacing:.05em;
  }

  .contact-sns{
    display:flex;
    justify-content:center;
    gap:26px;
  }

  .contact-sns a{
    width:26px;
    height:26px;
    color:var(--white);
    transition:color .2s ease;
  }

  .contact-sns a:hover{
    color:var(--yellow);
  }

  .contact-sns svg{
    width:100%;
    height:100%;
    fill:currentColor;
  }

  footer{
    padding:34px 8vw 40px;
    background:var(--black-2);
    display:flex;
    justify-content:space-between;
    align-items:center;
    flex-wrap:wrap;
    gap:14px;
  }

  footer p{
    font-size:11px;
    color:rgba(255,255,255,.4);
    letter-spacing:.1em;
  }

  footer .foot-icon{
    width:24px;
    height:24px;
  }

  footer .foot-icon img{
    width:100%;
    filter:grayscale(1) brightness(1.4);
  }

  /* =========================
     RESPONSIVE
  ========================= */

  @media(max-width:1024px){
    .members-grid{
      grid-template-columns:repeat(3,1fr);
    }
  }

  @media(max-width:900px){
    .track-grid{
      grid-template-columns:repeat(2,1fr);
    }

    .stage-year-note{
      display:none;
    }

    .about-grid{
      grid-template-columns:1fr;
    }

    .goods-grid{
      grid-template-columns:repeat(2,1fr);
    }

    .gen-grid{
      grid-template-columns:repeat(3,1fr);
      grid-template-rows:repeat(3,110px);
    }

    .gen-grid .i1{
      grid-column:1/3;
      grid-row:1/3;
    }

    .gen-grid .i2{
      grid-column:3/4;
      grid-row:1/2;
    }

    .gen-grid .i3{
      grid-column:3/4;
      grid-row:2/3;
    }

    .gen-grid .i4{
      grid-column:1/2;
      grid-row:3/4;
    }

    .gen-grid .i5{
      grid-column:2/4;
      grid-row:3/4;
    }

    .contact-wrap{
      grid-template-columns:1fr;
    }
  }

  @media(max-width:760px){
    .track-grid{
      grid-template-columns:1fr;
    }

    .stage-year-block{
      margin-bottom:52px;
    }

    .stage-year-title .stage-label{
      display:none;
    }

    .stage-year-title .year{
      font-size:40px;
    }

    .member-bg-num{
      font-size:54px;
      top:3px;
      right:6px;
    }

    nav{
      position:fixed;
      top:68px;
      left:0;
      right:0;
      background:rgba(0,0,0,.96);
      border-bottom:2px solid var(--yellow);
      max-height:0;
      overflow:hidden;
      transition:max-height .3s ease;
    }

    nav.open{
      max-height:380px;
    }

    nav ul{
      flex-direction:column;
      padding:10px 28px;
      gap:0;
    }

    nav ul li{
      border-bottom:1px solid rgba(255,255,255,.1);
    }

    nav ul li a{
      display:block;
      padding:16px 0;
    }

    .nav-toggle{
      display:block;
    }

    .head-sns{
      display:none;
    }

    .news-item{
      grid-template-columns:1fr;
      gap:6px;
      padding:18px 0;
    }

    .news-arrow{
      display:none;
    }

    .section-head{
      flex-direction:column;
      gap:8px;
    }
  }

    /* =========================
     MEMBERS : MOBILE FIX
  ========================= */
  @media(max-width:760px){

    #members{
      padding-left:4vw;
      padding-right:4vw;
    }

    .members-grid{
      grid-template-columns:repeat(2,1fr);
      gap:10px;
    }

    .member-info{
      padding:10px 10px 9px;
    }

    .member-nickname{
      font-size:8.5px;
      letter-spacing:.08em;
      margin-bottom:1px;
      word-break:break-word;
    }

    .member-name{
      font-size:13px;
      letter-spacing:.02em;
      line-height:1.25;
      margin-bottom:3px;
    }

    .member-faculty{
      font-size:9px;
    }

    .member-pos{
      top:8px;
      left:8px;
      font-size:8.5px;
      padding:2px 5px;
      letter-spacing:.05em;
    }

    .member-role{
      top:8px;
      right:8px;
      font-size:8px;
      padding:1px 4px;
    }

    .member-bg-num{
      font-size:34px;
      top:auto;
      bottom:auto;
      right:6px;
      top:30px;
    }
  }
</style>
</head>

<body class="locked">

<!-- =========================
     OPENING
========================= -->

<div id="opening">

  <div class="flash"></div>

  <div class="open-photos">
    <div class="open-photo" style="background-image:url('幕開け1.jpg');"></div>
    <div class="open-photo" style="background-image:url('幕開け2.jpg');"></div>
    <div class="open-photo" style="background-image:url('幕開け3.JPG');"></div>
    <div class="open-photo" style="background-image:url('幕開け4.JPG');"></div>
    <div class="open-photo" style="background-image:url('幕開け5.JPG');"></div>
    <div class="open-photo" style="background-image:url('幕開け6.JPG');"></div>
  </div>

  <div class="open-logo-wrap">
    <img src="shockers-logo.png" alt="SHOCKERS">
  </div>

  <p class="open-tagline">
    日本を元気に、世界を笑顔に
  </p>

  <p class="open-sub">
    WASEDA UNIV. MEN'S CHEERLEADING TEAM
  </p>

  <div id="enter-cue">
    ENTER
  </div>

</div>

<!-- =========================
     HEADER
========================= -->

<header id="site-header">

  <div class="head-left">

    <div class="head-icon">
      <img src="shockers-logo.png" alt="SHOCKERS">
    </div>

    <nav id="site-nav">
      <ul>
        <li><a href="#about">ABOUT SHOCKERS</a></li>
        <li><a href="#members">MEMBERS</a></li>
        <li><a href="#stage-archive">MUSIC ARCHIVE</a></li>
        <li><a href="#news">NEWS</a></li>
        <li><a href="#goods">GOODS</a></li>
        <li><a href="#gallery">GALLERY</a></li>
        <li><a href="#contact">CONTACT</a></li>
      </ul>
    </nav>

  </div>

  <div class="head-sns">

    <a href="https://x.com/SHOCKERS_waseda" aria-label="X">
      <svg viewBox="0 0 24 24">
        <path d="M18.9 2H22l-7.6 8.7L23.3 22h-7l-5.5-7.1L4.4 22H1.3l8.1-9.3L1 2h7.2l5 6.6L18.9 2zm-1.2 18h1.9L7.4 3.9H5.4L17.7 20z"/>
      </svg>
    </a>

    <a href="https://www.instagram.com/waseda_shockers/" aria-label="Instagram">
      <svg viewBox="0 0 24 24">
        <path d="M12 2c2.7 0 3.1 0 4.1.06 1.1.05 1.8.2 2.4.45.7.27 1.2.6 1.7 1.1.5.5.85 1 1.1 1.7.24.6.4 1.3.45 2.4.06 1 .06 1.4.06 4.1s0 3.1-.06 4.1c-.05 1.1-.2 1.8-.45 2.4-.27.7-.6 1.2-1.1 1.7-.5.5-1 .85-1.7 1.1-.6.24-1.3.4-2.4.45-1 .06-1.4.06-4.1.06s-3.1 0-4.1-.06c-1.1-.05-1.8-.2-2.4-.45-.7-.27-1.2-.6-1.7-1.1-.5-.5-.85-1-1.1-1.7-.24-.6-.4-1.3-.45-2.4C2 15.1 2 14.7 2 12s0-3.1.06-4.1c.05-1.1.2-1.8.45-2.4.27-.7.6-1.2 1.1-1.7.5-.5 1-.85 1.7-1.1.6-.24 1.3-.4 2.4-.45C8.9 2 9.3 2 12 2zm0 1.8c-2.6 0-2.9 0-4 .06-.9.04-1.4.18-1.7.3-.44.17-.75.37-1.08.7-.33.33-.53.64-.7 1.08-.12.3-.26.8-.3 1.7-.06 1.1-.06 1.4-.06 4s0 2.9.06 4c.04.9.18 1.4.3 1.7.17.44.37.75.7 1.08.33.33.64.53 1.08.7.3.12.8.26 1.7.3 1.1.06 1.4.06 4 .06s2.9 0 4-.06c.9-.04 1.4-.18 1.7-.3.44-.17.75-.37 1.08-.7.33-.33.53-.64.7-1.08.12-.3.26-.8.3-1.7.06-1.1.06-1.4.06-4s0-2.9-.06-4c-.04-.9-.18-1.4-.3-1.7-.17-.44-.37-.75-.7-1.08-.33-.33-.64-.53-1.08-.7-.3-.12-.8-.26-1.7-.3-1.1-.06-1.4-.18-1.7-.3zM12 7a5 5 0 110 10 5 5 0 010-10zm0 1.8a3.2 3.2 0 100 6.4 3.2 3.2 0 000-6.4zm5.2-2.5a1.17 1.17 0 110 2.34 1.17 1.17 0 010-2.34z"/>
      </svg>
    </a>

    <a href="https://www.tiktok.com/@shockers_waseda" aria-label="TikTok">
      <svg viewBox="0 0 24 24">
        <path d="M12.525.02c1.31-.02 2.61-.01 3.91-.01.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93v7.2c0 1.61-.6 3.16-1.67 4.29-1.08 1.16-2.6 1.83-4.22 1.91-1.63.08-3.25-.43-4.48-1.48-1.24-1.06-1.99-2.58-2.1-4.21-.12-1.63.4-3.25 1.44-4.49 1.05-1.25 2.57-2 4.22-2.12v4.06c-.45.02-.9.2-1.21.53-.32.33-.51.77-.52 1.23-.01.47.16.92.48 1.25.32.33.77.53 1.23.55.48.01.94-.14 1.28-.46.34-.31.55-.75.58-1.21V.02z"/>
      </svg>
    </a>

    <a href="https://www.youtube.com/@shockers4796" aria-label="YouTube">
      <svg viewBox="0 0 24 24">
        <path d="M23 12s0-3.4-.44-5A2.9 2.9 0 0020.5 5C18.9 4.6 12 4.6 12 4.6s-6.9 0-8.5.4A2.9 2.9 0 001.44 7C1 8.6 1 12 1 12s0 3.4.44 5A2.9 2.9 0 003.5 19c1.6.4 8.5.4 8.5.4s6.9 0 8.5-.4a2.9 2.9 0 002.06-2C23 15.4 23 12 23 12zM9.8 15.5v-7l6 3.5-6 3.5z"/>
        </svg>
    </a>

  </div>

  <button class="nav-toggle" id="nav-toggle" aria-label="menu">
    <span></span>
    <span></span>
    <span></span>
  </button>

</header>

<main>

<!-- =========================
     ABOUT
========================= -->

<section id="about">

  <div class="section-head">
    <h2 class="en">ABOUT <span>SHOCKERS</span></h2>
    <span class="jp">チーム紹介</span>
  </div>

  <div class="about-grid">

    <div class="about-photos">
      <div class="photo photo-1">
        <img src="about-shockers1.jpeg" alt="SHOCKERS 1">
      </div>

      <div class="photo photo-2">
        <img src="about-shockers2.jpg" alt="SHOCKERS 2">
      </div>

      <div class="photo photo-3">
        <img src="about-shockers3.jpeg" alt="SHOCKERS 3">
      </div>
    </div>

    <div>

      <p class="about-name">
        早稲田大学 男子チアリーディングチーム
      </p>

      <h3 class="about-title">
        世界的にも珍しい、<em>男子だけ</em>のチアリーディングチーム。
      </h3>

      <div class="about-body">
        <p>
          僕たちは、世界的にも珍しく男子だけで構成されたチアリーディングチーム、SHOCKERSです。
        </p>

        <p>
          「日本を元気に、世界を笑顔に」をモットーに、2004年のチーム発足以降、
          様々なステージにてパフォーマンスさせていただいております。
          演技を見てくださった方々が明日への活力を得られるよう、日々の練習に励んでいます。
        </p>

        <p>
          早稲田祭や単独公演、アメリカ大会出場を始めとして、
          地域や企業様のイベント等にも出演しております。
          男子大学生ならではの元気さや力強さを活かし、
          皆さまに迫力ある演技をお届けいたします。
        </p>
      </div>

      <div class="media-history">

        <h4>主なメディア出演履歴</h4>

        <ul>
          <li>
            <span class="yr">2016</span>
            <span>テレビ朝日「MUSIC STATION」</span>
          </li>

          <li>
            <span class="yr">2016</span>
            <span>日本テレビ「嵐にしやがれ」</span>
          </li>

          <li>
            <span class="yr">2018</span>
            <span>テレビ朝日「MUSIC STATION」</span>
          </li>

          <li>
            <span class="yr">2019</span>
            <span>NHK「紅白歌合戦」</span>
          </li>

          <li>
            <span class="yr">2025</span>
            <span>早稲田祭ステージ USJコラボ</span>
          </li>
          
          <li>
            <span class="yr">2025</span>
            <span>日本テレビ「news every.」</span>
          </li>
        </ul>

      </div>

      <a class="about-cta" href="#contact">
        出演依頼はこちら
      </a>

    </div>

  </div>

</section>

<!-- =========================
     MEMBERS
========================= -->

<section id="members">

  <div class="section-head">
    <h2 class="en">MEM<span>B</span>ERS</h2>
    <span class="jp">メンバー紹介</span>
  </div>

  <div class="member-tabs">
    <button class="tab-btn active" data-gen="all">ALL</button>
    <button class="tab-btn" data-gen="21">21st</button>
    <button class="tab-btn" data-gen="22">22nd</button>
    <button class="tab-btn" data-gen="23">23rd</button>
  </div>

  <div class="members-grid">

    <!-- 21st -->

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-role">代表</span>
        <span class="member-bg-num">21</span>
        <img src="gel.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">GELBALL</p>
        <h3 class="member-name">ジェルボール</h3>
        <p class="member-faculty">先進理工学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-role">副代表</span>
        <span class="member-bg-num">21</span>
        <img src="11th.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">11th GENTA</p>
        <h3 class="member-name">11人目の元太</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-role">練習長</span>
        <span class="member-bg-num">21</span>
        <img src="05.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">OKAMOTO 05</p>
        <h3 class="member-name">おかもと05</h3>
        <p class="member-faculty">先進理工学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-role">会計</span>
        <span class="member-bg-num">21</span>
        <img src="minamo.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">MINAMO</p>
        <h3 class="member-name">水面</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">21</span>
        <img src="izawa.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">IZAWA GRENADE</p>
        <h3 class="member-name">伊沢グレネード</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">21</span>
        <img src="gonbe.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">GONBE</p>
        <h3 class="member-name">ゴンベ</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">21</span>
        <img src="shumi.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SHUMIKEN</p>
        <h3 class="member-name">手美犬</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">21</span>
        <img src="daibo.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">DYNAMITE BODY</p>
        <h3 class="member-name">ダイナマイトボディ</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">TOP/BASE</span>
        <span class="member-bg-num">21</span>
        <img src="tan.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TANJIRO Jr.</p>
        <h3 class="member-name">たん二郎Jr.</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">21</span>
        <img src="ban.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">BANGBANG-G</p>
        <h3 class="member-name">棒棒鶏</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">21</span>
        <img src="poc.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">PEACE OF CAKE</p>
        <h3 class="member-name">Peace of cake</h3>
        <p class="member-faculty">政治経済学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">21</span>
        <img src="boku.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">BOKUBOKU</p>
        <h3 class="member-name">ぼくぼく</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">21</span>
        <img src="pro.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">PROSMA</p>
        <h3 class="member-name">ぷろすま</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">21</span>
        <img src="tore.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TRENDY</p>
        <h3 class="member-name">トレンディ</h3>
        <p class="member-faculty">駒澤大学</p>
      </div>
    </div>

    <div class="member-card" data-gen="21">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">21</span>
        <img src="angel.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">ANGEL</p>
        <h3 class="member-name">エンジェル</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <!-- 22nd -->

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">22</span>
        <img src="anpo.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">ANPO MAMORU</p>
        <h3 class="member-name">安保守</h3>
        <p class="member-faculty">法学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">22</span>
        <img src="bata.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">GLAMOROUS BUTTERFLY</p>
        <h3 class="member-name">美蝶々</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">22</span>
        <img src="shumai.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SHUMAI</p>
        <h3 class="member-name">ｼｭｳﾏｲ</h3>
        <p class="member-faculty">社会科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">22</span>
        <img src="srfusen.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SR.FUSEN</p>
        <h3 class="member-name">Sr.付箋</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">22</span>
        <img src="seto.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SETOKAN</p>
        <h3 class="member-name">せとかん</h3>
        <p class="member-faculty">国際教養学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">22</span>
        <img src="dug.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">DUGTRIO</p>
        <h3 class="member-name">ダグトリオ</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">22</span>
        <img src="a.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TANAKA A</p>
        <h3 class="member-name">田中A</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">22</span>
        <img src="mio.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">CHANMIO</p>
        <h3 class="member-name">ちゃんみお</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">22</span>
        <img src="tuki.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TUKI.(48)</p>
        <h3 class="member-name">tuki.(48)</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">22</span>
        <img src="toni-toni.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">#TONY TONY AKIO</p>
        <h3 class="member-name">#トニートニーアキオ</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">22</span>
        <img src="hub.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">HUB</p>
        <h3 class="member-name">HUB</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">22</span>
        <img src="yamada.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">YAMADA DENKI</p>
        <h3 class="member-name">山田殿騎</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">22</span>
        <img src="toro.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TORO</p>
        <h3 class="member-name">とろ</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="22">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">22</span>
        <img src="salmon.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SALMON</p>
        <h3 class="member-name">サーモン</h3>
        <p class="member-faculty">駒澤大学</p>
      </div>
    </div>


    <!-- 23rd -->

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">23</span>
        <img src="umbrella.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">UMBRELLA</p>
        <h3 class="member-name">ｱﾝｯブレラ</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">23</span>
        <img src="sax.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">EVENORMAL SAX</p>
        <h3 class="member-name">イブノーマルSAX</h3>
        <p class="member-faculty">国際教養学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">23</span>
        <img src="tiger.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">ULTRAMAN TIGA</p>
        <h3 class="member-name">ウルトラマン虎</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="guts.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">GUTS GEAR</p>
        <h3 class="member-name">ガッツギア</h3>
        <p class="member-faculty">政治経済学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">23</span>
        <img src="kanade.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">KANADE CANNON</p>
        <h3 class="member-name">奏キャノン</h3>
        <p class="member-faculty">国際教養学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="kaba.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">KABAYAKI-SAN TARO JR.</p>
        <h3 class="member-name">蒲焼さん太郎Jr.</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="4k.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">GUANGDONG 4K</p>
        <h3 class="member-name">広東4K</h3>
        <p class="member-faculty">文学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="kuchu.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">KUCCHUPE</p>
        <h3 class="member-name">クチュッペ</h3>
        <p class="member-faculty">社会科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">23</span>
        <img src="coro.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">COROCORO</p>
        <h3 class="member-name">コロコロ</h3>
        <p class="member-faculty">政治経済学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">23</span>
        <img src="skyn.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">SKYN</p>
        <h3 class="member-name">SKYN</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">23</span>
        <img src="ise.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">THERAPIST WATANABE</p>
        <h3 class="member-name">セラピスト渡邉</h3>
        <p class="member-faculty">社会科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="second.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">2ND STREET</p>
        <h3 class="member-name">セカ道</h3>
        <p class="member-faculty">法学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">23</span>
        <img src="daigenki.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">DAIGENKI</p>
        <h3 class="member-name">大元気</h3>
        <p class="member-faculty">人間科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE/MIDDLE</span>
        <span class="member-bg-num">23</span>
        <img src="chiro.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">CHIROMAJO</p>
        <h3 class="member-name">ちろまじょ</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="bootis.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TEKOGI BOAT</p>
        <h3 class="member-name">手漕ぎボート</h3>
        <p class="member-faculty">社会科学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">23</span>
        <img src="10garashi.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">10GARASHI</p>
        <h3 class="member-name">十辛子</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">23</span>
        <img src="token.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TOKEN RANP</p>
        <h3 class="member-name">闘犬ランプ</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="2200.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">DUA 2200</p>
        <h3 class="member-name">どぅわぁ2200</h3>
        <p class="member-faculty">法学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">23</span>
        <img src="army.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">TOKUSHU ARMY TIGHTS</p>
        <h3 class="member-name">特守armyタイツ</h3>
        <p class="member-faculty">文学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="banana.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">BANANA OF CAKE</p>
        <h3 class="member-name">バナナノケーキ</h3>
        <p class="member-faculty">商学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">SPOT</span>
        <span class="member-bg-num">23</span>
        <img src="hida.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">HIDA CHANNEL</p>
        <h3 class="member-name">飛騨ちゃんねる</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">TOP</span>
        <span class="member-bg-num">23</span>
        <img src="frasco.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">FRASCO</p>
        <h3 class="member-name">フラスコ</h3>
        <p class="member-faculty">文化構想学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">BASE</span>
        <span class="member-bg-num">23</span>
        <img src="miss.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">MISS.COMPASS</p>
        <h3 class="member-name">Miss.コンパス</h3>
        <p class="member-faculty">政治経済学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">23</span>
        <img src="mon.jpg" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">MON</p>
        <h3 class="member-name">もん</h3>
        <p class="member-faculty">教育学部</p>
      </div>
    </div>

    <div class="member-card" data-gen="23">
      <div class="member-img-wrap">
        <span class="member-pos">MANAGER</span>
        <span class="member-bg-num">23</span>
        <img src="kichi.JPG" alt="選手写真">
      </div>
      <div class="member-info">
        <p class="member-nickname">KICHI</p>
        <h3 class="member-name">きち</h3>
        <p class="member-faculty">社会科学部</p>
      </div>
    </div>

  </div>

</section>

<!-- =========================
     STAGE ARCHIVE
========================= -->

<section id="stage-archive">

  <div class="section-head">
    <h2 class="en">MUSIC <span> ARCHIVE</span></h2>
  </div>

  <style>
    #stage-archive .stage-intro{
      max-width:820px;
    }

    #stage-archive .archive-event{
      margin:0 0 42px;
      padding:0;
      border:1px solid rgba(255,255,255,.12);
      background:linear-gradient(145deg,rgba(255,255,255,.035),rgba(255,255,255,.01));
    }

    #stage-archive .archive-event-head{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:18px;
      padding:22px 24px;
      border-bottom:1px solid rgba(255,204,0,.25);
      background:rgba(255,204,0,.035);
    }

    #stage-archive .archive-event-kicker{
      display:block;
      margin-bottom:6px;
      color:var(--yellow);
      font-size:10px;
      font-weight:900;
      letter-spacing:.18em;
    }

    #stage-archive .archive-event-title{
      margin:0;
      font-size:clamp(20px,2.5vw,30px);
      font-weight:900;
      line-height:1.3;
    }

    #stage-archive .archive-event-meta{
      flex-shrink:0;
      color:rgba(255,255,255,.38);
      font-size:10px;
      font-weight:700;
      letter-spacing:.16em;
    }

    #stage-archive .archive-structures{
      display:grid;
      grid-template-columns:repeat(2,minmax(0,1fr));
      gap:1px;
      background:rgba(255,255,255,.1);
    }

    #stage-archive .archive-structure{
      padding:22px;
      background:#090909;
      min-width:0;
    }

    #stage-archive .archive-structure-head{
      display:flex;
      align-items:flex-start;
      gap:12px;
      margin-bottom:18px;
      padding-bottom:12px;
      border-bottom:1px solid rgba(255,255,255,.12);
    }

    #stage-archive .archive-structure-no{
      width:28px;
      height:28px;
      flex:0 0 28px;
      display:flex;
      align-items:center;
      justify-content:center;
      border:1px solid rgba(255,204,0,.55);
      color:var(--yellow);
      font-size:10px;
      font-weight:900;
    }

    #stage-archive .archive-structure-title{
      margin:0;
      font-size:16px;
      font-weight:900;
      line-height:1.4;
    }

    #stage-archive .archive-song-list{
      display:flex;
      flex-direction:column;
      gap:0;
    }

    #stage-archive .archive-song{
      display:grid;
      grid-template-columns:30px minmax(0,1fr) auto;
      align-items:center;
      gap:10px;
      min-height:48px;
      padding:8px 0;
      border-bottom:1px dashed rgba(255,255,255,.1);
    }

    #stage-archive .archive-song:last-child{
      border-bottom:none;
    }

    #stage-archive .archive-song-no{
      color:rgba(255,204,0,.65);
      font-size:10px;
      font-weight:900;
    }

    #stage-archive .archive-song-title{
      min-width:0;
      color:rgba(255,255,255,.9);
      font-size:13px;
      font-weight:700;
      line-height:1.45;
    }

    #stage-archive .archive-song-artist{
      color:rgba(255,255,255,.4);
      font-size:10px;
      text-align:right;
      white-space:nowrap;
    }

    #stage-archive .archive-song-status{
      grid-column:2 / 4;
      color:rgba(255,255,255,.25);
      font-size:8px;
      letter-spacing:.12em;
      margin-top:-4px;
    }

    #stage-archive .archive-song.confirmed .archive-song-status{
      color:var(--yellow);
    }

    @media(max-width:900px){
      #stage-archive .archive-structures{
        grid-template-columns:1fr;
      }
    }

    @media(max-width:760px){
      #stage-archive .archive-event-head{
        align-items:flex-start;
        flex-direction:column;
        padding:18px;
      }

      #stage-archive .archive-structure{
        padding:18px;
      }

      #stage-archive .archive-song{
        grid-template-columns:26px minmax(0,1fr);
      }

      #stage-archive .archive-song-artist{
        grid-column:2;
        text-align:left;
        white-space:normal;
        margin-top:-4px;
      }

      #stage-archive .archive-song-status{
        grid-column:2;
      }
    }

    /* ===== SONG PLAYER : 2026 OPENING / Destroy ===== */
    .archive-song-playable {
      grid-template-columns: 42px minmax(0, 1fr) minmax(150px, 0.7fr) auto;
      gap: 18px;
      align-items: center;
    }

    .archive-play-btn {
      appearance: none;
      border: 1px solid rgba(255,255,255,.28);
      background: #fff;
      color: #090909;
      min-width: 86px;
      padding: 10px 14px;
      border-radius: 999px;
      font: 800 11px/1 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      letter-spacing: .12em;
      cursor: pointer;
      transition: transform .2s ease, background .2s ease, color .2s ease;
    }

    .archive-play-btn:hover {
      transform: translateY(-2px);
      background: #111;
      color: #fff;
    }

    .archive-play-btn.is-playing {
      background: #111;
      color: #fff;
    }

    .archive-player {
      width: 100%;
      max-width: 560px;
      margin: 10px 0 18px 60px;
      border-radius: 14px;
      overflow: hidden;
      background: #000;
      display: none;
      aspect-ratio: 16 / 9;
    }

    .archive-player.is-open {
      display: block;
    }

    .archive-player iframe {
      width: 100%;
      height: 100%;
      border: 0;
      display: block;
    }

    @media (max-width: 720px) {
      .archive-song-playable {
        grid-template-columns: 34px minmax(0, 1fr) auto;
      }

      .archive-song-playable .archive-song-artist {
        display: none;
      }

      .archive-player {
        margin-left: 0;
      }
    }

  </style>

  <p class="stage-intro">

  </p>

  <div class="stage-filters" role="tablist" aria-label="年代で絞り込む">
    <button class="stage-filter active" data-stage-year="all">ALL</button>
    <button class="stage-filter" data-stage-year="ステ2026">SHOCKERS STAGE 2026 常翔</button>
    <button class="stage-filter" data-stage-year="早稲祭2026">早稲田祭 2026</button>
    <button class="stage-filter" data-stage-year="フェス2026">SHOCKERS FESTIVAL 2026</button>
  </div>

  <div class="stage-year-block" data-stage-block="ステ2026">

    <div class="stage-year-head">
      <div class="stage-year-title">
        <span class="year">21st PRI<span>D</span>E</span>
      </div>
    </div>

    <div class="archive-events">

      <article class="archive-event">

        <div class="archive-event-head">
          <div>
            <span class="archive-event-kicker">早稲田大学 大隈記念講堂</span>
            <h3 class="archive-event-title">SHOCKERS STAGE 2026 常翔</h3>
          </div>
          <span class="archive-event-meta">2026/09/21</span>
        </div>

        <div class="archive-structures">

          <div class="archive-structure">
            <div class="archive-structure-head">
              <span class="archive-structure-no">01</span>
              <h4 class="archive-structure-title">オープン構成</h4>
            </div>

            <div class="archive-song-list">

              <div class="archive-song archive-song-playable" data-youtube-id="MCSgR4q-q-Q">
                <span class="archive-song-no">01</span>
                <span class="archive-song-title">Destroy / Zatox</span>
                <button class="archive-play-btn" type="button" aria-label="Destroyを再生">▶ PLAY</button>
              </div>

              <div class="archive-song" archive-song-playable" data-youtube-id="https://www.youtube.com/watch?v=dSJdNUgqqXI">
                <span class="archive-song-no">02</span>
                <span class="archive-song-title">A New World / Cyber</span>
                <button class="archive-play-btn" type="button" aria-label="A New Worldを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">03</span>
                <span class="archive-song-title">We Got the Moves / Electric Callboy</span>
                <button class="archive-play-btn" type="button" aria-label="We Got the Movesを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">04</span>
                <span class="archive-song-title">82nd All the Way / Amaranthe</span>
                <button class="archive-play-btn" type="button" aria-label="82nd All the Wayを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">05</span>
                <span class="archive-song-title">body bag (feat. robbietheused) / mgk, YUNGBLUD & The Used</span>
                <button class="archive-play-btn" type="button" aria-label="body bagを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">06</span>
                <span class="archive-song-title">Top Gun Tglc 2026 / CheerMusicPro</span>
                <button class="archive-play-btn" type="button" aria-label="Top Gun Tglc 2026を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">07</span>
                <span class="archive-song-title">No Surrender / Beast in Black</span>
                <button class="archive-play-btn" type="button" aria-label="No Surrenderを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">08</span>
                <span class="archive-song-title">Dance, Kid, Dance / Shinedown</span>
                <button class="archive-play-btn" type="button" aria-label="Dance, Kid, Danceを再生">▶ PLAY</button>
              </div>

            </div>
          </div>

          <div class="archive-structure">
            <div class="archive-structure-head">
              <span class="archive-structure-no">02</span>
              <h4 class="archive-structure-title">就活生構成</h4>
            </div>

            <div class="archive-song-list">

              <div class="archive-song">
                <span class="archive-song-no">01</span>
                <span class="archive-song-title">予感 / SUPER BEAVER</span>
                <button class="archive-play-btn" type="button" aria-label="予感を再生">▶ PLAY</button>
              </div>


            </div>
          </div>

          <div class="archive-structure">
            <div class="archive-structure-head">
              <span class="archive-structure-no">03</span>
              <h4 class="archive-structure-title">夏構成</h4>
            </div>

            <div class="archive-song-list">

              <div class="archive-song">
                <span class="archive-song-no">01</span>
                <span class="archive-song-title">GO!!! / FLOW</span>
                <button class="archive-play-btn" type="button" aria-label="GO!!!を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">02</span>
                <span class="archive-song-title">departure! / 小野正利</span>
                <button class="archive-play-btn" type="button" aria-label="departure!を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">03</span>
                <span class="archive-song-title">No.1 / DISH//</span>
                <button class="archive-play-btn" type="button" aria-label="No.1を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">04</span>
                <span class="archive-song-title">CRAZA NOISY BIZARRE TOWN / THE DU</span>
                <button class="archive-play-btn" type="button" aria-label="CRAZA NOISY BIZARRE TOWNを再生">▶ PLAY</button>
              </div>

            </div>
          </div>

          <div class="archive-structure">
            <div class="archive-structure-head">
              <span class="archive-structure-no">04</span>
              <h4 class="archive-structure-title">期別構成</h4>
            </div>

            <div class="archive-song-list">

              <div class="archive-song">
                <span class="archive-song-no">01</span>
                <span class="archive-song-title">こっから / SixTONES</span>
                <button class="archive-play-btn" type="button" aria-label="こっからを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">02</span>
                <span class="archive-song-title">Anything Goes! / 大黒魔季</span>
                <button class="archive-play-btn" type="button" aria-label="Anything Goes!を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">03</span>
                <span class="archive-song-title">超最強 / 超ときめき♡宣伝部</span>
                <button class="archive-play-btn" type="button" aria-label="超最強を再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">04</span>
                <span class="archive-song-title">トンツカタンタン / クレイジーウォウウォ!!</span>
                <button class="archive-play-btn" type="button" aria-label="トンツカタンタンを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">05</span>
                <span class="archive-song-title">悲しみなんて笑い飛ばせ / FUNKY MONKEY BABYS</span>
                <button class="archive-play-btn" type="button" aria-label="悲しみなんて笑い飛ばせを再生">▶ PLAY</button>
              </div>

            </div>
          </div>

          <div class="archive-structure">
            <div class="archive-structure-head">
              <span class="archive-structure-no">05</span>
              <h4 class="archive-structure-title">エンド構成</h4>
            </div>

            <div class="archive-song-list">

              <div class="archive-song archive-song-playable">
                <span class="archive-song-no">01</span>
                <span class="archive-song-title">Fight For Something (feat.Max P.) / Brennan Heart & Coone</span>
                <button class="archive-play-btn" type="button" aria-label="Fight For Somethingを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">02</span>
                <span class="archive-song-title">Shame On Me / Catch Your Breath</span>
                <button class="archive-play-btn" type="button" aria-label="Shame On Meを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">03</span>
                <span class="archive-song-title">Don't Trust Me / 3OH!3</span>
                <button class="archive-play-btn" type="button" aria-label="Don't Trust Meを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">04</span>
                <span class="archive-song-title">Hard Knockin' Beats(2018 Edit) / Brennan Heart & TNT</span>
                <button class="archive-play-btn" type="button" aria-label="Hard Knockin' Beatsを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">05</span>
                <span class="archive-song-title">We Could Be Legends / Outskrts</span>
                <button class="archive-play-btn" type="button" aria-label="We Could Be Legendsを再生">▶ PLAY</button>
              </div>

              <div class="archive-song">
                <span class="archive-song-no">06</span>
                <span class="archive-song-title">You Who Swallowed a Falling Star / Galleons</span>
                <button class="archive-play-btn" type="button" aria-label="You Who Swallowed a Falling Starを再生">▶ PLAY</button>
              </div>


            </div>
          </div>

        </div>
      </article>
    </div>


    <div class="stage-year-block" data-stage-block="早稲祭2026">
    <div class="archive-events">

      <article class="archive-event">

        <div class="archive-event-head">
          <div>
            <span class="archive-event-kicker">早稲田大学</span>
            <h3 class="archive-event-title">早稲田祭 2026</h3>
          </div>
          <span class="archive-event-meta">2026/11/07 & 2026/11/08</span>
        </div>
      </article>
    </div>
        

    <div class="stage-year-block" data-stage-block="フェス2026">
    <div class="archive-events">

      <article class="archive-event">

        <div class="archive-event-head">
          <div>
            <span class="archive-event-kicker"></span>
            <h3 class="archive-event-title">SHOCKERS FESTIVAL 2026</h3>
          </div>
          <span class="archive-event-meta">2026/12/22</span>
        </div>
      </article>
    </div>
  </div>


</section>


<!-- =========================
     NEWS
========================= -->

<section id="news">

  <div class="section-head">
    <h2 class="en">NE<span>W</span>S</h2>
    <span class="jp">お知らせ</span>
  </div>

  <div class="news-list">

    <a class="news-item" href="#" data-news="shockers stage 2026">
      <span class="news-date">2026.09.21</span>
      <span class="news-tag">EVENT</span>
      <span class="news-title">SHOCKERS STAGE 2026 常翔</span>
      <span class="news-arrow"></span>
    </a>

    <a class="news-item" href="#" data-news="koc">
      <span class="news-date">2026.08.31</span>
      <span class="news-tag">EVENT</span>
      <span class="news-title">KOC紅白チア合戦 出演のご報告</span>
      <span class="news-arrow"></span>
    </a>

    <a class="news-item" href="#" data-news="inage">
      <span class="news-date">2026.08.22</span>
      <span class="news-tag">EVENT</span>
      <span class="news-title">アイプレイス稲毛 出演のご報告</span>
      <span class="news-arrow"></span>
    </a>

    <a class="news-item" href="#" data-news="ikiiki">
      <span class="news-date">2026.08.14</span>
      <span class="news-tag">EVENT</span>
      <span class="news-title">神明いきいきプラザ イベント出演のご報告</span>
      <span class="news-arrow"></span>
    </a>

    <a class="news-item" href="#" data-news="kitakaze">
      <span class="news-date">2026.07.12</span>
      <span class="news-tag">TEAM</span>
      <span class="news-title">北風祭 出演のご報告</span>
      <span class="news-arrow"></span>
    </a>

  </div>

</section>

<!-- =========================
     NEWS LIGHTBOX (photo modal)
========================= -->

<div class="news-modal" id="news-modal" aria-hidden="true">
  <div class="news-modal-inner" role="dialog" aria-modal="true" aria-labelledby="news-modal-title">
    <div class="news-modal-head">
      <div>
        <div class="news-modal-meta">
          <span class="news-modal-tag" id="news-modal-tag"></span>
          <span class="news-modal-date" id="news-modal-date"></span>
        </div>
        <h3 class="news-modal-title" id="news-modal-title"></h3>
      </div>
      <button class="news-modal-close" id="news-modal-close" type="button" aria-label="閉じる"></button>
    </div>
    <div class="news-modal-grid" id="news-modal-grid"></div>
  </div>
</div>

<div class="news-lightbox" id="news-lightbox" aria-hidden="true">
  <div class="news-lightbox-frame">
    <img id="news-lightbox-img" src="" alt="">
    <button class="news-lightbox-close" id="news-lightbox-close" type="button" aria-label="閉じる"></button>
    <button class="news-lightbox-prev" id="news-lightbox-prev" type="button" aria-label="前の写真"></button>
    <button class="news-lightbox-next" id="news-lightbox-next" type="button" aria-label="次の写真"></button>
    <p class="news-lightbox-cap">
      <span class="news-lightbox-count" id="news-lightbox-count"></span>
      <span id="news-lightbox-caption"></span>
    </p>
  </div>
</div>

<!-- =========================
     GOODS
========================= -->

<section id="goods">

  <div class="section-head">
    <h2 class="en">GOO<span>D</span>S</h2>
    <span class="jp">グッズ</span>
  </div>

  <div class="goods-grid">

    <div class="goods-card">
      <div class="mark">S</div>
      <p class="g-name"></p>
      <p class="g-status">COMING SOON</p>
    </div>

    <div class="goods-card">
      <div class="mark">S</div>
      <p class="g-name"></p>
      <p class="g-status">COMING SOON</p>
    </div>

    <div class="goods-card">
      <div class="mark">S</div>
      <p class="g-name"></p>
      <p class="g-status">COMING SOON</p>
    </div>

    <div class="goods-card">
      <div class="mark">S</div>
      <p class="g-name"></p>
      <p class="g-status">COMING SOON</p>
    </div>

  </div>

</section>

<!-- =========================
     GALLERY
========================= -->

<section id="gallery">

  <div class="section-head">
    <h2 class="en">GALLE<span>R</span>Y</h2>
    <span class="jp">ギャラリー</span>
  </div>

  <div class="gen-block">

    <div class="gen-title">
      <span class="num">21st</span>
      <span class="label">GENERATION</span>
    </div>

    <div class="gen-grid">
      <div class="g-item i1">
        <img src="21st1.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i2">
        <img src="21st2.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i3">
        <img src="21st3.JPG" alt="SHOCKERS">
      </div>
      <div class="g-item i4">
        <img src="21st4.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i5">
        <img src="21st5.jpg" alt="SHOCKERS">
      </div>
    </div>

  </div>

  <div class="gen-block">

    <div class="gen-title">
      <span class="num">22nd</span>
      <span class="label">GENERATION</span>
    </div>

    <div class="gen-grid">
      <div class="g-item i1">
        <img src="22nd2.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i2">
        <img src="22nd1.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i3">
        <img src="22nd3.JPG" alt="SHOCKERS">
      </div>
      <div class="g-item i4">
        <img src="22nd4.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i5">
        <img src="22nd5.jpg" alt="SHOCKERS">
      </div>
    </div>

  </div>

  <div class="gen-block">

    <div class="gen-title">
      <span class="num">23rd</span>
      <span class="label">GENERATION</span>
    </div>

    <div class="gen-grid">
      <div class="g-item i1">
        <img src="23rd1.JPG" alt="SHOCKERS">
      </div>
      <div class="g-item i2">
        <img src="23rd2.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i3">
        <img src="23rd5.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i4">
        <img src="23rd3.jpg" alt="SHOCKERS">
      </div>
      <div class="g-item i5">
        <img src="23rd4.jpg" alt="SHOCKERS">
      </div>
    </div>

  </div>

</section>

<!-- =========================
     CONTACT
========================= -->

<section id="contact">

  <div class="section-head">
    <h2 class="en">CONTA<span>C</span>T</h2>
    <span class="jp">お問い合わせ</span>
  </div>

  <div class="contact-wrap">

    <div class="contact-box">

      <h3>出演依頼</h3>

      <p>
        イベント・企業様・地域行事等への出演依頼は、
        下記メールアドレスまでご連絡ください。
        担当者より折り返しご案内いたします。
      </p>

      <a class="contact-mail" href="mailto:shockers.cheer.waseda@gmail.com">
        shockers.cheer.waseda@gmail.com
      </a>

    </div>

    <div class="contact-box">

      <h3>その他のお問い合わせ</h3>

      <p>
        当Webサイトの内容、グッズ、チケットに関するお問い合わせは、
        下記メールアドレスまでご連絡ください。
      </p>

      <a class="contact-mail" href="mailto:shockersweb@gmail.com">
        shockersweb@gmail.com
      </a>

    </div>

  </div>

  <div class="contact-note">

    <p>SHOCKERS 公式SNS</p>

    <div class="contact-sns">

      <a href="https://x.com/SHOCKERS_waseda" aria-label="X">
        <svg viewBox="0 0 24 24">
          <path d="M18.9 2H22l-7.6 8.7L23.3 22h-7l-5.5-7.1L4.4 22H1.3l8.1-9.3L1 2h7.2l5 6.6L18.9 2zm-1.2 18h1.9L7.4 3.9H5.4L17.7 20z"/>
        </svg>
      </a>

      <a href="https://www.instagram.com/waseda_shockers/" aria-label="Instagram">
        <svg viewBox="0 0 24 24">
          <path d="M12 2c2.7 0 3.1 0 4.1.06 1.1.05 1.8.2 2.4.45.7.27 1.2.6 1.7 1.1.5.5.85 1 1.1 1.7.24.6.4 1.3.45 2.4.06 1 .06 1.4.06 4.1s0 3.1-.06 4.1c-.05 1.1-.2 1.8-.45 2.4-.27.7-.6 1.2-1.1 1.7-.5.5-1 .85-1.7 1.1-.6.24-1.3.4-2.4.45-1 .06-1.4.06-4.1.06s-3.1 0-4.1-.06c-1.1-.05-1.8-.2-2.4-.45-.7-.27-1.2-.6-1.7-1.1-.5-.5-.85-1-1.1-1.7-.24-.6-.4-1.3-.45-2.4C2 15.1 2 14.7 2 12s0-3.1.06-4.1c.05-1.1.2-1.8.45-2.4.27-.7.6-1.2 1.1-1.7.5-.5 1-.85 1.7-1.1.6-.24 1.3-.4 2.4-.45C8.9 2 9.3 2 12 2zm0 1.8c-2.6 0-2.9 0-4 .06-.9.04-1.4.18-1.7.3-.44.17-.75.37-1.08.7-.33.33-.53.64-.7 1.08-.12.3-.26.8-.3 1.7-.06 1.1-.06 1.4-.06 4s0 2.9.06 4c.04.9.18 1.4.3 1.7.17.44.37.75.7 1.08.33.33.64.53 1.08.7.3.12.8.26 1.7.3 1.1.06 1.4.06 4 .06s2.9 0 4-.06c.9-.04 1.4-.18 1.7-.3.44-.17.75-.37 1.08-.7.33-.33.53-.64.7-1.08.12-.3.26-.8.3-1.7.06-1.1.06-1.4.06-4s0-2.9-.06-4c-.04-.9-.18-1.4-.3-1.7-.17-.44-.37-.75-.7-1.08-.33-.33-.64-.53-1.08-.7-.3-.12-.8-.26-1.7-.3-1.1-.06-1.4-.06-4-.06zM12 7a5 5 0 110 10 5 5 0 010-10zm0 1.8a3.2 3.2 0 100 6.4 3.2 3.2 0 000-6.4zm5.2-2.5a1.17 1.17 0 110 2.34 1.17 1.17 0 010-2.34z"/>
        </svg>
      </a>

      <a href="https://www.tiktok.com/@shockers_waseda" aria-label="TikTok">
        <svg viewBox="0 0 24 24">
          <path d="M12.525.02c1.31-.02 2.61-.01 3.91-.01.08 1.53.63 3.09 1.75 4.17 1.12 1.11 2.7 1.62 4.24 1.79v4.03c-1.44-.05-2.89-.35-4.2-.97-.57-.26-1.1-.59-1.62-.93v7.2c0 1.61-.6 3.16-1.67 4.29-1.08 1.16-2.6 1.83-4.22 1.91-1.63.08-3.25-.43-4.48-1.48-1.24-1.06-1.99-2.58-2.1-4.21-.12-1.63.4-3.25 1.44-4.49 1.05-1.25 2.57-2 4.22-2.12v4.06c-.45.02-.9.2-1.21.53-.32.33-.51.77-.52 1.23-.01.47.16.92.48 1.25.32.33.77.53 1.23.55.48.01.94-.14 1.28-.46.34-.31.55-.75.58-1.21V.02z"/>
        </svg>
      </a>

      <a href="https://www.youtube.com/@shockers4796" aria-label="YouTube">
        <svg viewBox="0 0 24 24">
          <path d="M23 12s0-3.4-.44-5A2.9 2.9 0 0020.5 5C18.9 4.6 12 4.6 12 4.6s-6.9 0-8.5.4A2.9 2.9 0 001.44 7C1 8.6 1 12 1 12s0 3.4.44 5A2.9 2.9 0 003.5 19c1.6.4 8.5.4 8.5.4s6.9 0 8.5-.4a2.9 2.9 0 002.06-2C23 15.4 23 12 23 12zM9.8 15.5v-7l6 3.5-6 3.5z"/>
        </svg>
      </a>

    </div>

  </div>

</section>

<footer>

  <div class="foot-icon">
    <img src="shockers-logo.png" alt="SHOCKERS">
  </div>

  <p>
    SHOCKERS since 2004 / Waseda University Men's Cheerleading Team
  </p>

</footer>

</main>

<script>

  /* =========================
     OPENING
  ========================= */

  const opening = document.getElementById('opening');
  const header = document.getElementById('site-header');
  const enterCue = document.getElementById('enter-cue');
  const body = document.body;

  function enterSite(){
    opening.classList.add('hide');
    header.classList.add('show');
    body.classList.remove('locked');

    setTimeout(()=>{
      opening.style.display='none';
    },1100);
  }

  enterCue.addEventListener('click',enterSite);

  opening.addEventListener('click',enterSite);

  setTimeout(enterSite,9000);


  /* =========================
     MEMBER FILTER
  ========================= */

  const memberTabs = document.querySelectorAll('.tab-btn');
  const memberCards = document.querySelectorAll('.member-card');

  memberTabs.forEach(button=>{

    button.addEventListener('click',()=>{

      const generation = button.dataset.gen;

      memberTabs.forEach(btn=>{
        btn.classList.remove('active');
      });

      button.classList.add('active');

      memberCards.forEach(card=>{

        if(
          generation === 'all' ||
          card.dataset.gen === generation
        ){
          card.style.display='';
        }else{
          card.style.display='none';
        }

      });

    });

  });


  /* =========================
     STAGE ARCHIVE FILTER
  ========================= */

  const stageFilters =
    document.querySelectorAll('.stage-filter');

  const stageBlocks =
    document.querySelectorAll('.stage-year-block');

  stageFilters.forEach(button=>{

    button.addEventListener('click',()=>{

      const year =
        button.dataset.stageYear;

      stageFilters.forEach(btn=>{
        btn.classList.remove('active');
      });

      button.classList.add('active');

      stageBlocks.forEach(block=>{

        block.classList.toggle(
          'is-hidden',
          year !== 'all' &&
          block.dataset.stageBlock !== year
        );

      });

    });

  });


  /* =========================
     MOBILE NAV
  ========================= */

  const navToggle =
    document.getElementById('nav-toggle');

  const siteNav =
    document.getElementById('site-nav');

  navToggle.addEventListener('click',()=>{
    siteNav.classList.toggle('open');
  });

  document
    .querySelectorAll('#site-nav a')
    .forEach(a=>{

      a.addEventListener('click',()=>{
        siteNav.classList.remove('open');
      });

    });


  /* =========================
     SONG PLAYER (全曲共通)
     ---------------------------------
     各 .archive-song に data-youtube-id="動画ID"
     を付けておくと、PLAYボタンでその場に
     ミュージックビデオを埋め込んで再生します。

     data-youtube-id が無い曲は、動画IDが
     未登録なので、代わりにYouTube検索結果を
     新しいタブで開きます（曲名 + アーティスト名で検索）。
     あとから正しい動画が見つかったら、その曲の
     .archive-song に data-youtube-id="XXXXXXXXXXX"
     を追加するだけで、その場再生に切り替わります。
  ========================= */

  document.querySelectorAll('.archive-song').forEach(song=>{

    const button = song.querySelector('.archive-play-btn');
    if(!button) return;

    // 再生プレイヤー用のdivを、この曲の直後に用意する
    const player = document.createElement('div');
    player.className = 'archive-player';
    player.setAttribute('aria-hidden','true');
    song.insertAdjacentElement('afterend', player);

    const titleEl = song.querySelector('.archive-song-title');
    const titleText = titleEl ? titleEl.textContent.trim() : '';
    const youtubeId = song.dataset.youtubeId || '';

    function closePlayer(){
      player.innerHTML = '';
      player.classList.remove('is-open');
      player.setAttribute('aria-hidden','true');
      button.classList.remove('is-playing');
      button.textContent = '▶ PLAY';
    }

    function openPlayer(){
      const iframe = document.createElement('iframe');
      iframe.src = `https://www.youtube-nocookie.com/embed/${youtubeId}?autoplay=1&playsinline=1&rel=0`;
      iframe.title = titleText;
      iframe.allow = 'autoplay; encrypted-media; picture-in-picture';
      iframe.allowFullscreen = true;

      player.appendChild(iframe);
      player.classList.add('is-open');
      player.setAttribute('aria-hidden','false');
      button.classList.add('is-playing');
      button.textContent = '■ STOP';
    }

    button.addEventListener('click', ()=>{

      if(youtubeId){
        // 動画IDが分かっている曲 → その場で再生 / 停止
        const isOpen = player.classList.contains('is-open');
        if(isOpen){
          closePlayer();
        }else{
          openPlayer();
        }
        return;
      }

      // 動画IDが未登録の曲 → YouTube検索結果を新しいタブで開く
      const query = encodeURIComponent(titleText.replace(' / ', ' '));
      window.open(
        `https://www.youtube.com/results?search_query=${query}`,
        '_blank',
        'noopener'
      );

    });

  });


  /* =========================
     NEWS LIGHTBOX
     ---------------------------------
     NEWSの各行をクリックすると、そのニュースに
     紐づいた写真をモーダルでグリッド表示します。
     さらにサムネイルをクリックすると、
     大きな写真ビューア（前へ/次へ・矢印キー対応）
     で1枚ずつ見られます。

     写真は data-news="news-1" などのIDごとに
     NEWS_PHOTOS で管理しています。
     実際の写真ファイルを下記の src と同じパスに
     置くだけで、その写真がそのまま表示されます。
     まだファイルが無い場合は、SHOCKERSカラーの
     プレースホルダー画像を自動で表示します。
  ========================= */

  const NEWS_PHOTOS = {

    'shockers stage 2026': {
      tag:   'EVENT',
      date:  '2026.09.21',
      title: 'SHOCKERS STAGE 2026 常翔',
      photos: [
        { src:'stage1.JPG', caption:'オープン構成' },
        { src:'stage2.JPG', caption:'オープン構成' },
        { src:'stage3.JPG', caption:'オープン構成' },
        { src:'stage4.JPG', caption:'オープン構成' },
        { src:'stage5.JPG', caption:'オープン構成' },
        { src:'stage6.JPG', caption:'就活生構成' },
        { src:'stage7.JPG', caption:'就活生構成' },
        { src:'stage8.JPG', caption:'就活生構成' },
        { src:'stage9.JPG', caption:'就活生構成' },
        { src:'stage10.JPG', caption:'就活生構成' },
        { src:'stage11.JPG', caption:'夏構成' },
        { src:'stage12.JPG', caption:'夏構成' },
        { src:'stage13.JPG', caption:'夏構成' },
        { src:'stage14.JPG', caption:'夏構成' },
        { src:'stage15.JPG', caption:'夏構成' },
        { src:'stage16.JPG', caption:'23期構成' },
        { src:'stage17.JPG', caption:'23期構成' },
        { src:'stage18.JPG', caption:'23期構成' },
        { src:'stage19.JPG', caption:'23期構成' },
        { src:'stage20.JPG', caption:'23期構成' },
        { src:'stage21.JPG', caption:'22期構成' },
        { src:'stage22.JPG', caption:'22期構成' },
        { src:'stage23.JPG', caption:'22期構成' },
        { src:'stage24.JPG', caption:'22期構成' },
        { src:'stage25.JPG', caption:'22期構成' },
        { src:'stage26.JPG', caption:'21期構成' },
        { src:'stage27.JPG', caption:'21期構成' },
        { src:'stage28.JPG', caption:'21期構成' },
        { src:'stage29.JPG', caption:'21期構成' },
        { src:'stage30.JPG', caption:'21期構成' },
        { src:'stage31.JPG', caption:'エンド構成' },
        { src:'stage32.JPG', caption:'エンド構成' },
        { src:'stage33.JPG', caption:'エンド構成' },
        { src:'stage34.JPG', caption:'エンド構成' },
        { src:'stage35.JPG', caption:'エンド構成' },
        { src:'stage36.JPG', caption:'アンコール構成' },
        { src:'stage37.JPG', caption:'アンコール構成' },
        { src:'stage38.JPG', caption:'アンコール構成' },
        { src:'stage39.JPG', caption:'アンコール構成' },
        { src:'stage40.JPG', caption:'アンコール構成' },
        { src:'stage41.JPG', caption:'メンバーオフショット' },
        { src:'stage42.jpg', caption:'メンバーオフショット' },
        { src:'stage43.JPG', caption:'メンバーオフショット' },
        { src:'stage44.JPG', caption:'メンバーオフショット' },
        { src:'stage45.JPG', caption:'メンバーオフショット' }
      ]
    },

    'koc': {
      tag:   'EVENT',
      date:  '2026.08.31',
      title: 'KOC紅白チア合戦 出演のご報告',
      photos: [
        { src:'koc1.JPG', caption:'夏構成' },
        { src:'koc2.JPG', caption:'夏構成' },
        { src:'koc3.jpg', caption:'夏構成' },
        { src:'koc4.JPG', caption:'23期構成' },
        { src:'koc5.JPG', caption:'23期構成' },
        { src:'koc6.JPG', caption:'23期構成' },
        { src:'koc7.JPG', caption:'パディハ' },
        { src:'koc8.JPG', caption:'パディハ' },
        { src:'koc9.jpg', caption:'パディハ' },
        { src:'koc10.jpg', caption:'対決の様子' },
        { src:'koc11.jpg', caption:'対決の様子' },
        { src:'koc12.JPG', caption:'メンバーオフショット' },
        { src:'koc13.JPG', caption:'メンバーオフショット' },
        { src:'koc14.JPG', caption:'メンバーオフショット' },
        { src:'koc15.JPG', caption:'メンバーオフショット' }
      ]
    },

    'inage': {
      tag:   'EVENT',
      date:  '2026.08.22',
      title: 'アイプレイス稲毛 出演のご報告',
      photos: [
        { src:'inage1.JPG', caption:'パフォーマンス' },
        { src:'inage2.JPG', caption:'パフォーマンス' },
        { src:'inage3.JPG', caption:'パフォーマンス' },
        { src:'inage4.JPG', caption:'パフォーマンス' },
        { src:'inage5.JPG', caption:'パフォーマンス' }
      ]
    },

    'ikiiki': {
      tag:   'EVENT',
      date:  '2026.08.14',
      title: '神明いきいきプラザ イベント出演のご報告',
      photos: [
        { src:'ikiiki1.JPG', caption:'パフォーマンス' },
        { src:'ikiiki2.JPG', caption:'パフォーマンス' },
        { src:'ikiiki3.JPG', caption:'パフォーマンス' },
        { src:'ikiiki4.JPG', caption:'パフォーマンス' },
        { src:'ikiiki5.JPG', caption:'パフォーマンス' },
        { src:'ikiiki6.JPG', caption:'交流の様子' },
        { src:'ikiiki7.JPG', caption:'交流の様子' },
        { src:'ikiiki8.JPG', caption:'交流の様子' },
        { src:'ikiiki9.JPG', caption:'メンバーオフショット' },
        { src:'ikiiki10.JPG', caption:'メンバーオフショット' }
      ]
    },

    'kitakaze': {
      tag:   'EVENT & TEAM',
      date:  '2026.07.12',
      title: '北風祭出演及び23期デビューのご報告',
      photos: [
        { src:'kitakazesai1.JPG', caption:'パフォーマンス' },
        { src:'kitakazesai2.JPG', caption:'パフォーマンス' },
        { src:'kitakazesai3.JPG', caption:'パフォーマンス' },
        { src:'kitakazesai4.JPG', caption:'パフォーマンス' },
        { src:'kitakazesai5.JPG', caption:'集合写真' },
        { src:'kitakazesai6.JPG', caption:'メンバーオフショット' },
        { src:'kitakazesai7.JPG', caption:'メンバーオフショット' },
        { src:'kitakazesai8.JPG', caption:'メンバーオフショット' },
        { src:'kitakazesai9.JPG', caption:'メンバーオフショット' }
      ]
    },

  };

  // 写真がまだ用意できていない曲・ニュース用の
  // SHOCKERSカラーのプレースホルダー画像を生成する
  function makeNewsPlaceholder(caption){

    const rotate = (Math.random() * 10 - 5).toFixed(1);

    const svg = `
      <svg xmlns="http://www.w3.org/2000/svg" width="640" height="480" viewBox="0 0 640 480">
        <defs>
          <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="#181818"/>
            <stop offset="100%" stop-color="#050505"/>
          </linearGradient>
        </defs>
        <rect width="640" height="480" fill="url(#g)"/>
        <text x="560" y="440" font-size="220" fill="#FFCC00" fill-opacity="0.06"
          font-family="Arial" transform="rotate(${rotate} 560 440)">⚡</text>
        <path d="M18 44 V18 H44" fill="none" stroke="#FFCC00" stroke-width="2"/>
        <path d="M622 436 V462 H596" fill="none" stroke="#FFCC00" stroke-width="2"/>
        <text x="320" y="248" font-size="22" fill="#FFCC00" fill-opacity="0.6"
          font-family="sans-serif" font-weight="900"
          text-anchor="middle" letter-spacing="4">SHOCKERS</text>
        <text x="320" y="278" font-size="11" fill="#ffffff" fill-opacity="0.35"
          font-family="sans-serif" letter-spacing="2"
          text-anchor="middle">PHOTO COMING SOON</text>
      </svg>`;

    return 'data:image/svg+xml;charset=UTF-8,' + encodeURIComponent(svg);
  }

  (function(){

    const modal       = document.getElementById('news-modal');
    const modalTag     = document.getElementById('news-modal-tag');
    const modalDate    = document.getElementById('news-modal-date');
    const modalTitle   = document.getElementById('news-modal-title');
    const modalGrid    = document.getElementById('news-modal-grid');
    const modalClose   = document.getElementById('news-modal-close');

    const lightbox        = document.getElementById('news-lightbox');
    const lightboxImg      = document.getElementById('news-lightbox-img');
    const lightboxCaption  = document.getElementById('news-lightbox-caption');
    const lightboxCount    = document.getElementById('news-lightbox-count');
    const lightboxClose    = document.getElementById('news-lightbox-close');
    const lightboxPrev     = document.getElementById('news-lightbox-prev');
    const lightboxNext     = document.getElementById('news-lightbox-next');

    if(!modal || !lightbox) return;

    let currentPhotos = [];
    let currentIndex = 0;

    function lockScroll(){
      document.body.style.overflow = 'hidden';
    }

    function unlockScrollIfAllClosed(){
      if(
        !modal.classList.contains('is-open') &&
        !lightbox.classList.contains('is-open')
      ){
        document.body.style.overflow = '';
      }
    }

    function openModal(newsId){

      const data = NEWS_PHOTOS[newsId];
      if(!data) return;

      modalTag.textContent = data.tag;
      modalDate.textContent = data.date;
      modalTitle.textContent = data.title;
      currentPhotos = data.photos;

      modalGrid.innerHTML = '';

      data.photos.forEach((photo, i)=>{

        const cell = document.createElement('div');
        cell.className = 'news-modal-photo';

        const img = document.createElement('img');
        img.src = photo.src;
        img.alt = photo.caption;
        img.loading = 'lazy';
        img.onerror = function(){
          this.onerror = null;
          this.src = makeNewsPlaceholder(photo.caption);
        };

        const cap = document.createElement('span');
        cap.className = 'news-modal-photo-cap';
        cap.textContent = photo.caption;

        cell.appendChild(img);
        cell.appendChild(cap);

        cell.addEventListener('click', ()=>{
          openLightbox(i);
        });

        modalGrid.appendChild(cell);

      });

      modal.classList.add('is-open');
      modal.setAttribute('aria-hidden','false');
      lockScroll();

    }

    function closeModal(){
      modal.classList.remove('is-open');
      modal.setAttribute('aria-hidden','true');
      unlockScrollIfAllClosed();
    }

    function renderLightbox(){

      const photo = currentPhotos[currentIndex];
      if(!photo) return;

      lightboxImg.src = photo.src;
      lightboxImg.alt = photo.caption;
      lightboxImg.onerror = function(){
        this.onerror = null;
        this.src = makeNewsPlaceholder(photo.caption);
      };

      lightboxCaption.textContent = photo.caption;
      lightboxCount.textContent =
        (currentIndex + 1) + ' / ' + currentPhotos.length;

    }

    function openLightbox(index){
      currentIndex = index;
      renderLightbox();
      lightbox.classList.add('is-open');
      lightbox.setAttribute('aria-hidden','false');
      lockScroll();
    }

    function closeLightbox(){
      lightbox.classList.remove('is-open');
      lightbox.setAttribute('aria-hidden','true');
      unlockScrollIfAllClosed();
    }

    function showPrev(){
      currentIndex =
        (currentIndex - 1 + currentPhotos.length) % currentPhotos.length;
      renderLightbox();
    }

    function showNext(){
      currentIndex =
        (currentIndex + 1) % currentPhotos.length;
      renderLightbox();
    }

    document
      .querySelectorAll('.news-item[data-news]')
      .forEach(item=>{

        item.addEventListener('click', (e)=>{
          e.preventDefault();
          openModal(item.dataset.news);
        });

      });

    modalClose.addEventListener('click', closeModal);

    modal.addEventListener('click', (e)=>{
      if(e.target === modal) closeModal();
    });

    lightboxClose.addEventListener('click', closeLightbox);
    lightboxPrev.addEventListener('click', showPrev);
    lightboxNext.addEventListener('click', showNext);

    lightbox.addEventListener('click', (e)=>{
      if(e.target === lightbox) closeLightbox();
    });

    document.addEventListener('keydown', (e)=>{

      if(lightbox.classList.contains('is-open')){
        if(e.key === 'Escape') closeLightbox();
        if(e.key === 'ArrowLeft') showPrev();
        if(e.key === 'ArrowRight') showNext();
      }else if(modal.classList.contains('is-open')){
        if(e.key === 'Escape') closeModal();
      }

    });

  })();

</script>

</body>
</html>
