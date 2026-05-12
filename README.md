<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lakbay | Modernizing the Filipino Commute</title>
    
    <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Montserrat:wght@400;700&display=swap" rel="stylesheet">

    <style>
        :root {
            --navy: #0b1445;
            --gold: #f2d675;
            --white: #ffffff;
            --light: #f4f7ff;
            --accent: #1e2a7a;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Montserrat', sans-serif; color: var(--navy); line-height: 1.6; overflow-x: hidden; scroll-behavior: smooth; }

        /* HEADER */
        header {
            background-color: var(--navy);
            background-image:  linear-gradient(45deg, #131d5e 25%, transparent 25%), 
                               linear-gradient(-45deg, #131d5e 25%, transparent 25%), 
                               linear-gradient(45deg, transparent 75%, #131d5e 75%), 
                               linear-gradient(-45deg, transparent 75%, #131d5e 75%);
            background-size: 30px 30px;
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 2000;
            border-bottom: 3px solid var(--gold);
        }

        .logo { font-family: 'Cinzel Decorative', cursive; color: var(--gold); font-size: 1.8rem; letter-spacing: 3px; text-decoration: none; }
        nav a { color: var(--white); text-decoration: none; margin-left: 25px; font-weight: 700; font-size: 0.9rem; transition: 0.3s; cursor: pointer; }
        nav a:hover { color: var(--gold); }

        /* HERO SECTION */
        .hero {
            padding: 80px 5% 50px;
            display: flex;
            align-items: center;
            background: var(--light);
            min-height: 90vh;
            gap: 30px;
        }

        .hero-text { flex: 1.2; padding-right: 50px; }
        .hero-text h1 { font-size: 3.5rem; margin-bottom: 20px; font-family: 'Cinzel Decorative', serif; line-height: 1.1; }
        .hero-text p { font-size: 1.1rem; margin-bottom: 30px; color: #444; }

        .cta-btn {
            background: var(--navy);
            color: var(--gold);
            padding: 18px 35px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1rem;
            display: inline-block;
            box-shadow: 0 10px 20px rgba(11, 20, 69, 0.2);
            transition: 0.3s;
            cursor: pointer;
            border: none;
        }
        .cta-btn:hover { transform: translateY(-3px); box-shadow: 0 15px 30px rgba(11, 20, 69, 0.3); }

        /* SMARTPHONE MOCKUP */
        .phone-mockup { flex: 0.8; display: flex; justify-content: center; }
        
        .smartphone {
            width: 320px;
            height: 650px;
            background: #000;
            border: 12px solid var(--navy);
            border-radius: 45px;
            position: relative;
            box-shadow: 0 30px 60px rgba(0,0,0,0.4);
            overflow: hidden;
        }

        .smartphone::after {
            content: '';
            position: absolute;
            top: 0; left: 50%;
            transform: translateX(-50%);
            width: 130px; height: 25px;
            background: var(--navy);
            border-bottom-left-radius: 15px;
            border-bottom-right-radius: 15px;
            z-index: 1001;
        }

        /* APP INTERFACE */
        .app-window { width: 100%; height: 100%; background: white; position: relative; overflow: hidden; }
        
        #brand-splash {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--gold);
            display: flex; justify-content: center; align-items: center;
            z-index: 1000;
            transition: transform 0.8s cubic-bezier(0.7, 0, 0.3, 1);
            cursor: pointer;
        }

        .brand-text { font-family: 'Cinzel Decorative'; font-size: 28px; color: var(--navy); text-align: center; }

        .app-header {
            background-color: var(--navy);
            background-image: linear-gradient(45deg, #131d5e 25%, transparent 25%), linear-gradient(-45deg, #131d5e 25%, transparent 25%);
            background-size: 20px 20px;
            color: var(--gold);
            padding: 30px 0 15px;
            text-align: center;
            font-family: 'Cinzel Decorative';
            letter-spacing: 3px;
            border-bottom: 2px solid var(--gold);
        }

        .app-content { padding: 15px; height: calc(100% - 70px); overflow-y: auto; text-align: center; display: none; }
        .app-content.active { display: block; }

        .app-card { background: #f8f9fa; padding: 20px; border-radius: 15px; margin: 15px 0; border: 1px solid #eee; }
        .app-input { width: 100%; padding: 12px; margin: 8px 0; border-radius: 8px; border: 1px solid #ccc; font-family: inherit; }
        .app-btn-ui { background: var(--navy); color: var(--gold); width: 100%; padding: 12px; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; margin: 5px 0; }
        .app-btn-sec { background: #eef0f7; color: var(--navy); }

        /* FEATURES SECTION */
        .features { padding: 80px 5%; text-align: center; background: white; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; margin-top: 50px; }
        .feature-card { padding: 40px; border-radius: 20px; background: var(--light); transition: 0.3s; border-top: 5px solid var(--gold); }

        /* NEW CONTACT SECTION WITH BUTTONS */
        .contact-section { padding: 80px 5%; background: var(--navy); color: white; text-align: center; }
        .contact-section h2 { font-family: 'Cinzel Decorative'; font-size: 2.5rem; margin-bottom: 30px; color: var(--gold); }
        .social-buttons { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin-top: 30px; }
        
        .social-btn {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 15px 30px;
            border-radius: 10px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
            color: var(--navy);
            background: var(--gold);
            min-width: 200px;
            justify-content: center;
        }
        .social-btn:hover { transform: scale(1.05); background: white; }
        .social-btn.fb { background: #1877F2; color: white; }
        .social-btn.ig { background: #E4405F; color: white; }
        .social-btn.mail { background: #f2d675; color: var(--navy); }

        footer { background: #050a24; color: #888; padding: 50px 5%; text-align: center; border-top: 1px solid #1a1a1a; }

        @media (max-width: 768px) {
            .hero { flex-direction: column; text-align: center; }
            .hero-text { padding-right: 0; }
        }
    </style>
</head>
<body>

    <header>
        <a href="#" class="logo">LAKBAY</a>
        <nav>
            <a href="#features">Features</a>
            <a onclick="startDemo()">Live Demo</a>
            <a href="#contact">Contact Us</a>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-text">
            <h1>Commute with <br><span style="color:var(--accent)">Confidence.</span></h1>
            <p>The Philippines' first cultural-centric smart transit app. Seamlessly pay for rides, track earnings, and modernize your journey with one scan.</p>
            <button class="cta-btn" onclick="startDemo()">Experience the Demo</button>
        </div>

        <div class="phone-mockup">
            <div class="smartphone">
                <div class="app-window">
                    <div id="brand-splash" onclick="startDemo()">
                        <div class="brand-text">LAKBAY APP</div>
                    </div>
                    <div class="app-header">LAKBAY</div>
                    <div id="screen-login" class="app-content active">
                        <div style="margin-top: 40px;">
                            <h3 style="margin-bottom: 20px;">Welcome back!</h3>
                            <input type="text" class="app-input" placeholder="Username" value="lakbay_user">
                            <input type="password" class="app-input" placeholder="Password" value="password">
                            <button class="app-btn-ui" onclick="showScreen('screen-home')">Login</button>
                        </div>
                    </div>
                    <div id="screen-home" class="app-content">
                        <div class="app-card">
                            <p style="font-size: 0.8rem; color: #888;">Wallet Balance</p>
                            <strong style="font-size: 1.8rem;">₱<span id="bal-val">100.00</span></strong>
                        </div>
                        <button class="app-btn-ui" onclick="simulatePay()">Scan to Pay Ride</button>
                        <button class="app-btn-ui app-btn-sec" onclick="showScreen('screen-driver')">Driver Mode</button>
                    </div>
                    <div id="screen-driver" class="app-content">
                        <h3>Driver Dashboard</h3>
                        <div class="app-card">
                            <p style="font-size: 0.8rem; color: #888;">Today's Earnings</p>
                            <strong style="font-size: 1.8rem;">₱520.00</strong>
                        </div>
                        <div id="driver-qr" style="display: flex; justify-content: center; margin-bottom: 15px;"></div>
                        <button class="app-btn-ui app-btn-sec" onclick="showScreen('screen-home')">Back to Commuter</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <h2>Why Lakbay?</h2>
        <div class="grid">
            <div class="feature-card"><h3>Cashless Payments</h3><p>Pay via QR Ph, GCash, or Maya directly through the app.</p></div>
            <div class="feature-card"><h3>Driver Dashboards</h3><p>Real-time earning tracking for our hardworking drivers.</p></div>
            <div class="feature-card"><h3>Privacy First</h3><p>Toggle your balance visibility with one tap.</p></div>
        </div>
    </section>

    <section class="contact-section" id="contact">
        <h2>Connect With Us</h2>
        <p>Have questions? We're here to help you get moving.</p>
        
        <div class="social-buttons">
            <a href="https://facebook.com" class="social-btn fb" target="_blank">
                Facebook
            </a>
            <a href="https://instagram.com" class="social-btn ig" target="_blank">
                Instagram
            </a>
            <a href="mailto:support@lakbay-app.ph" class="social-btn mail">
                Email Support
            </a>
        </div>
    </section>

    <footer id="footer">
        <div class="logo" style="margin-bottom: 20px;">LAKBAY</div>
        <p>&copy; 2026 Lakbay Smart Commute. Proudly Filipino Made.</p>
    </footer>

    <script>
        let balance = 100.00;

        function startDemo() {
            document.getElementById('brand-splash').style.transform = 'translateY(-100%)';
            document.getElementById('driver-qr').innerHTML = "";
            new QRCode(document.getElementById("driver-qr"), {
                text: "LAKBAY-DRIVER-123",
                width: 120, height: 120
            });
        }

        function showScreen(screenId) {
            document.querySelectorAll('.app-content').forEach(s => s.classList.remove('active'));
            document.getElementById(screenId).classList.add('active');
        }

        function simulatePay() {
            if(balance >= 15) {
                balance -= 15;
                document.getElementById('bal-val').innerText = balance.toFixed(2);
                alert("Payment Successful! ₱15.00 deducted.");
            } else {
                alert("Insufficient Balance.");
            }
        }
    </script>
</body>
</html>
