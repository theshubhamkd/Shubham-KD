
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anushka, Be My Valentine? 💕</title>
    <link href="https://fonts.googleapis.com/css2?family=Righteous&family=DM+Sans:wght@400;500;700&family=Fredoka:wght@400;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --pink: #FFB3D9;
            --soft-pink: #FFE5F1;
            --coral: #FF8FAB;
            --beige: #FFF5E4;
            --soft-red: #FF6B9D;
            --cream: #FFFEF9;
            --text: #5A4A4A;
        }

        body {
            font-family: 'DM Sans', sans-serif;
            background: linear-gradient(135deg, var(--beige) 0%, var(--soft-pink) 100%);
            color: var(--text);
            overflow-x: hidden;
            position: relative;
        }

        /* Floating hearts background */
        .bg-hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
            overflow: hidden;
        }

        .heart-float {
            position: absolute;
            font-size: 20px;
            animation: float-up 15s infinite;
            opacity: 0;
        }

        @keyframes float-up {
            0% {
                transform: translateY(100vh) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.6;
            }
            90% {
                opacity: 0.6;
            }
            100% {
                transform: translateY(-100vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Cute doodles */
        .doodle {
            position: fixed;
            pointer-events: none;
            z-index: 1;
            opacity: 0.6;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(5deg); }
        }

        .doodle-1 { top: 10%; left: 5%; font-size: 3rem; animation-delay: 0s; }
        .doodle-2 { top: 20%; right: 8%; font-size: 2.5rem; animation-delay: 1s; }
        .doodle-3 { top: 50%; left: 3%; font-size: 2rem; animation-delay: 2s; }
        .doodle-4 { top: 70%; right: 5%; font-size: 3.5rem; animation-delay: 1.5s; }
        .doodle-5 { top: 85%; left: 10%; font-size: 2rem; animation-delay: 0.5s; }
        .doodle-6 { top: 40%; right: 10%; font-size: 2.5rem; animation-delay: 2.5s; }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
            position: relative;
            z-index: 2;
        }

        /* Hero Section */
        .hero {
            text-align: center;
            padding: 80px 20px 60px;
            animation: fadeInDown 1s ease-out;
        }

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

        .hero h1 {
            font-family: 'Righteous', cursive;
            font-size: clamp(2.5rem, 8vw, 5rem);
            color: var(--soft-red);
            margin-bottom: 20px;
            text-shadow: 3px 3px 0px rgba(255, 107, 157, 0.2);
            line-height: 1.1;
            animation: bounce 2s ease-in-out infinite;
        }

        @keyframes bounce {
            0%, 100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-10px);
            }
        }

        .hero p {
            font-size: clamp(1rem, 3vw, 1.4rem);
            color: var(--text);
            font-weight: 500;
            margin-bottom: 50px;
            animation: fadeIn 1s ease-out 0.3s both;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        /* Button Container */
        .button-container {
            display: flex;
            gap: 20px;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
            margin: 40px 0;
            position: relative;
            min-height: 150px;
        }

        .btn {
            font-family: 'Fredoka', sans-serif;
            font-size: 1.5rem;
            padding: 20px 50px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.5s ease;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
            position: relative;
        }

        .btn-yes {
            background: linear-gradient(135deg, var(--soft-red) 0%, var(--coral) 100%);
            color: white;
            animation: pulse 2s ease-in-out infinite;
            z-index: 10;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.05);
            }
        }

        .btn-yes:hover {
            box-shadow: 0 12px 30px rgba(255, 107, 157, 0.4);
        }

        .btn-yes.growing {
            animation: none !important;
        }

        .btn-no {
            background: linear-gradient(135deg, #E8E8E8 0%, #D0D0D0 100%);
            color: var(--text);
            transition: all 0.2s ease;
            position: relative;
        }

        .btn-no:hover {
            transform: scale(0.95);
        }

        .btn-no.running {
            position: absolute !important;
        }

        /* Success Section */
        .success-section {
            display: none;
            text-align: center;
            padding: 60px 20px;
            animation: zoomIn 0.5s ease-out;
        }

        @keyframes zoomIn {
            from {
                opacity: 0;
                transform: scale(0.8);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .success-section.show {
            display: block;
        }

        .success-section h2 {
            font-family: 'Righteous', cursive;
            font-size: clamp(2rem, 6vw, 4rem);
            color: var(--soft-red);
            margin-bottom: 30px;
        }

        /* Confetti */
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            top: -10px;
            z-index: 1000;
            animation: confetti-fall 3s linear forwards;
        }

        @keyframes confetti-fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        /* Love Letter Section */
        .letter-section {
            margin: 80px 0;
            text-align: center;
        }

        .section-title {
            font-family: 'Righteous', cursive;
            font-size: clamp(2rem, 5vw, 3rem);
            color: var(--soft-red);
            margin-bottom: 40px;
            text-align: center;
        }

        .envelope {
            width: 300px;
            height: 200px;
            margin: 0 auto 40px;
            position: relative;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .envelope:hover {
            transform: scale(1.05);
        }

        .envelope-back {
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, var(--pink) 0%, var(--coral) 100%);
            border-radius: 10px;
            position: relative;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }

        .envelope-flap {
            width: 0;
            height: 0;
            border-left: 150px solid transparent;
            border-right: 150px solid transparent;
            border-top: 100px solid var(--soft-red);
            position: absolute;
            top: 0;
            left: 0;
            transform-origin: top;
            transition: transform 0.5s ease;
            z-index: 2;
        }

        .envelope.open .envelope-flap {
            transform: rotateX(-180deg);
        }

        .envelope-letter {
            background: var(--cream);
            padding: 30px;
            border-radius: 10px;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 90%;
            height: 85%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            transition: all 0.5s ease;
            z-index: 1;
        }

        .envelope.open .envelope-letter {
            transform: translate(-50%, -120%);
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.3);
        }

        .letter-content {
            background: var(--cream);
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            max-width: 600px;
            margin: 0 auto;
            font-size: 1.2rem;
            line-height: 1.8;
            text-align: left;
            opacity: 0;
            max-height: 0;
            overflow: hidden;
            transition: opacity 0.5s ease, max-height 0.5s ease, padding 0.5s ease;
            padding: 0 40px;
        }

        .envelope.open ~ .letter-content {
            opacity: 1;
            max-height: 1000px;
            padding: 40px;
            margin-top: 20px;
        }

        /* Photo Gallery */
        .gallery-section {
            margin: 80px 0;
        }

        .photo-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .photo-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            transition: transform 0.3s ease;
            cursor: pointer;
            position: relative;
        }

        .photo-card:hover {
            transform: translateY(-10px);
        }

        .photo-placeholder {
            background: linear-gradient(135deg, var(--soft-pink) 0%, var(--pink) 100%);
            aspect-ratio: 1;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3rem;
        }

        .photo-content {
            display: none;
        }

        .photo-content.revealed {
            display: block;
        }

        .photo-content img {
            width: 100%;
            aspect-ratio: 1;
            object-fit: cover;
        }

        .photo-caption {
            padding: 20px;
            font-size: 1rem;
            color: var(--text);
            text-align: center;
            background: var(--cream);
        }

        /* Date Ideas */
        .date-section {
            margin: 80px 0;
        }

        .date-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .date-item {
            background: linear-gradient(135deg, var(--soft-pink) 0%, var(--beige) 100%);
            padding: 30px 20px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .date-item:hover {
            transform: scale(1.05);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
        }

        .date-item .emoji {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .date-item h3 {
            font-family: 'Fredoka', sans-serif;
            font-size: 1.3rem;
            color: var(--soft-red);
            margin-bottom: 10px;
        }

        /* Easter Eggs */
        .easter-eggs {
            margin: 80px 0;
            text-align: center;
        }

        .egg-container {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-top: 40px;
        }

        .egg {
            width: 80px;
            height: 100px;
            background: linear-gradient(135deg, var(--coral) 0%, var(--soft-red) 100%);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            cursor: pointer;
            transition: transform 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .egg:hover {
            transform: scale(1.1) rotate(10deg);
        }

        .surprise-message {
            display: none;
            background: white;
            padding: 20px;
            border-radius: 15px;
            margin-top: 20px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
            animation: bounceIn 0.5s ease-out;
        }

        @keyframes bounceIn {
            0% {
                transform: scale(0.3);
                opacity: 0;
            }
            50% {
                transform: scale(1.05);
            }
            70% {
                transform: scale(0.9);
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        .surprise-message.show {
            display: block;
        }

        /* Final Question */
        .final-question {
            margin: 80px 0;
            text-align: center;
        }

        .question-box {
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            max-width: 600px;
            margin: 40px auto;
        }

        .question-box h3 {
            font-family: 'Fredoka', sans-serif;
            font-size: 1.8rem;
            color: var(--soft-red);
            margin-bottom: 30px;
        }

        .btn-no-2 {
            background: linear-gradient(135deg, #E8E8E8 0%, #D0D0D0 100%);
            color: var(--text);
            position: relative;
            transition: all 0.2s ease;
        }

        .consequence-msg {
            display: none;
            background: linear-gradient(135deg, var(--soft-red) 0%, var(--coral) 100%);
            color: white;
            padding: 30px;
            border-radius: 20px;
            margin-top: 30px;
            font-size: 1.3rem;
            font-weight: 600;
            box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 60px 20px 40px;
            font-size: 1.2rem;
            color: var(--text);
        }

        footer span {
            display: inline-block;
            animation: heartbeat 1.5s ease-in-out infinite;
        }

        @keyframes heartbeat {
            0%, 100% {
                transform: scale(1);
            }
            25% {
                transform: scale(1.2);
            }
            50% {
                transform: scale(1);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 3rem;
            }
            
            .btn {
                font-size: 1.2rem;
                padding: 15px 35px;
            }
            
            .photo-grid {
                grid-template-columns: 1fr;
            }
            
            .doodle {
                font-size: 2rem !important;
            }
        }
    </style>
</head>
<body>
    <!-- Floating hearts background -->
    <div class="bg-hearts" id="bgHearts"></div>

    <!-- Cute doodles -->
    <div class="doodle doodle-1">💝</div>
    <div class="doodle doodle-2">💕</div>
    <div class="doodle doodle-3">💖</div>
    <div class="doodle doodle-4">💗</div>
    <div class="doodle doodle-5">💘</div>
    <div class="doodle doodle-6">❤️</div>

    <div class="container">
        <!-- Hero Section -->
        <section class="hero">
            <h1>Will You Be My Valentine? 💕</h1>
            <p>Hey Anushka! I have something special to ask you... 🌹</p>
            
            <div class="button-container" id="buttonContainer">
                <button class="btn btn-yes" id="yesBtn">YES! 💖</button>
                <button class="btn btn-no" id="noBtn">No 😢</button>
            </div>
        </section>

        <!-- Success Section (hidden initially) -->
        <section class="success-section" id="successSection">
            <h2>Yay! You Said YES! 🎉💕</h2>
            <p style="font-size: 1.5rem; margin-top: 20px;">
                This is going to be amazing! Keep scrolling to see what I have planned for us... ✨
            </p>
        </section>

        <!-- Love Letter Section -->
        <section class="letter-section">
            <h2 class="section-title">A Message For You 💌</h2>
            
            <div class="envelope" id="envelope">
                <div class="envelope-back">
                    <div class="envelope-flap"></div>
                    <div class="envelope-letter">💌</div>
                </div>
            </div>

            <div class="letter-content">
                <p>
                    Hey Anushka,
                    <br><br>
                    I feel like we're not giving this match the chance it genuinely deserves... and we really should. I've gone through your profile and honestly you're super cute. Maybe it's just me but every time I look at you, I can already picture you walking next to me with your hand in mine. So how about we make this real with a Valentine's date?
                </p>
            </div>
        </section>

        <!-- Photo Gallery -->
        <section class="gallery-section">
            <h2 class="section-title">Some Pictures I Cant Stop Admiring'📸</h2>
            <p style="text-align: center; font-size: 1.2rem; margin-bottom: 20px;">
                Click on each photo to reveal it! ✨
            </p>

            <div class="photo-grid">
                <div class="photo-card" onclick="revealPhoto(this)">
                    <div class="photo-placeholder">🎁</div>
                    <div class="photo-content">
                        <img src="https://image2url.com/r2/default/images/1770031771242-48e3af38-3495-4734-8954-58759962fca4.jpg" alt="Photo 1">
                    </div>
                    <div class="photo-caption">
                        The saree's pretty... but you're stealing all the attention!💖
                    </div>
                </div>

                <div class="photo-card" onclick="revealPhoto(this)">
                    <div class="photo-placeholder">🎁</div>
                    <div class="photo-content">
                        <img src="https://image2url.com/r2/default/images/1770032186443-a57c2d24-05cf-445c-a1b9-23d026c8960a.jpg" alt="Photo 2">
                    </div>
                    <div class="photo-caption">
                        If elegance had a face and a favourite colour, it'd be you in black🖤✨
                    </div>
                </div>

                <div class="photo-card" onclick="revealPhoto(this)">
                    <div class="photo-placeholder">🎁</div>
                    <div class="photo-content">
                        <img src="https://image2url.com/r2/default/images/1770032379931-6cdc4c82-5f5a-4b7c-afd6-82dbeac06a10.jpg" alt="Photo 3">
                    </div>
                    <div class="photo-caption">
                        Not g
