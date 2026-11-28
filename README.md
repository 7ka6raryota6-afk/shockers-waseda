[SHOCKERSホームページ.html](https://github.com/user-attachments/files/35538798/SHOCKERS.html)
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SHOCKERS | 早稲田大学男子チアリーディングチーム</title>
    <!-- SNSアイコン用のFontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --color-black: #000000;
            --color-white: #ffffff;
            --color-yellow: #ffe600;
            --color-dark-gray: #1a1a1a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Helvetica Neue', Arial, 'Hiragino Kaku Gothic ProN', 'Hiragino Sans', Meiryo, sans-serif;
        }

        body {
            background-color: var(--color-black);
            color: var(--color-white);
            line-height: 1.6;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        a {
            color: var(--color-yellow);
            text-decoration: none;
            transition: opacity 0.3s ease;
        }

        a:hover { opacity: 0.7; }
        ul { list-style: none; }

        .placeholder {
            background: repeating-linear-gradient(-45deg, #111, #111 10px, #222 10px, #222 20px);
            border: 2px solid var(--color-yellow);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-yellow);
            font-weight: bold;
            letter-spacing: 2px;
            width: 100%;
            height: 100%;
            min-height: 200px;
        }

        /* 追従ヘッダー */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            height: 80px;
            background-color: rgba(0, 0, 0, 0.9);
            border-bottom: 2px solid var(--color-yellow);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 40px;
            z-index: 1000;
        }

        .header-left { display: flex; align-items: center; gap: 15px; }
        .header-icon {
            width: 40px;
            height: 40px;
            background-color: var(--color-yellow);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-black);
            font-weight: bold;
            font-size: 20px;
        }
        .header-logo {
    display: flex;
    align-items: center;
    height: 60px;
}

