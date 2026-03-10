# index.html
index.html
<!DOCTYPE html>
<html lang="so">
<head>
    <meta charset="UTF-8">
    <title>SOLSMART.io — Solana AI Trading Terminal</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="SOLSMART.io — Terminal-ka AI ee Solana. Qalabka ugu xawaaraha badan Solana memecoin sniping.">
    <meta name="keywords" content="Solana, bot, sniper, memecoin, AI, crypto, trading">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='.9em' font-size='90'%3E🚀%3C/text%3E%3C/svg%3E">
    <style>
        body { font-family: 'Segoe UI', Tahoma, system-ui, sans-serif; background: #1a1238; color: #fff; margin:0; }
        nav {
            display: flex; justify-content: space-between; align-items: center;
            padding: 18px 50px; background: #271a51e6; backdrop-filter: blur(8px);
            border-bottom: 1.5px solid #7c3aed44; position: sticky; top: 0;
        }
        .logo { font-size: 27px; font-weight: 800; letter-spacing: 0.04em;
            background: linear-gradient(120deg, #06b6d4, #a855f7);
            -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        }
        .nav-links { display: flex; gap: 28px; list-style: none; }
        .nav-links a { color: #c9c2ea; text-decoration: none; font-weight: 500; transition: color .3s;}
        .nav-links a:hover { color: #06b6d4; }
        .nav-btn {
            background: linear-gradient(120deg, #a855f7, #06b6d4);
            color: #fff; border: none; padding:8px 22px; border-radius: 8px;
            font-weight: 600; font-size: 16px; cursor: pointer;
            box-shadow: 0 3px 15px #7c3aed44; transition: box-shadow .3s, transform .2s;
        }
        .nav-btn:hover { transform: scale(1.04); box-shadow: 0 7px 28px #06b6d499;}
        .wallet-section { text-align:center; margin: 30px 0 10px 0;}
        .wallet-btn {
            background: linear-gradient(120deg, #06b6d4, #a855f7);
            color: #fff; border: none; padding: 14px 36px; border-radius: 10px;
            font-size: 19px; font-weight: bold; margin-bottom:14px; cursor:pointer;
            transition: box-shadow .2s, transform .2s; box-shadow:0 4px 18px #a855f766;
            display:inline-block;
        }
        .wallet-btn:hover { transform: scale(1.03); box-shadow:0 8px 26px #06b6d4aa;}
        .wallet-address { color:#06b6d4; font-weight:600; margin-top:6px; }
        /* HERO */
        .hero {text-align:center; padding:90px 15px 60px;}
        .hero h1 {font-size:54px; font-weight:900; margin-bottom:14px;
            background: linear-gradient(120deg,#fff,#a855f7); -webkit-background-clip: text; -webkit-text-fill-color:transparent; letter-spacing:.04em;}
        .hero p {font-size:22px;color:#c9c2ea;max-width:520px;margin:0 auto 36px;}
        .hero-btn {
            background: linear-gradient(120deg, #a855f7,#06b6d4);
            color:#fff;border:none;padding:15px 42px;border-radius:12px;font-size:19px;
            font-weight:bold;box-shadow:0 4px 18px #06b6d455;cursor:pointer;
            transition:box-shadow .2s, transform .2s;
        }
        .hero-btn:hover {transform:scale(1.04);box-shadow:0 8px 30px #a855f788;}
        /* FEATURES */
        .features {padding:60px 40px; text-align:center;}
        .features h2 {font-size:36px;color:#a855f7;margin-bottom:34px;}
        .features-grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:22px;max-width:1100px;margin:0 auto;}
        .feature-card {background:#2b2055cc;border:1px solid #a855f755;border-radius:16px;padding:26px;transition:transform .2s, box-shadow .2s;}
        .feature-card:hover {transform:translateY(-8px);box-shadow:0 8px 20px #a855f755;}
        .feature-icon {font-size:38px;margin-bottom:10px;}
        .feature-card h3 {font-size:19px;color:#fff;margin-bottom:8px;}
        .feature-card p {color:#c9c2ea;font-size:16px;}
        /* HOW IT WORKS */
        .how-it-works {padding:60px 40px;text-align:center;background:#1e164099;}
        .how-it-works h2 {font-size:35px;color:#06b6d4;margin-bottom:34px;}
        .steps {display:flex;justify-content:center;gap:28px;flex-wrap:wrap;max-width:900px;margin:0 auto;}
        .step {flex:1;min-width:215px;background:#06b6d422;border:1px solid #06b6d499;border-radius:16px;padding:24px;}
        .step-number {width:44px;height:44px;background:linear-gradient(120deg,#a855f7,#06b6d4);border-radius:50%;
            display:flex;align-items:center;justify-content:center;font-size:21px;font-weight:800;margin:0 auto 12px;}
        .step h3 {margin-bottom:8px;color:#fff;}
        .step p {color:#c9c2ea;font-size:15px;}
        /* COMPARISON */
        .comparison {padding:60px 40px;text-align:center;}
        .comparison h2 {font-size:35px;color:#a855f7;}
        .comparison .subtitle {color:#c9c2ea;margin-bottom:32px;}
        .compare-grid {display:grid;grid-template-columns:1fr 1fr;gap:22px;max-width:850px;margin:0 auto;}
        .compare-card {border-radius:16px;padding:26px;}
        .compare-card:hover {transform:scale(1.025);}
        .compare-card.others {background:#ef444466;border:1px solid #ef444433;}
        .compare-card.us {background:#22c55e22;border:1px solid #22c55e44;}
        .compare-card h3 {margin-bottom:12px;font-size:22px;}
        .compare-card ul {list-style:none;text-align:left;}
        .compare-card ul li {padding:8px 0;color:#c9c2ea;display:flex;align-items:center;gap:8px;}
        /* FAQ */
        .faq {padding:60px 40px;max-width:720px;margin:0 auto;}
        .faq h2 {font-size:34px;text-align:center;margin-bottom:30px;color:#06b6d4;}
        .faq-item {background:#a855f711;border:1px solid #a855f744;border-radius:10px;margin-bottom:14px;overflow:hidden;}
        .faq-question {padding:18px;cursor:pointer;font-weight:600;display:flex;justify-content:space-between;align-items:center;}
        .faq-question:hover {background:#a855f722;}
        .faq-answer {padding:0 18px 14px;color:#c9c2ea;font-size:16px;display:none;}
        .faq-item.active .faq-answer {display:block;}
        .faq-item.active .faq-question span {transform:rotate(180deg);}
        .faq-question span {transition:transform .3s;}
        /* FOOTER */
        footer {padding:32px 40px;text-align:center;border-top:1px solid #a855f744;color:#c9c2ea;}
        footer a {color:#a855f7;text-decoration:none;transition:color .3s;}
        footer a:hover {color:#06b6d4;text-decoration:underline;}
        /* RESPONSIVE */
        @media(max-width:700px){
            nav {padding:11px 12px;flex-direction:column;gap:14px;}
            .nav-links {flex-direction:column;gap:9px;text-align:center;}
            .hero h1 {font-size:33px;}
            .hero p {font-size:16px;}
            .features,.faq,.how-it-works,.comparison {padding:28px 8px;}
            .compare-grid {grid-template-columns:1fr;}
            .steps {gap:12px;}
        }
    </style>
    <script src="https://unpkg.com/@solana/web3.js@latest/lib/index.iife.min.js"></script>
</head>
<body>
<nav>
    <div class="logo">🚀 SOLSMART.io</div>
    <ul class="nav-links">
        <li><a href="#features">Astaamaha</a></li>
        <li><a href="#how">Sidee u shaqeeyaa</a></li>
        <li><a href="#compare">Is-barbar dhig</a></li>
        <li><a href="#faq">Su'aalaha</a></li>
    </ul>
    <button class="nav-btn" id="getStartedBtn">Bilow Hadda 🚀</button>
</nav>
<!-- WALLET CONNECT SECTION -->
<div class="wallet-section">
    <button class="wallet-btn" id="connectWalletBtn">Ku xidh Solana Wallet-ka 🎒</button>
    <div class="wallet-address" id="walletAddress"></div>
</div>
<section class="hero">
    <h1>Terminal-ka AI ee Solana</h1>
    <p>Ku xidh wallet-kaaga Solana, bilow ganacsi smart ah — SOLSMART.io waa bot ugu xawaaraha badan Solana memecoin sniping.</p>
    <button class="hero-btn" id="heroBtn">Bilow Sniping 🚀</button>
</section>
<section class="features" id="features">
    <h2>⚡ Astaamaha Gaarka ah</h2>
    <div class="features-grid">
        <div class="feature-card"><div class="feature-icon">🤖</div><h3>Ganacsi Toos ah (AI)</h3>
            <p>AI smart engine oo si toos ah u baadho blockchain-ka oo keena token-ada cusub.</p></div>
        <div class="feature-card"><div class="feature-icon">🛡️</div><h3>Ilaalinta Xadgudubka</h3>
            <p>Scam-filter iyo rug-pull protection. Wallet-kaagu waa ammaan!</p></div>
        <div class="feature-card"><div class="feature-icon">⚡</div><h3>Xawaaraha Sare</h3>
            <p>23x ka dhakhso badan bots-yada caadiga ah.</p></div>
        <div class="feature-card"><div class="feature-icon">🔒</div><h3>Filter-ro Amniga</h3>
            <p>Filter advanced oo ilaalinaya hantidaada iyo wicitaanka blockchain.</p></div>
        <div class="feature-card"><div class="feature-icon">🌐</div><h3>DEX Badan</h3>
            <p>Raydium, Meteora, PumpSwap iyo DEX kale oo la taageero.</p></div>
        <div class="feature-card"><div class="feature-icon">🖥️</div><h3>RPC Gaarka ah</h3>
            <p>Isticmaal RPC endpoint-kaaga si aad u hesho xawaare iyo isku-halayn.</p></div>
    </div>
</section>
<section class="how-it-works" id="how">
    <h2>🚀 Sidee u Shaqeeyaa?</h2>
    <div class="steps">
        <div class="step">
            <div class="step-number">1</div>
            <h3>💰 Maalgeliso Jeebkaaga</h3>
            <p>Ku xidh wallet-ka Solana, soo gali maalka aad rabto.</p>
        </div>
        <div class="step">
            <div class="step-number">2</div>
            <h3>⚙️ Habee Settings-ka</h3>
            <p>Habee qodobbada as-aasa ee bot-ka.</p>
        </div>
        <div class="step">
            <div class="step-number">3</div>
            <h3>🚀 Bilow Ganacsi</h3>
            <p>Bilow bot-ka, lacagtaada si smart ah u shaqeyso.</p>
        </div>
    </div>
</section>
<section class="comparison" id="compare">
    <h2>23x Ka Dhakhso Badan 🏆</h2>
    <p class="subtitle">Maxaa SOLSMART ka duwan bots-yada kale?</p>
    <div class="compare-grid">
        <div class="compare-card others">
            <h3>❌ Bot-yada Kale</h3>
            <ul>
                <li><span>❌</span> Interface ma lahan</li>
                <li><span>❌</span> Xawaare hoose</li>
                <li><span>❌</span> Setup adag oo waqti qaada</li>
                <li><span>❌</span> La isku halayn karin</li>
                <li><span>❌</span> Qaali ah</li>
                <li><span>❌</span> Taageero la'aan</li>
            </ul>
        </div>
        <div class="compare-card us">
            <h3>✅ SOLSMART.io</h3>
            <ul>
                <li><span>✅</span> Interface sahlan</li>
                <li><span>✅</span> Xawaare sare</li>
                <li><span>✅</span> Web App fudud</li>
                <li><span>✅</span> Ammaan buuxa</li>
                <li><span>✅</span> Qiimo jaban & cad</li>
                <li><span>✅</span> Taageero Discord</li>
            </ul>
        </div>
    </div>
</section>
<section class="faq" id="faq">
    <h2>❓ Su'aalaha Badanaa La Is Weydiiyo</h2>
    <div class="faq-item active">
        <div class="faq-question" onclick="toggleFaq(this)">
            Waa maxay SOLSMART? <span>▼</span>
        </div>
        <div class="faq-answer">
            SOLSMART waa bot AI-powered Solana sniper oo loogu talagalay ganacsatada memecoin-yada cusub. Taageero DEX badan iyo smart protection.
        </div>
    </div>
    <div class="faq-item">
        <div class="faq-question" onclick="toggleFaq(this)">
            Sidee ayuu u shaqeeyaa? <span>▼</span>
        </div>
        <div class="faq-answer">
            Engine-ka AI wuxuu si joogto ah u baadhayaa blockchain-ka, bot-ku wuxuu samaynayaa dalab toos ah iyadoo la isticmaalayo filter-ro amniga.
        </div>
    </div>
    <div class="faq-item">
        <div class="faq-question" onclick="toggleFaq(this)">
            Immisa ayuu ku kacayaa? <span>▼</span>
        </div>
        <div class="faq-answer">
            <strong>Bilaash:</strong> Nooc aasaasi ah, filter caadi ah.<br>
            <strong>Premium:</strong> Filter advanced iyo features extra.
        </div>
    </div>
    <div class="faq-item">
        <div class="faq-question" onclick="toggleFaq(this)">
            Ma ammaan baa? <span>▼</span>
        </div>
        <div class="faq-answer">
            Haa! Waxaad xakameyn kartaa furahaaga, hantidaada. Taageero Discord buuxda jirta.
        </div>
    </div>
</section>
<footer>
    <p>© 2026 SOLSMART.io — Xuquuqdu way dhowran yihiin 🚀</p>
    <p>
        <a href="https://discord.gg/zadsniper" target="_blank">Discord</a> · 
        <a href="https://twitter.com/zadsniper" target="_blank">Twitter</a> · 
        <a href="https://t.me/zadsniper" target="_blank">Telegram</a>
    </p>
</footer>
<script>
    // WALLET CONNECT
    document.getElementById("connectWalletBtn").addEventListener("click", async function() {
        if (window.solana && window.solana.isPhantom) {
            try {
                const resp = await window.solana.connect();
                document.getElementById("walletAddress").innerText = "Wallet address: " + resp.publicKey.toString();
                document.getElementById("connectWalletBtn").innerText = "Wallet-ka waa la xidhay 🎒";
                document.getElementById("connectWalletBtn").disabled = true;
            } catch (e) {
                alert("Qaab khaldan ama wallet-ka waa la diiday!");
            }
        } else {
            alert("Phantom wallet laguma hayo. Fadlan install-garee Phantom (https://phantom.app/) kadib refresh.");
        }
    });
    // FAQ toggle
    function toggleFaq(el) { el.parentElement.classList.toggle('active'); }
    // Smooth scrolling
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function(e){
            e.preventDefault();
            const target = document.querySelector(this.getAttribute('href'));
            if(target){target.scrollIntoView({behavior:'smooth'});}
        });
    });
    // Navbar/Hero button
    document.querySelectorAll('#getStartedBtn,#heroBtn').forEach(btn=>{
        btn.addEventListener('click',function(){
            window.location.href='https://app.zadsniper.io';
        });
    });
    // FAQ auto-close
    document.querySelectorAll('.faq-question').forEach(question=>{
        question.addEventListener('click',function(){
            const parent=this.parentElement;
            if(!parent.classList.contains('active')){
                document.querySelectorAll('.faq-item').forEach(item=>{
                    if(item!==parent)item.classList.remove('active');
                });
            }
        });
    });
</script>
</body>
</html>
