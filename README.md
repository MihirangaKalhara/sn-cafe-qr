<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SN Cafe & Bakery | Home Made & Online Store</title>
    
    <!-- Google Fonts: Playfair Display (Luxury Serif) & Plus Jakarta Sans (Clean Modern) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <style>
        :root {
            --bg-dark: #140d0a;
            --card-bg: rgba(34, 22, 17, 0.85);
            --gold-primary: #e5b869;
            --gold-light: #f6d89c;
            --cream-text: #fdf8f2;
            --muted-text: #cbbba8;
            --whatsapp-green: #25D366;
            --whatsapp-dark: #128C7E;
            --facebook-blue: #1877F2;
            --facebook-dark: #0d52ad;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: var(--bg-dark);
            background-image: 
                radial-gradient(circle at 15% 20%, rgba(229, 184, 105, 0.16) 0%, transparent 45%),
                radial-gradient(circle at 85% 80%, rgba(166, 94, 46, 0.2) 0%, transparent 50%),
                linear-gradient(135deg, #120b08 0%, #24150e 50%, #140d0a 100%);
            min-height: 100vh;
            min-height: 100dvh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            color: var(--cream-text);
            overflow-x: hidden;
        }

        /* Floating Popup Window Card */
        .popup-window {
            width: 100%;
            max-width: 410px;
            background: var(--card-bg);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border: 1px solid rgba(229, 184, 105, 0.3);
            border-radius: 28px;
            padding: 36px 26px 28px;
            text-align: center;
            box-shadow: 
                0 25px 60px rgba(0, 0, 0, 0.75),
                0 0 0 1px rgba(255, 255, 255, 0.05) inset;
            animation: popupAppear 0.55s cubic-bezier(0.16, 1, 0.3, 1) forwards;
            position: relative;
        }

        @keyframes popupAppear {
            0% {
                opacity: 0;
                transform: scale(0.9) translateY(20px);
            }
            100% {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        /* Top Decorative Gold Glow */
        .popup-window::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 45%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--gold-primary), transparent);
            border-radius: 0 0 4px 4px;
        }

        /* Logo Container */
        .logo-wrapper {
            width: 104px;
            height: 104px;
            margin: 0 auto 18px;
            border-radius: 50%;
            padding: 4px;
            background: linear-gradient(135deg, var(--gold-light), #8c5a2b);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.45);
            display: flex;
            align-items: center;
            justify-content: center;
            position: relative;
        }

        .logo-inner {
            width: 100%;
            height: 100%;
            border-radius: 50%;
            background: #1c110c;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        /* ඔබේ Logo පින්තූරය සඳහා Style එක */
        .logo-inner img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            display: block;
        }

        /* Logo පින්තූරය නොමැති විට පෙනෙන Default Icon එක */
        .fallback-logo {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            color: var(--gold-primary);
        }

        .fallback-logo i {
            font-size: 32px;
            margin-bottom: 2px;
        }

        .fallback-logo span {
            font-family: 'Playfair Display', serif;
            font-weight: 700;
            font-size: 13px;
            letter-spacing: 1px;
        }

        /* Brand Title & Subtitle */
        .brand-name {
            font-family: 'Playfair Display', serif;
            font-size: 27px;
            font-weight: 700;
            color: var(--cream-text);
            letter-spacing: 0.4px;
            margin-bottom: 6px;
            line-height: 1.2;
        }

        .brand-tagline {
            display: inline-block;
            font-size: 11.5px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 2.2px;
            color: var(--gold-primary);
            background: rgba(229, 184, 105, 0.12);
            border: 1px solid rgba(229, 184, 105, 0.25);
            padding: 5px 14px;
            border-radius: 50px;
            margin-bottom: 22px;
        }

        .divider {
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(229, 184, 105, 0.25), transparent);
            margin: 0 auto 20px;
            width: 85%;
        }

        .prompt-text {
            font-size: 14.5px;
            color: var(--muted-text);
            line-height: 1.5;
            margin-bottom: 22px;
            font-weight: 400;
        }

        /* Action Buttons */
        .btn-group {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        .action-btn {
            display: flex;
            align-items: center;
            justify-content: space-between;
            text-decoration: none;
            padding: 15px 20px;
            border-radius: 18px;
            transition: all 0.28s cubic-bezier(0.25, 0.8, 0.25, 1);
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }

        .btn-left {
            display: flex;
            align-items: center;
            gap: 14px;
            text-align: left;
        }

        .icon-box {
            width: 44px;
            height: 44px;
            border-radius: 13px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            flex-shrink: 0;
        }

        .btn-text-group {
            display: flex;
            flex-direction: column;
        }

        .btn-title {
            font-size: 15.5px;
            font-weight: 700;
            color: #ffffff;
            letter-spacing: 0.2px;
        }

        .btn-subtitle {
            font-size: 12px;
            color: rgba(255, 255, 255, 0.82);
            margin-top: 2px;
        }

        .arrow-icon {
            font-size: 14px;
            color: rgba(255, 255, 255, 0.8);
            transition: transform 0.25s ease;
        }

        /* WhatsApp Button Style */
        .btn-whatsapp {
            background: linear-gradient(135deg, #22c35e 0%, #128c7e 100%);
            box-shadow: 0 10px 22px rgba(37, 211, 102, 0.25);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        .btn-whatsapp .icon-box {
            background: rgba(255, 255, 255, 0.2);
            color: #ffffff;
        }

        /* Facebook Button Style */
        .btn-facebook {
            background: linear-gradient(135deg, #1b74e4 0%, #0d4ea6 100%);
            box-shadow: 0 10px 22px rgba(24, 119, 242, 0.25);
            border: 1px solid rgba(255, 255, 255, 0.18);
        }

        .btn-facebook .icon-box {
            background: rgba(255, 255, 255, 0.2);
            color: #ffffff;
        }

        /* Hover & Touch Effects */
        @media (hover: hover) {
            .action-btn:hover {
                transform: translateY(-3px);
                filter: brightness(1.06);
            }
            .action-btn:hover .arrow-icon {
                transform: translateX(4px);
            }
        }

        .action-btn:active {
            transform: scale(0.97);
        }

        /* Footer */
        .popup-footer {
            margin-top: 26px;
            font-size: 11.5px;
            color: rgba(203, 187, 168, 0.55);
            letter-spacing: 0.3px;
        }

        /* Small Screens Optimization */
        @media (max-width: 360px) {
            .popup-window {
                padding: 28px 18px 22px;
            }
            .brand-name {
                font-size: 23px;
            }
            .logo-wrapper {
                width: 90px;
                height: 90px;
            }
        }
    </style>
</head>
<body>

    <div class="popup-window" role="dialog" aria-labelledby="brandTitle">
        
        <!-- Logo Section -->
        <div class="logo-wrapper">
            <div class="logo-inner">
                <!-- 
                  ඔබේ LOGO එක දාගන්නා ආකාරය:
                  ඔබේ logo පින්තූරය 'logo.png' නමින් index.html ඇති folder එකටම දමන්න.
                  පින්තූරය නොමැති නම් ස්වයංක්‍රීයව පහත Icon එක පෙන්වයි.
                -->
                <img src="logo.png" alt="SN Cafe & Bakery Logo" onerror="this.style.display='none'; document.getElementById('fallbackLogo').style.display='flex';">
                
                <div id="fallbackLogo" class="fallback-logo" style="display: none;">
                    <i class="fa-solid fa-cake-candles"></i>
                    <span>SN</span>
                </div>
            </div>
        </div>

        <!-- Title & Tagline -->
        <h1 id="brandTitle" class="brand-name">SN Cafe & Bakery</h1>
        <div class="brand-tagline">Home Made &amp; Online Store</div>

        <div class="divider"></div>

        <p class="prompt-text">
            Where would you like to connect with us?<br>
            <span style="font-size: 13px; opacity: 0.85;">ඔබට සම්බන්ධ වීමට අවශ්‍ය මාධ්‍යය තෝරන්න</span>
        </p>

        <!-- Action Buttons -->
        <div class="btn-group">
            
            <!-- WhatsApp Link: 94770000000 වෙනුවට ඔබේ WhatsApp අංකය දමන්න -->
            <a href="https://wa.me/94723104944?text=Hello%20SN%20Cafe%20%26%20Bakery!%20I%20would%20like%20to%20place%20an%20order." class="action-btn btn-whatsapp" target="_blank" rel="noopener noreferrer">
                <div class="btn-left">
                    <div class="icon-box">
                        <i class="fa-brands fa-whatsapp"></i>
                    </div>
                    <div class="btn-text-group">
                        <span class="btn-title">WhatsApp Message</span>
                        <span class="btn-subtitle">Order &amp; quick inquiries</span>
                    </div>
                </div>
                <i class="fa-solid fa-chevron-right arrow-icon"></i>
            </a>

            <!-- Facebook Link: ඔබේ FB Page Link එක පහත href තුළට දමන්න -->
            <a href="https://www.facebook.com/share/1EBbLwSffx/?mibextid=wwXIfr" class="action-btn btn-facebook" target="_blank" rel="noopener noreferrer">
                <div class="btn-left">
                    <div class="icon-box">
                        <i class="fa-brands fa-facebook-f"></i>
                    </div>
                    <div class="btn-text-group">
                        <span class="btn-title">Facebook Page</span>
                        <span class="btn-subtitle">Explore our menu &amp; updates</span>
                    </div>
                </div>
                <i class="fa-solid fa-chevron-right arrow-icon"></i>
            </a>

        </div>

        <div class="popup-footer">
            &copy; 2026 SN Cafe &amp; Bakery. All rights reserved.
        </div>

    </div>

</body>
</html>
