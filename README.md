<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nightlyfe - Premium Nightlife Discovery & Booking</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-dark: #0b0b0d;
            --bg-card: #151518;
            --text-primary: #ffffff;
            --text-secondary: #b0b0b0;
            --accent-purple: #7B61FF;
            --accent-cyan: #00E5FF;
            --accent-gold: #FFD166;
            --accent-neon: #00ff88;
            --border-color: #2a2a2e;
            --shadow-glow: 0 0 15px rgba(123, 97, 255, 0.3);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header Styles */
        .header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            background-color: rgba(11, 11, 13, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 15px 20px;
            border-bottom: 1px solid var(--border-color);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1400px;
            margin: 0 auto;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 700;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            cursor: pointer;
        }

        .logo i {
            margin-right: 8px;
            color: var(--accent-purple);
        }

        .header-actions {
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .btn {
            padding: 10px 20px;
            border-radius: 30px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 0.9rem;
        }

        .btn-outline {
            border: 1px solid var(--accent-purple);
            color: var(--accent-purple);
            background: transparent;
        }

        .btn-outline:hover {
            background-color: rgba(123, 97, 255, 0.1);
        }

        .btn-primary {
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            color: var(--bg-dark);
            border: none;
            font-weight: 600;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-glow);
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.2rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            margin-top: 80px;
            height: 70vh;
            min-height: 500px;
            background: linear-gradient(rgba(11, 11, 13, 0.7), rgba(11, 11, 13, 0.9)), 
                        url('https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero-content {
            max-width: 800px;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan), var(--accent-gold));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1.2;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-secondary);
            margin-bottom: 30px;
        }

        .hero-search {
            max-width: 600px;
            margin: 0 auto;
            position: relative;
        }

        .hero-search input {
            width: 100%;
            padding: 18px 25px;
            border-radius: 50px;
            border: 2px solid rgba(255, 255, 255, 0.1);
            background-color: rgba(21, 21, 24, 0.8);
            color: var(--text-primary);
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .hero-search input:focus {
            outline: none;
            border-color: var(--accent-purple);
            box-shadow: var(--shadow-glow);
        }

        .hero-search button {
            position: absolute;
            right: 10px;
            top: 50%;
            transform: translateY(-50%);
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            border: none;
            color: var(--bg-dark);
            width: 50px;
            height: 50px;
            border-radius: 50%;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .hero-search button:hover {
            transform: translateY(-50%) scale(1.05);
        }

        /* Search Suggestions */
        .search-suggestions {
            position: absolute;
            top: 100%;
            left: 0;
            right: 0;
            background-color: var(--bg-card);
            border-radius: 15px;
            margin-top: 10px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            z-index: 100;
            max-height: 300px;
            overflow-y: auto;
            display: none;
        }

        .search-suggestions.active {
            display: block;
        }

        .suggestion-item {
            padding: 12px 20px;
            border-bottom: 1px solid var(--border-color);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .suggestion-item:hover {
            background-color: rgba(123, 97, 255, 0.1);
        }

        .suggestion-name {
            font-weight: 500;
        }

        .suggestion-meta {
            font-size: 0.8rem;
            color: var(--text-secondary);
        }

        /* Trending Cities Section */
        .section {
            padding: 80px 20px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 40px;
        }

        .section-title {
            font-size: 2rem;
            font-weight: 700;
            position: relative;
            display: inline-block;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 0;
            width: 60px;
            height: 3px;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            border-radius: 3px;
        }

        .view-all {
            color: var(--accent-cyan);
            font-weight: 500;
            display: flex;
            align-items: center;
            gap: 5px;
            transition: all 0.3s ease;
        }

        .view-all:hover {
            gap: 10px;
        }

        .cities-carousel {
            display: flex;
            gap: 20px;
            overflow-x: auto;
            padding: 10px 5px;
            scrollbar-width: none;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
        }

        .cities-carousel::-webkit-scrollbar {
            display: none;
        }

        .city-card {
            min-width: 280px;
            height: 350px;
            border-radius: 15px;
            overflow: hidden;
            position: relative;
            transition: all 0.3s ease;
            cursor: pointer;
            scroll-snap-align: start;
        }

        .city-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-glow);
        }

        .city-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .city-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 20px;
            background: linear-gradient(transparent, rgba(11, 11, 13, 0.9));
            color: var(--text-primary);
        }

        .city-name {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .city-venues {
            font-size: 0.9rem;
            color: var(--text-secondary);
        }

        /* Categories Section - Horizontal Scroll */
        .categories-container {
            overflow-x: auto;
            padding: 10px 5px;
            scrollbar-width: none;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
        }

        .categories-container::-webkit-scrollbar {
            display: none;
        }

        .categories {
            display: flex;
            gap: 20px;
            width: max-content;
        }

        .category-card {
            background-color: var(--bg-card);
            border-radius: 15px;
            padding: 25px 15px;
            text-align: center;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid var(--border-color);
            min-width: 150px;
            scroll-snap-align: start;
        }

        .category-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-purple);
            box-shadow: var(--shadow-glow);
        }

        .category-icon {
            font-size: 2rem;
            margin-bottom: 15px;
            color: var(--accent-cyan);
        }

        .category-name {
            font-weight: 500;
        }

        /* Featured Venues Section */
        .venues-carousel {
            display: flex;
            gap: 20px;
            overflow-x: auto;
            padding: 10px 5px;
            scrollbar-width: none;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
        }

        .venues-carousel::-webkit-scrollbar {
            display: none;
        }

        .venue-card {
            min-width: 300px;
            background-color: var(--bg-card);
            border-radius: 15px;
            overflow: hidden;
            transition: all 0.3s ease;
            cursor: pointer;
            border: 1px solid var(--border-color);
            position: relative;
            scroll-snap-align: start;
        }

        .venue-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-purple);
            box-shadow: var(--shadow-glow);
        }

        .venue-image {
            width: 100%;
            height: 180px;
            object-fit: cover;
        }

        .venue-logo {
            position: absolute;
            top: 15px;
            left: 15px;
            width: 40px;
            height: 40px;
            border-radius: 8px;
            background-color: var(--bg-dark);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            border: 1px solid var(--border-color);
        }

        .venue-logo img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .venue-content {
            padding: 20px;
        }

        .venue-badges {
            display: flex;
            gap: 8px;
            margin-bottom: 10px;
            flex-wrap: wrap;
        }

        .badge {
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.7rem;
            font-weight: 500;
        }

        .badge-verified {
            background-color: rgba(0, 229, 255, 0.2);
            color: var(--accent-cyan);
        }

        .badge-sponsored {
            background-color: rgba(255, 209, 102, 0.2);
            color: var(--accent-gold);
        }

        .badge-new {
            background-color: rgba(123, 97, 255, 0.2);
            color: var(--accent-purple);
        }

        .badge-featured {
            background-color: rgba(0, 255, 136, 0.2);
            color: var(--accent-neon);
        }

        .badge-category {
            background-color: rgba(255, 255, 255, 0.1);
            color: var(--text-secondary);
        }

        .venue-name {
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .venue-meta {
            font-size: 0.9rem;
            color: var(--text-secondary);
            margin-bottom: 10px;
        }

        .venue-short-description {
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 10px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .venue-info {
            display: flex;
            justify-content: space-between;
            font-size: 0.85rem;
            color: var(--text-secondary);
            margin-bottom: 15px;
        }

        .venue-rating {
            display: flex;
            align-items: center;
            gap: 5px;
            color: var(--accent-gold);
        }

        .venue-actions {
            display: flex;
            gap: 10px;
        }

        .action-btn {
            flex: 1;
            padding: 8px 0;
            border-radius: 5px;
            text-align: center;
            font-size: 0.8rem;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .action-call {
            background-color: rgba(0, 229, 255, 0.1);
            color: var(--accent-cyan);
        }

        .action-whatsapp {
            background-color: rgba(0, 255, 136, 0.1);
            color: var(--accent-neon);
        }

        .action-book {
            background-color: rgba(123, 97, 255, 0.1);
            color: var(--accent-purple);
        }

        .action-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 10px rgba(0, 0, 0, 0.2);
        }

        /* Premium Ad Carousel */
        .premium-ad-carousel {
            margin: 40px 0;
            position: relative;
        }

        .ad-carousel-container {
            display: flex;
            gap: 20px;
            overflow-x: auto;
            padding: 10px 5px;
            scrollbar-width: none;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
        }

        .ad-carousel-container::-webkit-scrollbar {
            display: none;
        }

        .ad-card {
            min-width: 280px;
            height: 180px;
            border-radius: 15px;
            overflow: hidden;
            position: relative;
            cursor: pointer;
            scroll-snap-align: start;
            transition: all 0.3s ease;
        }

        .ad-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-glow);
        }

        .ad-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .ad-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            padding: 15px;
            background: linear-gradient(transparent, rgba(11, 11, 13, 0.9));
            color: var(--text-primary);
        }

        .ad-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .ad-description {
            font-size: 0.8rem;
            color: var(--text-secondary);
        }

        /* Explore Feed - Horizontal Scroll */
        .explore-feed-container {
            overflow-x: auto;
            padding: 10px 5px;
            scrollbar-width: none;
            scroll-behavior: smooth;
            scroll-snap-type: x mandatory;
        }

        .explore-feed-container::-webkit-scrollbar {
            display: none;
        }

        .explore-feed {
            display: flex;
            gap: 25px;
            width: max-content;
        }

        /* Footer */
        .footer {
            background-color: var(--bg-card);
            padding: 60px 20px 30px;
            border-top: 1px solid var(--border-color);
        }

        .footer-container {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
        }

        .footer-column h3 {
            font-size: 1.2rem;
            margin-bottom: 20px;
            position: relative;
            display: inline-block;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: -8px;
            left: 0;
            width: 40px;
            height: 2px;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .footer-links a {
            color: var(--text-secondary);
            transition: all 0.3s ease;
            flex: 1;
        }

        .footer-links a:hover {
            color: var(--accent-cyan);
            padding-left: 5px;
        }

        .footer-link-btn {
            background: var(--accent-purple);
            color: white;
            border: none;
            border-radius: 4px;
            padding: 4px 8px;
            font-size: 0.7rem;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-left: 10px;
        }

        .footer-link-btn:hover {
            background: var(--accent-cyan);
            transform: translateY(-2px);
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-link {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.05);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
        }

        .social-link:hover {
            background-color: var(--accent-purple);
            transform: translateY(-3px);
        }

        .footer-bottom {
            max-width: 1400px;
            margin: 40px auto 0;
            padding-top: 20px;
            border-top: 1px solid var(--border-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: var(--text-secondary);
            font-size: 0.9rem;
        }

        /* Overlay Styles - Enhanced */
        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.9);
            z-index: 2000;
            display: none;
            overflow-y: auto;
        }

        .overlay.open {
            display: block;
        }

        .overlay-content {
            background-color: var(--bg-dark);
            margin: 20px auto;
            max-width: 1000px;
            border-radius: 15px;
            overflow: hidden;
            position: relative;
        }

        .overlay-close {
            position: absolute;
            top: 20px;
            right: 20px;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.5rem;
            cursor: pointer;
            z-index: 10;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            background-color: rgba(0, 0, 0, 0.5);
        }

        .venue-full {
            width: 100%;
        }

        .venue-hero {
            height: 400px;
            position: relative;
        }

        .venue-hero img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .venue-body {
            padding: 30px;
        }

        .venue-full .venue-name {
            font-size: 2rem;
            margin-bottom: 10px;
            z-index: 5;
            position: relative;
        }

        .venue-full .venue-meta {
            font-size: 1.1rem;
            margin-bottom: 20px;
            z-index: 5;
            position: relative;
        }

        .venue-details {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .detail-item {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .detail-icon {
            color: var(--accent-cyan);
            font-size: 1.2rem;
        }

        .venue-ctas {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .cta {
            padding: 12px 25px;
            border-radius: 30px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
            border: none;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            color: var(--bg-dark);
        }

        .cta.outline {
            background: transparent;
            border: 1px solid var(--accent-purple);
            color: var(--accent-purple);
        }

        .cta:hover {
            transform: translateY(-2px);
            box-shadow: var(--shadow-glow);
        }

        .venue-description {
            line-height: 1.8;
            color: var(--text-secondary);
        }

        /* Enhanced Image Carousel */
        .image-carousel {
            position: relative;
            width: 100%;
            height: 100%;
            overflow: hidden;
        }

        .carousel-slides {
            display: flex;
            transition: transform 0.5s ease;
            height: 100%;
        }

        .carousel-slide {
            min-width: 100%;
            height: 100%;
            position: relative;
        }

        .carousel-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            cursor: pointer;
        }

        .carousel-controls {
            position: absolute;
            top: 50%;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            transform: translateY(-50%);
            z-index: 5;
        }

        .carousel-btn {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            color: white;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .carousel-btn:hover {
            background-color: rgba(0, 0, 0, 0.8);
        }

        .carousel-indicators {
            position: absolute;
            bottom: 20px;
            left: 0;
            right: 0;
            display: flex;
            justify-content: center;
            gap: 10px;
            z-index: 5;
        }

        .carousel-indicator {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.5);
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .carousel-indicator.active {
            background-color: white;
            transform: scale(1.2);
        }

        .carousel-thumbnails {
            display: flex;
            gap: 10px;
            margin-top: 10px;
            overflow-x: auto;
            padding: 10px 0;
            scrollbar-width: none;
        }

        .carousel-thumbnails::-webkit-scrollbar {
            display: none;
        }

        .carousel-thumbnail {
            width: 60px;
            height: 60px;
            border-radius: 8px;
            overflow: hidden;
            cursor: pointer;
            opacity: 0.6;
            transition: all 0.3s ease;
            flex-shrink: 0;
        }

        .carousel-thumbnail.active {
            opacity: 1;
            border: 2px solid var(--accent-cyan);
        }

        .carousel-thumbnail img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Lightbox */
        .lightbox {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.95);
            z-index: 3000;
            display: none;
            align-items: center;
            justify-content: center;
        }

        .lightbox.open {
            display: flex;
        }

        .lightbox-content {
            position: relative;
            max-width: 90%;
            max-height: 90%;
        }

        .lightbox-image {
            max-width: 100%;
            max-height: 90vh;
            object-fit: contain;
        }

        .lightbox-close {
            position: absolute;
            top: 20px;
            right: 20px;
            background: none;
            border: none;
            color: white;
            font-size: 2rem;
            cursor: pointer;
            z-index: 10;
        }

        .lightbox-controls {
            position: absolute;
            top: 50%;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            transform: translateY(-50%);
        }

        .lightbox-btn {
            background-color: rgba(0, 0, 0, 0.5);
            border: none;
            color: white;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .lightbox-btn:hover {
            background-color: rgba(0, 0, 0, 0.8);
        }

        /* Mobile Actions Modal */
        .mobile-actions-modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 3000;
            display: none;
            align-items: center;
            justify-content: center;
        }

        .mobile-actions-modal.open {
            display: flex;
        }

        .mobile-actions-content {
            background-color: var(--bg-card);
            border-radius: 15px;
            padding: 30px;
            width: 90%;
            max-width: 400px;
            text-align: center;
        }

        .mobile-actions-content h3 {
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .mobile-action-btn {
            display: block;
            width: 100%;
            padding: 15px;
            margin-bottom: 15px;
            border-radius: 10px;
            background-color: var(--bg-dark);
            color: var(--text-primary);
            border: 1px solid var(--border-color);
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .mobile-action-btn:hover {
            background-color: rgba(123, 97, 255, 0.1);
            border-color: var(--accent-purple);
        }

        .mobile-actions-close {
            margin-top: 10px;
            background: none;
            border: none;
            color: var(--text-secondary);
            cursor: pointer;
        }

        /* Ad Slot */
        .ad-slot {
            min-height: 100px;
            background-color: var(--bg-card);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-secondary);
            margin: 20px 0;
            border: 1px dashed var(--border-color);
        }

        /* Data Pages */
        .data-page {
            display: none;
        }

        .data-page.active {
            display: block;
        }

        .page-header {
            padding: 100px 20px 50px;
            text-align: center;
            background: linear-gradient(rgba(11, 11, 13, 0.8), rgba(11, 11, 13, 0.9)), 
                        url('https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
        }

        .page-title {
            font-size: 3rem;
            font-weight: 700;
            margin-bottom: 20px;
            background: linear-gradient(90deg, var(--accent-purple), var(--accent-cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .page-content {
            padding: 50px 20px;
            max-width: 1000px;
            margin: 0 auto;
        }

        /* FAQ Accordion */
        .faq-accordion {
            margin: 30px 0;
        }

        .faq-item {
            margin-bottom: 15px;
            border: 1px solid var(--border-color);
            border-radius: 10px;
            overflow: hidden;
        }

        .faq-question {
            padding: 20px;
            background-color: var(--bg-card);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 500;
            transition: all 0.3s ease;
        }

        .faq-question:hover {
            background-color: rgba(123, 97, 255, 0.1);
        }

        .faq-question.active {
            background-color: rgba(123, 97, 255, 0.2);
        }

        .faq-answer {
            padding: 0 20px;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease, padding 0.3s ease;
            background-color: var(--bg-dark);
        }

        .faq-answer.open {
            padding: 20px;
            max-height: 1000px;
        }

        .faq-toggle {
            transition: transform 0.3s ease;
        }

        .faq-toggle.active {
            transform: rotate(180deg);
        }

        /* Mobile Sticky CTA - Removed */
        .mobile-sticky-cta {
            display: none !important;
        }

        /* Mobile Responsive */
        @media (max-width: 1024px) {
            .hero h1 {
                font-size: 2.8rem;
            }
        }

        @media (max-width: 768px) {
            .header-container {
                flex-wrap: wrap;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .header-actions .btn {
                display: none;
            }
            
            .hero h1 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1rem;
            }
            
            .section {
                padding: 50px 20px;
            }
            
            .section-title {
                font-size: 1.6rem;
            }

            .venue-ctas {
                flex-direction: column;
            }

            .cta {
                width: 100%;
            }

            .carousel-controls {
                display: none;
            }
            
            .footer-links li {
                flex-direction: column;
                align-items: flex-start;
            }
            
            .footer-link-btn {
                margin-left: 0;
                margin-top: 5px;
                align-self: flex-start;
            }
        }

        @media (max-width: 480px) {
            .hero {
                height: 60vh;
                min-height: 400px;
            }
            
            .hero h1 {
                font-size: 1.8rem;
            }
            
            .footer-container {
                grid-template-columns: 1fr;
            }
            
            .footer-bottom {
                flex-direction: column;
                gap: 15px;
                text-align: center;
            }

            .page-title {
                font-size: 2rem;
            }
            
            .venue-full .venue-name {
                font-size: 1.5rem;
            }
            
            .venue-full .venue-meta {
                font-size: 0.9rem;
            }
        }

        /* Utility Classes */
        .no-scroll {
            overflow: hidden;
        }

        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header class="header">
        <div class="header-container">
            <a href="#" class="logo" id="header-logo">
                <i class="fas fa-cocktail"></i>
                Nightlyfe
            </a>
            
            <div class="header-actions">
                <a href="#" class="btn btn-outline" id="loginBtn">Login</a>
                <a href="#" class="btn btn-primary" id="listClubBtn">List Your Club</a>
                <button class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main id="main-content">
        <!-- Home Page -->
        <div id="home-page" class="data-page active">
            <!-- Hero Section -->
            <section class="hero">
                <div class="hero-content">
                    <h1>Find the city's best nightlife — clubs, rooftops & late-night eats</h1>
                    <p>Discover premium venues, book tables, and experience unforgettable nights</p>
                    <div class="hero-search">
                        <input type="text" id="hero-search-input" placeholder="Search clubs, rooftops, pubs, city...">
                        <button id="hero-search-btn">
                            <i class="fas fa-search"></i>
                        </button>
                        <div class="search-suggestions" id="search-suggestions"></div>
                    </div>
                </div>
            </section>

            <!-- Trending Cities -->
            <section class="section">
                <div class="section-header">
                    <h2 class="section-title">Trending Cities</h2>
                    <a href="#" class="view-all" id="view-all-cities">
                        View All <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="cities-carousel" id="cities-carousel">
                    <!-- Cities will be populated by JavaScript -->
                </div>
            </section>

            <!-- Premium Ad Carousel 1 -->
            <section class="section premium-ad-carousel">
                <div class="ad-carousel-container" id="ad-carousel-1">
                    <!-- Ads will be populated by JavaScript -->
                </div>
            </section>

            <!-- Categories -->
            <section class="section">
                <div class="section-header">
                    <h2 class="section-title">Explore Categories</h2>
                </div>
                
                <div class="categories-container">
                    <div class="categories" id="categories-grid">
                        <!-- Categories will be populated by JavaScript -->
                    </div>
                </div>
            </section>

            <!-- Featured Venues -->
            <section class="section">
                <div class="section-header">
                    <h2 class="section-title">Featured Venues</h2>
                    <a href="#" class="view-all" id="view-all-venues">
                        View All <i class="fas fa-arrow-right"></i>
                    </a>
                </div>
                
                <div class="venues-carousel" id="featured-venues">
                    <!-- Featured venues will be populated by JavaScript -->
                </div>
            </section>

            <!-- Premium Ad Carousel 2 -->
            <section class="section premium-ad-carousel">
                <div class="ad-carousel-container" id="ad-carousel-2">
                    <!-- Ads will be populated by JavaScript -->
                </div>
            </section>

            <!-- Explore Feed -->
            <section class="section">
                <div class="section-header">
                    <h2 class="section-title">Explore Nightlife</h2>
                </div>
                
                <div class="explore-feed-container">
                    <div class="explore-feed" id="explore-feed">
                        <!-- Venues will be populated by JavaScript -->
                    </div>
                </div>
            </section>

            <!-- Premium Ad Carousel 3 -->
            <section class="section premium-ad-carousel">
                <div class="ad-carousel-container" id="ad-carousel-3">
                    <!-- Ads will be populated by JavaScript -->
                </div>
            </section>
        </div>

        <!-- City Page -->
        <div id="city-page" class="data-page">
            <div class="page-header">
                <h1 class="page-title" id="city-page-title">City Name</h1>
                <p id="city-page-subtitle">Explore the best nightlife in this city</p>
            </div>
            <div class="page-content">
                <div class="section-header">
                    <h2 class="section-title">Venues in <span id="city-name-span"></span></h2>
                </div>
                <div class="explore-feed-container">
                    <div class="explore-feed" id="city-venues">
                        <!-- City venues will be populated by JavaScript -->
                    </div>
                </div>
            </div>
        </div>

        <!-- Category Page -->
        <div id="category-page" class="data-page">
            <div class="page-header">
                <h1 class="page-title" id="category-page-title">Category Name</h1>
                <p id="category-page-subtitle">Explore the best venues in this category</p>
            </div>
            <div class="page-content">
                <div class="section-header">
                    <h2 class="section-title"><span id="category-name-span"></span> Venues</h2>
                </div>
                <div class="explore-feed-container">
                    <div class="explore-feed" id="category-venues">
                        <!-- Category venues will be populated by JavaScript -->
                    </div>
                </div>
            </div>
        </div>

        <!-- Search Results Page -->
        <div id="search-results-page" class="data-page">
            <div class="page-header">
                <h1 class="page-title">Search Results</h1>
                <p id="search-results-count">Found 0 results</p>
            </div>
            <div class="page-content">
                <div class="explore-feed-container">
                    <div class="explore-feed" id="search-results">
                        <!-- Search results will be populated by JavaScript -->
                    </div>
                </div>
            </div>
        </div>

        <!-- Static Pages -->
        <div id="static-page" class="data-page">
            <div class="page-header">
                <h1 class="page-title" id="static-page-title">Page Title</h1>
            </div>
            <div class="page-content" id="static-page-content">
                <!-- Static page content will be populated by JavaScript -->
            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="footer">
        <div class="footer-container">
            <div class="footer-column">
                <h3>Nightlyfe</h3>
                <p>India's premium nightlife discovery & booking platform for clubs, lounges, rooftop bars, and late-night experiences.</p>
                <div class="social-links">
                    <a href="#" class="social-link">
                        <i class="fab fa-facebook-f"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-instagram"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-twitter"></i>
                    </a>
                    <a href="#" class="social-link">
                        <i class="fab fa-youtube"></i>
                    </a>
                </div>
            </div>
            
            <div class="footer-column">
                <h3>Explore</h3>
                <ul class="footer-links">
                    <li><a href="#" class="footer-link" data-page="city" data-city="all">Cities</a></li>
                    <li><a href="#" class="footer-link" data-page="category" data-category="all">Categories</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="events">Events</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="featured">Featured Venues</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="trending">Trending</a></li>
                </ul>
            </div>
            
            <div class="footer-column">
                <h3>Business</h3>
                <ul class="footer-links">
                    <li>
                        <a href="#" class="footer-link" data-page="static" data-static="list-your-club">List Your Club</a>
                        <button class="footer-link-btn" data-url="https://docs.google.com/forms/d/e/1FAIpQLSf_example_list_club/viewform">Open</button>
                    </li>
                    <li>
                        <a href="#" class="footer-link" data-page="static" data-static="advertise">Advertise</a>
                        <button class="footer-link-btn" data-url="https://docs.google.com/forms/d/e/1FAIpQLSf_example_advertise/viewform">Open</button>
                    </li>
                    <li>
                        <a href="#" class="footer-link" data-page="static" data-static="partnerships">Partnerships</a>
                        <button class="footer-link-btn" data-url="https://docs.google.com/forms/d/e/1FAIpQLSf_example_partner/viewform">Open</button>
                    </li>
                    <li>
                        <a href="#" class="footer-link" data-page="static" data-static="affiliate">Affiliate Program</a>
                        <button class="footer-link-btn" data-url="https://docs.google.com/forms/d/e/1FAIpQLSf_example_affiliate/viewform">Open</button>
                    </li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="venue-dashboard">Venue Dashboard</a></li>
                </ul>
            </div>
            
            <div class="footer-column">
                <h3>Support</h3>
                <ul class="footer-links">
                    <li><a href="#" class="footer-link" data-page="static" data-static="help">Help Center</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="contact">Contact Us</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="privacy">Privacy Policy</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="terms">Terms of Service</a></li>
                    <li><a href="#" class="footer-link" data-page="static" data-static="cookie">Cookie Policy</a></li>
                </ul>
            </div>
        </div>
        
        <div class="footer-bottom">
            <p>&copy; 2024 Nightlyfe. All rights reserved.</p>
            <p>Made with <i class="fas fa-heart" style="color: #ff4d6d;"></i> for nightlife enthusiasts</p>
        </div>
    </footer>

    <!-- Overlay for Venue Details -->
    <div id="overlay" class="overlay">
        <div class="overlay-content">
            <button class="overlay-close" id="overlay-close">✕</button>
            <div id="venue-overlay-content">
                <!-- Venue details will be populated by JavaScript -->
            </div>
        </div>
    </div>

    <!-- Lightbox for Images -->
    <div id="lightbox" class="lightbox">
        <button class="lightbox-close" id="lightbox-close">✕</button>
        <div class="lightbox-content">
            <img src="" alt="" class="lightbox-image" id="lightbox-image">
        </div>
        <div class="lightbox-controls">
            <button class="lightbox-btn" id="lightbox-prev">
                <i class="fas fa-chevron-left"></i>
            </button>
            <button class="lightbox-btn" id="lightbox-next">
                <i class="fas fa-chevron-right"></i>
            </button>
        </div>
    </div>

    <!-- Mobile Actions Modal -->
    <div id="mobile-actions-modal" class="mobile-actions-modal">
        <div class="mobile-actions-content">
            <h3>Account</h3>
            <button class="mobile-action-btn" id="mobile-login-btn">Login</button>
            <button class="mobile-action-btn" id="mobile-list-club-btn">List Your Club</button>
            <button class="mobile-actions-close" id="mobile-actions-close">Cancel</button>
        </div>
    </div>

    <script>
        // CONFIG
        const CONFIG = {
            HOME_LINK: "/index.html",
            GOOGLE_FORMS: {
                login: "https://docs.google.com/forms/d/e/1FAIpQLSf_example_login/viewform",
                listYourClub: "https://docs.google.com/forms/d/e/1FAIpQLSf_example_list_club/viewform",
                advertise: "https://docs.google.com/forms/d/e/1FAIpQLSf_example_advertise/viewform",
                partner: "https://docs.google.com/forms/d/e/1FAIpQLSf_example_partner/viewform",
                affiliate: "https://docs.google.com/forms/d/e/1FAIpQLSf_example_affiliate/viewform"
            },
            AD_SLOTS: {
                heroCarousel: "<!-- paste hero ad embed code -->",
                gridBanner: "<!-- paste grid ad embed code -->",
                footerBanner: "<!-- paste footer ad embed code -->"
            },
            SEARCH_OPTIONS: {
                fuseOptions: {
                    keys: ["name", "category", "city", "tags", "description", "shortDescription"],
                    threshold: 0.35,
                    includeMatches: true,
                    minMatchCharLength: 2
                },
                resultsLimit: 100
            },
            ANALYTICS_ENABLED: true
        };

        // Global Data Store
        window.__VENUES = [];
        window.__CITIES = [];
        window.__CATEGORIES = [];
        window.__PAGES = {};
        window.__FAQS = [];
        window.__ADS = [];

        // Current venue for mobile sticky CTA
        let currentVenue = null;

        // Lightbox state
        let lightboxImages = [];
        let currentLightboxIndex = 0;

        // Core Functions
        async function loadData() {
            try {
                // Load venues data
                const venuesResponse = await fetch('/data/venues.json');
                window.__VENUES = await venuesResponse.json();
                
                // Load cities data
                const citiesResponse = await fetch('/data/cities.json');
                window.__CITIES = await citiesResponse.json();
                
                // Load categories data
                const categoriesResponse = await fetch('/data/categories.json');
                window.__CATEGORIES = await categoriesResponse.json();
                
                // Load FAQ data
                const faqResponse = await fetch('/data/pages/faq.json');
                window.__FAQS = await faqResponse.json();
                
                // Load ads data
                const adsResponse = await fetch('/data/ads.json');
                window.__ADS = await adsResponse.json();
                
                // Load static pages data
                const pages = ['help', 'contact', 'privacy', 'terms', 'cookie', 'affiliate', 'venue-dashboard', 'partnerships', 'advertise', 'list-your-club', 'events', 'featured', 'trending'];
                
                for (const page of pages) {
                    try {
                        const pageResponse = await fetch(`/data/pages/${page}.json`);
                        window.__PAGES[page] = await pageResponse.json();
                    } catch (error) {
                        console.warn(`Could not load page: ${page}`, error);
                        // Create a default page object if file doesn't exist
                        window.__PAGES[page] = {
                            title: page.charAt(0).toUpperCase() + page.slice(1).replace('-', ' '),
                            content: `<p>Content for ${page} page would be loaded from /data/pages/${page}.json</p>`
                        };
                    }
                }
                
                console.log('Data loaded successfully');
                initApp();
            } catch (error) {
                console.error('Error loading data:', error);
                // Fallback to sample data if fetch fails
                loadSampleData();
            }
        }

        function loadSampleData() {
            // Sample venues data with enhanced fields
            window.__VENUES = [
                {
                    "id":"bhopal-rooftop-01",
                    "name":"Skyline Rooftop",
                    "slug":"skyline-rooftop",
                    "category":"rooftop",
                    "subCategory":"fine-dining",
                    "city":"Bhopal",
                    "region":"Madhya Pradesh, India",
                    "address":"MG Road, Bhopal",
                    "lat":23.2599,"lng":77.4126,
                    "timings":"6 PM - 2 AM",
                    "priceRange":"₹1200 - ₹3500",
                    "coverCharge":"₹300 (Fri & Sat)",
                    "dressCode":"Smart Casual",
                    "vibe":"Chill, Lounge, Live DJ",
                    "safetyScore":4.7,
                    "avgRating":4.5,
                    "reviewsCount":142,
                    "photos":[
                        "https://images.unsplash.com/photo-1559329007-40df8a9345d8?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80",
                        "https://images.unsplash.com/photo-1514933651103-005eec06c04b?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80",
                        "https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80"
                    ],
                    "logo":"https://images.unsplash.com/photo-1611269154421-4e27233ac5c7?ixlib=rb-4.0.3&auto=format&fit=crop&w=100&q=80",
                    "video": "/videos/skyline-reel.mp4",
                    "phone":"+91-9876543210",
                    "whatsapp":"https://wa.me/919876543210",
                    "email":"info@skyline.example.com",
                    "website":"https://skyline.example.com",
                    "bookingLink":"https://booking.skyline.example.com",
                    "cta":[
                        {"label":"Book Table","type":"external","url":"https://booking.skyline.example.com"},
                        {"label":"WhatsApp","type":"external","url":"https://wa.me/919876543210"},
                        {"label":"Directions","type":"external","url":"https://maps.google.com/?q=23.2599,77.4126"}
                    ],
                    "tags":["rooftop","live-dj","fine-dining","romantic"],
                    "shortDescription":"Premium rooftop dining with panoramic city views and live music.",
                    "longDescription":"<p>Skyline Rooftop offers the best views of Bhopal city, with live bands on Saturdays and ladies night on Wednesdays. Our premium menu features international cuisine with a local twist, and our bar serves signature cocktails crafted by expert mixologists.</p><p>With comfortable seating, ambient lighting, and a sophisticated atmosphere, Skyline is the perfect destination for date nights, celebrations, or casual evenings with friends.</p>",
                    "menuPdf":"https://skyline.example.com/menu.pdf",
                    "safetyMeasures":["Fire Extinguisher", "Security", "CCTV", "First Aid"],
                    "featured": true,
                    "publishedAt":"2025-11-01",
                    "sponsored": false,
                    "affiliateUrl":""
                },
                {
                    "id":"bhopal-club-01",
                    "name":"Pulse Club",
                    "slug":"pulse-club",
                    "category":"club",
                    "city":"Bhopal",
                    "region":"Madhya Pradesh",
                    "address":"Zone 1, Bittan Market",
                    "timings":"9 PM - 4 AM",
                    "priceRange":"₹400 - ₹2500",
                    "coverCharge":"₹400 (Weekend)",
                    "dressCode":"Party Wear",
                    "vibe":"EDM, House",
                    "safetyScore":4.2,
                    "avgRating":4.3,
                    "reviewsCount":89,
                    "photos":[
                        "https://images.unsplash.com/photo-1566737236500-c8ac43014a67?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80",
                        "https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80"
                    ],
                    "logo":"https://images.unsplash.com/photo-1611269154421-4e27233ac5c7?ixlib=rb-4.0.3&auto=format&fit=crop&w=100&q=80",
                    "phone":"+91-9876543210",
                    "whatsapp":"https://wa.me/919876543210",
                    "website":"https://pulse.example.com",
                    "cta":[{"label":"Guest List","type":"external","url":"https://forms.gle/guestlist"}],
                    "tags":["club","edm","guestlist","dance"],
                    "shortDescription":"Bhopal's #1 EDM destination with top DJs and vibrant atmosphere.",
                    "longDescription":"<p>Pulse is the city's premier EDM destination, featuring top local and international DJs. With state-of-the-art sound systems, immersive lighting, and a vibrant dance floor, Pulse offers an unforgettable nightlife experience.</p><p>Book your spot on the guestlist to skip the queue and enjoy exclusive offers. Open till 4 AM on weekends.</p>",
                    "safetyMeasures":["Security", "CCTV", "First Aid", "Emergency Exits"],
                    "featured": false,
                    "publishedAt":"2025-10-20",
                    "sponsored": false,
                    "affiliateUrl":""
                },
                {
                    "id":"bhopal-midnightfood-01",
                    "name":"Midnight Bites",
                    "slug":"midnight-bites",
                    "category":"midnight-food",
                    "city":"Bhopal",
                    "region":"Madhya Pradesh",
                    "address":"Near Old Bus Stand",
                    "timings":"11 PM - 5 AM",
                    "priceRange":"₹80 - ₹400",
                    "vibe":"Street Food",
                    "safetyScore":4.0,
                    "avgRating":4.2,
                    "reviewsCount":67,
                    "photos":["https://images.unsplash.com/photo-1565299624946-b28f40a0ca4b?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80"],
                    "logo":"https://images.unsplash.com/photo-1611269154421-4e27233ac5c7?ixlib=rb-4.0.3&auto=format&fit=crop&w=100&q=80",
                    "phone":"+91-9876543210",
                    "whatsapp":"",
                    "website":"",
                    "cta":[{"label":"Call","type":"tel","url":"tel:+919876543210"}],
                    "tags":["street-food","late-night","budget","kebabs"],
                    "shortDescription":"Best late-night kebabs and shawarma, open till 5 AM.",
                    "longDescription":"<p>Midnight Bites serves the best late-night kebabs and shawarma in Bhopal, open till 5 AM. Our secret recipes and fresh ingredients make our food a favorite among night owls and party-goers.</p><p>Located conveniently near the Old Bus Stand, we're the perfect stop for a delicious meal after a night out.</p>",
                    "safetyMeasures":["Food Safety Certified", "Clean Kitchen"],
                    "featured": false,
                    "publishedAt":"2025-11-10",
                    "sponsored": false,
                    "affiliateUrl":""
                },
                {
                    "id":"mumbai-club-01",
                    "name":"Club XYZ",
                    "slug":"club-xyz",
                    "category":"club",
                    "city":"Mumbai",
                    "region":"Maharashtra",
                    "address":"Bandra West, Mumbai",
                    "timings":"10 PM - 4 AM",
                    "priceRange":"₹1500 - ₹5000",
                    "coverCharge":"₹1500",
                    "dressCode":"Upscale",
                    "vibe":"EDM, Bollywood",
                    "safetyScore":4.5,
                    "avgRating":4.7,
                    "reviewsCount":245,
                    "photos":[
                        "https://images.unsplash.com/photo-1534423861386-85a16f5d13fd?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80",
                        "https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80"
                    ],
                    "logo":"https://images.unsplash.com/photo-1611269154421-4e27233ac5c7?ixlib=rb-4.0.3&auto=format&fit=crop&w=100&q=80",
                    "phone":"+91-9876543210",
                    "whatsapp":"https://wa.me/919876543210",
                    "website":"https://clubxyz.example.com",
                    "cta":[
                        {"label":"Book Table","type":"external","url":"https://booking.clubxyz.example.com"},
                        {"label":"WhatsApp","type":"external","url":"https://wa.me/919876543210"},
                        {"label":"Directions","type":"external","url":"https://maps.google.com/?q=19.0596,72.8295"}
                    ],
                    "tags":["club","edm","bollywood","upscale","luxury"],
                    "shortDescription":"Premier nightclub in Mumbai with top DJs and luxurious ambiance.",
                    "longDescription":"<p>Club XYZ is Mumbai's premier nightlife destination, featuring top international DJs, luxurious interiors, and an exclusive atmosphere. Located in the heart of Bandra, we offer an unparalleled clubbing experience with state-of-the-art sound and lighting systems.</p><p>Our VIP sections provide privacy and premium service for special occasions and corporate events. Dress code is strictly enforced to maintain our upscale ambiance.</p>",
                    "safetyMeasures":["Security", "CCTV", "First Aid", "Emergency Exits", "Valet Parking"],
                    "featured": true,
                    "publishedAt":"2025-11-15",
                    "sponsored": true,
                    "affiliateUrl":""
                }
            ];

            // Sample cities data
            window.__CITIES = [
                {"slug":"bhopal","name":"Bhopal","country":"India","count":120},
                {"slug":"indore","name":"Indore","country":"India","count":98},
                {"slug":"mumbai","name":"Mumbai","country":"India","count":540},
                {"slug":"delhi","name":"Delhi","country":"India","count":620}
            ];

            // Sample categories data
            window.__CATEGORIES = [
                {"slug":"club","name":"Clubs"},
                {"slug":"rooftop","name":"Rooftops"},
                {"slug":"pub","name":"Pubs & Bars"},
                {"slug":"late-cafe","name":"Late Night Cafés"},
                {"slug":"midnight-food","name":"Midnight Street Food"},
                {"slug":"microbrewery","name":"Microbreweries"},
                {"slug":"afterparty","name":"After-Party Food Spots"},
                {"slug":"events","name":"Event Venues"}
            ];

            // Sample ads data
            window.__ADS = [
                {
                    "id": "ad-1",
                    "title": "Premium Nightclub Experience",
                    "description": "Exclusive access to VIP tables and bottle service",
                    "image": "https://images.unsplash.com/photo-1566737236500-c8ac43014a67?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad1"
                },
                {
                    "id": "ad-2",
                    "title": "Weekend Brunch Special",
                    "description": "Bottomless mimosas and live DJ every Sunday",
                    "image": "https://images.unsplash.com/photo-1414235077428-338989a2e8c0?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad2"
                },
                {
                    "id": "ad-3",
                    "title": "Ladies Night Wednesday",
                    "description": "Free entry and complimentary drinks for ladies",
                    "image": "https://images.unsplash.com/photo-1534423861386-85a16f5d13fd?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad3"
                },
                {
                    "id": "ad-4",
                    "title": "Craft Beer Festival",
                    "description": "50+ craft beers from local and international breweries",
                    "image": "https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad4"
                },
                {
                    "id": "ad-5",
                    "title": "Rooftop Summer Series",
                    "description": "Sunset sessions with panoramic city views",
                    "image": "https://images.unsplash.com/photo-1559329007-40df8a9345d8?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad5"
                },
                {
                    "id": "ad-6",
                    "title": "DJ Masterclass",
                    "description": "Learn mixing from industry professionals",
                    "image": "https://images.unsplash.com/photo-1470229722913-7c0e2dbbafd3?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80",
                    "url": "https://example.com/ad6"
                }
            ];

            // Sample FAQ data
            window.__FAQS = [
                {"q":"How do I list my club?","a":"Click 'List Your Club' in the header or footer, fill out the Google Form with your venue details, and our team will review and contact you within 48 hours."},
                {"q":"How are safety scores calculated?","a":"Safety scores are based on multiple factors including security presence, emergency exits, fire safety measures, customer reviews, and our team's verification."},
                {"q":"Can I book a table directly through Nightlyfe?","a":"Currently, we redirect you to the venue's booking system or provide contact information. We're working on direct booking integration for the future."},
                {"q":"Is there a cost to list my venue?","a":"Basic listings are free. Premium features like featured placement, sponsored listings, and enhanced profiles are available through our advertising programs."},
                {"q":"How do I update my venue information?","a":"Venue owners can access the Venue Dashboard to update information, photos, and special offers. Contact support if you need assistance."},
                {"q":"What payment methods do venues accept?","a":"Payment methods vary by venue. Most accept cash, credit/debit cards, UPI, and digital wallets. Check individual venue details for specific payment options."},
                {"q":"How do I report an issue with a venue?","a":"Use the 'Contact Us' form or email support@nightlyfe.com with details about your experience. We take all reports seriously and will investigate."},
                {"q":"Can I filter venues by specific amenities?","a":"Yes, use the category filters and search functionality to find venues with specific features like live music, outdoor seating, or valet parking."},
                {"q":"Do you have a mobile app?","a":"Our mobile-friendly website works on all devices. We're developing a dedicated mobile app for iOS and Android, coming soon."},
                {"q":"How can I advertise on Nightlyfe?","a":"Visit our Advertise page for information on advertising opportunities, or contact our partnerships team at advertise@nightlyfe.com."}
            ];

            // Sample static pages data
            window.__PAGES = {
                "help": {
                    "title": "Help Center",
                    "heroImage": "/images/help-hero.jpg",
                    "sections": [
                        {
                            "title": "How to list your club",
                            "content": "<p>To list your venue on Nightlyfe, simply click the 'List Your Club' button and fill out our Google Form with your venue details. Our team will review your submission and contact you within 48 hours.</p>",
                            "cta": {
                                "label": "List Now",
                                "url": CONFIG.GOOGLE_FORMS.listYourClub
                            }
                        },
                        {
                            "title": "FAQ",
                            "content": "<div class='faq-accordion' id='help-faq'></div>"
                        }
                    ],
                    "contactEmail": "support@nightlyfe.com",
                    "contactPhone": "+91-9876543210"
                },
                "contact": {
                    "title": "Contact Us",
                    "content": "<p>If you need assistance, please contact us at support@nightlyfe.com or call us at +91-9876543210.</p><p>For venue partnerships and advertising inquiries, email partnerships@nightlyfe.com.</p>"
                },
                "privacy": {
                    "title": "Privacy Policy",
                    "content": "<p>This privacy policy explains how we collect, use, and protect your personal information.</p><h3>Information We Collect</h3><p>We collect information you provide directly to us, such as when you create an account, search for venues, or contact us.</p><h3>How We Use Your Information</h3><p>We use the information we collect to provide, maintain, and improve our services, and to communicate with you.</p>"
                },
                "terms": {
                    "title": "Terms of Service",
                    "content": "<p>By using Nightlyfe, you agree to our terms of service.</p><h3>User Responsibilities</h3><p>You are responsible for maintaining the confidentiality of your account and for all activities that occur under your account.</p><h3>Content Guidelines</h3><p>You agree not to post content that is illegal, offensive, or infringes on the rights of others.</p>"
                },
                "cookie": {
                    "title": "Cookie Policy",
                    "content": "<p>We use cookies to enhance your experience on our platform.</p><h3>What Are Cookies</h3><p>Cookies are small text files that are stored on your device when you visit our website.</p><h3>How We Use Cookies</h3><p>We use cookies to remember your preferences, analyze site traffic, and personalize content.</p>"
                },
                "affiliate": {
                    "title": "Affiliate Program",
                    "content": "<p>Join our affiliate program and earn commissions by referring venues to Nightlyfe.</p><h3>How It Works</h3><p>Sign up for our affiliate program, share your unique referral link, and earn commissions for every venue that lists through your link.</p><h3>Commission Structure</h3><p>Earn 15% commission on the first month's advertising fee for any venue that signs up through your referral.</p>"
                },
                "venue-dashboard": {
                    "title": "Venue Dashboard",
                    "content": "<p>Manage your venue listing, bookings, and promotions through our venue dashboard.</p><h3>Features</h3><ul><li>Update venue information and photos</li><li>View analytics and customer insights</li><li>Manage special offers and events</li><li>Respond to customer reviews</li></ul>"
                },
                "partnerships": {
                    "title": "Partnerships",
                    "content": "<p>We partner with venues, event organizers, and brands to create unforgettable nightlife experiences.</p><h3>Partnership Opportunities</h3><ul><li>Featured listings and promotions</li><li>Event sponsorship and co-marketing</li><li>Exclusive content partnerships</li><li>Corporate membership programs</li></ul>"
                },
                "advertise": {
                    "title": "Advertise",
                    "content": "<p>Reach our audience of nightlife enthusiasts through targeted advertising on Nightlyfe.</p><h3>Advertising Options</h3><ul><li>Hero carousel placements</li><li>Sponsored venue listings</li><li>Category takeovers</li><li>Newsletter features</li></ul><h3>Pricing</h3><p>Contact us for custom pricing based on your advertising goals and target audience.</p>"
                },
                "list-your-club": {
                    "title": "List Your Club",
                    "content": "<p>Add your venue to Nightlyfe and reach thousands of potential customers.</p><h3>Benefits</h3><ul><li>Increased visibility and bookings</li><li>Access to premium features</li><li>Analytics and customer insights</li><li>Marketing and promotion support</li></ul>"
                },
                "events": {
                    "title": "Events",
                    "content": "<p>Discover upcoming nightlife events in your city.</p><h3>Featured Events</h3><p>Check back soon for upcoming events in your area.</p>"
                },
                "featured": {
                    "title": "Featured Venues",
                    "content": "<p>Check out our hand-picked selection of premium nightlife venues.</p>"
                },
                "trending": {
                    "title": "Trending",
                    "content": "<p>See what's popular right now in the nightlife scene.</p>"
                }
            };

            console.log('Sample data loaded');
            initApp();
        }

        function initApp() {
            renderHomePage();
            bindEventListeners();
            initSearch();
            console.log('App initialized');
        }

        function renderHomePage() {
            renderCities();
            renderCategories();
            renderFeaturedVenues();
            renderExploreFeed();
            renderAdCarousels();
        }

        function renderCities() {
            const citiesContainer = document.getElementById('cities-carousel');
            citiesContainer.innerHTML = '';
            
            window.__CITIES.forEach(city => {
                const cityCard = document.createElement('div');
                cityCard.className = 'city-card';
                cityCard.setAttribute('data-city', city.slug);
                cityCard.innerHTML = `
                    <img src="https://images.unsplash.com/photo-1587474260584-136574528ed5?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80" alt="${city.name}" class="city-image">
                    <div class="city-overlay">
                        <h3 class="city-name">${city.name}</h3>
                        <p class="city-venues">${city.count}+ venues</p>
                    </div>
                `;
                cityCard.addEventListener('click', () => showCityPage(city.slug));
                citiesContainer.appendChild(cityCard);
            });
        }

        function renderCategories() {
            const categoriesContainer = document.getElementById('categories-grid');
            categoriesContainer.innerHTML = '';
            
            window.__CATEGORIES.forEach(category => {
                const categoryCard = document.createElement('div');
                categoryCard.className = 'category-card';
                categoryCard.setAttribute('data-category', category.slug);
                categoryCard.innerHTML = `
                    <div class="category-icon">
                        <i class="fas fa-glass-cheers"></i>
                    </div>
                    <h3 class="category-name">${category.name}</h3>
                `;
                categoryCard.addEventListener('click', () => showCategoryPage(category.slug));
                categoriesContainer.appendChild(categoryCard);
            });
        }

        function renderFeaturedVenues() {
            const featuredContainer = document.getElementById('featured-venues');
            featuredContainer.innerHTML = '';
            
            const featuredVenues = window.__VENUES.filter(venue => venue.featured);
            
            featuredVenues.forEach(venue => {
                const venueCard = createVenueCard(venue);
                featuredContainer.appendChild(venueCard);
            });
        }

        function renderExploreFeed() {
            const exploreContainer = document.getElementById('explore-feed');
            exploreContainer.innerHTML = '';
            
            // Show a mix of featured and regular venues
            const exploreVenues = window.__VENUES.slice(0, 6);
            
            exploreVenues.forEach((venue, index) => {
                const venueCard = createVenueCard(venue);
                exploreContainer.appendChild(venueCard);
            });
        }

        function renderAdCarousels() {
            // Render ad carousels in all three locations
            renderAdCarousel('ad-carousel-1');
            renderAdCarousel('ad-carousel-2');
            renderAdCarousel('ad-carousel-3');
        }

        function renderAdCarousel(containerId) {
            const container = document.getElementById(containerId);
            container.innerHTML = '';
            
            window.__ADS.forEach(ad => {
                const adCard = document.createElement('div');
                adCard.className = 'ad-card';
                adCard.setAttribute('data-ad-id', ad.id);
                adCard.innerHTML = `
                    <img src="${ad.image}" alt="${ad.title}" class="ad-image">
                    <div class="ad-overlay">
                        <h3 class="ad-title">${ad.title}</h3>
                        <p class="ad-description">${ad.description}</p>
                    </div>
                `;
                adCard.addEventListener('click', () => {
                    window.open(ad.url, '_blank', 'noopener,noreferrer');
                });
                container.appendChild(adCard);
            });
        }

        function createVenueCard(venue) {
            const venueCard = document.createElement('div');
            venueCard.className = 'venue-card';
            venueCard.setAttribute('data-venue-id', venue.id);
            
            // Determine badges
            let badgesHtml = '';
            if (venue.featured) {
                badgesHtml += '<span class="badge badge-featured">Featured</span>';
            }
            if (venue.sponsored) {
                badgesHtml += '<span class="badge badge-sponsored">Sponsored</span>';
            }
            // Add "New" badge for venues published in the last 30 days
            const publishedDate = new Date(venue.publishedAt);
            const currentDate = new Date();
            const daysSincePublished = Math.floor((currentDate - publishedDate) / (1000 * 60 * 60 * 24));
            if (daysSincePublished <= 30) {
                badgesHtml += '<span class="badge badge-new">New</span>';
            }
            
            // Add category badge
            badgesHtml += `<span class="badge badge-category">${getCategoryName(venue.category)}</span>`;
            
            // Add safety score badge
            if (venue.safetyScore >= 4.5) {
                badgesHtml += '<span class="badge badge-verified">Verified Safety</span>';
            }
            
            venueCard.innerHTML = `
                <div class="venue-logo">
                    <img src="${venue.logo}" alt="${venue.name} logo" loading="lazy">
                </div>
                <img src="${venue.photos[0]}" alt="${venue.name}" class="venue-image" loading="lazy">
                <div class="venue-content">
                    <div class="venue-badges">
                        ${badgesHtml}
                    </div>
                    <h3 class="venue-name">${venue.name}</h3>
                    <p class="venue-meta">${venue.city} • ${getDistanceText(venue)}</p>
                    <p class="venue-short-description">${venue.shortDescription}</p>
                    <div class="venue-info">
                        <span>${venue.priceRange}</span>
                        <span>${venue.vibe}</span>
                        <div class="venue-rating">
                            <i class="fas fa-star"></i>
                            <span>${venue.safetyScore}</span>
                        </div>
                    </div>
                    <div class="venue-actions">
                        <a href="tel:${venue.phone}" class="action-btn action-call">
                            <i class="fas fa-phone"></i> Call
                        </a>
                        <a href="${venue.whatsapp || '#'}" class="action-btn action-whatsapp" ${!venue.whatsapp ? 'style="display:none"' : ''}>
                            <i class="fab fa-whatsapp"></i>
                        </a>
                        <a href="#" class="action-btn action-book">
                            <i class="fas fa-ticket-alt"></i> Book
                        </a>
                    </div>
                </div>
            `;
            
            venueCard.addEventListener('click', (e) => {
                // Don't trigger if clicking on action buttons
                if (!e.target.closest('.venue-actions')) {
                    showVenueOverlay(venue.id);
                }
            });
            
            return venueCard;
        }

        function getCategoryName(categorySlug) {
            const category = window.__CATEGORIES.find(cat => cat.slug === categorySlug);
            return category ? category.name : categorySlug;
        }

        function getDistanceText(venue) {
            // In a real app, this would calculate actual distance
            const distances = ['1.5km', '2.3km', '3.7km', '4.1km', '5.2km'];
            return distances[Math.floor(Math.random() * distances.length)];
        }

        function initSearch() {
            // Load Fuse.js from CDN if not already loaded
            if (typeof Fuse === 'undefined') {
                const script = document.createElement('script');
                script.src = 'https://cdn.jsdelivr.net/npm/fuse.js@6.6.2/dist/fuse.min.js';
                script.onload = setupFuse;
                document.head.appendChild(script);
            } else {
                setupFuse();
            }
        }

        function setupFuse() {
            window.fuse = new Fuse(window.__VENUES, CONFIG.SEARCH_OPTIONS.fuseOptions);
        }

        function bindEventListeners() {
            // Header logo
            document.getElementById('header-logo').addEventListener('click', (e) => {
                e.preventDefault();
                goToHomePage();
            });
            
            // Hero search
            const heroSearchInput = document.getElementById('hero-search-input');
            const heroSearchBtn = document.getElementById('hero-search-btn');
            const searchSuggestions = document.getElementById('search-suggestions');
            
            heroSearchInput.addEventListener('input', (e) => {
                const query = e.target.value.trim();
                if (query.length < 2) {
                    searchSuggestions.classList.remove('active');
                    return;
                }
                
                const results = window.fuse.search(query).slice(0, 8);
                renderSearchSuggestions(results, query);
            });
            
            heroSearchInput.addEventListener('focus', () => {
                const query = heroSearchInput.value.trim();
                if (query.length >= 2) {
                    const results = window.fuse.search(query).slice(0, 8);
                    renderSearchSuggestions(results, query);
                }
            });
            
            document.addEventListener('click', (e) => {
                if (!e.target.closest('.hero-search')) {
                    searchSuggestions.classList.remove('active');
                }
            });
            
            heroSearchBtn.addEventListener('click', () => {
                performSearch(heroSearchInput.value);
            });
            
            heroSearchInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    performSearch(heroSearchInput.value);
                }
            });
            
            // View All buttons
            document.getElementById('view-all-cities').addEventListener('click', (e) => {
                e.preventDefault();
                showCityPage('all');
            });
            
            document.getElementById('view-all-venues').addEventListener('click', (e) => {
                e.preventDefault();
                showCategoryPage('all');
            });
            
            // Footer links
            document.querySelectorAll('.footer-link').forEach(link => {
                link.addEventListener('click', (e) => {
                    e.preventDefault();
                    const page = link.getAttribute('data-page');
                    const city = link.getAttribute('data-city');
                    const category = link.getAttribute('data-category');
                    const staticPage = link.getAttribute('data-static');
                    
                    if (page === 'city') {
                        showCityPage(city);
                    } else if (page === 'category') {
                        showCategoryPage(category);
                    } else if (page === 'static') {
                        showStaticPage(staticPage);
                    }
                });
            });
            
            // Footer buttons
            document.querySelectorAll('.footer-link-btn').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    e.preventDefault();
                    const url = btn.getAttribute('data-url');
                    if (url) {
                        window.open(url, '_blank', 'noopener,noreferrer');
                    }
                });
            });
            
            // Header actions
            document.getElementById('loginBtn').addEventListener('click', (e) => {
                e.preventDefault();
                window.open(CONFIG.GOOGLE_FORMS.login, '_blank', 'noopener,noreferrer');
            });
            
            document.getElementById('listClubBtn').addEventListener('click', (e) => {
                e.preventDefault();
                window.open(CONFIG.GOOGLE_FORMS.listYourClub, '_blank', 'noopener,noreferrer');
            });
            
            // Mobile menu
            document.getElementById('mobileMenuBtn').addEventListener('click', () => {
                document.getElementById('mobile-actions-modal').classList.add('open');
                document.body.classList.add('no-scroll');
            });
            
            document.getElementById('mobile-login-btn').addEventListener('click', () => {
                window.open(CONFIG.GOOGLE_FORMS.login, '_blank', 'noopener,noreferrer');
                closeMobileActionsModal();
            });
            
            document.getElementById('mobile-list-club-btn').addEventListener('click', () => {
                window.open(CONFIG.GOOGLE_FORMS.listYourClub, '_blank', 'noopener,noreferrer');
                closeMobileActionsModal();
            });
            
            document.getElementById('mobile-actions-close').addEventListener('click', closeMobileActionsModal);
            
            // Overlay close
            document.getElementById('overlay-close').addEventListener('click', closeVenueOverlay);
            
            // Lightbox
            document.getElementById('lightbox-close').addEventListener('click', closeLightbox);
            document.getElementById('lightbox-prev').addEventListener('click', showPrevLightboxImage);
            document.getElementById('lightbox-next').addEventListener('click', showNextLightboxImage);
            
            // Keyboard navigation for lightbox
            document.addEventListener('keydown', (e) => {
                if (document.getElementById('lightbox').classList.contains('open')) {
                    if (e.key === 'Escape') {
                        closeLightbox();
                    } else if (e.key === 'ArrowLeft') {
                        showPrevLightboxImage();
                    } else if (e.key === 'ArrowRight') {
                        showNextLightboxImage();
                    }
                }
            });
        }

        function goToHomePage() {
            // Hide all pages
            document.querySelectorAll('.data-page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show home page
            document.getElementById('home-page').classList.add('active');
            
            // Scroll to top
            window.scrollTo({top: 0, behavior: 'smooth'});
            
            // Update URL if SPA
            if (window.history && window.history.pushState) {
                window.history.pushState({}, '', CONFIG.HOME_LINK);
            }
        }

        function renderSearchSuggestions(results, query) {
            const searchSuggestions = document.getElementById('search-suggestions');
            
            if (results.length === 0) {
                searchSuggestions.innerHTML = '<div class="suggestion-item">No results found</div>';
                searchSuggestions.classList.add('active');
                return;
            }
            
            let html = '';
            results.forEach(result => {
                const venue = result.item;
                html += `
                    <div class="suggestion-item" data-venue-id="${venue.id}">
                        <div class="suggestion-name">${venue.name}</div>
                        <div class="suggestion-meta">${getCategoryName(venue.category)} • ${venue.city}</div>
                    </div>
                `;
            });
            
            searchSuggestions.innerHTML = html;
            searchSuggestions.classList.add('active');
            
            // Add click events to suggestion items
            searchSuggestions.querySelectorAll('.suggestion-item').forEach(item => {
                item.addEventListener('click', () => {
                    const venueId = item.getAttribute('data-venue-id');
                    showVenueOverlay(venueId);
                    searchSuggestions.classList.remove('active');
                    document.getElementById('hero-search-input').value = '';
                });
            });
        }

        function performSearch(query) {
            if (!query.trim()) return;
            
            const results = window.fuse.search(query).slice(0, CONFIG.SEARCH_OPTIONS.resultsLimit);
            showSearchResults(results, query);
        }

        function showSearchResults(results, query) {
            // Hide all pages
            document.querySelectorAll('.data-page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show search results page
            const searchResultsPage = document.getElementById('search-results-page');
            searchResultsPage.classList.add('active');
            
            // Update results count
            document.getElementById('search-results-count').textContent = `Found ${results.length} results for "${query}"`;
            
            // Render results
            const searchResultsContainer = document.getElementById('search-results');
            searchResultsContainer.innerHTML = '';
            
            if (results.length === 0) {
                searchResultsContainer.innerHTML = '<p>No venues found matching your search.</p>';
                return;
            }
            
            results.forEach((result, index) => {
                const venueCard = createVenueCard(result.item);
                searchResultsContainer.appendChild(venueCard);
            });
            
            // Scroll to top
            window.scrollTo(0, 0);
        }

        function showVenueOverlay(id) {
            const venue = window.__VENUES.find(v => v.id === id);
            if (!venue) return;
            
            currentVenue = venue;
            
            const overlay = document.getElementById('overlay');
            const venueOverlayContent = document.getElementById('venue-overlay-content');
            
            // Generate CTA buttons
            let ctaButtons = '';
            if (venue.cta && venue.cta.length > 0) {
                ctaButtons = venue.cta.map(c => 
                    `<button class="cta" onclick="handleExternal('${c.url}','${c.label}','${id}')">${c.label}</button>`
                ).join('');
            } else {
                // Default CTAs if none specified
                ctaButtons = `
                    <button class="cta" onclick="handleExternal('${venue.bookingLink || venue.website || '#'}','Book','${id}')">Book Now</button>
                    <button class="cta" onclick="handleExternal('${venue.whatsapp || '#'}','WhatsApp','${id}')">WhatsApp</button>
                    <button class="cta outline" onclick="window.open('${CONFIG.GOOGLE_FORMS.listYourClub}','_blank','noopener,noreferrer')">List your club</button>
                `;
            }
            
            // Generate safety measures
            let safetyMeasuresHtml = '';
            if (venue.safetyMeasures && venue.safetyMeasures.length > 0) {
                safetyMeasuresHtml = `
                    <div class="detail-item">
                        <i class="fas fa-shield-alt detail-icon"></i>
                        <span>${venue.safetyMeasures.join(', ')}</span>
                    </div>
                `;
            }
            
            // Generate menu link
            let menuLinkHtml = '';
            if (venue.menuPdf) {
                menuLinkHtml = `
                    <div class="detail-item">
                        <i class="fas fa-file-pdf detail-icon"></i>
                        <a href="${venue.menuPdf}" target="_blank" rel="noopener noreferrer">Download Menu</a>
                    </div>
                `;
            }
            
            venueOverlayContent.innerHTML = `
                <div class="venue-full">
                    <div class="venue-hero">
                        <div class="image-carousel" id="venue-carousel">
                            <div class="carousel-slides">
                                ${venue.photos.map((photo, index) => `
                                    <div class="carousel-slide" data-index="${index}">
                                        <img src="${photo}" alt="${venue.name} - Image ${index + 1}" loading="lazy">
                                    </div>
                                `).join('')}
                            </div>
                            <div class="carousel-controls">
                                <button class="carousel-btn" id="carousel-prev">
                                    <i class="fas fa-chevron-left"></i>
                                </button>
                                <button class="carousel-btn" id="carousel-next">
                                    <i class="fas fa-chevron-right"></i>
                                </button>
                            </div>
                            <div class="carousel-indicators">
                                ${venue.photos.map((_, index) => `
                                    <div class="carousel-indicator" data-index="${index}"></div>
                                `).join('')}
                            </div>
                        </div>
                        <div class="carousel-thumbnails">
                            ${venue.photos.map((photo, index) => `
                                <div class="carousel-thumbnail" data-index="${index}">
                                    <img src="${photo}" alt="${venue.name} - Thumbnail ${index + 1}" loading="lazy">
                                </div>
                            `).join('')}
                        </div>
                    </div>
                    <div class="venue-body">
                        <h1 class="venue-name">${venue.name}</h1>
                        <p class="venue-meta">${getCategoryName(venue.category)} • ${venue.city} • ${venue.vibe}</p>
                        
                        <div class="venue-details">
                            <div class="detail-item">
                                <i class="fas fa-map-marker-alt detail-icon"></i>
                                <span>${venue.address}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-clock detail-icon"></i>
                                <span>${venue.timings}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-tag detail-icon"></i>
                                <span>${venue.priceRange}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-user-tie detail-icon"></i>
                                <span>${venue.dressCode}</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-shield-alt detail-icon"></i>
                                <span>Safety Score: ${venue.safetyScore}/5</span>
                            </div>
                            <div class="detail-item">
                                <i class="fas fa-phone detail-icon"></i>
                                <span>${venue.phone}</span>
                            </div>
                            ${safetyMeasuresHtml}
                            ${menuLinkHtml}
                        </div>
                        
                        <div class="venue-ctas">
                            ${ctaButtons}
                        </div>
                        
                        <div class="venue-description">
                            ${venue.longDescription}
                        </div>
                    </div>
                </div>
            `;
            
            overlay.classList.add('open');
            document.body.classList.add('no-scroll');
            
            // Initialize image carousel
            initImageCarousel('#venue-carousel', venue.photos);
            
            // Add JSON-LD for SEO
            addJsonLd(venue);
        }

        function initImageCarousel(containerSelector, photos) {
            const container = document.querySelector(containerSelector);
            if (!container || !photos || photos.length === 0) return;
            
            const slides = container.querySelector('.carousel-slides');
            const prevBtn = container.querySelector('#carousel-prev');
            const nextBtn = container.querySelector('#carousel-next');
            const indicators = container.querySelectorAll('.carousel-indicator');
            const thumbnails = container.querySelectorAll('.carousel-thumbnail');
            
            let currentSlide = 0;
            const totalSlides = photos.length;
            
            function showSlide(index) {
                if (index < 0) index = totalSlides - 1;
                if (index >= totalSlides) index = 0;
                
                currentSlide = index;
                slides.style.transform = `translateX(-${currentSlide * 100}%)`;
                
                // Update indicators
                indicators.forEach((indicator, i) => {
                    indicator.classList.toggle('active', i === currentSlide);
                });
                
                // Update thumbnails
                thumbnails.forEach((thumbnail, i) => {
                    thumbnail.classList.toggle('active', i === currentSlide);
                });
            }
            
            // Event listeners
            prevBtn.addEventListener('click', () => {
                showSlide(currentSlide - 1);
            });
            
            nextBtn.addEventListener('click', () => {
                showSlide(currentSlide + 1);
            });
            
            indicators.forEach((indicator, index) => {
                indicator.addEventListener('click', () => {
                    showSlide(index);
                });
            });
            
            thumbnails.forEach((thumbnail, index) => {
                thumbnail.addEventListener('click', () => {
                    showSlide(index);
                });
            });
            
            // Touch swipe support
            let startX = 0;
            let endX = 0;
            
            container.addEventListener('touchstart', (e) => {
                startX = e.touches[0].clientX;
            });
            
            container.addEventListener('touchend', (e) => {
                endX = e.changedTouches[0].clientX;
                handleSwipe();
            });
            
            function handleSwipe() {
                const diff = startX - endX;
                const swipeThreshold = 50;
                
                if (Math.abs(diff) > swipeThreshold) {
                    if (diff > 0) {
                        // Swipe left - next slide
                        showSlide(currentSlide + 1);
                    } else {
                        // Swipe right - previous slide
                        showSlide(currentSlide - 1);
                    }
                }
            }
            
            // Image click to open lightbox
            slides.querySelectorAll('img').forEach((img, index) => {
                img.addEventListener('click', () => {
                    openLightbox(photos, index);
                });
            });
            
            // Keyboard navigation
            document.addEventListener('keydown', (e) => {
                if (!document.getElementById('overlay').classList.contains('open')) return;
                
                if (e.key === 'ArrowLeft') {
                    showSlide(currentSlide - 1);
                } else if (e.key === 'ArrowRight') {
                    showSlide(currentSlide + 1);
                }
            });
        }

        function openLightbox(images, startIndex) {
            lightboxImages = images;
            currentLightboxIndex = startIndex;
            
            const lightbox = document.getElementById('lightbox');
            const lightboxImage = document.getElementById('lightbox-image');
            
            lightboxImage.src = lightboxImages[currentLightboxIndex];
            lightbox.classList.add('open');
            document.body.classList.add('no-scroll');
        }

        function closeLightbox() {
            const lightbox = document.getElementById('lightbox');
            lightbox.classList.remove('open');
            document.body.classList.remove('no-scroll');
        }

        function showPrevLightboxImage() {
            currentLightboxIndex = (currentLightboxIndex - 1 + lightboxImages.length) % lightboxImages.length;
            document.getElementById('lightbox-image').src = lightboxImages[currentLightboxIndex];
        }

        function showNextLightboxImage() {
            currentLightboxIndex = (currentLightboxIndex + 1) % lightboxImages.length;
            document.getElementById('lightbox-image').src = lightboxImages[currentLightboxIndex];
        }

        function closeVenueOverlay() {
            const overlay = document.getElementById('overlay');
            overlay.classList.remove('open');
            document.body.classList.remove('no-scroll');
            currentVenue = null;
        }

        function showCityPage(citySlug) {
            // Hide all pages
            document.querySelectorAll('.data-page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show city page
            const cityPage = document.getElementById('city-page');
            cityPage.classList.add('active');
            
            let cityName, cityVenues;
            
            if (citySlug === 'all') {
                cityName = 'All Cities';
                cityVenues = window.__VENUES;
            } else {
                const city = window.__CITIES.find(c => c.slug === citySlug);
                cityName = city ? city.name : citySlug;
                cityVenues = window.__VENUES.filter(venue => venue.city.toLowerCase() === cityName.toLowerCase());
            }
            
            // Update page title
            document.getElementById('city-page-title').textContent = cityName;
            document.getElementById('city-page-subtitle').textContent = `Explore the best nightlife in ${cityName}`;
            document.getElementById('city-name-span').textContent = cityName;
            
            // Render venues
            const cityVenuesContainer = document.getElementById('city-venues');
            cityVenuesContainer.innerHTML = '';
            
            if (cityVenues.length === 0) {
                cityVenuesContainer.innerHTML = '<p>No venues found in this city.</p>';
                return;
            }
            
            cityVenues.forEach((venue, index) => {
                const venueCard = createVenueCard(venue);
                cityVenuesContainer.appendChild(venueCard);
            });
            
            // Scroll to top
            window.scrollTo(0, 0);
        }

        function showCategoryPage(categorySlug) {
            // Hide all pages
            document.querySelectorAll('.data-page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show category page
            const categoryPage = document.getElementById('category-page');
            categoryPage.classList.add('active');
            
            let categoryName, categoryVenues;
            
            if (categorySlug === 'all') {
                categoryName = 'All Categories';
                categoryVenues = window.__VENUES;
            } else {
                const category = window.__CATEGORIES.find(c => c.slug === categorySlug);
                categoryName = category ? category.name : categorySlug;
                categoryVenues = window.__VENUES.filter(venue => venue.category === categorySlug);
            }
            
            // Update page title
            document.getElementById('category-page-title').textContent = categoryName;
            document.getElementById('category-page-subtitle').textContent = `Explore the best ${categoryName.toLowerCase()} venues`;
            document.getElementById('category-name-span').textContent = categoryName;
            
            // Render venues
            const categoryVenuesContainer = document.getElementById('category-venues');
            categoryVenuesContainer.innerHTML = '';
            
            if (categoryVenues.length === 0) {
                categoryVenuesContainer.innerHTML = '<p>No venues found in this category.</p>';
                return;
            }
            
            categoryVenues.forEach((venue, index) => {
                const venueCard = createVenueCard(venue);
                categoryVenuesContainer.appendChild(venueCard);
            });
            
            // Scroll to top
            window.scrollTo(0, 0);
        }

        function showStaticPage(pageSlug) {
            // Hide all pages
            document.querySelectorAll('.data-page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Show static page
            const staticPage = document.getElementById('static-page');
            staticPage.classList.add('active');
            
            const pageData = window.__PAGES[pageSlug];
            
            if (!pageData) {
                document.getElementById('static-page-title').textContent = 'Page Not Found';
                document.getElementById('static-page-content').innerHTML = '<p>The requested page could not be found.</p>';
                return;
            }
            
            // Update page content
            document.getElementById('static-page-title').textContent = pageData.title;
            
            let contentHtml = '';
            
            if (pageData.sections) {
                contentHtml = pageData.sections.map(section => {
                    let sectionHtml = `
                        <section>
                            <h2>${section.title}</h2>
                            ${section.content}
                    `;
                    
                    if (section.cta) {
                        sectionHtml += `
                            <div style="margin-top: 20px;">
                                <a href="${section.cta.url}" target="_blank" rel="noopener noreferrer" class="btn btn-primary">${section.cta.label}</a>
                            </div>
                        `;
                    }
                    
                    sectionHtml += `</section>`;
                    return sectionHtml;
                }).join('');
            } else {
                contentHtml = pageData.content;
            }
            
            // Add contact info if available
            if (pageData.contactEmail || pageData.contactPhone) {
                contentHtml += `
                    <div style="margin-top: 40px; padding: 20px; background-color: var(--bg-card); border-radius: 10px;">
                        <h3>Contact Us</h3>
                        <p>If you need further assistance, please don't hesitate to contact us:</p>
                        <ul>
                            ${pageData.contactEmail ? `<li>Email: <a href="mailto:${pageData.contactEmail}">${pageData.contactEmail}</a></li>` : ''}
                            ${pageData.contactPhone ? `<li>Phone: <a href="tel:${pageData.contactPhone}">${pageData.contactPhone}</a></li>` : ''}
                        </ul>
                    </div>
                `;
            }
            
            document.getElementById('static-page-content').innerHTML = contentHtml;
            
            // Initialize FAQ accordion if needed
            if (pageSlug === 'help') {
                renderFAQ('#help-faq');
            }
            
            // Scroll to top
            window.scrollTo(0, 0);
        }

        function renderFAQ(containerSelector) {
            const container = document.querySelector(containerSelector);
            if (!container || !window.__FAQS || window.__FAQS.length === 0) return;
            
            container.innerHTML = window.__FAQS.map((faq, index) => `
                <div class="faq-item">
                    <div class="faq-question" id="faq-question-${index}">
                        <span>${faq.q}</span>
                        <i class="fas fa-chevron-down faq-toggle"></i>
                    </div>
                    <div class="faq-answer" id="faq-answer-${index}">
                        <p>${faq.a}</p>
                    </div>
                </div>
            `).join('');
            
            // Add event listeners to FAQ questions
            window.__FAQS.forEach((_, index) => {
                const question = document.getElementById(`faq-question-${index}`);
                const answer = document.getElementById(`faq-answer-${index}`);
                const toggle = question.querySelector('.faq-toggle');
                
                question.addEventListener('click', () => {
                    const isOpen = answer.classList.contains('open');
                    
                    // Close all FAQ answers
                    document.querySelectorAll('.faq-answer').forEach(ans => {
                        ans.classList.remove('open');
                    });
                    document.querySelectorAll('.faq-question').forEach(q => {
                        q.classList.remove('active');
                    });
                    document.querySelectorAll('.faq-toggle').forEach(t => {
                        t.classList.remove('active');
                    });
                    
                    // Toggle current FAQ
                    if (!isOpen) {
                        answer.classList.add('open');
                        question.classList.add('active');
                        toggle.classList.add('active');
                    }
                });
                
                // Keyboard accessibility
                question.addEventListener('keydown', (e) => {
                    if (e.key === 'Enter' || e.key === ' ') {
                        e.preventDefault();
                        question.click();
                    }
                });
            });
        }

        function closeMobileActionsModal() {
            document.getElementById('mobile-actions-modal').classList.remove('open');
            document.body.classList.remove('no-scroll');
        }

        function handleExternal(url, label, venueId) {
            // Track analytics (in a real implementation)
            if (CONFIG.ANALYTICS_ENABLED) {
                console.log(`CTA clicked: ${label} for venue ${venueId}`);
                trackEvent('cta_click', { label, venueId, url });
            }
            
            if (url.startsWith('http') || url.startsWith('https')) {
                window.open(url, '_blank', 'noopener,noreferrer');
            } else if (url.startsWith('tel:') || url.startsWith('mailto:') || url.startsWith('https://wa.me')) {
                window.location.href = url;
            }
        }

        function trackEvent(name, payload) {
            // In a real implementation, this would send data to analytics service
            console.log(`Event: ${name}`, payload);
        }

        function addJsonLd(venue) {
            // Remove existing JSON-LD
            const existingJsonLd = document.getElementById('venue-json-ld');
            if (existingJsonLd) {
                existingJsonLd.remove();
            }
            
            // Create new JSON-LD
            const jsonLd = document.createElement('script');
            jsonLd.type = 'application/ld+json';
            jsonLd.id = 'venue-json-ld';
            
            const jsonLdData = {
                "@context": "https://schema.org",
                "@type": "NightClub",
                "name": venue.name,
                "description": venue.shortDescription,
                "address": {
                    "@type": "PostalAddress",
                    "streetAddress": venue.address,
                    "addressLocality": venue.city,
                    "addressRegion": venue.region
                },
                "geo": {
                    "@type": "GeoCoordinates",
                    "latitude": venue.lat,
                    "longitude": venue.lng
                },
                "openingHours": venue.timings,
                "priceRange": venue.priceRange,
                "telephone": venue.phone,
                "url": venue.website,
                "image": venue.photos,
                "aggregateRating": {
                    "@type": "AggregateRating",
                    "ratingValue": venue.avgRating,
                    "ratingCount": venue.reviewsCount
                }
            };
            
            jsonLd.textContent = JSON.stringify(jsonLdData);
            document.head.appendChild(jsonLd);
        }

        // Initialize the app when DOM is loaded
        document.addEventListener('DOMContentLoaded', () => {
            loadData();
        });
    </script>
</body>
</html>
