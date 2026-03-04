<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>All About Cats - Your Complete Cat Care Guide</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #ffeaa7 0%, #fab1a0 100%);
        }

        /* Header & Navigation */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: opacity 0.3s;
            font-weight: 500;
        }

        .nav-links a:hover {
            opacity: 0.8;
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 25px;
            height: 3px;
            background: white;
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            margin-top: 70px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 4rem 2rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: "🐱";
            position: absolute;
            font-size: 20rem;
            opacity: 0.1;
            top: -50px;
            right: -50px;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            animation: fadeInDown 1s;
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 800px;
            margin: 0 auto 2rem;
            animation: fadeInUp 1s;
        }

        .cta-button {
            display: inline-block;
            background: #fd79a8;
            color: white;
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            transition: transform 0.3s, box-shadow 0.3s;
            animation: fadeInUp 1s;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        /* Container */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        /* Section Styles */
        section {
            background: white;
            margin: 2rem auto;
            padding: 3rem 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        h2 {
            color: #667eea;
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            text-align: center;
            position: relative;
            padding-bottom: 1rem;
        }

        h2::after {
            content: "";
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 2px;
        }

        h3 {
            color: #764ba2;
            font-size: 1.8rem;
            margin: 2rem 0 1rem;
        }

        /* Grid Layouts */
        .grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        /* Cards */
        .card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 2rem;
            border-radius: 15px;
            transition: transform 0.3s, box-shadow 0.3s;
            text-align: center;
        }

        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
        }

        .card-icon {
            font-size: 4rem;
            margin-bottom: 1rem;
        }

        .card h3 {
            margin-top: 0;
            text-align: center;
        }

        /* Love/Hate Sections */
        .love-hate-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            margin-top: 2rem;
        }

        .love-box {
            background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
            padding: 2rem;
            border-radius: 15px;
            border-left: 5px solid #00b894;
        }

        .hate-box {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            padding: 2rem;
            border-radius: 15px;
            border-left: 5px solid #d63031;
        }

        .love-box h3 {
            color: #00b894;
        }

        .hate-box h3 {
            color: #d63031;
        }

        .love-hate-box ul {
            list-style: none;
            padding: 0;
        }

        .love-hate-box li {
            padding: 0.8rem;
            margin: 0.5rem 0;
            background: rgba(255,255,255,0.7);
            border-radius: 8px;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        /* Food Sections */
        .food-safe {
            background: #d4edda;
            border: 2px solid #28a745;
        }

        .food-unsafe {
            background: #f8d7da;
            border: 2px solid #dc3545;
        }

        .food-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
            margin-top: 1rem;
        }

        .food-item {
            background: white;
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }

        .food-item .emoji {
            font-size: 3rem;
            display: block;
            margin-bottom: 0.5rem;
        }

        /* Play Section */
        .play-activities {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .activity-card {
            background: white;
            border: 3px solid #667eea;
            border-radius: 15px;
            padding: 2rem;
            text-align: center;
            transition: all 0.3s;
        }

        .activity-card:hover {
            background: #667eea;
            color: white;
            transform: scale(1.05);
        }

        .activity-card h4 {
            color: #764ba2;
            margin: 1rem 0;
            font-size: 1.3rem;
        }

        .activity-card:hover h4 {
            color: white;
        }

        /* Gallery */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }

        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 15px;
            height: 300px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img {
            transform: scale(1.1);
        }

        .gallery-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 1rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-caption {
            transform: translateY(0);
        }

        /* Tips Section */
        .tips-list {
            list-style: none;
            padding: 0;
        }

        .tips-list li {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            margin: 1rem 0;
            padding: 1.5rem;
            border-radius: 10px;
            display: flex;
            align-items: start;
            gap: 1rem;
            transition: transform 0.3s;
        }

        .tips-list li:hover {
            transform: translateX(10px);
        }

        .tips-list .tip-number {
            background: #667eea;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            flex-shrink: 0;
        }

        /* FAQ Section */
        .faq-item {
            background: #f8f9fa;
            margin: 1rem 0;
            padding: 1.5rem;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .faq-item:hover {
            background: #e9ecef;
        }

        .faq-question {
            font-weight: bold;
            color: #667eea;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .faq-answer {
            margin-top: 1rem;
            display: none;
            padding-top: 1rem;
            border-top: 1px solid #dee2e6;
        }

        .faq-item.active .faq-answer {
            display: block;
        }

        /* Footer */
        footer {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 3rem 2rem;
            margin-top: 3rem;
        }

        .footer-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .social-links {
            margin: 2rem 0;
            display: flex;
            justify-content: center;
            gap: 2rem;
        }

        .social-links a {
            color: white;
            font-size: 2rem;
            transition: transform 0.3s;
        }

        .social-links a:hover {
            transform: translateY(-5px);
        }

        /* Animations */
        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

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

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: flex;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .hero p {
                font-size: 1rem;
            }

            .love-hate-container {
                grid-template-columns: 1fr;
            }

            h2 {
                font-size: 2rem;
            }

            section {
                padding: 2rem 1rem;
            }
        }

        /* Scroll to top button */
        .scroll-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #667eea;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            opacity: 0;
            transition: opacity 0.3s, transform 0.3s;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            z-index: 999;
        }

        .scroll-top.visible {
            opacity: 1;
        }

        .scroll-top:hover {
            transform: translateY(-5px);
            background: #764ba2;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">🐱 All About Cats</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#care">Care Guide</a></li>
                <li><a href="#food">Food</a></li>
                <li><a href="#play">Play</a></li>
                <li><a href="#love-hate">Love & Hate</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#faq">FAQ</a></li>
            </ul>
            <div class="mobile-menu" onclick="toggleMenu()">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>Welcome to the Ultimate Cat Guide! 🐾</h1>
        <p>Everything you need to know about your feline friends - from care tips to understanding their behavior, food preferences, and play styles. Your one-stop resource for being the best cat parent!</p>
        <a href="#care" class="cta-button">Start Learning</a>
    </section>

    <div class="container">
        <!-- Care Guide Section -->
        <section id="care">
            <h2>How to Care for Your Cat 🏥</h2>
            <div class="grid-3">
                <div class="card">
                    <div class="card-icon">🏠</div>
                    <h3>Safe Environment</h3>
                    <p>Create a safe, comfortable space with hiding spots, scratching posts, and cozy beds. Keep toxic plants and dangerous items out of reach.</p>
                </div>
                <div class="card">
                    <div class="card-icon">💧</div>
                    <h3>Fresh Water</h3>
                    <p>Always provide fresh, clean water. Consider a water fountain as many cats prefer running water over still water bowls.</p>
                </div>
                <div class="card">
                    <div class="card-icon">🧹</div>
                    <h3>Clean Litter Box</h3>
                    <p>Scoop daily and change litter weekly. Have one box per cat plus one extra. Place in quiet, accessible locations.</p>
                </div>
                <div class="card">
                    <div class="card-icon">✂️</div>
                    <h3>Grooming</h3>
                    <p>Brush regularly to reduce shedding and hairballs. Trim nails every 2-3 weeks. Check ears and teeth regularly.</p>
                </div>
                <div class="card">
                    <div class="card-icon">💉</div>
                    <h3>Vet Visits</h3>
                    <p>Schedule annual check-ups, keep vaccinations current, and maintain parasite prevention. Spay/neuter your cat.</p>
                </div>
                <div class="card">
                    <div class="card-icon">❤️</div>
                    <h3>Love & Attention</h3>
                    <p>Spend quality time daily. Respect their boundaries. Learn their body language and respond to their needs.</p>
                </div>
            </div>

            <h3>Understanding Cat Body Language</h3>
            <div class="grid-2">
                <div class="tips-list">
                    <li>
                        <span class="tip-number">1</span>
                        <div><strong>Happy Cat:</strong> Purring, kneading, slow blinking, upright tail with slight curve, relaxed ears</div>
                    </li>
                    <li>
                        <span class="tip-number">2</span>
                        <div><strong>Scared Cat:</strong> Flattened ears, tucked tail, hiding, dilated pupils, crouched position</div>
                    </li>
                    <li>
                        <span class="tip-number">3</span>
                        <div><strong>Angry Cat:</strong> Hissing, growling, arched back, puffed tail, flattened ears, showing teeth</div>
                    </li>
                    <li>
                        <span class="tip-number">4</span>
                        <div><strong>Playful Cat:</strong> Wiggle butt before pouncing, dilated pupils, chasing, batting at objects</div>
                    </li>
                </div>
                <div class="tips-list">
                    <li>
                        <span class="tip-number">5</span>
                        <div><strong>Affectionate:</strong> Head bunting, rubbing against you, showing belly (not always for petting!), following you</div>
                    </li>
                    <li>
                        <span class="tip-number">6</span>
                        <div><strong>Overstimulated:</strong> Tail twitching, skin rippling, ears turning back, sudden biting during petting</div>
                    </li>
                    <li>
                        <span class="tip-number">7</span>
                        <div><strong>Hungry:</strong> Meowing at feeding time, leading you to food bowl, rubbing against legs</div>
                    </li>
                    <li>
                        <span class="tip-number">8</span>
                        <div><strong>Stressed:</strong> Excessive grooming, changes in appetite, litter box avoidance, aggression</div>
                    </li>
                </div>
            </div>
        </section>

        <!-- Food Section -->
        <section id="food">
            <h2>Cat Nutrition Guide 🍖</h2>
            
            <h3>✅ Safe Foods Cats Love</h3>
            <div class="food-grid">
                <div class="food-item food-safe">
                    <span class="emoji">🐟</span>
                    <strong>High-Quality Cat Food</strong>
                    <p>Complete & balanced nutrition</p>
                </div>
                <div class="food-item food-safe">
                    <span class="emoji">🍗</span>
                    <strong>Cooked Chicken</strong>
                    <p>Plain, unseasoned, boneless</p>
                </div>
                <div class="food-item food-safe">
                    <span class="emoji">🥩</span>
                    <strong>Cooked Turkey</strong>
                    <p>Lean protein source</p>
                </div>
                <div class="food-item food-safe">
                    <span class="emoji">🐠</span>
                    <strong>Cooked Fish</strong>
                    <p>Salmon, tuna (in moderation)</p>
                </div>
                <div class="food-item food-safe">
                    <span class="emoji">🥚</span>
                    <strong>Cooked Eggs</strong>
                    <p>Great protein source</p>
                </div>
                <div class="food-item food-safe">
                    <span class="emoji">🎃</span>
                    <strong>Pumpkin</strong>
                    <p>Aids digestion (plain, cooked)</p>
                </div>
            </div>

            <h3>❌ Dangerous Foods - NEVER Feed These!</h3>
            <div class="food-grid">
                <div class="food-item food-unsafe">
                    <span class="emoji">🍫</span>
                    <strong>Chocolate</strong>
                    <p>Contains theobromine - toxic!</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🧅</span>
                    <strong>Onions & Garlic</strong>
                    <p>Damages red blood cells</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🍇</span>
                    <strong>Grapes & Raisins</strong>
                    <p>Can cause kidney failure</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🥛</span>
                    <strong>Cow's Milk</strong>
                    <p>Most cats are lactose intolerant</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🍺</span>
                    <strong>Alcohol</strong>
                    <p>Extremely toxic, even small amounts</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">☕</span>
                    <strong>Caffeine</strong>
                    <p>Causes rapid heart rate, seizures</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🦴</span>
                    <strong>Cooked Bones</strong>
                    <p>Can splinter and cause injury</p>
                </div>
                <div class="food-item food-unsafe">
                    <span class="emoji">🥜</span>
                    <strong>Xylitol</strong>
                    <p>Artificial sweetener - deadly</p>
                </div>
            </div>

            <h3>Feeding Tips</h3>
            <ul class="tips-list">
                <li>
                    <span class="tip-number">1</span>
                    <div><strong>Portion Control:</strong> Follow feeding guidelines based on weight and age. Avoid free-feeding to prevent obesity.</div>
                </li>
                <li>
                    <span class="tip-number">2</span>
                    <div><strong>Feeding Schedule:</strong> Adult cats: 2 meals daily. Kittens: 3-4 small meals. Senior cats: Consult your vet.</div>
                </li>
                <li>
                    <span class="tip-number">3</span>
                    <div><strong>Wet vs Dry Food:</strong> Wet food provides hydration. Dry food helps dental health. Many owners feed a combination of both.</div>
                </li>
                <li>
                    <span class="tip-number">4</span>
                    <div><strong>Treats:</strong> Should make up no more than 10% of daily calories. Use healthy, cat-specific treats.</div>
                </li>
            </ul>
        </section>

        <!-- Play Section -->
        <section id="play">
            <h2>How to Play with Your Cat 🎾</h2>
            <p style="text-align: center; font-size: 1.2rem; margin-bottom: 2rem;">Play is essential for your cat's physical and mental health! It prevents boredom, reduces stress, and strengthens your bond.</p>
            
            <div class="play-activities">
                <div class="activity-card">
                    <div class="card-icon">🪶</div>
                    <h4>Wand Toys</h4>
                    <p>Feather wands and string toys mimic prey movement. Move them erratically like birds or mice. Great for interactive play!</p>
                </div>
                <div class="activity-card">
                    <div class="card-icon">🔦</div>
                    <h4>Laser Pointer</h4>
                    <p>Cats love chasing the red dot! Always end with a physical toy they can "catch" to prevent frustration.</p>
                </div>
                <div class="activity-card">
                    <div class="card-icon">📦</div>
                    <h4>Boxes & Tunnels</h4>
                    <p>Cats adore hiding and pouncing. Provide cardboard boxes, paper bags (handles removed), and tunnels.</p>
                </div>
                <div class="activity-card">
                    <div class="card-icon">🧶</div>
                    <h4>Ball Toys</h4>
                    <p>Small balls, crinkle balls, or balls with bells. Some cats enjoy fetching! Never leave string unattended.</p>
                </div>
                <div class="activity-card">
                    <div class="card-icon">🧩</div>
                    <h4>Puzzle Feeders</h4>
                    <p>Mental stimulation while earning treats. Great for smart cats who need extra enrichment.</p>
                </div>
                <div class="activity-card">
                    <div class="card-icon">🌿</div>
                    <h4>Catnip & Cat Grass</h4>
                    <p>Many cats go crazy for catnip toys! Cat grass is safe to chew and aids digestion.</p>
                </div>
            </div>

            <h3>Play Time Tips</h3>
            <div class="grid-2">
                <div class="card">
                    <h3>⏰ Duration & Frequency</h3>
                    <p><strong>Kittens:</strong> Multiple 10-15 minute sessions daily<br>
                    <strong>Adults:</strong> 2-3 sessions of 15-20 minutes<br>
                    <strong>Seniors:</strong> Shorter, gentler play sessions</p>
                </div>
                <div class="card">
                    <h3>🎯 Best Practices</h3>
                    <p>• Let your cat "catch" the toy occasionally<br>
                    • End on a high note<br>
                    • Rotate toys to maintain interest<br>
                    • Never use hands as toys<br>
                    • Play before meals (hunt, eat, sleep cycle)</p>
                </div>
            </div>
        </section>

        <!-- Love & Hate Section -->
        <section id="love-hate">
            <h2>What Cats Love & Hate 💕</h2>
            
            <div class="love-hate-container">
                <div class="love-box">
                    <h3>❤️ What Cats LOVE</h3>
                    <ul>
                        <li>✅ Warm, sunny spots for napping</li>
                        <li>✅ High perches and climbing spaces</li>
                        <li>✅ Gentle chin and cheek scratches</li>
                        <li>✅ Predictable routines and schedules</li>
                        <li>✅ Clean, quiet litter boxes</li>
                        <li>✅ Vertical spaces (cat trees, shelves)</li>
                        <li>✅ Interactive play sessions</li>
                        <li>✅ Their own safe spaces</li>
                        <li>✅ Fresh water (especially fountains)</li>
                        <li>✅ Being respected when they say "no"</li>
                        <li>✅ Soft, cozy bedding</li>
                        <li>✅ Window views of birds/outside</li>
                        <li>✅ Gentle brushing (if they enjoy it)</li>
                        <li>✅ Treats and food puzzles</li>
                        <li>✅ Slow blinks (cat kisses!)</li>
                    </ul>
                </div>

                <div class="hate-box">
                    <h3>😾 What Cats HATE</h3>
                    <ul>
                        <li>❌ Loud, sudden noises</li>
                        <li>❌ Belly rubs (often overstimulating)</li>
                        <li>❌ Being held against their will</li>
                        <li>❌ Dirty litter boxes</li>
                        <li>❌ Strong scents (citrus, perfumes)</li>
                        <li>❌ Changes in routine</li>
                        <li>❌ Being stared at directly</li>
                        <li>❌ Dogs or other animals chasing them</li>
                        <li>❌ Car rides (usually)</li>
                        <li>❌ Water sprays (punishment)</li>
                        <li>❌ Being woken up suddenly</li>
                        <li>❌ Over-petting (petting-induced aggression)</li>
                        <li>❌ Competition for resources</li>
                        <li>❌ Being ignored when seeking attention</li>
                        <li>❌ Unfamiliar people invading their space</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Cat Behavior Section -->
        <section id="behavior">
            <h2>Understanding Cat Behavior 🧠</h2>
            
            <h3>Why Do Cats...?</h3>
            <div class="grid-2">
                <div class="card">
                    <h3>Knead ("Make Biscuits")</h3>
                    <p>Cats knead when they're happy and comfortable. It's a behavior from kittenhood when they kneaded their mother's belly to stimulate milk flow. Adult cats do it when content!</p>
                </div>
                <div class="card">
                    <h3>Bring You "Gifts"</h3>
                    <p>When cats bring you dead prey, they're sharing their hunting success! They may see you as family who needs to learn to hunt, or they're presenting a gift of love.</p>
                </div>
                <div class="card">
                    <h3>Zoom Around at Night</h3>
                    <p>"Zoomies" or Frenetic Random Activity Periods (FRAPs) are normal! Cats are crepuscular (most active at dawn/dusk). They're releasing pent-up energy.</p>
                </div>
                <div class="card">
                    <h3>Sit in Boxes</h3>
                    <p>Boxes provide security, warmth, and a perfect ambush spot for "hunting." They're also great stress-relief zones where cats feel safe and hidden.</p>
                </div>
                <div class="card">
                    <h3>Knock Things Over</h3>
                    <p>Cats are curious and love to explore with their paws. They may be bored, seeking attention, or simply investigating if that object is "prey."</p>
                </div>
                <div class="card">
                    <h3>Chatter at Birds</h3>
                    <p>That chattering sound when watching birds? It's frustration at not being able to catch prey, or possibly an instinctive killing bite motion!</p>
                </div>
            </div>
        </section>

        <!-- Gallery Section -->
        <section id="gallery">
            <h2>Adorable Cat Gallery 📸</h2>
            <p style="text-align: center; margin-bottom: 2rem;">Enjoy these beautiful feline friends!</p>
            
            <div class="gallery">
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=400&h=300&fit=crop" alt="Cute kitten">
                    <div class="gallery-caption">Curious kittens exploring the world</div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1573865526739-10659fec78a5?w=400&h=300&fit=crop" alt="Sleeping cat">
                    <div class="gallery-caption">Peaceful nap time</div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1495360019602-e05980bf549a?w=400&h=300&fit=crop" alt="Playing cat">
                    <div class="gallery-caption">Playtime is the best time!</div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1533738363-b7f9aef128ce?w=400&h=300&fit=crop" alt="Cat with sunglasses">
                    <div class="gallery-caption">Cool cats wear sunglasses</div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1519052537078-e6302a4968d4?w=400&h=300&fit=crop" alt="Cat and kitten">
                    <div class="gallery-caption">Mother cat with her kitten</div>
                </div>
                <div class="gallery-item">
                    <img src="https://images.unsplash.com/photo-1513360371669-4adf3dd7dff8?w=400&h=300&fit=crop" alt="Tabby cat">
                    <div class="gallery-caption">Beautiful tabby patterns</div>
                </div>
            </div>
        </section>

        <!-- FAQ Section -->
        <section id="faq">
            <h2>Frequently Asked Questions ❓</h2>
            
            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    How much should I feed my cat?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>It depends on age, weight, and activity level. Generally, adult cats need about 20-30 calories per pound of body weight daily. Check your cat food packaging for specific guidelines and consult your vet for personalized advice. Most adult cats do well with 1/2 to 1 cup of dry food daily, split into two meals, or 3-5 oz of wet food per meal.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    How often should I take my cat to the vet?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>Kittens need visits every 3-4 weeks until 16 weeks for vaccinations. Adult cats (1-7 years) should go annually. Senior cats (7+ years) benefit from check-ups every 6 months. Always go immediately if you notice changes in behavior, appetite, litter box habits, or signs of illness.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    Why does my cat meow so much?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>Cats meow to communicate with humans! Common reasons: hunger, greeting, attention-seeking, stress, boredom, or medical issues. Excessive meowing could indicate hyperthyroidism, kidney disease, or cognitive dysfunction in older cats. If it's a sudden change, consult your vet.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    Should my cat be indoor or outdoor?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>Indoor cats live significantly longer (13-17 years vs 2-5 years for outdoor cats). Indoor cats are safer from cars, predators, diseases, and parasites. Provide enrichment like cat trees, toys, and window perches. If you want outdoor access, consider a secure catio or supervised harness walks.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    How do I introduce a new cat to my home?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>1. Set up a separate room with essentials<br>2. Let them adjust for a few days<br>3. Swap scents using blankets<br>4. Feed on opposite sides of a closed door<br>5. Use a baby gate for visual contact<br>6. Supervised short meetings<br>7. Go slowly - introductions can take weeks or months!</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    Why does my cat scratch furniture?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>Scratching is natural! Cats scratch to mark territory, stretch muscles, shed claw sheaths, and relieve stress. Provide appealing alternatives: sturdy scratching posts (vertical and horizontal), place near furniture they target, use catnip, and reward use. Never declaw - it's amputation and causes behavioral issues.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    Can cats eat dog food?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>No! Cats are obligate carnivores requiring taurine, arachidonic acid, and vitamin A from animal sources. Dog food lacks these essential nutrients. Long-term feeding causes severe health problems including heart disease and blindness. In an emergency, a small amount won't hurt, but never make it a habit.</p>
                </div>
            </div>

            <div class="faq-item" onclick="toggleFaq(this)">
                <div class="faq-question">
                    How do I stop my cat from biting/scratching me?
                    <span>+</span>
                </div>
                <div class="faq-answer">
                    <p>Never use hands as toys! Redirect to appropriate toys. Watch for overstimulation signs (tail twitching, ears back). Don't punish - it increases fear/aggression. Use positive reinforcement for gentle play. If biting is aggressive or sudden, see a vet to rule out pain/illness. Consider consulting a cat behaviorist.</p>
                </div>
            </div>
        </section>

        <!-- Health Warning Signs -->
        <section id="health">
            <h2>⚠️ When to Call the Vet</h2>
            <p style="text-align: center; margin-bottom: 2rem;">Cats hide illness well. Watch for these warning signs:</p>
            
            <div class="grid-3">
                <div class="card" style="background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);">
                    <h3>🚨 Emergency (Go Immediately)</h3>
                    <ul style="text-align: left; margin-top: 1rem;">
                        <li>Difficulty breathing</li>
                        <li>Straining to urinate</li>
                        <li>Seizures</li>
                        <li>Trauma/injury</li>
                        <li>Poison ingestion</li>
                        <li>Unconsciousness</li>
                        <li>Severe bleeding</li>
                        <li>Extreme lethargy</li>
                    </ul>
                </div>
                <div class="card" style="background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);">
                    <h3>⚡ Urgent (Within 24 Hours)</h3>
                    <ul style="text-align: left; margin-top: 1rem;">
                        <li>Not eating for 24+ hours</li>
                        <li>Vomiting repeatedly</li>
                        <li>Diarrhea</li>
                        <li>Limping</li>
                        <li>Excessive thirst/urination</li>
                        <li>Eye problems</li>
                        <li>Sudden behavior changes</li>
                        <li>Weight loss</li>
                    </ul>
                </div>
                <div class="card" style="background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);">
                    <h3>📅 Schedule Appointment</h3>
                    <ul style="text-align: left; margin-top: 1rem;">
                        <li>Dental issues</li>
                        <li>Ear problems</li>
                        <li>Skin conditions</li>
                        <li>Mild limping</li>
                        <li>Occasional vomiting</li>
                        <li>Behavior concerns</li>
                        <li>Annual checkup</li>
                        <li>Vaccinations</li>
                    </ul>
                </div>
            </div>
        </section>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <h2>🐱 All About Cats</h2>
            <p>Your complete resource for cat care, behavior, and happiness!</p>
            <div class="social-links">
                <a href="#">📘</a>
                <a href="#">📸</a>
                <a href="#">🐦</a>
                <a href="#">📌</a>
            </div>
            <p style="margin-top: 2rem;">Made with ❤️ for cat lovers everywhere</p>
            <p style="margin-top: 1rem; font-size: 0.9rem;">© 2026 All About Cats. Remember: When in doubt, always consult your veterinarian!</p>
        </div>
    </footer>

    <!-- Scroll to Top Button -->
    <div class="scroll-top" onclick="scrollToTop()">↑</div>

    <script>
        // Smooth scrolling for navigation links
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
            });
        });

        // FAQ Toggle
        function toggleFaq(element) {
            element.classList.toggle('active');
            const span = element.querySelector('.faq-question span');
            span.textContent = element.classList.contains('active') ? '−' : '+';
        }

        // Scroll to Top Button
        const scrollTopBtn = document.querySelector('.scroll-top');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                scrollTopBtn.classList.add('visible');
            } else {
                scrollTopBtn.classList.remove('visible');
            }
        });

        function scrollToTop() {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        }

        // Mobile Menu Toggle
        function toggleMenu() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            
            if (navLinks.style.display === 'flex') {
                navLinks.style.position = 'absolute';
                navLinks.style.top = '100%';
                navLinks.style.left = '0';
                navLinks.style.right = '0';
                navLinks.style.background = 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)';
                navLinks.style.flexDirection = 'column';
                navLinks.style.padding = '2rem';
                navLinks.style.boxShadow = '0 5px 10px rgba(0,0,0,0.2)';
            }
        }

        // Add animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);

        // Observe all cards and sections
        document.querySelectorAll('.card, .activity-card, .gallery-item, .faq-item').forEach((el) => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(el);
        });

        // Fun fact generator
        const funFacts = [
            "Cats spend 70% of their lives sleeping!",
            "A cat's purr vibrates at a frequency that promotes bone density and healing.",
            "Cats have a third eyelid called a 'haw'.",
            "A group of cats is called a 'clowder'.",
            "Cats can rotate their ears 180 degrees!",
            "A cat's nose print is unique, like a human fingerprint.",
            "Cats can jump up to 6 times their length!",
            "Ancient Egyptians shaved their eyebrows to mourn the death of their cats."
        ];

        // Display random fun fact on page load
        window.addEventListener('load', () => {
            const randomFact = funFacts[Math.floor(Math.random() * funFacts.length)];
            console.log('🐱 Cat Fun Fact: ' + randomFact);
        });

        console.log('🐱 Welcome to All About Cats! Check out the console for a fun cat fact!');
    </script>
</body>
</html>
