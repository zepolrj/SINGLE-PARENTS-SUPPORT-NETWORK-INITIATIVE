<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Single Parents Support Network</title>
    <style>
        /* Modern Reset */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        :root {
            --primary: #4361ee;
            --primary-light: #4895ef;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --light: #f8f9fa;
            --dark: #2b2d42;
            --text: #4a4e69;
            --success: #4cc9f0;
        }
        
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: var(--text);
            line-height: 1.7;
            min-height: 100vh;
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header */
        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            padding: 1rem 0;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .logo-icon {
            font-size: 2rem;
            color: var(--dark);
        }
        
        .logo h1 {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }
        
        nav ul li a {
            color: var(--dark);
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 25px;
            transition: all 0.3s ease;
        }
        
        nav ul li a:hover {
            background: var(--primary);
            color: white;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 140px 0 80px;
            text-align: center;
            margin-top: 80px;
            border-radius: 0 0 30px 30px;
        }
        
        .hero h2 {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            font-weight: 700;
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            opacity: 0.9;
        }
        
        .btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: var(--accent);
            color: white;
            padding: 15px 30px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(247, 37, 133, 0.3);
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(247, 37, 133, 0.4);
        }
        
        /* Content Sections */
        section {
            padding: 80px 0;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--dark);
        }
        
        /* Features Section */
        .features {
            background: white;
        }
        
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .feature-card {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            transition: all 0.3s ease;
            border: 1px solid rgba(255,255,255,0.2);
            text-align: center;
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.12);
        }
        
        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            display: block;
        }
        
        .feature-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }
        
        /* SDG 3 Section */
        .sdg-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        
        .sdg-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .sdg-card {
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            padding: 2rem;
            border-radius: 15px;
            border: 1px solid rgba(255,255,255,0.2);
        }
        
        .sdg-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: white;
        }
        
        /* Why Join Section */
        .why-join {
            background: white;
        }
        
        .why-join-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 2rem;
        }
        
        .why-join-card {
            background: var(--light);
            padding: 2.5rem;
            border-radius: 15px;
            text-align: center;
            transition: all 0.3s ease;
            border-left: 4px solid var(--light);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        
        .why-join-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
        }
        
        .why-join-icon {
            font-size: 3rem;
            margin-bottom: 1.5rem;
            color: var(--dark);
        }
        
        .why-join-card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--dark);
            text-align: center;
        }
        
        .why-join-card p {
            text-align: center;
            line-height: 1.6;
        }
        
        /* CTA Section */
        .cta {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            text-align: center;
            padding: 100px 0;
            border-radius: 30px 30px 0 0;
        }
        
        .cta h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }
        
        .cta p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            opacity: 0.9;
        }
        
        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 40px 0 20px;
        }
        
        .footer-main {
            text-align: center;
            margin-bottom: 2rem;
        }
        
        .footer-logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            margin-bottom: 1rem;
        }
        
        .footer-logo .logo-icon {
            font-size: 2rem;
            color: var(--success);
        }
        
        .footer-logo h2 {
            font-size: 1.5rem;
            color: white;
        }
        
        .footer-tagline {
            font-size: 1.1rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }
        
        .quick-links {
            margin-bottom: 2rem;
        }
        
        .quick-links .links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            flex-wrap: wrap;
        }
        
        .quick-links .links a {
            color: white;
            text-decoration: none;
            padding: 0.5rem 1rem;
            border-radius: 25px;
            transition: all 0.3s ease;
            background: rgba(255,255,255,0.1);
        }
        
        .quick-links .links a:hover {
            background: var(--primary);
        }
        
        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            color: #bdc3c7;
        }
        
        /* Responsive Design */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 1rem;
            }
            
            nav ul {
                gap: 1rem;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .feature-card, .sdg-card, .why-join-card {
                padding: 2rem;
            }
            
            .quick-links .links {
                gap: 1rem;
            }
            
            .why-join-grid {
                grid-template-columns: 1fr;
                gap: 1.5rem;
            }
        }
        
        @media (max-width: 480px) {
            nav ul {
                flex-direction: column;
                gap: 0.5rem;
            }
            
            .hero {
                padding: 120px 0 60px;
            }
            
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .quick-links .links {
                flex-direction: column;
                gap: 0.5rem;
            }
            
            .why-join-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <div class="logo-icon">👨‍👩‍👧‍👦</div>
                    <h1>Single Parents Support Network</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#features">Support</a></li>
                        <li><a href="#sdg3">SDG 3</a></li>
                        <li><a href="#why-join">Why Join Us?</a></li>
                        <li><a href="#cta">Join Us</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h2>You're Not Alone in Your Parenting Journey</h2>
            <p>Connect with other single parents, share experiences, and find the support you need to thrive as a parent and individual.</p>
            <a href="#cta" class="btn">
                Join Our Community
                <span>→</span>
            </a>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <h2 class="section-title">How We Support Single Parents</h2>
            <div class="feature-grid">
                <div class="feature-card">
                    <div class="feature-icon">💬</div>
                    <h3>Community Forums</h3>
                    <p>Connect with other single parents in our safe, moderated forums. Share your experiences and get advice from those who understand.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📚</div>
                    <h3>Resource Sharing</h3>
                    <p>Access and share helpful resources - from childcare tips to financial advice and local support services.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🤝</div>
                    <h3>Peer Support</h3>
                    <p>Find encouragement and practical support from other single parents who've faced similar challenges.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- SDG 3 Section -->
    <section class="sdg-section" id="sdg3">
        <div class="container">
            <h2 class="section-title" style="color: white;">SDG 3: Good Health & Well-being</h2>
            <div class="sdg-content">
                <div class="sdg-card">
                    <h3>Mental Health Support</h3>
                    <p>Access resources and community support to maintain your mental and emotional well-being while navigating single parenthood.</p>
                </div>
                <div class="sdg-card">
                    <h3>Parenting Resources</h3>
                    <p>Practical advice and shared experiences to help you raise happy, healthy children while managing everything on your own.</p>
                </div>
                <div class="sdg-card">
                    <h3>Work-Life Balance</h3>
                    <p>Strategies and support for balancing career responsibilities with parenting duties as a single parent.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Why Join Section -->
    <section class="why-join" id="why-join">
        <div class="container">
            <h2 class="section-title">Why Join Us?</h2>
            <div class="why-join-grid">
                <div class="why-join-card">
                    <div class="why-join-icon">👥</div>
                    <h3>Connect with Understanding Parents</h3>
                    <p>Meet other single parents who truly understand your challenges and can offer genuine support and advice.</p>
                </div>
                <div class="why-join-card">
                    <div class="why-join-icon">💡</div>
                    <h3>Access Practical Solutions</h3>
                    <p>Get real-world advice from parents who have successfully navigated the same challenges you're facing.</p>
                </div>
                <div class="why-join-card">
                    <div class="why-join-icon">🌍</div>
                    <h3>Local & Global Community</h3>
                    <p>Connect with parents in your local area while also accessing support from our global community.</p>
                </div>
                <div class="why-join-card">
                    <div class="why-join-icon">🆓</div>
                    <h3>Completely Free</h3>
                    <p>All our resources, forums, and community features are completely free - no hidden costs or membership fees.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="cta" id="cta">
        <div class="container">
            <h2>Ready to Join Our Supportive Community?</h2>
            <p>Sign up today and start connecting with other single parents who understand your journey. Together, we can navigate the challenges of single parenthood.</p>
            <a href="#" class="btn">
                Create Your Free Account
                <span>→</span>
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-main">
                <div class="footer-logo">
                    <div class="logo-icon">👨‍👩‍👧‍👦</div>
                    <h2>Single Parents Support Network</h2>
                </div>
                <p class="footer-tagline">Creating supportive communities for single parents to thrive!</p>
            </div>
            
            <div class="quick-links">
                <div class="links">
                    <a href="#home">Home</a>
                    <a href="#features">Support</a>
                    <a href="#sdg3">SDG 3</a>
                    <a href="#why-join">Why Join Us?</a>
                    <a href="#cta">Join Us</a>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2025 Single Parents Support Network Initiatives. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 100,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Add scroll effect to header
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if (window.scrollY > 50) {
                header.style.background = 'rgba(255, 255, 255, 0.98)';
            } else {
                header.style.background = 'rgba(255, 255, 255, 0.95)';
            }
        });
    </script>
</body>
</html>
