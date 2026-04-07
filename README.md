# MelSam
Minecraft server 
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MelSam - Lifesteal & PvP Minecraft Server</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            color: #ffffff;
            overflow-x: hidden;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(0, 0, 0, 0.9);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            padding: 1rem 0;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2rem;
            font-weight: bold;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4, #45b7d1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: #ffffff;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s ease;
        }

        .nav-links a:hover {
            color: #4ecdc4;
        }

        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .hamburger span {
            width: 25px;
            height: 3px;
            background: #ffffff;
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1000 1000"><defs><radialGradient id="a" cx="50%" cy="50%"><stop offset="0%" stop-color="%23ff6b6b"/><stop offset="100%" stop-color="%23000"/></radialGradient></defs><rect width="100%" height="100%" fill="url(%23a)"/><circle cx="200" cy="200" r="50" fill="%23fff" opacity="0.1"/><circle cx="800" cy="300" r="30" fill="%234ecdc4" opacity="0.2"/><circle cx="400" cy="700" r="70" fill="%23ff9f43" opacity="0.15"/></svg>') center/cover;
            position: relative;
        }

        .hero-content h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero-content .subtitle {
            font-size: clamp(1.2rem, 4vw, 2rem);
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            color: white;
            padding: 1rem 2.5rem;
            font-size: 1.2rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
        }

        .cta-button:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.6);
        }

        /* Server Info Section */
        .server-info {
            padding: 100px 0;
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
        }

        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 3rem;
            background: linear-gradient(45deg, #4ecdc4, #45b7d1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .info-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: 20px;
            text-align: center;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.2);
            transition: transform 0.3s ease;
        }

        .info-card:hover {
            transform: translateY(-10px);
        }

        .info-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: #4ecdc4;
        }

        /* Owner Section */
        .owner-section {
            padding: 100px 0;
            text-align: center;
        }

        .owner-card {
            max-width: 600px;
            margin: 0 auto;
            background: rgba(0, 0, 0, 0.4);
            padding: 3rem;
            border-radius: 20px;
            backdrop-filter: blur(20px);
        }

        .owner-avatar {
            width: 150px;
            height: 150px;
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            border-radius: 50%;
            margin: 0 auto 2rem;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            font-weight: bold;
        }

        /* Discord Section */
        .discord-section {
            padding: 100px 0;
            background: linear-gradient(135deg, #7289da 0%, #99aab5 100%);
            color: #2c2f33;
        }

        .discord-button {
            display: inline-block;
            background: #7289da;
            color: white;
            padding: 1.5rem 3rem;
            font-size: 1.5rem;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            margin-top: 2rem;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(114, 137, 218, 0.4);
        }

        .discord-button:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(114, 137, 218, 0.6);
        }

        /* Footer */
        footer {
            background: rgba(0, 0, 0, 0.9);
            padding: 2rem 0;
            text-align: center;
        }

        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .hamburger {
                display: flex;
            }

            .nav-links {
                position: fixed;
                left: -100%;
                top: 70px;
                flex-direction: column;
                background-color: rgba(0, 0, 0, 0.95);
                width: 100%;
                text-align: center;
                transition: 0.3s;
                padding: 2rem 0;
            }

            .nav-links.active {
                left: 0;
            }

            .hero-content h1 {
                margin-top: 100px;
            }

            .info-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .fade-in {
            animation: fadeInUp 0.8s ease forwards;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <div class="logo">MelSam</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#server">Server</a></li>
                <li><a href="#owner">Owner</a></li>
                <li><a href="#discord">Discord</a></li>
            </ul>
            <div class="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content fade-in">
            <h1>MelSam</h1>
            <p class="subtitle">Lifesteal & PvP Minecraft Server</p>
            <a href="#discord" class="cta-button">Join Discord</a>
        </div>
    </section>

    <!-- Server Info -->
    <section id="server" class="server-info">
        <div class="container">
            <h2 class="section-title">Server Information</h2>
            <div class="info-grid">
                <div class="info-card fade-in">
                    <h3>🎮 Game Mode</h3>
                    <p><strong>Lifesteal & PvP</strong><br>
                    Fight to steal hearts from your enemies!</p>
                </div>
                <div class="info-card fade-in">
                    <h3>👑 Owner</h3>
                    <p>thesamog & melxi<br>
                    Leading the best lifesteal experience!</p>
                </div>
                <div class="info-card fade-in">
                    <h3>📱 Multi-Platform</h3>
                    <p>Works on PC, Mobile & Consoles<br>
                    Play anywhere, anytime!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Owner Section -->
    <section id="owner" class="owner-section">
        <div class="container">
            <div class="owner-card fade-in">
                <div class="owner-avatar">👑</div>
                <h2>Meet Our Owners</h2>
                <p><strong>thesamog</strong> & <strong>melxi</strong></p>
                <p>Bringing you the ultimate Lifesteal PvP experience!</p>
            </div>
        </div>
    </section>

    <!-- Discord Section -->
    <section id="discord" class="discord-section">
        <div class="container">
            <h2 class="section-title" style="color: #fff; -webkit-text-fill-color: #fff;">Join Our Community</h2>
            <p style="font-size: 1.5rem; margin-bottom: 2rem; text-align: center;">
                Get server IP, updates, and connect with players!
            </p>
            <a href="https://discord.gg/XS4B6PkhZ" target="_blank" class="discord-button">Join Discord Server</a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2024 MelSam Minecraft Server. Made with ❤️ by thesamog & melxi</p>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const hamburger = document.querySelector('.hamburger');
        const navLinks = document.querySelector('.nav-links');

        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Smooth scrolling
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
                navLinks.classList.remove('active');
            });
        });

        // Fade in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationDelay = '0.2s';
                    entry.target.classList.add('fade-in');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });
    </script>
</body>
</html>