.header-logo img {
    height: 55px;
    width: auto;
    display: block;
    object-fit: contain;
}

        .header-nav { display: flex; gap: 30px; }
        .header-nav a { color: var(--color-white); font-weight: bold; font-size: 14px; letter-spacing: 1px; text-transform: uppercase; }
        .header-nav a:hover { color: var(--color-yellow); }
        .header-sns { display: flex; gap: 20px; font-size: 20px; }
        .header-sns a { color: var(--color-white); }
        .header-sns a:hover { color: var(--color-yellow); }

        /* 幕開け (Hero) セクション */
        #hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
            background-color: var(--color-black);
            overflow: hidden;
            /* 背景のフラッシュは少し控えめに */
            animation: bgFlash 1.5s ease-out forwards;
        }

        @keyframes bgFlash {
            0% { background-color: var(--color-black); }
            5% { background-color: rgba(255, 255, 255, 0.2); } /* 少しだけ明るく */
            10% { background-color: var(--color-black); }
            15% { background-color: rgba(255, 255, 255, 0.5); } /* もう少し明るく */
            100% { background-color: var(--color-black); }
        }

        /* リアルな雷の画像を使った演出 */
        .lightning-flash {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            /* 実際に使用する雷の画像のURLを指定してください */
            background-image: url('lightning.jpg'); 
            background-size: cover;
            background-position: center;
            opacity: 0;
            z-index: 3;
            /* 激しくフラッシュさせる */
            animation: lightningStrike 1.5s ease-out forwards;
            /* mix-blend-modeで背景と馴染ませる（よりリアルになる） */
            mix-blend-mode: screen; 
        }

        @keyframes lightningStrike {
            0% { opacity: 0; }
            5% { opacity: 1; }
            10% { opacity: 0; }
            15% { opacity: 0.8; }
            20% { opacity: 0; }
            30% { opacity: 1; }
            100% { opacity: 0; }
        }

        .hero-logo {
            position: absolute;
            z-index: 2;
            max-width: 80%;
            width: 600px;
            opacity: 0;
            filter: drop-shadow(0 0 20px rgba(255, 230, 0, 0.8));
            /* 雷の直後に、少しドスンと登場するイメージ */
            animation: logoIntro 4s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
            animation-delay: 0.8s; 
        }

        @keyframes logoIntro {
            0% { opacity: 0; transform: scale(1.5); } /* 大きな状態から */
            15% { opacity: 1; transform: scale(1); }  /* 通常サイズへ（ドスン）*/
            80% { opacity: 1; transform: scale(1); }  
            100% { opacity: 0; transform: scale(0.9); } 
        }

        /* --- スライドショー --- */
        .hero-slideshow {
            position: absolute;
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            z-index: 1;
            opacity: 0;
            animation: showSlides 1s forwards;
            animation-delay: 4.5s; 
        }

        @keyframes showSlides {
            to { opacity: 1; }
        }

        .slide {
            position: absolute;
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            background-size: cover;
            background-position: center;
            opacity: 0;
            animation: slideAnim 15s infinite;
        }

        .slide:nth-child(1) { animation-delay: 4.5s; }
        .slide:nth-child(2) { animation-delay: 9.5s; }
        .slide:nth-child(3) { animation-delay: 14.5s; }

        @keyframes slideAnim {
            0% { opacity: 0; transform: scale(1); }
            10% { opacity: 1; }
            33% { opacity: 1; }
            43% { opacity: 0; transform: scale(1.05); }
            100% { opacity: 0; }
        }

        /* --- ここから追加：写真のスライドショー --- */
        .hero-slideshow {
            position: absolute;
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            z-index: 1;
            opacity: 0;
            /* ロゴが消えかかる頃に全体を表示し始める */
            animation: showSlides 1s forwards;
            animation-delay: 4.5s; 
        }

        @keyframes showSlides {
            to { opacity: 1; }
        }

        .slide {
            position: absolute;
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%;
            background-size: cover;
            background-position: center;
            opacity: 0;
            /* 3枚の画像を順番にループ (1枚5秒 × 3枚 = 15秒) */
            animation: slideAnim 15s infinite;
        }

        /* 写真ごとの再生開始タイミングをずらす */
        .slide:nth-child(1) { animation-delay: 4.5s; }
        .slide:nth-child(2) { animation-delay: 9.5s; }
        .slide:nth-child(3) { animation-delay: 14.5s; }

        @keyframes slideAnim {
            0% { opacity: 0; transform: scale(1); }
            10% { opacity: 1; }  /* フェードイン */
            33% { opacity: 1; }  /* 表示を維持 */
            43% { opacity: 0; transform: scale(1.05); } /* ゆっくりズームしつつフェードアウト */
            100% { opacity: 0; }
        }

        /* セクション共通 */
        section { padding: 100px 10%; }
        .section-title {
            text-align: center; font-size: 40px; font-weight: 900; color: var(--color-yellow);
            margin-bottom: 60px; letter-spacing: 4px; text-transform: uppercase;
        }

        /* ABOUT SHOCKERS */
        .about-container { display: flex; flex-wrap: wrap; gap: 50px; align-items: center; }
        .about-text { flex: 1; min-width: 300px; }
        .about-image { flex: 1; min-width: 300px; height: 400px; }
        .about-text h3 { font-size: 28px; margin-bottom: 10px; color: var(--color-white); }
        .about-text h4 { font-size: 20px; color: var(--color-yellow); margin-bottom: 20px; }
        .about-text p { margin-bottom: 20px; font-size: 16px; }
        .media-history { background-color: var(--color-dark-gray); border-left: 4px solid var(--color-yellow); padding: 20px; margin-top: 30px; }
        .media-history h5 { color: var(--color-yellow); font-size: 18px; margin-bottom: 15px; }
        .media-history ul li { margin-bottom: 8px; font-size: 14px; display: flex; align-items: center; }
        .media-history ul li::before { content: "⚡"; margin-right: 10px; color: var(--color-yellow); font-size: 12px; }

        /* NEWS & GOODS */
        .grid-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; }
        .card { background-color: var(--color-dark-gray); padding: 20px; border-bottom: 3px solid var(--color-yellow); transition: transform 0.3s; }
        .card:hover { transform: translateY(-5px); }
        .card-img { height: 200px; margin-bottom: 15px; }
        .card-date { color: var(--color-yellow); font-size: 12px; margin-bottom: 10px; font-weight: bold; }
        .card-title { font-size: 16px; font-weight: bold; }

        /* GALLERY */
        #gallery { background-color: #0a0a0a; }
        .gallery-generation { margin-bottom: 60px; }
        .generation-title { font-size: 28px; color: var(--color-white); margin-bottom: 20px; border-bottom: 2px solid var(--color-yellow); display: inline-block; padding-bottom: 5px; }
        .gallery-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
        .gallery-item { height: 250px; }
        .gallery-item:nth-child(1), .gallery-item:nth-child(2) { grid-column: span 2; }
        .gallery-item.photo {
    height: 250px;
    border: 2px solid var(--color-yellow);
    overflow: hidden;
    background-color: var(--color-black);
}

