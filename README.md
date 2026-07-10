<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M/S EMAAR Builders | AA-Class Government Contractors & Engineers</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        /* Global Reset & Premium Variables */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }

        :root {
            --primary: #0A1424;       /* Deep Luxury Obsidian Blue */
            --primary-light: #162238; /* Lighter variant for cards/sections */
            --accent: #D4AF37;        /* Premium Metallic Gold */
            --accent-gradient: linear-gradient(135deg, #F3CF65 0%, #D4AF37 50%, #AA820A 100%);
            --text-light: #FFFFFF;
            --text-dark: #1E293B;
            --text-muted: #64748B;
            --text-silver: #E2E8F0;
            --bg-light: #F8FAFC;
            --bg-card: #FFFFFF;
            --transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            --shadow-sm: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
            --shadow-md: 0 10px 25px -5px rgba(0, 0, 0, 0.08);
            --shadow-lg: 0 20px 40px -15px rgba(0, 0, 0, 0.15);
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            overflow-x: hidden;
            line-height: 1.7;
        }

        /* Accessibility Skip Link */
        .skip-link {
            position: absolute;
            top: -40px;
            left: 0;
            background: var(--accent);
            color: var(--primary);
            padding: 8px;
            z-index: 1001;
            transition: top 0.2s;
        }
        .skip-link:focus { top: 0; }

        /* Utility Components */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            padding: 14px 32px;
            font-size: 14px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-radius: 4px;
            transition: var(--transition);
            text-decoration: none;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background: var(--accent-gradient);
            color: var(--primary);
            box-shadow: 0 6px 20px rgba(212, 175, 55, 0.25);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 25px rgba(212, 175, 55, 0.4);
            filter: brightness(1.05);
        }

        .btn-outline {
            border: 2px solid var(--accent);
            color: var(--accent);
            background: transparent;
        }

        .btn-outline:hover {
            background: var(--accent);
            color: var(--primary);
            transform: translateY(-3px);
        }

        /* Top Bar Info */
        .top-bar {
            background-color: #050B14;
            color: #94A3B8;
            padding: 10px 8%;
            font-size: 13px;
            font-weight: 500;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .top-bar-left {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .top-bar-left span i {
            color: var(--accent);
            margin-right: 5px;
        }

        .top-bar-right {
            display: flex;
            gap: 20px;
        }

        .top-bar-right a {
            color: #CBD5E1;
            text-decoration: none;
            transition: var(--transition);
        }

        .top-bar-right a:hover {
            color: var(--accent);
        }

        /* Header Navigation */
        header {
            background-color: rgba(10, 20, 36, 0.96);
            backdrop-filter: blur(10px);
            border-bottom: 2px solid var(--accent);
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow-md);
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 15px;
            text-decoration: none;
        }

        .burj-logo-premium {
            display: flex;
            align-items: flex-end;
            gap: 3px;
            height: 55px;
            width: 45px;
            position: relative;
        }

        .logo-tier {
            background: var(--accent-gradient);
            border-radius: 2px 2px 0 0;
            position: relative;
        }

        .lt-1 { width: 5px; height: 22px; opacity: 0.6; }
        .lt-2 { width: 6px; height: 36px; opacity: 0.8; }
        .lt-3 { width: 7px; height: 50px; }
        .lt-3::before {
            content: '';
            position: absolute;
            bottom: 100%;
            left: 50%;
            transform: translateX(-50%);
            width: 2px;
            height: 12px;
            background: var(--accent);
        }
        .lt-4 { width: 6px; height: 42px; opacity: 0.8; }
        .lt-5 { width: 5px; height: 28px; opacity: 0.6; }

        .logo-text h1 {
            color: var(--text-light);
            font-family: 'Cinzel', serif;
            font-size: 26px;
            letter-spacing: 1.5px;
            line-height: 1;
        }

        .logo-text h1 span {
            color: var(--accent);
            font-weight: 700;
        }

        .logo-text p {
            color: #94A3B8;
            font-size: 10.5px;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-top: 4px;
            font-weight: 600;
        }

        /* Hero Split Screen Section */
        .hero {
            position: relative;
            background: linear-gradient(135deg, rgba(5, 11, 20, 0.97) 40%, rgba(10, 20, 36, 0.85) 100%), 
                        url('https://images.unsplash.com/photo-1541888946425-d81bb19240f5?q=80&w=1920') no-repeat center center/cover;
            min-height: 85vh;
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            align-items: center;
            padding: 60px 8%;
            gap: 40px;
        }

        .hero::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 100px;
            background: linear-gradient(to top, var(--bg-light), transparent);
            pointer-events: none;
        }

        .hero-content {
            z-index: 2;
        }

        .hero-badge {
            background: rgba(212, 175, 55, 0.1);
            border: 1.5px solid var(--accent);
            color: var(--accent);
            padding: 8px 20px;
            border-radius: 50px;
            font-size: 13px;
            font-weight: 700;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 25px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }

        .hero h2 {
            font-size: 54px;
            color: var(--text-light);
            line-height: 1.15;
            margin-bottom: 20px;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .hero h2 span {
            background: var(--accent-gradient);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero .tagline {
            font-size: 19px;
            color: #94A3B8;
            max-width: 680px;
            margin-bottom: 40px;
            font-weight: 400;
            line-height: 1.6;
        }

        .hero-actions {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
        }

        .hero-stats-card {
            background: rgba(255, 255, 255, 0.03);
            border: 1px solid rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(16px);
            border-radius: 12px;
            padding: 35px;
            display: grid;
            grid-template-columns: 1fr;
            gap: 25px;
            z-index: 2;
            border-left: 4px solid var(--accent);
        }

        .stat-item {
            text-align: left;
        }

        .stat-number {
            font-size: 36px;
            font-weight: 800;
            color: var(--text-light);
            line-height: 1;
        }

        .stat-number span {
            color: var(--accent);
        }

        .stat-label {
            color: #94A3B8;
            font-size: 13px;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 5px;
            font-weight: 500;
        }

        /* Generic Section Blueprint */
        .section {
            padding: 100px 8%;
            position: relative;
        }

        .section-header {
            text-align: center;
            max-width: 700px;
            margin: 0 auto 65px;
        }

        .section-badge {
            color: var(--accent);
            text-transform: uppercase;
            font-size: 12px;
            letter-spacing: 3px;
            font-weight: 700;
            margin-bottom: 10px;
            display: block;
        }

        .section-title {
            font-size: 38px;
            color: var(--primary);
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 70px;
            height: 4px;
            background: var(--accent-gradient);
            margin: 15px auto 0;
            border-radius: 2px;
        }

        /* Features Section Grid & Interactivity */
        .badges-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .badge-card {
            background: var(--bg-card);
            padding: 50px 40px;
            border-radius: 8px;
            box-shadow: var(--shadow-sm);
            border: 1px solid #E2E8F0;
            position: relative;
            overflow: hidden;
            transition: var(--transition);
        }

        .badge-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--primary);
            transition: var(--transition);
        }

        .badge-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-lg);
            border-color: transparent;
        }

        .badge-card:hover::before {
            background: var(--accent-gradient);
            height: 6px;
        }

        .badge-icon-box {
            width: 70px;
            height: 70px;
            background: #F1F5F9;
            border-radius: 6px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 28px;
            color: var(--primary);
            margin-bottom: 25px;
            transition: var(--transition);
        }

        .badge-card:hover .badge-icon-box {
            background: var(--primary);
            color: var(--accent);
        }

        .badge-card h3 {
            color: var(--primary);
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 15px;
        }

        .badge-card p {
            color: var(--text-muted);
            font-size: 15px;
        }

        /* Premium Core Expertise Cards Layout */
        .services-wrapper {
            background-color: #0F1A2C;
            color: var(--text-light);
        }

        .services-wrapper .section-title {
            color: var(--text-light);
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
            gap: 35px;
        }

        .service-card {
            background: #16243D;
            border: 1px solid rgba(255, 255, 255, 0.05);
            border-radius: 8px;
            overflow: hidden;
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .service-img-placeholder {
            height: 220px;
            background-size: cover;
            background-position: center;
            position: relative;
        }

        .srv-img-1 { background-image: url('https://images.unsplash.com/photo-1517646287270-a5a9ca602e5c?q=80&w=600'); }
        .srv-img-2 { background-image: url('https://images.unsplash.com/photo-1581094288338-2314dddb7ece?q=80&w=600'); }
        .srv-img-3 { background-image: url('https://images.unsplash.com/photo-1590381105924-c72589b9ef3f?q=80&w=600'); }

        .service-img-placeholder::after {
            content: '';
            position: absolute;
            inset: 0;
            background: linear-gradient(to top, #16243D, transparent);
        }

        .service-content {
            padding: 35px;
            flex-grow: 1;
        }

        .service-icon-floating {
            width: 55px;
            height: 55px;
            background: var(--accent-gradient);
            color: var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            margin-top: -65px;
            position: relative;
            z-index: 5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
        }

        .service-content h3 {
            font-size: 23px;
            margin: 20px 0 12px;
            font-weight: 700;
            color: var(--text-light);
        }

        .service-content p {
            color: #94A3B8;
            font-size: 15px;
        }

        .service-card:hover {
            transform: translateY(-10px);
            border-color: rgba(212, 175, 55, 0.3);
            box-shadow: var(--shadow-lg);
        }

        /* Advanced Form Split Contact Section */
        .contact-section {
            background-color: var(--bg-light);
        }

        .contact-box-grid {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            background: var(--bg-card);
            border-radius: 12px;
            box-shadow: var(--shadow-lg);
            overflow: hidden;
            border: 1px solid #E2E8F0;
        }

        .contact-info-panel {
            background-color: var(--primary);
            color: var(--text-light);
            padding: 60px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .contact-info-panel h3 {
            font-size: 28px;
            font-weight: 700;
            color: var(--text-light);
            margin-bottom: 15px;
        }

        .contact-info-panel h3 span {
            color: var(--accent);
        }

        .contact-info-panel p.subtitle {
            color: #94A3B8;
            margin-bottom: 40px;
        }

        .info-details-stack {
            display: flex;
            flex-direction: column;
            gap: 30px;
        }

        .info-detail-block {
            display: flex;
            gap: 20px;
            align-items: flex-start;
        }

        .info-detail-block i {
            font-size: 22px;
            color: var(--accent);
            margin-top: 4px;
        }

        .info-detail-block div h5 {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: var(--accent);
            margin-bottom: 4px;
        }

        .info-detail-block div p, .info-detail-block div a {
            color: var(--text-silver);
            font-size: 16px;
            text-decoration: none;
            font-weight: 500;
        }

        .phone-stack {
            display: flex;
            flex-direction: column;
            gap: 6px;
        }

        .phone-stack a {
            transition: var(--transition);
        }

        .phone-stack a:hover {
            color: var(--accent);
            padding-left: 5px;
        }

        .form-interactive-panel {
            padding: 60px;
            background: #FFFFFF;
        }

        .form-interactive-panel h4 {
            font-size: 22px;
            font-weight: 700;
            margin-bottom: 25px;
            color: var(--primary);
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            margin-bottom: 8px;
            text-transform: uppercase;
            color: var(--text-dark);
            letter-spacing: 0.5px;
        }

        .form-control {
            width: 100%;
            padding: 14px 18px;
            border: 1px solid #CBD5E1;
            background-color: #F8FAFC;
            border-radius: 4px;
            font-size: 15px;
            color: var(--text-dark);
            transition: var(--transition);
        }

        .form-control:focus {
            outline: none;
            border-color: var(--accent);
            background-color: #FFFFFF;
            box-shadow: 0 0 0 4px rgba(212, 175, 55, 0.15);
        }

        /* Elegant Footer Architecture */
        footer {
            background-color: #050B14;
            color: #64748B;
            padding: 80px 8% 30px;
            border-top: 3px solid var(--accent);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.5fr 1fr;
            gap: 50px;
            margin-bottom: 50px;
        }

        .footer-brand {
            display: flex;
            flex-direction: column;
        }

        .footer-brand h4 {
            color: var(--text-light);
            font-family: 'Cinzel', serif;
            font-size: 24px;
            margin-bottom: 15px;
        }

        .footer-brand h4 span {
            color: var(--accent);
        }

        .footer-brand p {
            max-width: 450px;
            font-size: 14px;
            line-height: 1.7;
        }

        .footer-links h5 {
            color: var(--text-light);
            font-size: 16px;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 20px;
        }

        .footer-links ul {
            list-style: none;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .footer-links ul li a {
            color: #94A3B8;
            text-decoration: none;
            font-size: 14px;
            transition: var(--transition);
        }

        .footer-links ul li a:hover {
            color: var(--accent);
            padding-left: 5px;
        }

        .footer-bottom {
            border-top: 1px solid rgba(255, 255, 255, 0.05);
            padding-top: 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 13px;
        }

        /* Fluid Media Queries */
        @media (max-width: 1200px) {
            .hero {
                grid-template-columns: 1fr;
                text-align: center;
                min-height: auto;
                padding: 80px 5% 120px
