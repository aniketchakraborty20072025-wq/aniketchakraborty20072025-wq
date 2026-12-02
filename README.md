<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Aniket Chakraborty | Developer Dashboard</title>

    <meta
        name="description"
        content="Aniket Chakraborty - Web Developer, B.Tech CSE AI/ML Student and Published Author."
    >

    <style>

        /* =========================================================
           GLOBAL
        ========================================================= */

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg: #050816;
            --panel: #0a1020;
            --panel-2: #0d1426;
            --border: rgba(148, 163, 184, 0.13);

            --text: #f8fafc;
            --muted: #718096;
            --muted-2: #94a3b8;

            --blue: #3b82f6;
            --cyan: #06b6d4;
            --purple: #8b5cf6;
            --pink: #ec4899;
            --orange: #f97316;
            --yellow: #facc15;
            --green: #22c55e;

            --shadow:
                0 25px 80px rgba(0, 0, 0, 0.35);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            min-height: 100vh;

            background:
                radial-gradient(
                    circle at 10% 10%,
                    rgba(59, 130, 246, 0.10),
                    transparent 30%
                ),
                radial-gradient(
                    circle at 90% 20%,
                    rgba(139, 92, 246, 0.10),
                    transparent 30%
                ),
                radial-gradient(
                    circle at 50% 100%,
                    rgba(6, 182, 212, 0.07),
                    transparent 35%
                ),
                var(--bg);

            color: var(--text);

            font-family:
                Inter,
                ui-sans-serif,
                system-ui,
                -apple-system,
                BlinkMacSystemFont,
                "Segoe UI",
                sans-serif;

            padding: 50px 20px;
        }

        a {
            color: inherit;
            text-decoration: none;
        }


        /* =========================================================
           MAIN CONTAINER
        ========================================================= */

        .dashboard {
            width: min(1250px, 100%);
            margin: auto;
        }


        /* =========================================================
           TOP IDENTITY
        ========================================================= */

        .identity {
            position: relative;

            padding: 45px;

            border: 1px solid var(--border);
            border-radius: 30px;

            background:
                linear-gradient(
                    135deg,
                    rgba(15, 23, 42, 0.95),
                    rgba(7, 12, 25, 0.95)
                );

            box-shadow: var(--shadow);

            overflow: hidden;
        }

        .identity::before {
            content: "";

            position: absolute;

            width: 300px;
            height: 300px;

            top: -150px;
            right: -80px;

            border-radius: 50%;

            background:
                radial-gradient(
                    circle,
                    rgba(59, 130, 246, 0.25),
                    transparent 70%
                );

            filter: blur(10px);
        }

        .identity::after {
            content: "";

            position: absolute;

            width: 250px;
            height: 250px;

            bottom: -160px;
            left: 20%;

            border-radius: 50%;

            background:
                radial-gradient(
                    circle,
                    rgba(236, 72, 153, 0.14),
                    transparent 70%
                );

            filter: blur(10px);
        }

        .identity-content {
            position: relative;
            z-index: 2;

            display: flex;
            justify-content: space-between;
            align-items: center;

            gap: 40px;
        }

        .identity-left {
            max-width: 750px;
        }

        .status {
            display: inline-flex;
            align-items: center;
            gap: 8px;

            padding: 8px 13px;

            border-radius: 999px;

            background: rgba(34, 197, 94, 0.08);
            border: 1px solid rgba(34, 197, 94, 0.18);

            color: #86efac;

            font-size: 11px;
            font-weight: 800;

            letter-spacing: 1.3px;

            text-transform: uppercase;
        }

        .status-dot {
            width: 7px;
            height: 7px;

            border-radius: 50%;

            background: var(--green);

            box-shadow:
                0 0 12px var(--green);
        }

        .identity h1 {
            margin-top: 22px;

            font-size: clamp(38px, 7vw, 72px);

            line-height: 0.95;

            letter-spacing: -3px;
        }

        .gradient-name {
            background:
                linear-gradient(
                    90deg,
                    #ffffff,
                    #60a5fa,
                    #a78bfa,
                    #f472b6
                );

            -webkit-background-clip: text;
            background-clip: text;

            color: transparent;
        }

        .identity-subtitle {
            margin-top: 20px;

            color: var(--muted-2);

            font-size: 17px;

            line-height: 1.7;
        }

        .identity-subtitle strong {
            color: white;
        }

        .identity-actions {
            display: flex;

            flex-wrap: wrap;

            gap: 10px;

            margin-top: 28px;
        }

        .button {
            display: inline-flex;

            align-items: center;
            justify-content: center;

            gap: 9px;

            padding: 13px 18px;

            border-radius: 12px;

            font-size: 13px;

            font-weight: 800;

            transition:
                transform 0.25s ease,
                box-shadow 0.25s ease;
        }

        .button:hover {
            transform: translateY(-3px);
        }

        .button-primary {
            background:
                linear-gradient(
                    135deg,
                    var(--blue),
                    var(--cyan)
                );

            box-shadow:
                0 10px 30px rgba(59, 130, 246, 0.25);
        }

        .button-secondary {
            background: rgba(255,255,255,0.04);

            border: 1px solid var(--border);

            color: #cbd5e1;
        }

        .button-book {
            background:
                linear-gradient(
                    135deg,
                    #f97316,
                    #ec4899
                );

            box-shadow:
                0 10px 30px rgba(236, 72, 153, 0.18);
        }

        .identity-orbit {
            width: 230px;
            height: 230px;

            flex-shrink: 0;

            border-radius: 50%;

            border:
                1px solid rgba(59, 130, 246, 0.25);

            background:
                radial-gradient(
                    circle,
                    rgba(59, 130, 246, 0.16),
                    rgba(139, 92, 246, 0.07),
                    transparent 65%
                );

            display: grid;
            place-items: center;

            box-shadow:
                0 0 80px rgba(59, 130, 246, 0.10);
        }

        .orbit-inner {
            width: 135px;
            height: 135px;

            display: grid;
            place-items: center;

            border-radius: 50%;

            background:
                linear-gradient(
                    135deg,
                    #111827,
                    #172554
                );

            border:
                1px solid rgba(96, 165, 250, 0.25);

            box-shadow:
                inset 0 0 30px rgba(59, 130, 246, 0.08);
        }

        .orbit-code {
            font-family: monospace;

            font-size: 30px;

            font-weight: 900;

            color: #60a5fa;
        }


        /* =========================================================
           TERMINAL SECTION LABEL
        ========================================================= */

        .section-label {
            display: inline-flex;

            align-items: center;

            margin-top: 45px;
            margin-bottom: 18px;

            padding: 7px 11px;

            border-radius: 8px;

            background: #0f172a;

            border: 1px solid rgba(148, 163, 184, 0.12);

            color: #cbd5e1;

            font-family:
                "JetBrains Mono",
                "Courier New",
                monospace;

            font-size: 14px;

            font-weight: 800;
        }

        .section-label span {
            color: var(--cyan);
        }


        /* =========================================================
           STACK
        ========================================================= */

        .stack-grid {
            display: grid;

            grid-template-columns:
                repeat(6, 1fr);

            gap: 13px;
        }

        .stack-card {
            min-height: 145px;

            padding: 19px;

            position: relative;

            overflow: hidden;

            border-radius: 18px;

            background:
                linear-gradient(
                    145deg,
                    #0c1425,
                    #080d19
                );

            border: 1px solid var(--border);

            transition:
                transform 0.25s ease,
                border-color 0.25s ease,
                box-shadow 0.25s ease;
        }

        .stack-card:hover {
            transform: translateY(-7px);

            border-color:
                rgba(96, 165, 250, 0.3);

            box-shadow:
                0 15px 45px rgba(0,0,0,0.3);
        }

        .stack-card::after {
            content: "";

            position: absolute;

            width: 100px;
            height: 100px;

            right: -50px;
            top: -50px;

            border-radius: 50%;

            opacity: 0.15;

            filter: blur(2px);
        }

        .stack-icon {
            width: 48px;
            height: 48px;

            display: grid;
            place-items: center;

            border-radius: 13px;

            background: #111827;

            font-size: 20px;

            font-weight: 900;
        }

        .stack-card h3 {
            margin-top: 16px;

            font-size: 14px;
        }

        .stack-card p {
            margin-top: 4px;

            color: var(--muted);

            font-size: 11px;
        }

        .html-card .stack-icon {
            color: #f97316;
        }

        .html-card::after {
            background: #f97316;
        }

        .css-card .stack-icon {
            color: #38bdf8;
        }

        .css-card::after {
            background: #38bdf8;
        }

        .js-card .stack-icon {
            color: #facc15;
        }

        .js-card::after {
            background: #facc15;
        }

        .python-card .stack-icon {
            color: #60a5fa;
        }

        .python-card::after {
            background: #60a5fa;
        }

        .web-card .stack-icon {
            color: #22d3ee;
        }

        .web-card::after {
            background: #22d3ee;
        }

        .math-card .stack-icon {
            color: #c084fc;
        }

        .math-card::after {
            background: #c084fc;
        }


        /* =========================================================
           ACTIVITY
        ========================================================= */

        .activity-panel {
            display: grid;

            grid-template-columns: 275px 1fr;

            gap: 30px;

            padding: 28px;

            border-radius: 25px;

            background:
                radial-gradient(
                    circle at 80% 20%,
                    rgba(37, 99, 235, 0.08),
                    transparent 40%
                ),
                #080e1b;

            border: 1px solid var(--border);

            box-shadow: var(--shadow);
        }


        /* =========================================================
           ACTIVITY LEFT SIDE
        ========================================================= */

        .activity-stats {
            display: flex;

            flex-direction: column;

            justify-content: center;

            gap: 21px;
        }

        .activity-stat {
            display: flex;

            align-items: center;

            gap: 13px;
        }

        .activity-icon {
            width: 46px;
            height: 46px;

            display: grid;
            place-items: center;

            flex-shrink: 0;

            border-radius: 13px;

            background: #101827;

            font-size: 20px;
        }

        .blue {
            color: #38bdf8;
        }

        .purple {
            color: #a78bfa;
        }

        .pink {
            color: #f472b6;
        }

        .cyan {
            color: #22d3ee;
        }

        .orange {
            color: #fb923c;
        }

        .activity-stat strong {
            display: block;

            font-size: 16px;

            color: #e2e8f0;
        }

        .activity-stat small {
            display: block;

            margin-top: 4px;

            color: #64748b;

            font-size: 11px;
        }


        /* =========================================================
           GRAPH
        ========================================================= */

        .chart-top {
            display: flex;

            align-items: center;

            justify-content: space-between;

            margin-bottom: 15px;
        }

        .chart-title small {
            display: block;

            color: #64748b;

            font-size: 10px;

            text-transform: uppercase;

            letter-spacing: 1.5px;
        }

        .chart-title strong {
            display: block;

            margin-top: 4px;

            color: #cbd5e1;

            font-size: 17px;
        }

        .activity-status {
            display: flex;

            align-items: center;

            gap: 7px;

            color: #4ade80;

            font-size: 11px;
        }

        .live-dot {
            width: 7px;
            height: 7px;

            border-radius: 50%;

            background: #22c55e;

            box-shadow:
                0 0 12px #22c55e;
        }

        .graph {
            position: relative;

            height: 280px;

            border-radius: 16px;

            overflow: hidden;

            background:
                linear-gradient(
                    180deg,
                    rgba(59, 130, 246, 0.025),
                    transparent
                );
        }

        .graph-grid {
            position: absolute;

            inset: 0;

            display: flex;

            flex-direction: column;

            justify-content: space-between;
        }

        .grid-row {
            width: 100%;

            border-top:
                1px dashed
                rgba(100,116,139,0.14);
        }

        .graph-svg {
            position: absolute;

            left: 0;
            top: 10px;

            width: 100%;
            height: 235px;

            overflow: visible;
        }

        .graph-area {
            fill:
                url(#areaGradient);
        }

        .graph-line {
            fill: none;

            stroke:
                url(#lineGradient);

            stroke-width: 4;

            stroke-linecap: round;

            stroke-linejoin: round;

            filter:
                drop-shadow(
                    0 0 8px
                    rgba(59,130,246,0.55)
                );
        }

        .graph-point {
            fill: #60a5fa;

            stroke: #0b1120;

            stroke-width: 4;
        }

        .month-labels {
            position: absolute;

            bottom: 4px;
            left: 0;
            right: 0;

            display: flex;

            justify-content: space-between;

            padding: 0 5px;

            color: #475569;

            font-family: monospace;

            font-size: 10px;
        }


        /* =========================================================
           QUICK METRICS
        ========================================================= */

        .metrics {
            display: grid;

            grid-template-columns:
                repeat(4, 1fr);

            gap: 13px;

            margin-top: 15px;
        }

        .metric {
            padding: 18px;

            border-radius: 17px;

            background: #0b1220;

            border: 1px solid var(--border);
        }

        .metric-value {
            font-size: 24px;

            font-weight: 900;
        }

        .metric-label {
            margin-top: 5px;

            color: var(--muted);

            font-size: 11px;
        }

        .metric:nth-child(1) .metric-value {
            color: #38bdf8;
        }

        .metric:nth-child(2) .metric-value {
            color: #a78bfa;
        }

        .metric:nth-child(3) .metric-value {
            color: #f472b6;
        }

        .metric:nth-child(4) .metric-value {
            color: #fb923c;
        }


        /* =========================================================
           PROFILE
        ========================================================= */

        .profile-grid {
            display: grid;

            grid-template-columns:
                repeat(4, 1fr);

            gap: 13px;
        }

        .profile-card {
            min-height: 145px;

            padding: 23px;

            border-radius: 19px;

            background: #0b1220;

            border: 1px solid var(--border);

            position: relative;

            overflow: hidden;

            transition:
                transform 0.25s ease;
        }

        .profile-card:hover {
            transform: translateY(-6px);
        }

        .profile-card::before {
            content: "";

            position: absolute;

            left: 0;
            top: 0;

            width: 100%;
            height: 2px;
        }

        .profile-card:nth-child(1)::before {
            background: #3b82f6;
        }

        .profile-card:nth-child(2)::before {
            background: #8b5cf6;
        }

        .profile-card:nth-child(3)::before {
            background: #ec4899;
        }

        .profile-card:nth-child(4)::before {
            background: #f97316;
        }

        .profile-emoji {
            font-size: 27px;
        }

        .profile-card small {
            display: block;

            margin-top: 20px;

            color: #64748b;

            font-size: 9px;

            font-weight: 900;

            letter-spacing: 1.5px;
        }

        .profile-card h3 {
            margin-top: 5px;

            font-size: 16px;
        }

        .profile-card p {
            margin-top: 5px;

            color: #64748b;

            font-size: 11px;
        }


        /* =========================================================
           BOOK / CREATOR CARD
        ========================================================= */

        .creator {
            margin-top: 15px;

            display: grid;

            grid-template-columns: 1fr auto;

            align-items: center;

            gap: 30px;

            padding: 30px;

            border-radius: 23px;

            background:
                radial-gradient(
                    circle at 90% 20%,
                    rgba(236,72,153,0.12),
                    transparent 35%
                ),
                radial-gradient(
                    circle at 10% 90%,
                    rgba(249,115,22,0.10),
                    transparent 35%
                ),
                #0a101e;

            border: 1px solid var(--border);
        }

        .creator-label {
            color: #fb923c;

            font-size: 10px;

            font-weight: 900;

            letter-spacing: 2px;
        }

        .creator h2 {
            margin-top: 8px;

            font-size: 25px;
        }

        .creator p {
            max-width: 700px;

            margin-top: 8px;

            color: #718096;

            font-size: 13px;

            line-height: 1.7;
        }

        .book-badge {
            min-width: 130px;

            min-height: 130px;

            padding: 18px;

            display: grid;

            place-items: center;

            text-align: center;

            border-radius: 20px;

            background:
                linear-gradient(
                    135deg,
                    #f97316,
                    #ec4899
                );

            box-shadow:
                0 20px 50px rgba(236,72,153,0.18);

            transform: rotate(3deg);
        }

        .book-badge strong {
            font-size: 25px;
        }

        .book-badge span {
            display: block;

            margin-top: 3px;

            font-size: 10px;

            font-weight: 900;

            letter-spacing: 1px;
        }


        /* =========================================================
           CONTACT
        ========================================================= */

        .contact {
            margin-top: 15px;

            padding: 30px;

            display: flex;

            align-items: center;

            justify-content: space-between;

            gap: 30px;

            border-radius: 23px;

            background:
                linear-gradient(
                    120deg,
                    rgba(37,99,235,0.08),
                    rgba(139,92,246,0.08),
                    rgba(236,72,153,0.08)
                );

            border: 1px solid var(--border);
        }

        .contact-kicker {
            color: #38bdf8;

            font-size: 10px;

            font-weight: 900;

            letter-spacing: 2px;
        }

        .contact h2 {
            margin-top: 8px;

            font-size: 27px;
        }

        .contact p {
            margin-top: 6px;

            color: #64748b;

            font-size: 12px;
        }

        .contact-buttons {
            display: flex;

            gap: 10px;

            flex-shrink: 0;
        }


        /* =========================================================
           FOOTER
        ========================================================= */

        footer {
            margin-top: 35px;

            padding-top: 25px;

            border-top:
                1px solid
                rgba(148,163,184,0.08);

            text-align: center;

            color: #475569;

            font-size: 11px;
        }

        footer span {
            color: #ec4899;
        }


        /* =========================================================
           RESPONSIVE
        ========================================================= */

        @media (max-width: 1000px) {

            .stack-grid {
                grid-template-columns:
                    repeat(3, 1fr);
            }

            .profile-grid {
                grid-template-columns:
                    repeat(2, 1fr);
            }

            .activity-panel {
                grid-template-columns: 1fr;
            }

            .activity-stats {
                display: grid;

                grid-template-columns:
                    repeat(2, 1fr);
            }

        }


        @media (max-width: 700px) {

            body {
                padding: 20px 12px;
            }

            .identity {
                padding: 28px;
            }

            .identity-content {
                flex-direction: column;

                align-items: flex-start;
            }

            .identity-orbit {
                width: 160px;
                height: 160px;

                align-self: center;
            }

            .orbit-inner {
                width: 100px;
                height: 100px;
            }

            .identity h1 {
                letter-spacing: -2px;
            }

            .stack-grid {
                grid-template-columns:
                    repeat(2, 1fr);
            }

            .metrics {
                grid-template-columns:
                    repeat(2, 1fr);
            }

            .profile-grid {
                grid-template-columns:
                    1fr;
            }

            .creator {
                grid-template-columns: 1fr;
            }

            .book-badge {
                width: 120px;
            }

            .contact {
                flex-direction: column;

                align-items: flex-start;
            }

            .contact-buttons {
                flex-wrap: wrap;
            }

        }


        @media (max-width: 430px) {

            .stack-grid {
                grid-template-columns: 1fr;
            }

            .activity-stats {
                grid-template-columns: 1fr;
            }

            .identity-actions {
                flex-direction: column;
            }

            .button {
                width: 100%;
            }

            .contact-buttons {
                width: 100%;

                flex-direction: column;
            }

            .contact-buttons .button {
                width: 100%;
            }

        }

    </style>
</head>


<body>

<div class="dashboard">


    <!-- =========================================================
         IDENTITY
    ========================================================== -->

    <section class="identity">

        <div class="identity-content">

            <div class="identity-left">

                <div class="status">
                    <span class="status-dot"></span>
                    Currently Building
                </div>

                <h1>
                    Hi, I'm
                    <span class="gradient-name">
                        Aniket.
                    </span>
                </h1>

                <p class="identity-subtitle">

                    <strong>Web Developer</strong>
                    &nbsp;•&nbsp;
                    B.Tech CSE (AI/ML) Student
                    &nbsp;•&nbsp;
                    Published Author

                    <br>

                    I build interfaces, explore technology,
                    study artificial intelligence and turn
                    ideas into projects.

                </p>


                <div class="identity-actions">

                    <!-- CHANGE THIS LINK -->
                    <a
                        href="YOUR_PORTFOLIO_URL"
                        class="button button-primary"
                    >
                        🌐 Visit Portfolio
                    </a>

                    <a
                        href="mailto:aniketchakraborty20072025@gmail.com"
                        class="button button-secondary"
                    >
                        ✉ Email Me
                    </a>

                    <a
                        href="https://www.amazon.com/dp/B0H74YNZ8C"
                        class="button button-book"
                    >
                        📚 My Books
                    </a>

                </div>

            </div>


            <div class="identity-orbit">

                <div class="orbit-inner">

                    <div class="orbit-code">
                        &lt;/&gt;
                    </div>

                </div>

            </div>

        </div>

    </section>



    <!-- =========================================================
         STACK
    ========================================================== -->

    <div class="section-label">
        <span>./</span>stack
    </div>


    <section class="stack-grid">

        <div class="stack-card html-card">

            <div class="stack-icon">
                &lt;/&gt;
            </div>

            <h3>HTML5</h3>

            <p>Semantic Structure</p>

        </div>


        <div class="stack-card css-card">

            <div class="stack-icon">
                ✦
            </div>

            <h3>CSS3</h3>

            <p>UI & Visual Design</p>

        </div>


        <div class="stack-card js-card">

            <div class="stack-icon">
                JS
            </div>

            <h3>JavaScript</h3>

            <p>Web Interactivity</p>

        </div>


        <div class="stack-card python-card">

            <div class="stack-icon">
                🐍
            </div>

            <h3>Python</h3>

            <p>Programming & AI/ML</p>

        </div>


        <div class="stack-card web-card">

            <div class="stack-icon">
                🌐
            </div>

            <h3>Web Development</h3>

            <p>Frontend Projects</p>

        </div>


        <div class="stack-card math-card">

            <div class="stack-icon">
                ∑
            </div>

            <h3>Mathematics</h3>

            <p>Logic & Problem Solving</p>

        </div>

    </section>



    <!-- =========================================================
         ACTIVITY
    ========================================================== -->

    <div class="section-label">
        <span>./</span>activity
    </div>


    <section class="activity-panel">


        <!-- LEFT -->
        <div class="activity-stats">


            <div class="activity-stat">

                <div class="activity-icon blue">
                    ⌁
                </div>

                <div>
                    <strong>2 Months</strong>
                    <small>Developer journey</small>
                </div>

            </div>


            <div class="activity-stat">

                <div class="activity-icon purple">
                    ◫
                </div>

                <div>
                    <strong>04</strong>
                    <small>Repositories</small>
                </div>

            </div>


            <div class="activity-stat">

                <div class="activity-icon pink">
                    ◷
                </div>

                <div>
                    <strong>2026</strong>
                    <small>Current journey</small>
                </div>

            </div>


            <div class="activity-stat">

                <div class="activity-icon cyan">
                    &lt;/&gt;
                </div>

                <div>
                    <strong>Web + AI/ML</strong>
                    <small>Current focus</small>
                </div>

            </div>


            <div class="activity-stat">

                <div class="activity-icon orange">
                    ✍
                </div>

                <div>
                    <strong>04 Books</strong>
                    <small>Published author</small>
                </div>

            </div>


        </div>



        <!-- RIGHT GRAPH -->
        <div>


            <div class="chart-top">

                <div class="chart-title">

                    <small>
                        contributions
                    </small>

                    <strong>
                        activity over the last 2 months
                    </strong>

                </div>


                <div class="activity-status">

                    <span class="live-dot"></span>

                    Active

                </div>

            </div>



            <div class="graph">

                <div class="graph-grid">

                    <div class="grid-row"></div>
                    <div class="grid-row"></div>
                    <div class="grid-row"></div>
                    <div class="grid-row"></div>
                    <div class="grid-row"></div>

                </div>


                <svg
                    class="graph-svg"
                    viewBox="0 0 900 240"
                    preserveAspectRatio="none"
                >

                    <defs>

                        <linearGradient
                            id="areaGradient"
                            x1="0"
                            y1="0"
                            x2="0"
                            y2="1"
                        >

                            <stop
                                offset="0%"
                                stop-color="#3b82f6"
                                stop-opacity="0.38"
                            />

                            <stop
                                offset="100%"
                                stop-color="#3b82f6"
                                stop-opacity="0"
                            />

                        </linearGradient>


                        <linearGradient
                            id="lineGradient"
                            x1="0"
                            y1="0"
                            x2="1"
                            y2="0"
                        >

                            <stop
                                offset="0%"
                                stop-color="#06b6d4"
                            />

                            <stop
                                offset="45%"
                                stop-color="#3b82f6"
                            />

                            <stop
                                offset="75%"
                                stop-color="#8b5cf6"
                            />

                            <stop
                                offset="100%"
                                stop-color="#ec4899"
                            />

                        </linearGradient>

                    </defs>


                    <!-- AREA -->

                    <path
                        class="graph-area"
                        d="
                            M 0 220

                            L 30 218
                            L 60 221
                            L 90 210
                            L 120 214
                            L 150 198
                            L 180 205
                            L 210 188
                            L 240 194
                            L 270 173
                            L 300 181
                            L 330 158
                            L 360 169
                            L 390 143
                            L 420 151
                            L 450 126
                            L 480 139
                            L 510 111
                            L 540 125
                            L 570 96
                            L 600 110
                            L 630 80
                            L 660 97
                            L 690 66
                            L 720 84
                            L 750 54
                            L 780 72
                            L 810 40
                            L 840 61
                            L 870 30
                            L 900 48

                            L 900 240
                            L 0 240
                            Z
                        "
                    />


                    <!-- LINE -->

                    <path
                        class="graph-line"
                        d="
                            M 0 220

                            L 30 218
                            L 60 221
                            L 90 210
                            L 120 214
                            L 150 198
                            L 180 205
                            L 210 188
                            L 240 194
                            L 270 173
                            L 300 181
                            L 330 158
                            L 360 169
                            L 390 143
                            L 420 151
                            L 450 126
                            L 480 139
                            L 510 111
                            L 540 125
                            L 570 96
                            L 600 110
                            L 630 80
                            L 660 97
                            L 690 66
                            L 720 84
                            L 750 54
                            L 780 72
                            L 810 40
                            L 840 61
                            L 870 30
                            L 900 48
                        "
                    />


                    <!-- HIGHLIGHT POINTS -->

                    <circle
                        class="graph-point"
                        cx="390"
                        cy="143"
                        r="6"
                    />

                    <circle
                        class="graph-point"
                        cx="630"
                        cy="80"
                        r="6"
                    />

                    <circle
                        class="graph-point"
                        cx="810"
                        cy="40"
                        r="6"
                    />

                    <circle
                        class="graph-point"
                        cx="900"
                        cy="48"
                        r="7"
                    />

                </svg>


                <div class="month-labels">

                    <span>OCT</span>

                    <span>LATE OCT</span>

                    <span>NOV</span>

                    <span>LATE NOV</span>

                    <span>DEC</span>

                </div>

            </div>


            <!-- METRICS -->

            <div class="metrics">

                <div class="metric">

                    <div class="metric-value">
                        04
                    </div>

                    <div class="metric-label">
                        Repositories
                    </div>

                </div>


                <div class="metric">

                    <div class="metric-value">
                        02
                    </div>

                    <div class="metric-label">
                        Months Active
                    </div>

                </div>


                <div class="metric">

                    <div class="metric-value">
                        04
                    </div>

                    <div class="metric-label">
                        Published Books
                    </div>

                </div>


                <div class="metric">

                    <div class="metric-value">
                        ∞
                    </div>

                    <div class="metric-label">
                        Ideas to Build
                    </div>

                </div>

            </div>

        </div>

    </section>



    <!-- =========================================================
         PROFILE
    ========================================================== -->

    <div class="section-label">
        <span>./</span>profile
    </div>


    <section class="profile-grid">


        <div class="profile-card">

            <div class="profile-emoji">
                💻
            </div>

            <small>
                ROLE
            </small>

            <h3>
                Web Developer
            </h3>

            <p>
                HTML • CSS • JavaScript
            </p>

        </div>


        <div class="profile-card">

            <div class="profile-emoji">
                🤖
            </div>

            <small>
                FIELD
            </small>

            <h3>
                AI / ML Student
            </h3>

            <p>
                Python • Mathematics
            </p>

        </div>


        <div class="profile-card">

            <div class="profile-emoji">
                ✍️
            </div>

            <small>
                CREATOR
            </small>

            <h3>
                Published Author
            </h3>

            <p>
                Amazon KDP • 4 Books
            </p>

        </div>


        <div class="profile-card">

            <div class="profile-emoji">
                🚀
            </div>

            <small>
                CURRENT FOCUS
            </small>

            <h3>
                Building Projects
            </h3>

            <p>
                Learn • Build • Improve
            </p>

        </div>


    </section>



    <!-- =========================================================
         AUTHOR
    ========================================================== -->

    <div class="section-label">
        <span>./</span>author
    </div>


    <section class="creator">


        <div>

            <div class="creator-label">
                AMAZON KDP • PUBLISHED AUTHOR
            </div>

            <h2>
                Technology isn't my only way of creating.
            </h2>

            <p>
                Alongside software development and AI/ML,
                I write books exploring mindset, psychology,
                business, wealth, self-mastery and
                storytelling.
            </p>

            <div class="identity-actions">

                <a
                    href="https://www.amazon.com/dp/B0HRVVZPLV"
                    class="button button-secondary"
                >
                    The Destiny Blueprint
                </a>

                <a
                    href="https://www.amazon.com/dp/B0HS4RYG26"
                    class="button button-secondary"
                >
                    Defeat Your Inner Villain
                </a>

                <a
                    href="https://www.amazon.com/dp/B0HKWZJ4LH"
                    class="button button-secondary"
                >
                    Marwadi Business Mind
                </a>

                <a
                    href="https://www.amazon.com/dp/B0H74YNZ8C"
                    class="button button-secondary"
                >
                    The Love We Had
                </a>

            </div>

        </div>


        <div class="book-badge">

            <div>

                <strong>
                    04
                </strong>

                <span>
                    BOOKS
                </span>

            </div>

        </div>


    </section>



    <!-- =========================================================
         CONTACT
    ========================================================== -->

    <div class="section-label">
        <span>./</span>connect
    </div>


    <section class="contact">


        <div>

            <div class="contact-kicker">
                HAVE AN IDEA?
            </div>

            <h2>
                Let's build something interesting.
            </h2>

            <p>
                Projects • Web Development • AI/ML • Collaboration
                • Creative Ideas
            </p>

        </div>


        <div class="contact-buttons">

            <!-- CHANGE THIS LINK -->

            <a
                href="YOUR_PORTFOLIO_URL"
                class="button button-primary"
            >
                ↗ Visit Portfolio
            </a>


            <a
                href="mailto:aniketchakraborty20072025@gmail.com"
                class="button button-secondary"
            >
                ✉ Email Me
            </a>

        </div>


    </section>



    <!-- =========================================================
         FOOTER
    ========================================================== -->

    <footer>

        Designed & built by
        <span>
            Aniket Chakraborty
        </span>

        •

        Web Developer
        •
        AI/ML Student
        •
        Author

    </footer>


</div>

</body>
</html>