.gallery-item.photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
}

        
        /* CONTACT */
        .contact-wrapper { max-width: 800px; margin: 0 auto; background-color: var(--color-dark-gray); border: 1px solid #333; padding: 50px; text-align: center; }
        .contact-info { margin-bottom: 40px; padding-bottom: 40px; border-bottom: 1px dashed #555; }
        .contact-info:last-child { border-bottom: none; margin-bottom: 0; padding-bottom: 0; }
        .contact-title { font-size: 22px; color: var(--color-yellow); margin-bottom: 15px; font-weight: bold; }
        .contact-desc { font-size: 14px; margin-bottom: 15px; color: #ccc; }
        .contact-email { font-size: 24px; font-weight: bold; color: var(--color-white); background: var(--color-black); padding: 15px 30px; display: inline-block; border: 2px solid var(--color-yellow); border-radius: 5px; transition: all 0.3s; }
        .contact-email:hover { background: var(--color-yellow); color: var(--color-black); }
        .contact-sns { margin-top: 50px; }
        .contact-sns p { margin-bottom: 20px; color: var(--color-yellow); font-weight: bold; }
        .contact-sns-icons { display: flex; justify-content: center; gap: 30px; font-size: 36px; }

        footer { background-color: var(--color-black); text-align: center; padding: 30px; border-top: 1px solid #333; font-size: 12px; color: #666; }

        @media (max-width: 900px) {
            .header-nav { display: none; }
            .about-container { flex-direction: column; }
            .gallery-item { grid-column: span 1 !important; }
            .contact-email { font-size: 16px; padding: 15px; width: 100%; word-break: break-all; }
            .contact-wrapper { padding: 30px 15px; }
        }
    </style>
</head>
<body>

    <header>
        <div class="header-left">
    <a href="#hero" class="header-logo">
        <img src="images.png" alt="SHOCKERS">
    </a>
        </div>

        <nav class="header-nav">
            <a href="#about">About</a>
            <a href="#news">News</a>
            <a href="#goods">Goods</a>
            <a href="#gallery">Gallery</a>
            <a href="#contact">Contact</a>
        </nav>
        <div class="header-sns">
            <a href="#"><i class="fa-brands fa-x-twitter"></i></a>
            <a href="#"><i class="fa-brands fa-instagram"></i></a>
            <a href="#"><i class="fa-brands fa-youtube"></i></a>
        </div>
    </header>

    <section id="hero">
        <!-- リアルな雷の演出（画像を背景にする） -->
        <div class="lightning-flash"></div>
        
        <!-- ロゴ -->
        <img src="images.png" alt="SHOCKERS LOGO" class="hero-logo">

        <!-- いろいろな写真（スライドショー） -->
        <div class="hero-slideshow">
            <div class="slide" style="background-image: url(幕開け1.jpg);"></div>
            <div class="slide" style="background-image: url('23rd2.jpg');"></div>
            <div class="slide" style="background-image: url('23rd3.jpg');"></div>
        </div>
    </section>

    <section id="about">
        <h2 class="section-title">ABOUT SHOCKERS</h2>
        <div class="about-container">
            <div class="about-text">
                <h3>早稲田大学</h3>
                <h4>男子チアリーディングチーム SHOCKERS</h4>
                <p>僕たちは、世界的にも珍しく男子だけで構成されたチアリーディングチーム、SHOCKERSです。</p>
                <p>「日本を元気に、世界を笑顔に」をモットーに、2004年のチーム発足以降、様々なステージにてパフォーマンスさせていただいております。演技を見てくださった方々が明日への活力を得られるよう、日々の練習に励んでいます。</p>
                <p>早稲田祭や単独公演、アメリカ大会出場を始めとして、地域や企業様のイベント等にも出演しております。男子大学生ならではの元気さや力強さを活かし、皆さまに迫力ある演技をお届けいたします。</p>
                <p>出演依頼は <a href="#contact">Contact</a> よりご連絡お願いいたします。</p>

                <div class="media-history">
                    <h5>主なメディア出演履歴</h5>
                    <ul>
                        <li>NHK「紅白歌合戦」(2019年)</li>
                        <li>テレビ朝日「MUSIC STATION」(2016, 18年)</li>
                        <li>日本テレビ「嵐にしやがれ」(2016年)</li>
                        <li>映画「チア男子！」(2019年) など</li>
                    </ul>
                </div>
            </div>
            <div class="about-image">
                <div class="placeholder">準備中 (PHOTO)</div>
            </div>
        </div>
    </section>

    <section id="news">
        <h2 class="section-title">NEWS</h2>
        <div class="grid-container">
            <div class="card"><div class="card-date">202X.XX.XX</div><div class="card-title">早稲田祭パフォーマンス詳細決定！</div></div>
            <div class="card"><div class="card-date">202X.XX.XX</div><div class="card-title">新入生歓迎パフォーマンスのお知らせ</div></div>
            <div class="card"><div class="card-date">202X.XX.XX</div><div class="card-title">アメリカ大会出場に関するご報告</div></div>
        </div>
    </section>

    <section id="goods">
        <h2 class="section-title">GOODS</h2>
        <div class="grid-container">
            <div class="card"><div class="card-img"><div class="placeholder">準備中</div></div><div class="card-title">SHOCKERS オリジナルTシャツ</div></div>
            <div class="card"><div class="card-img"><div class="placeholder">準備中</div></div><div class="card-title">公式マフラータオル</div></div>
            <div class="card"><div class="card-img"><div class="placeholder">準備中</div></div><div class="card-title">リストバンド</div></div>
            <div class="card"><div class="card-img"><div class="placeholder">準備中</div></div><div class="card-title">ステッカーセット</div></div>
        </div>
    </section>

    <section id="gallery">
        <h2 class="section-title">GALLERY</h2>
        
        <div class="gallery-generation">
            <h3 class="generation-title">21st Generation</h3>
            <div class="gallery-grid">
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
            </div>
        </div>

        <div class="gallery-generation">
            <h3 class="generation-title">22nd Generation</h3>
            <div class="gallery-grid">
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
                <div class="gallery-item"><div class="placeholder">準備中</div></div>
            </div>
        </div>

        <div class="gallery-generation">
            <h3 class="generation-title">23rd Generation</h3>
            <div class="gallery-grid">
                <div class="gallery-item photo">
    <img src="23rd1.jpg" alt="SHOCKERS 23rd Generation">
</div>
<div class="gallery-item photo">
    <img src="23rd2.jpg" alt="SHOCKERS 23rd Generation">
</div>
<div class="gallery-item photo">
    <img src="23rd3.jpg" alt="SHOCKERS 23rd Generation">
</div>
<div class="gallery-item photo">
    <img src="23rd4.jpg" alt="SHOCKERS 23rd Generation">
</div>
<div class="gallery-item photo">
    <img src="23rd5.jpg" alt="SHOCKERS 23rd Generation">
</div>

            </div>
        </div>
    </section>

    <section id="contact">
        <h2 class="section-title">CONTACT</h2>
        <div class="contact-wrapper">
            <div class="contact-info">
                <div class="contact-title">出演依頼について</div>
                <p class="contact-desc">イベント出演、メディア出演等のご依頼は以下のメールアドレスまでお願いいたします。</p>
                <a href="mailto:shockers.cheer.waseda@gmail.com" class="contact-email">
                    <i class="fa-regular fa-envelope"></i> shockers.cheer.waseda@gmail.com
                </a>
            </div>
            <div class="contact-info">
                <div class="contact-title">その他のお問い合わせ</div>
                <p class="contact-desc">当Webサイト・グッズやチケットに関するお問い合わせはこちらへお願いいたします。</p>
                <a href="mailto:shockersweb@gmail.com" class="contact-email">
                    <i class="fa-regular fa-envelope"></i> shockersweb@gmail.com
                </a>
            </div>
            <div class="contact-sns">
                <p>FOLLOW US</p>
                <div class="contact-sns-icons">
                    <a href="#"><i class="fa-brands fa-x-twitter"></i></a>
                    <a href="#"><i class="fa-brands fa-instagram"></i></a>
                    <a href="#"><i class="fa-brands fa-youtube"></i></a>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; SHOCKERS. All Rights Reserved.</p>
    </footer>

</body>
</html>
