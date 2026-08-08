<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>CORE Coffee ERP Pro — Enterprise Edition</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js">
    </script>
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js">
    </script>

    <style>
        /* ════════════════════════════════════════════════════════════════
           GLOBAL RESET & VARIABLES
           ════════════════════════════════════════════════════════════════ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg: #0b0e14;
            --bg2: #131a24;
            --bg3: #1a2432;
            --bg4: #243040;
            --card: rgba(20, 30, 44, 0.82);
            --card-border: rgba(212, 168, 67, 0.18);
            --text: #e8edf5;
            --text2: #a0b4cc;
            --text3: #6a8099;
            --gold: #d4a843;
            --gold2: #f0d080;
            --gold3: #b8922f;
            --blue: #3a7bd5;
            --green: #2ecc71;
            --red: #e74c3c;
            --orange: #f39c12;
            --purple: #9b59b6;
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.55);
            --radius: 16px;
            --radius-sm: 10px;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --sidebar-width: 240px;
            --fab-size: 56px;
        }

        [data-theme="light"] {
            --bg: #f0f2f5;
            --bg2: #e4e8ed;
            --bg3: #d5dbe3;
            --bg4: #c5cdd8;
            --card: rgba(255, 255, 255, 0.88);
            --card-border: rgba(0, 0, 0, 0.08);
            --text: #1a1f2e;
            --text2: #3d4a5c;
            --text3: #6a7a8e;
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.10);
        }

        html {
            font-size: 14px;
            scroll-behavior: smooth;
            font-family: 'Poppins', 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            font-family: 'Poppins', 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--bg);
            color: var(--text);
            min-height: 100vh;
            transition: var(--transition);
            overflow-x: hidden;
        }

        ::-webkit-scrollbar {
            width: 5px;
            height: 5px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg2);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--gold);
            border-radius: 4px;
        }

        /* ════════════════════════════════════════════════════════════════
           LOGIN SCREEN
           ════════════════════════════════════════════════════════════════ */
        .login-wrapper {
            position: fixed;
            inset: 0;
            z-index: 10000;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(-45deg, #0f172a, #1e3a8a, #2563eb, #06b6d4);
            background-size: 400% 400%;
            animation: gradientBg 12s ease infinite;
            transition: opacity 0.6s ease, transform 0.6s ease;
        }
        .login-wrapper.hidden {
            opacity: 0;
            transform: scale(1.05);
            pointer-events: none;
        }

        @keyframes gradientBg {
            0% {
                background-position: 0% 50%;
            }
            50% {
                background-position: 100% 50%;
            }
            100% {
                background-position: 0% 50%;
            }
        }

        .login-bg-circle {
            position: absolute;
            border-radius: 50%;
            background: rgba(255, 255, 255, .08);
            backdrop-filter: blur(5px);
            pointer-events: none;
        }
        .login-bg-circle.c1 {
            width: 300px;
            height: 300px;
            top: -100px;
            left: -80px;
        }
        .login-bg-circle.c2 {
            width: 250px;
            height: 250px;
            bottom: -80px;
            right: -50px;
        }

        .login-card {
            width: 420px;
            max-width: 92%;
            background: rgba(255, 255, 255, .12);
            backdrop-filter: blur(25px);
            border: 1px solid rgba(255, 255, 255, .2);
            border-radius: 28px;
            padding: 35px;
            box-shadow: 0 25px 50px rgba(0, 0, 0, .25);
            color: #fff;
            text-align: center;
            animation: fadeInLogin .8s ease;
            position: relative;
            z-index: 1;
        }
        .login-card:hover {
            transform: translateY(-2px);
        }

        @keyframes fadeInLogin {
            from {
                opacity: 0;
                transform: translateY(25px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .login-logo {
            width: 90px;
            height: 90px;
            margin: auto;
            border-radius: 50%;
            background: rgba(255, 255, 255, .15);
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 40px;
            margin-bottom: 15px;
        }
        .login-card h1 {
            font-size: 26px;
            margin-bottom: 5px;
            font-weight: 700;
        }
        .login-card .subtitle {
            opacity: .85;
            margin-bottom: 25px;
            font-size: 14px;
        }

        .input-group {
            text-align: left;
            margin-bottom: 18px;
        }
        .input-group label {
            display: block;
            margin-bottom: 6px;
            font-size: 13px;
            font-weight: 500;
        }
        .input-box {
            position: relative;
        }
        .input-box input {
            width: 100%;
            padding: 14px 16px;
            border: none;
            outline: none;
            border-radius: 14px;
            background: rgba(255, 255, 255, .15);
            color: #fff;
            font-size: 14px;
            font-family: 'Poppins', sans-serif;
            transition: background 0.3s, box-shadow 0.3s;
        }
        .input-box input:focus {
            background: rgba(255, 255, 255, .22);
            box-shadow: 0 0 0 3px rgba(255, 255, 255, .15);
        }
        .input-box input::placeholder {
            color: rgba(255, 255, 255, .7);
        }

        .toggle-pw {
            position: absolute;
            right: 15px;
            top: 50%;
            transform: translateY(-50%);
            cursor: pointer;
            user-select: none;
            opacity: 0.7;
            transition: opacity 0.2s;
        }
        .toggle-pw:hover {
            opacity: 1;
        }

        .login-options {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin: 10px 0 20px;
            font-size: 13px;
        }
        .login-options a {
            color: #fff;
            text-decoration: none;
            opacity: 0.7;
            transition: opacity 0.2s;
        }
        .login-options a:hover {
            opacity: 1;
        }
        .login-options label {
            display: flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
        }
        .login-options input[type="checkbox"] {
            accent-color: #2563eb;
            width: 16px;
            height: 16px;
            cursor: pointer;
        }

        .login-btn {
            width: 100%;
            padding: 14px;
            border: none;
            border-radius: 14px;
            background: #ffffff;
            color: #1e3a8a;
            font-weight: 700;
            font-size: 15px;
            cursor: pointer;
            transition: transform 0.2s, box-shadow 0.3s, opacity 0.2s;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
            position: relative;
            font-family: 'Poppins', sans-serif;
        }
        .login-btn:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(255, 255, 255, .25);
        }
        .login-btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none !important;
        }

        .login-btn .spinner {
            display: none;
            width: 22px;
            height: 22px;
            border: 3px solid rgba(30, 58, 138, 0.15);
            border-top-color: #1e3a8a;
            border-radius: 50%;
            animation: spin 0.7s linear infinite;
        }
        .login-btn.loading .spinner {
            display: inline-block;
        }
        .login-btn.loading .btn-text {
            display: none;
        }

        @keyframes spin {
            to {
                transform: rotate(360deg);
            }
        }

        .login-clock {
            margin-top: 20px;
            font-size: 15px;
            font-weight: 600;
        }
        .login-date {
            font-size: 13px;
            opacity: .85;
        }

        .login-footer {
            margin-top: 25px;
            font-size: 12px;
            opacity: .8;
            line-height: 1.8;
        }
        .login-version {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            background: rgba(255, 255, 255, .15);
        }

        /* ════════════════════════════════════════════════════════════════
           TOAST
           ════════════════════════════════════════════════════════════════ */
        .toast-container {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 9999;
            display: flex;
            flex-direction: column;
            gap: 8px;
            max-width: 380px;
        }
        .toast {
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-left: 4px solid var(--gold);
            border-radius: var(--radius-sm);
            padding: 14px 18px;
            color: var(--text);
            font-size: 13px;
            box-shadow: var(--shadow);
            animation: slideIn 0.3s ease;
            display: flex;
            align-items: center;
            gap: 10px;
            font-family: 'Poppins', sans-serif;
        }
        .toast.error {
            border-left-color: var(--red);
        }
        .toast.success {
            border-left-color: var(--green);
        }
        .toast.warning {
            border-left-color: var(--orange);
        }
        .toast.info {
            border-left-color: var(--blue);
        }

        @keyframes slideIn {
            from {
                transform: translateX(100%);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        /* ════════════════════════════════════════════════════════════════
           USER MANAGEMENT MODAL
           ════════════════════════════════════════════════════════════════ */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.7);
            backdrop-filter: blur(8px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 999;
            padding: 20px;
            animation: fadeInModal 0.25s ease;
        }
        .modal-overlay.active {
            display: flex;
        }

        @keyframes fadeInModal {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .modal-box {
            width: 100%;
            max-width: 580px;
            background: rgba(20, 25, 40, 0.94);
            backdrop-filter: blur(32px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            border-radius: 32px;
            padding: 34px 30px 30px;
            box-shadow: 0 40px 100px rgba(0, 0, 0, 0.6);
            animation: modalSlide 0.30s ease;
            max-height: 92vh;
            overflow-y: auto;
            color: #fff;
            font-family: 'Poppins', sans-serif;
        }
        .modal-box::-webkit-scrollbar {
            width: 4px;
        }
        .modal-box::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.04);
            border-radius: 4px;
        }
        .modal-box::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.15);
            border-radius: 4px;
        }

        @keyframes modalSlide {
            from {
                opacity: 0;
                transform: scale(0.94) translateY(20px);
            }
            to {
                opacity: 1;
                transform: scale(1) translateY(0);
            }
        }

        .modal-box h2 {
            font-size: 24px;
            font-weight: 700;
            margin-bottom: 6px;
            letter-spacing: -0.3px;
            color: #fff;
        }
        .modal-box .modal-sub {
            color: rgba(255, 255, 255, 0.4);
            font-size: 13px;
            margin-bottom: 22px;
        }
        .modal-box label {
            display: block;
            font-size: 12px;
            font-weight: 600;
            color: rgba(255, 255, 255, 0.5);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-top: 14px;
            margin-bottom: 4px;
        }
        .modal-box input,
        .modal-box select {
            width: 100%;
            padding: 14px 16px;
            border: 1.5px solid rgba(255, 255, 255, 0.08);
            border-radius: 14px;
            font-size: 14px;
            outline: none;
            transition: border-color 0.2s, box-shadow 0.2s;
            background: rgba(255, 255, 255, 0.05);
            color: #fff;
            font-family: 'Poppins', sans-serif;
        }
        .modal-box input:focus,
        .modal-box select:focus {
            border-color: rgba(37, 99, 235, 0.5);
            box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.1);
        }
        .modal-box input::placeholder {
            color: rgba(255, 255, 255, 0.2);
        }
        .modal-box select option {
            background: #1a1f30;
            color: #fff;
        }

        .modal-divider {
            border: none;
            border-top: 1px solid rgba(255, 255, 255, 0.06);
            margin: 22px 0 16px;
        }

        .user-list {
            margin: 12px 0 16px;
            max-height: 200px;
            overflow-y: auto;
            border-radius: 14px;
            border: 1px solid rgba(255, 255, 255, 0.06);
        }
        .user-list::-webkit-scrollbar {
            width: 4px;
        }
        .user-list::-webkit-scrollbar-track {
            background: rgba(255, 255, 255, 0.02);
        }
        .user-list::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.12);
            border-radius: 4px;
        }

        .user-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 16px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.04);
            transition: background 0.2s;
        }
        .user-item:last-child {
            border-bottom: none;
        }
        .user-item:hover {
            background: rgba(255, 255, 255, 0.04);
        }

        .user-info {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .user-info .uname {
            font-weight: 500;
            font-size: 14px;
        }
        .user-info .urole {
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            padding: 2px 12px;
            border-radius: 20px;
            background: rgba(37, 99, 235, 0.25);
            color: rgba(255, 255, 255, 0.7);
        }
        .user-info .urole.admin-role {
            background: rgba(239, 68, 68, 0.2);
            color: #f87171;
        }
        .user-info .urole.developer-role {
            background: rgba(251, 191, 36, 0.2);
            color: #fbbf24;
        }
        .user-info .urole.manager-role {
            background: rgba(16, 185, 129, 0.2);
            color: #34d399;
        }
        .user-info .urole.staff-role {
            background: rgba(99, 102, 241, 0.2);
            color: #a5b4fc;
        }

        .user-item .remove-user-btn {
            background: rgba(239, 68, 68, 0.15);
            border: none;
            color: #f87171;
            width: 32px;
            height: 32px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 16px;
            transition: background 0.2s, transform 0.15s;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Poppins', sans-serif;
        }
        .user-item .remove-user-btn:hover {
            background: rgba(239, 68, 68, 0.3);
            transform: scale(1.05);
        }
        .user-item .remove-user-btn:disabled {
            opacity: 0.3;
            cursor: not-allowed;
            transform: none !important;
        }

        .add-user-row {
            display: flex;
            gap: 10px;
            margin-top: 6px;
            flex-wrap: wrap;
        }
        .add-user-row input {
            flex: 1;
            min-width: 100px;
        }
        .add-user-row select {
            flex: 0 0 120px;
        }
        .add-user-row .add-btn {
            padding: 12px 22px;
            border: none;
            border-radius: 14px;
            background: rgba(16, 185, 129, 0.7);
            color: #fff;
            font-weight: 600;
            cursor: pointer;
            transition: background 0.2s, transform 0.15s;
            font-size: 13px;
            white-space: nowrap;
            font-family: 'Poppins', sans-serif;
        }
        .add-user-row .add-btn:hover {
            background: rgba(16, 185, 129, 1);
            transform: scale(1.02);
        }

        .modal-actions {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-top: 24px;
        }
        .modal-actions .save-btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 14px;
            cursor: pointer;
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            color: #fff;
            font-weight: 700;
            font-size: 15px;
            transition: transform 0.15s, box-shadow 0.3s;
            font-family: 'Poppins', sans-serif;
        }
        .modal-actions .save-btn:hover {
            transform: scale(1.01);
            box-shadow: 0 6px 30px rgba(37, 99, 235, 0.3);
        }
        .modal-actions .close-btn {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 14px;
            cursor: pointer;
            background: rgba(255, 255, 255, 0.06);
            color: rgba(255, 255, 255, 0.6);
            font-weight: 600;
            font-size: 15px;
            transition: background 0.2s;
            font-family: 'Poppins', sans-serif;
        }
        .modal-actions .close-btn:hover {
            background: rgba(255, 255, 255, 0.12);
        }
        .empty-state {
            text-align: center;
            padding: 18px 0;
            color: rgba(255, 255, 255, 0.3);
            font-size: 13px;
        }

        /* ════════════════════════════════════════════════════════════════
           ERP SYSTEM
           ════════════════════════════════════════════════════════════════ */
        .erp-app {
            display: none;
            min-height: 100vh;
        }
        .erp-app.active {
            display: block;
        }

        /* ─── SIDEBAR ─── */
        .sidebar {
            position: fixed;
            top: 0;
            left: 0;
            width: var(--sidebar-width);
            height: 100vh;
            background: var(--bg2);
            border-right: 1px solid var(--card-border);
            z-index: 1000;
            overflow-y: auto;
            transition: var(--transition);
            padding: 0 0 20px 0;
            display: flex;
            flex-direction: column;
            font-family: 'Poppins', 'Segoe UI', sans-serif;
        }
        .sidebar.collapsed {
            transform: translateX(-100%);
        }
        .sidebar-brand {
            padding: 20px 20px 16px 20px;
            border-bottom: 1px solid var(--card-border);
            display: flex;
            align-items: center;
            gap: 12px;
            flex-shrink: 0;
        }
        .sidebar-brand .logo {
            font-size: 28px;
            line-height: 1;
        }
        .sidebar-brand .name {
            font-size: 16px;
            font-weight: 800;
            letter-spacing: -0.3px;
            color: var(--gold);
        }
        .sidebar-brand .sub {
            font-size: 9px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            opacity: 0.5;
            display: block;
            margin-top: 1px;
        }
        .sidebar-nav {
            flex: 1;
            padding: 12px 10px;
            overflow-y: auto;
        }
        .sidebar-nav .group {
            font-size: 9px;
            text-transform: uppercase;
            letter-spacing: 1.2px;
            color: var(--text3);
            padding: 16px 12px 6px 12px;
            opacity: 0.6;
            font-weight: 700;
        }
        .sidebar-nav .item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 9px 14px;
            border-radius: var(--radius-sm);
            cursor: pointer;
            transition: var(--transition);
            color: var(--text2);
            font-size: 13px;
            font-weight: 500;
            margin-bottom: 2px;
            border: none;
            background: transparent;
            width: 100%;
            text-align: left;
            font-family: 'Poppins', sans-serif;
        }
        .sidebar-nav .item:hover {
            background: var(--bg3);
            color: var(--text);
        }
        .sidebar-nav .item.active {
            background: rgba(212, 168, 67, 0.15);
            color: var(--gold);
            box-shadow: inset 3px 0 0 var(--gold);
        }
        .sidebar-nav .item .icon {
            font-size: 18px;
            width: 28px;
            text-align: center;
            flex-shrink: 0;
        }
        .sidebar-footer {
            padding: 14px 20px;
            border-top: 1px solid var(--card-border);
            font-size: 10px;
            color: var(--text3);
            text-align: center;
            line-height: 1.6;
            flex-shrink: 0;
        }
        .sidebar-footer strong {
            color: var(--gold);
        }
        .sidebar-toggle {
            position: fixed;
            top: 12px;
            left: 12px;
            z-index: 1100;
            background: var(--card);
            border: 1px solid var(--card-border);
            border-radius: 10px;
            color: var(--text);
            padding: 8px 12px;
            cursor: pointer;
            font-size: 18px;
            backdrop-filter: blur(12px);
            transition: var(--transition);
            display: none;
            font-family: 'Poppins', sans-serif;
        }
        .sidebar-toggle:hover {
            background: var(--bg3);
        }

        /* ─── MAIN ─── */
        .main {
            margin-left: var(--sidebar-width);
            padding: 20px 24px 40px 24px;
            min-height: 100vh;
            transition: var(--transition);
        }
        .main.full {
            margin-left: 0;
        }

        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 0 20px 0;
            flex-wrap: wrap;
            gap: 12px;
        }
        .topbar .left h1 {
            font-size: 22px;
            font-weight: 800;
            letter-spacing: -0.3px;
            background: linear-gradient(135deg, var(--gold), var(--gold2));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .topbar .left .sub {
            font-size: 12px;
            color: var(--text2);
            margin-top: 2px;
        }
        .topbar .right {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .topbar .right .badge {
            background: var(--card);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            padding: 6px 14px;
            font-size: 12px;
            color: var(--text2);
            backdrop-filter: blur(12px);
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .topbar .right .badge .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            display: inline-block;
        }
        .topbar .right .badge .dot.green {
            background: var(--green);
        }
        .topbar .right .badge .dot.red {
            background: var(--red);
        }

        .theme-toggle {
            background: var(--card);
            border: 1px solid var(--card-border);
            border-radius: 10px;
            color: var(--text);
            padding: 8px 12px;
            cursor: pointer;
            font-size: 16px;
            backdrop-filter: blur(12px);
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }
        .theme-toggle:hover {
            background: var(--bg3);
        }

        /* ─── FLOATING ACTION BUTTON ─── */
        .fab {
            position: fixed;
            bottom: 30px;
            right: 30px;
            z-index: 5000;
            width: var(--fab-size);
            height: var(--fab-size);
            border-radius: 50%;
            background: linear-gradient(135deg, var(--gold), var(--gold3));
            color: #0b0e14;
            border: none;
            box-shadow: 0 4px 20px rgba(212, 168, 67, 0.4);
            font-size: 28px;
            cursor: pointer;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Poppins', sans-serif;
        }
        .fab:hover {
            transform: scale(1.08) translateY(-2px);
            box-shadow: 0 6px 30px rgba(212, 168, 67, 0.6);
        }
        .fab:active {
            transform: scale(0.92);
        }
        .fab .tooltip {
            position: absolute;
            right: calc(100% + 14px);
            background: var(--card);
            backdrop-filter: blur(12px);
            border: 1px solid var(--card-border);
            padding: 6px 14px;
            border-radius: var(--radius-sm);
            font-size: 12px;
            font-weight: 600;
            white-space: nowrap;
            color: var(--text);
            opacity: 0;
            transform: translateX(10px);
            transition: all 0.25s ease;
            pointer-events: none;
        }
        .fab:hover .tooltip {
            opacity: 1;
            transform: translateX(0);
        }
        .fab .badge-dot {
            position: absolute;
            top: 4px;
            right: 4px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: var(--green);
            border: 2px solid var(--bg2);
            animation: pulse-dot 2s infinite;
        }
        @keyframes pulse-dot {
            0%,
            100% {
                transform: scale(1);
                opacity: 1;
            }
            50% {
                transform: scale(1.3);
                opacity: 0.7;
            }
        }

        /* ─── STYLE SWITCHER ─── */
        .style-switcher {
            display: flex;
            align-items: center;
            gap: 4px;
            background: var(--card);
            border: 1px solid var(--card-border);
            border-radius: 20px;
            padding: 3px;
            backdrop-filter: blur(12px);
        }
        .style-switcher .style-btn {
            background: transparent;
            border: none;
            padding: 4px 10px;
            border-radius: 16px;
            font-size: 11px;
            font-weight: 600;
            color: var(--text3);
            cursor: pointer;
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }
        .style-switcher .style-btn:hover {
            color: var(--text);
            background: var(--bg3);
        }
        .style-switcher .style-btn.active {
            background: var(--gold);
            color: #0b0e14;
        }

        /* ─── CARDS & GRIDS ─── */
        .page {
            display: none;
            animation: fadeUp 0.4s ease;
        }
        .page.active {
            display: block;
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(16px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .card {
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-radius: var(--radius);
            padding: 20px;
            box-shadow: var(--shadow);
            transition: var(--transition);
            margin-bottom: 18px;
        }
        .card:hover {
            border-color: rgba(212, 168, 67, 0.25);
        }
        .card .title {
            font-size: 13px;
            font-weight: 700;
            color: var(--text2);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .card .title .icon {
            font-size: 16px;
        }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 14px;
            margin-bottom: 20px;
        }
        .kpi-card {
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-radius: var(--radius-sm);
            padding: 16px 18px;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
            cursor: default;
        }
        .kpi-card::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -30%;
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(212, 168, 67, 0.06), transparent 70%);
            pointer-events: none;
        }
        .kpi-card:hover {
            transform: translateY(-2px);
            border-color: rgba(212, 168, 67, 0.3);
        }
        .kpi-card .label {
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            color: var(--text3);
            font-weight: 600;
            margin-bottom: 4px;
        }
        .kpi-card .value {
            font-size: 24px;
            font-weight: 800;
            color: var(--text);
            line-height: 1.2;
            font-variant-numeric: tabular-nums;
        }
        .kpi-card .bar {
            height: 3px;
            background: var(--bg3);
            border-radius: 2px;
            margin-top: 8px;
            overflow: hidden;
        }
        .kpi-card .bar .fill {
            height: 100%;
            border-radius: 2px;
            transition: width 0.8s ease;
        }
        .kpi-card .bar .fill.gold {
            background: var(--gold);
        }
        .kpi-card .bar .fill.green {
            background: var(--green);
        }
        .kpi-card .bar .fill.red {
            background: var(--red);
        }
        .kpi-card .bar .fill.orange {
            background: var(--orange);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 18px;
        }
        .grid-3 {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 18px;
        }
        .grid-4 {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
        }

        /* ─── FORMS ─── */
        .form-group {
            margin-bottom: 14px;
        }
        .form-group label {
            display: block;
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: var(--text3);
            margin-bottom: 4px;
        }
        .form-control {
            width: 100%;
            padding: 10px 14px;
            border-radius: var(--radius-sm);
            border: 1px solid var(--card-border);
            background: var(--bg2);
            color: var(--text);
            font-size: 13px;
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }
        .form-control:focus {
            outline: none;
            border-color: var(--gold);
            box-shadow: 0 0 0 3px rgba(212, 168, 67, 0.15);
        }
        .form-control::placeholder {
            color: var(--text3);
        }
        select.form-control {
            appearance: none;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%236a8099' stroke-width='1.5' fill='none'/%3E%3C/svg%3E");
            background-repeat: no-repeat;
            background-position: right 12px center;
            padding-right: 36px;
        }
        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 14px;
        }

        .btn {
            padding: 9px 18px;
            border-radius: var(--radius-sm);
            border: none;
            font-weight: 600;
            font-size: 12px;
            cursor: pointer;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-family: 'Poppins', sans-serif;
        }
        .btn:hover {
            transform: translateY(-1px);
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
        }
        .btn-gold {
            background: linear-gradient(135deg, var(--gold), var(--gold3));
            color: #0b0e14;
        }
        .btn-gold:hover {
            background: linear-gradient(135deg, var(--gold2), var(--gold));
        }
        .btn-blue {
            background: var(--blue);
            color: #fff;
        }
        .btn-blue:hover {
            background: #2a6bc5;
        }
        .btn-green {
            background: var(--green);
            color: #0b0e14;
        }
        .btn-green:hover {
            background: #27ae60;
        }
        .btn-red {
            background: var(--red);
            color: #fff;
        }
        .btn-red:hover {
            background: #c0392b;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid var(--card-border);
            color: var(--text2);
        }
        .btn-outline:hover {
            background: var(--bg3);
            color: var(--text);
        }
        .btn-sm {
            padding: 5px 12px;
            font-size: 11px;
        }

        /* ─── TABLE ─── */
        .table-wrap {
            overflow-x: auto;
            border-radius: var(--radius-sm);
            border: 1px solid var(--card-border);
        }
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
        }
        table th {
            background: var(--bg3);
            color: var(--text2);
            font-weight: 600;
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            padding: 10px 14px;
            text-align: left;
            border-bottom: 1px solid var(--card-border);
            position: sticky;
            top: 0;
            z-index: 10;
        }
        table td {
            padding: 9px 14px;
            border-bottom: 1px solid var(--card-border);
            color: var(--text);
            vertical-align: middle;
        }
        table tr:hover td {
            background: var(--bg3);
        }
        table .num {
            text-align: right;
            font-variant-numeric: tabular-nums;
        }
        table .total td {
            background: var(--bg3);
            font-weight: 700;
        }

        .status {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            padding: 3px 10px;
            border-radius: 20px;
            font-size: 10px;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.3px;
        }
        .status.green {
            background: rgba(46, 204, 113, 0.15);
            color: var(--green);
        }
        .status.red {
            background: rgba(231, 76, 60, 0.15);
            color: var(--red);
        }
        .status.orange {
            background: rgba(243, 156, 18, 0.15);
            color: var(--orange);
        }
        .status.blue {
            background: rgba(58, 123, 213, 0.15);
            color: var(--blue);
        }

        /* ─── CHART ─── */
        .chart-wrap {
            position: relative;
            height: 260px;
        }
        .chart-wrap.tall {
            height: 340px;
        }

        /* ─── MODAL OVERRIDES ─── */
        .modal-overlay.erp-modal .modal-box {
            max-width: 720px;
        }

        /* ─── RESPONSIVE ─── */
        @media(max-width:1024px) {
            .sidebar {
                transform: translateX(-100%);
                width: 280px;
            }
            .sidebar.open {
                transform: translateX(0);
            }
            .sidebar-toggle {
                display: block;
            }
            .main {
                margin-left: 0;
                padding: 16px;
            }
            .main.full {
                margin-left: 0;
            }
            .grid-2,
            .grid-3,
            .grid-4 {
                grid-template-columns: 1fr 1fr;
            }
        }

        @media(max-width:640px) {
            .grid-2,
            .grid-3,
            .grid-4 {
                grid-template-columns: 1fr;
            }
            .kpi-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .topbar .left h1 {
                font-size: 18px;
            }
            .kpi-card .value {
                font-size: 20px;
            }
            .fab {
                bottom: 16px;
                right: 16px;
                width: 48px;
                height: 48px;
                font-size: 22px;
            }
            .style-switcher .style-btn {
                font-size: 9px;
                padding: 2px 6px;
            }
            .form-row {
                grid-template-columns: 1fr;
            }
            .login-card {
                padding: 25px;
            }
            .login-card h1 {
                font-size: 22px;
            }
            .modal-box {
                padding: 24px 18px;
                max-width: 100%;
            }
            .login-options {
                flex-direction: column;
                gap: 10px;
                align-items: flex-start;
            }
            .add-user-row {
                flex-direction: column;
            }
            .add-user-row select {
                flex: 1;
            }
            .user-info {
                flex-direction: column;
                align-items: flex-start;
                gap: 4px;
            }
        }

        @media(max-width:400px) {
            .login-card {
                padding: 20px 14px;
            }
            .login-card h1 {
                font-size: 19px;
            }
        }

        @media print {
            .sidebar,
            .topbar .right,
            .sidebar-toggle,
            .btn,
            .fab,
            .style-switcher,
            .login-wrapper {
                display: none !important;
            }
            .main {
                margin-left: 0 !important;
                padding: 20px !important;
            }
            .page {
                display: block !important;
            }
            .card {
                break-inside: avoid;
                box-shadow: none !important;
                border: 1px solid #ddd;
            }
        }

        /* ─── PRESENTATION STYLES ─── */
        body.style-presentation .card {
            border-radius: 8px;
            padding: 14px;
        }
        body.style-presentation .kpi-card .value {
            font-size: 32px;
        }
        body.style-presentation .chart-wrap {
            height: 320px;
        }
        body.style-presentation .topbar .left h1 {
            font-size: 28px;
        }
        body.style-presentation .kpi-grid {
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        }

        body.style-compact .card {
            padding: 10px 12px;
            margin-bottom: 8px;
        }
        body.style-compact .kpi-card {
            padding: 10px 12px;
        }
        body.style-compact .kpi-card .value {
            font-size: 18px;
        }
        body.style-compact table td,
        body.style-compact table th {
            padding: 4px 8px;
            font-size: 11px;
        }
        body.style-compact .form-control {
            padding: 4px 8px;
            font-size: 11px;
        }
        body.style-compact .btn {
            padding: 4px 10px;
            font-size: 10px;
        }
        body.style-compact .chart-wrap {
            height: 180px;
        }
        body.style-compact .topbar .left h1 {
            font-size: 16px;
        }
        body.style-compact .topbar .left .sub {
            font-size: 10px;
        }

        /* ─── MANUAL INPUT HIGHLIGHT ─── */
        .iy {
            background: rgba(243, 156, 18, 0.12) !important;
            border-color: var(--orange) !important;
        }
        .ib {
            font-weight: 600;
        }
        .ig2 {
            background: rgba(46, 204, 113, 0.12) !important;
        }
        .io {
            background: rgba(243, 156, 18, 0.12) !important;
        }

        .flex {
            display: flex;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }
        .flex-between {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        .mt-2 {
            margin-top: 12px;
        }
        .mb-2 {
            margin-bottom: 12px;
        }
        .text-muted {
            color: var(--text3);
        }
        .text-sm {
            font-size: 12px;
        }
        .text-center {
            text-align: center;
        }
        .text-gold {
            color: var(--gold);
        }
        .fw-700 {
            font-weight: 700;
        }
        .hidden {
            display: none !important;
        }
        .w-full {
            width: 100%;
        }

        /* ─── WORLD CLOCK ─── */
        .world-clock-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
            gap: 12px;
        }
        .clock-card {
            background: linear-gradient(135deg, var(--bg2), var(--bg3));
            border-radius: var(--radius-sm);
            padding: 14px 12px;
            text-align: center;
            border: 1px solid var(--card-border);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }
        .clock-card::after {
            content: '';
            position: absolute;
            top: -50%;
            right: -30%;
            width: 100px;
            height: 100px;
            background: radial-gradient(circle, rgba(212, 168, 67, 0.05), transparent 70%);
            border-radius: 50%;
        }
        .clock-card .city {
            font-size: 11px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            opacity: 0.7;
            margin-bottom: 4px;
        }
        .clock-card .time {
            font-size: 26px;
            font-weight: 800;
            letter-spacing: 1px;
            font-variant-numeric: tabular-nums;
        }
        .clock-card .date {
            font-size: 10px;
            opacity: 0.5;
            margin-top: 2px;
        }
        .clock-card .offset {
            font-size: 9px;
            opacity: 0.4;
            margin-top: 2px;
        }
        .clock-card .flag {
            font-size: 18px;
            display: block;
            margin-bottom: 4px;
        }

        /* ─── AI CARDS ─── */
        .ai-card {
            background: linear-gradient(135deg, rgba(212, 168, 67, 0.08), rgba(58, 123, 213, 0.05));
            border: 1px solid rgba(212, 168, 67, 0.15);
            border-radius: var(--radius-sm);
            padding: 18px 20px;
            margin-bottom: 12px;
        }
        .ai-card .head {
            font-size: 12px;
            font-weight: 700;
            color: var(--gold);
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 6px;
        }
        .ai-card .body {
            font-size: 13px;
            line-height: 1.7;
            color: var(--text2);
        }
        .ai-card .body strong {
            color: var(--text);
        }

        /* ─── REPORT GENERATOR ─── */
        .report-container {
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-radius: var(--radius);
            padding: 30px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .report-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding-bottom: 20px;
            border-bottom: 3px solid var(--gold);
            margin-bottom: 24px;
            flex-wrap: wrap;
            gap: 16px;
        }
        .report-header-left h1 {
            font-size: 24px;
            font-weight: 800;
            color: var(--text);
            letter-spacing: -0.5px;
        }
        .report-header-left .sub {
            font-size: 13px;
            color: var(--text3);
            margin-top: 4px;
        }
        .report-header-right {
            text-align: right;
            font-size: 12px;
            color: var(--text3);
            line-height: 1.6;
        }
        .report-header-right .badge {
            background: var(--gold);
            color: #0b0e14;
            padding: 4px 14px;
            border-radius: 20px;
            font-weight: 700;
            font-size: 11px;
            display: inline-block;
        }
        .report-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
            margin-bottom: 24px;
        }
        .report-card {
            background: var(--bg2);
            border-radius: var(--radius-sm);
            padding: 16px 18px;
            border-left: 4px solid var(--gold);
        }
        .report-card .label {
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.8px;
            color: var(--text3);
            font-weight: 600;
        }
        .report-card .value {
            font-size: 22px;
            font-weight: 800;
            color: var(--text);
            margin-top: 2px;
        }
        .report-card .change {
            font-size: 12px;
            font-weight: 600;
            margin-top: 4px;
        }
        .report-card .change.up {
            color: var(--green);
        }
        .report-card .change.dn {
            color: var(--red);
        }
        .report-card.ok {
            border-left-color: var(--green);
        }
        .report-card.warn {
            border-left-color: var(--orange);
        }
        .report-card.info {
            border-left-color: var(--blue);
        }
        .report-section-title {
            font-size: 16px;
            font-weight: 700;
            color: var(--text);
            margin: 24px 0 12px 0;
            padding-bottom: 8px;
            border-bottom: 2px solid var(--card-border);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .report-section-title .badge-count {
            background: var(--gold);
            color: #0b0e14;
            font-size: 10px;
            padding: 2px 10px;
            border-radius: 12px;
            font-weight: 600;
        }
        .report-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
            margin-bottom: 16px;
        }
        .report-table th {
            background: var(--bg3);
            color: var(--text2);
            padding: 10px 14px;
            text-align: left;
            font-weight: 600;
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            border-bottom: 1px solid var(--card-border);
        }
        .report-table td {
            padding: 8px 14px;
            border-bottom: 1px solid var(--card-border);
            color: var(--text);
        }
        .report-table .num {
            text-align: right;
            font-feature-settings: "tnum";
        }
        .report-table .up {
            color: var(--green);
        }
        .report-table .dn {
            color: var(--red);
        }
        .report-footer {
            margin-top: 24px;
            padding-top: 16px;
            border-top: 2px solid var(--card-border);
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
            font-size: 11px;
            color: var(--text3);
        }
        .report-footer strong {
            color: var(--text);
        }
        .report-chart-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin: 16px 0 24px 0;
        }
        .report-chart-box {
            background: var(--bg2);
            border-radius: var(--radius-sm);
            padding: 16px;
            border: 1px solid var(--card-border);
        }
        .report-chart-box h4 {
            font-size: 12px;
            font-weight: 600;
            color: var(--text3);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 10px;
        }
        .report-chart-box .chart-wrap {
            position: relative;
            height: 220px;
        }
        .status-badge {
            display: inline-block;
            padding: 2px 10px;
            border-radius: 12px;
            font-size: 10px;
            font-weight: 700;
            text-transform: uppercase;
        }
        .status-badge.good {
            background: rgba(46, 204, 113, 0.15);
            color: var(--green);
        }
        .status-badge.avg {
            background: rgba(243, 156, 18, 0.15);
            color: var(--orange);
        }
        .status-badge.poor {
            background: rgba(231, 76, 60, 0.15);
            color: var(--red);
        }

        /* ─── CALENDAR ─── */
        .cal-grid {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 6px;
        }
        .cal-day {
            background: var(--bg3);
            border-radius: var(--radius-sm);
            padding: 8px 6px;
            text-align: center;
            font-size: 12px;
            border: 1px solid var(--card-border);
            transition: var(--transition);
            min-height: 70px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }
        .cal-day.weekend {
            background: var(--bg4);
        }
        .cal-day .day-num {
            font-weight: 700;
            font-size: 14px;
            color: var(--text);
        }
        .cal-day .day-sales {
            font-weight: 600;
            font-size: 11px;
        }
        .cal-day .day-ach {
            font-size: 10px;
            padding: 2px 6px;
            border-radius: 10px;
            display: inline-block;
            margin-top: 2px;
        }
        .cal-day .day-ach.good {
            background: rgba(46, 204, 113, 0.2);
            color: var(--green);
        }
        .cal-day .day-ach.avg {
            background: rgba(243, 156, 18, 0.2);
            color: var(--orange);
        }
        .cal-day .day-ach.bad {
            background: rgba(231, 76, 60, 0.2);
            color: var(--red);
        }
        .cal-day.empty {
            background: transparent;
            border-color: transparent;
        }

        /* ─── EXPORT DROPDOWN ─── */
        .export-dropdown {
            position: relative;
            display: inline-block;
        }
        .export-dropdown .dropdown-menu {
            display: none;
            position: absolute;
            right: 0;
            top: 100%;
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-radius: var(--radius-sm);
            min-width: 180px;
            padding: 6px 0;
            z-index: 100;
            box-shadow: var(--shadow);
            margin-top: 4px;
        }
        .export-dropdown .dropdown-menu.open {
            display: block;
        }
        .export-dropdown .dropdown-menu button {
            display: flex;
            align-items: center;
            gap: 10px;
            width: 100%;
            padding: 10px 18px;
            border: none;
            background: transparent;
            font-size: 12px;
            font-weight: 500;
            color: var(--text);
            cursor: pointer;
            transition: var(--transition);
            text-align: left;
            font-family: 'Poppins', sans-serif;
        }
        .export-dropdown .dropdown-menu button:hover {
            background: var(--bg3);
        }
        .export-dropdown .dropdown-menu button .icon {
            font-size: 16px;
            width: 24px;
            text-align: center;
        }

        /* ─── COLOR OPTIONS ─── */
        .color-options {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        .color-options .color-swatch {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            cursor: pointer;
            border: 3px solid transparent;
            transition: var(--transition);
        }
        .color-options .color-swatch:hover {
            transform: scale(1.1);
        }
        .color-options .color-swatch.active {
            border-color: var(--gold);
            box-shadow: 0 0 0 2px var(--bg), 0 0 0 4px var(--gold);
        }

        .widget-toggle {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 8px 0;
            border-bottom: 1px solid var(--card-border);
        }
        .widget-toggle .toggle-track {
            width: 44px;
            height: 24px;
            background: var(--bg3);
            border-radius: 12px;
            cursor: pointer;
            position: relative;
            transition: var(--transition);
            flex-shrink: 0;
        }
        .widget-toggle .toggle-track .toggle-thumb {
            width: 18px;
            height: 18px;
            background: var(--card);
            border-radius: 50%;
            position: absolute;
            top: 3px;
            left: 3px;
            transition: var(--transition);
            box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
        }
        .widget-toggle .toggle-track.active {
            background: var(--gold);
        }
        .widget-toggle .toggle-track.active .toggle-thumb {
            left: 23px;
        }
        .widget-toggle .toggle-label {
            font-size: 13px;
            font-weight: 500;
            flex: 1;
        }
        .widget-toggle .toggle-desc {
            font-size: 11px;
            color: var(--text3);
        }

        .role-badge {
            background: linear-gradient(135deg, #2563eb, #7c3aed);
            color: #fff;
            font-size: 10px;
            font-weight: 700;
            padding: 4px 14px;
            border-radius: 40px;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            display: inline-block;
        }

        /* ─── ENHANCED CALENDAR STYLES ─── */
        .cal-header {
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            gap: 6px;
            margin-bottom: 6px;
            font-weight: 700;
            font-size: 11px;
            text-transform: uppercase;
            color: var(--text3);
            letter-spacing: 0.5px;
        }
        .cal-header>div {
            text-align: center;
            padding: 6px 0;
            background: var(--bg3);
            border-radius: var(--radius-sm);
        }
        .cal-day.weekend {
            background: var(--bg4);
        }
        .cal-day.today {
            border-color: var(--gold);
            box-shadow: 0 0 0 2px var(--gold);
        }
        .cal-day .day-extra {
            font-size: 9px;
            color: var(--text3);
            margin-top: 2px;
        }
        .cal-day .day-status {
            font-size: 8px;
            margin-top: 2px;
            padding: 1px 6px;
            border-radius: 8px;
            display: inline-block;
        }
        .cal-day .day-status.good {
            background: rgba(46, 204, 113, 0.15);
            color: var(--green);
        }
        .cal-day .day-status.avg {
            background: rgba(243, 156, 18, 0.15);
            color: var(--orange);
        }
        .cal-day .day-status.bad {
            background: rgba(231, 76, 60, 0.15);
            color: var(--red);
        }

        /* ─── MTD ENHANCED ─── */
        .mtd-metric-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 12px;
            margin-bottom: 16px;
        }
        .mtd-metric {
            background: var(--bg3);
            border-radius: var(--radius-sm);
            padding: 12px 14px;
            text-align: center;
            border: 1px solid var(--card-border);
        }
        .mtd-metric .mtd-label {
            font-size: 9px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
            color: var(--text3);
            font-weight: 600;
        }
        .mtd-metric .mtd-value {
            font-size: 20px;
            font-weight: 800;
            color: var(--text);
            margin-top: 2px;
        }
        .mtd-metric .mtd-change {
            font-size: 11px;
            font-weight: 600;
        }
        .mtd-metric .mtd-change.up {
            color: var(--green);
        }
        .mtd-metric .mtd-change.down {
            color: var(--red);
        }
        .mtd-metric.highlight {
            border-color: var(--gold);
            background: rgba(212, 168, 67, 0.08);
        }

        /* fix for user management modal in erp context */
        #userManagementModal .modal-box {
            background: rgba(20, 25, 40, 0.96);
        }
        #userManagementModal .modal-box h2 {
            color: var(--gold);
        }
        #userManagementModal .modal-box label {
            color: rgba(255, 255, 255, 0.5);
        }
        #userManagementModal .modal-box input,
        #userManagementModal .modal-box select {
            background: rgba(255, 255, 255, 0.06);
            color: #fff;
            border-color: rgba(255, 255, 255, 0.1);
        }
        #userManagementModal .modal-box input:focus,
        #userManagementModal .modal-box select:focus {
            border-color: var(--gold);
            box-shadow: 0 0 0 3px rgba(212, 168, 67, 0.15);
        }

        .table-wrap .total-row td {
            background: var(--bg3);
            font-weight: 700;
            border-top: 2px solid var(--gold);
            padding: 10px 14px;
        }
        .table-wrap .total-row td .highlight-total {
            color: var(--gold);
            font-weight: 800;
        }
        .table-wrap .sub-total td {
            background: var(--bg4);
            font-weight: 600;
        }
        .table-wrap .grand-total td {
            background: linear-gradient(135deg, var(--bg3), var(--bg4));
            font-weight: 800;
            font-size: 13px;
            border-top: 3px solid var(--gold);
        }
        .table-wrap .grand-total td .grand {
            color: var(--gold);
            font-weight: 900;
        }
        .cal-stat-row {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
            padding: 12px 16px;
            background: var(--bg3);
            border-radius: var(--radius-sm);
            font-size: 12px;
        }
        .cal-stat-row .stat-item {
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .cal-stat-row .stat-item .stat-label {
            color: var(--text3);
        }
        .cal-stat-row .stat-item .stat-value {
            font-weight: 700;
            color: var(--text);
        }

        /* ─── SEARCH/FILTER STYLES ─── */
        .filter-bar {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 14px;
            padding: 12px 16px;
            background: var(--bg3);
            border-radius: var(--radius-sm);
            align-items: center;
        }
        .filter-bar .filter-group {
            display: flex;
            align-items: center;
            gap: 6px;
            flex-wrap: wrap;
        }
        .filter-bar .filter-group label {
            font-size: 11px;
            font-weight: 600;
            color: var(--text3);
            text-transform: uppercase;
            letter-spacing: 0.3px;
        }
        .filter-bar .filter-group input,
        .filter-bar .filter-group select {
            padding: 6px 12px;
            border-radius: var(--radius-sm);
            border: 1px solid var(--card-border);
            background: var(--bg2);
            color: var(--text);
            font-size: 12px;
            font-family: 'Poppins', sans-serif;
            min-width: 120px;
            outline: none;
            transition: var(--transition);
        }
        .filter-bar .filter-group input:focus,
        .filter-bar .filter-group select:focus {
            border-color: var(--gold);
            box-shadow: 0 0 0 2px rgba(212, 168, 67, 0.15);
        }
        .filter-bar .filter-group input::placeholder {
            color: var(--text3);
        }
        .filter-bar .filter-group .clear-btn {
            background: none;
            border: none;
            color: var(--red);
            cursor: pointer;
            font-size: 14px;
            padding: 4px 8px;
            border-radius: 50%;
            transition: var(--transition);
        }
        .filter-bar .filter-group .clear-btn:hover {
            background: rgba(231, 76, 60, 0.15);
        }
        .filter-bar .filter-count {
            font-size: 11px;
            color: var(--text3);
            margin-left: auto;
        }
        .filter-bar .filter-count strong {
            color: var(--text);
        }

        .search-highlight {
            background: rgba(212, 168, 67, 0.2);
            border-radius: 2px;
            padding: 0 2px;
        }

        /* ─── GLOBAL SEARCH ─── */
        .global-search {
            position: relative;
            display: inline-flex;
            align-items: center;
        }
        .global-search input {
            padding: 6px 14px 6px 32px;
            border-radius: 20px;
            border: 1px solid var(--card-border);
            background: var(--bg2);
            color: var(--text);
            font-size: 12px;
            font-family: 'Poppins', sans-serif;
            width: 180px;
            outline: none;
            transition: var(--transition);
        }
        .global-search input:focus {
            border-color: var(--gold);
            box-shadow: 0 0 0 2px rgba(212, 168, 67, 0.15);
            width: 220px;
        }
        .global-search input::placeholder {
            color: var(--text3);
        }
        .global-search .search-icon {
            position: absolute;
            left: 10px;
            font-size: 14px;
            color: var(--text3);
            pointer-events: none;
        }
        .global-search .search-results {
            position: absolute;
            top: calc(100% + 4px);
            right: 0;
            background: var(--card);
            backdrop-filter: blur(16px);
            border: 1px solid var(--card-border);
            border-radius: var(--radius-sm);
            min-width: 280px;
            max-height: 300px;
            overflow-y: auto;
            box-shadow: var(--shadow);
            display: none;
            z-index: 100;
        }
        .global-search .search-results.open {
            display: block;
        }
        .global-search .search-results .result-item {
            padding: 8px 14px;
            font-size: 12px;
            cursor: pointer;
            transition: var(--transition);
            border-bottom: 1px solid var(--card-border);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .global-search .search-results .result-item:last-child {
            border-bottom: none;
        }
        .global-search .search-results .result-item:hover {
            background: var(--bg3);
        }
        .global-search .search-results .result-item .result-icon {
            font-size: 16px;
        }
        .global-search .search-results .result-item .result-label {
            font-weight: 500;
            color: var(--text);
        }
        .global-search .search-results .result-item .result-sub {
            font-size: 10px;
            color: var(--text3);
            margin-left: auto;
        }
        .global-search .search-results .result-empty {
            padding: 12px 14px;
            color: var(--text3);
            font-size: 12px;
            text-align: center;
        }

        /* ─── REFRESH BUTTON ─── */
        .refresh-btn {
            background: var(--card);
            border: 1px solid var(--card-border);
            border-radius: 10px;
            color: var(--text);
            padding: 8px 12px;
            cursor: pointer;
            font-size: 16px;
            backdrop-filter: blur(12px);
            transition: var(--transition);
            font-family: 'Poppins', sans-serif;
        }
        .refresh-btn:hover {
            background: var(--bg3);
            transform: rotate(180deg);
        }
        .refresh-btn:active {
            transform: rotate(360deg) scale(0.9);
        }

        /* fix for user management modal in erp context */
        #userManagementModal .modal-box {
            background: rgba(20, 25, 40, 0.96);
        }
        #userManagementModal .modal-box h2 {
            color: var(--gold);
        }
        #userManagementModal .modal-box label {
            color: rgba(255, 255, 255, 0.5);
        }
        #userManagementModal .modal-box input,
        #userManagementModal .modal-box select {
            background: rgba(255, 255, 255, 0.06);
            color: #fff;
            border-color: rgba(255, 255, 255, 0.1);
        }
        #userManagementModal .modal-box input:focus,
        #userManagementModal .modal-box select:focus {
            border-color: var(--gold);
            box-shadow: 0 0 0 3px rgba(212, 168, 67, 0.15);
        }

        .table-wrap .total-row td {
            background: var(--bg3);
            font-weight: 700;
            border-top: 2px solid var(--gold);
            padding: 10px 14px;
        }
        .table-wrap .total-row td .highlight-total {
            color: var(--gold);
            font-weight: 800;
        }
        .table-wrap .sub-total td {
            background: var(--bg4);
            font-weight: 600;
        }
        .table-wrap .grand-total td {
            background: linear-gradient(135deg, var(--bg3), var(--bg4));
            font-weight: 800;
            font-size: 13px;
            border-top: 3px solid var(--gold);
        }
        .table-wrap .grand-total td .grand {
            color: var(--gold);
            font-weight: 900;
        }
        .cal-stat-row {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
            padding: 12px 16px;
            background: var(--bg3);
            border-radius: var(--radius-sm);
            font-size: 12px;
        }
        .cal-stat-row .stat-item {
            display: flex;
            align-items: center;
            gap: 6px;
        }
        .cal-stat-row .stat-item .stat-label {
            color: var(--text3);
        }
        .cal-stat-row .stat-item .stat-value {
            font-weight: 700;
            color: var(--text);
        }
    </style>
</head>
<body>

    <!-- ════════════════════════════════════════════════════════════════
    TOAST CONTAINER
    ════════════════════════════════════════════════════════════════ -->
    <div class="toast-container" id="toastContainer"></div>

    <!-- ════════════════════════════════════════════════════════════════
    LOGIN SCREEN
    ════════════════════════════════════════════════════════════════ -->
    <div class="login-wrapper" id="loginWrapper">
        <div class="login-bg-circle c1"></div>
        <div class="login-bg-circle c2"></div>

        <div class="login-card" id="loginCard">
            <div class="login-logo" id="loginLogo">☕</div>
            <h1 id="loginStoreTitle">CORE COFFEE ERP PRO</h1>
            <p class="subtitle" id="loginWelcome">Welcome SAIDUR RAHAMAN</p>

            <div class="input-group">
                <label>Username</label>
                <div class="input-box">
                    <input type="text" id="loginUsername" placeholder="Enter Username" autocomplete="username" />
                </div>
            </div>

            <div class="input-group">
                <label>Password</label>
                <div class="input-box">
                    <input type="password" id="loginPassword" placeholder="Enter Password" autocomplete="current-password" />
                    <span class="toggle-pw" onclick="toggleLoginPassword()">👁</span>
                </div>
            </div>

            <div class="login-options">
                <label>
                    <input type="checkbox" id="loginRemember" />
                    Remember Me
                </label>
                <a href="#">Forgot Password?</a>
            </div>

            <button class="login-btn" id="loginBtn" onclick="handleLogin()">
                <span class="btn-text">LOGIN TO SYSTEM</span>
                <span class="spinner"></span>
            </button>

            <div class="login-clock" id="loginClock"></div>
            <div class="login-date" id="loginDate"></div>

            <div class="login-footer">
                <div class="login-version" id="loginVersion">Version 3.0 Enterprise</div>
                <br />
                Powered by <strong>CORE Coffee &amp; Roastery</strong><br />
                Developed by <strong id="loginDeveloper">SAIDUR RAHAMAN</strong><br />
                © 2026 All Rights Reserved
            </div>
        </div>
    </div>

    <!-- ════════════════════════════════════════════════════════════════
    ERP APPLICATION
    ════════════════════════════════════════════════════════════════ -->
    <div class="erp-app" id="erpApp">

        <!-- ─── SIDEBAR ─── -->
        <div class="sidebar" id="sidebar">
            <div class="sidebar-brand">
                <span class="logo" id="sideLogo">☕</span>
                <div>
                    <span class="name" id="sideName">CORE ERP</span>
                    <span class="sub" id="sideSub">Enterprise Pro</span>
                </div>
            </div>
            <nav class="sidebar-nav" id="sidebarNav">
                <div class="group">Command Center</div>
                <button class="item active" data-page="setup"><span class="icon">⚙️</span> Setup</button>
                <button class="item" data-page="dashboard"><span class="icon">📊</span> Dashboard</button>

                <div class="group">Operations</div>
                <button class="item" data-page="daily"><span class="icon">💰</span> Daily Sales</button>
                <button class="item" data-page="products"><span class="icon">🍰</span> Products</button>
                <button class="item" data-page="staff"><span class="icon">👥</span> Staff</button>
                <button class="item" data-page="inventory"><span class="icon">📦</span> Inventory</button>
                <button class="item" data-page="financials"><span class="icon">💰</span> Financials</button>

                <div class="group">Analytics</div>
                <button class="item" data-page="compare"><span class="icon">📈</span> Compare</button>
                <button class="item" data-page="mtd"><span class="icon">📊</span> MTD</button>
                <button class="item" data-page="monthly"><span class="icon">📅</span> Monthly</button>
                <button class="item" data-page="prodsales"><span class="icon">🏆</span> Product Sales</button>

                <div class="group">Intelligence</div>
                <button class="item" data-page="ai"><span class="icon">🧠</span> AI Executive</button>

                <div class="group">Reports</div>
                <button class="item" data-page="reports"><span class="icon">📋</span> Reports</button>
                <button class="item" data-page="exports"><span class="icon">📤</span> Export Hub</button>

                <div class="group">System</div>
                <button class="item" data-page="settings"><span class="icon">⚙️</span> Settings</button>
                <button class="item" data-page="data"><span class="icon">💾</span> Data Management</button>

                <div class="group">Account</div>
                <button class="item" id="logoutSidebarBtn" onclick="handleLogout()"><span class="icon">🚪</span> Logout</button>
            </nav>
            <div class="sidebar-footer">
                <strong id="sideFooterName">SAIDUR RAHAMAN</strong><br />
                <span id="sideFooterStore">CORE Coffee &amp; Roastery</span><br />
                © 2026 Enterprise Edition
            </div>
        </div>

        <!-- ─── SIDEBAR TOGGLE ─── -->
        <button class="sidebar-toggle" id="sidebarToggle">☰</button>

        <!-- ─── FLOATING ACTION BUTTON ─── -->
        <button class="fab" id="fabButton" title="Quick Entry">
            <span class="tooltip">➕ Quick Entry</span>
            <span class="badge-dot"></span>
            <span style="line-height:1;">⚡</span>
        </button>

        <!-- ─── MAIN CONTENT ─── -->
        <div class="main" id="main">

            <!-- TOP BAR -->
            <div class="topbar">
                <div class="left">
                    <h1 id="pageTitle">System Setup</h1>
                    <div class="sub" id="pageSub">Configure your store and business parameters</div>
                </div>
                <div class="right">
                    <span class="role-badge" id="roleBadge">ADMIN</span>
                    <span class="badge"><span class="dot green"></span> Live</span>
                    <span class="badge" id="clockDisplay">🕐 00:00:00</span>
                    <!-- Global Search -->
                    <div class="global-search">
                        <span class="search-icon">🔍</span>
                        <input type="text" id="globalSearchInput" placeholder="Search..." oninput="globalSearch(this.value)" onfocus="this.select()" />
                        <div class="search-results" id="globalSearchResults"></div>
                    </div>
                    <select class="badge" id="currencySelect" style="background:var(--card);border:1px solid var(--card-border);border-radius:20px;padding:6px 14px;font-size:12px;color:var(--text2);backdrop-filter:blur(12px);outline:none;cursor:pointer;" onchange="changeCurrency(this.value)">
                        <option value="SAR"> SAR</option>
                        <option value="USD">$ USD</option>
                        <option value="EUR">€ EUR</option>
                        <option value="GBP">£ GBP</option>
                        <option value="AED">د.إ AED</option>
                    </select>
                    <div class="style-switcher" id="styleSwitcher">
                        <button class="style-btn active" data-style="standard" title="Standard View">📐 Std</button>
                        <button class="style-btn" data-style="presentation" title="Presentation Mode">📊 Pres</button>
                        <button class="style-btn" data-style="compact" title="Compact View">📋 Comp</button>
                    </div>
                    <button class="refresh-btn" id="refreshBtn" onclick="refreshApp()" title="Refresh Data">🔄</button>
                    <button class="theme-toggle" id="themeToggle" title="Toggle Theme">🌓</button>
                    <button class="theme-toggle" onclick="openCustomizationModal()" title="Customize">🎨</button>
                    <button class="theme-toggle" onclick="openUserManagementModal()" title="User Management" style="background:var(--card);border:1px solid var(--card-border);border-radius:10px;color:var(--text);padding:8px 12px;cursor:pointer;font-size:16px;backdrop-filter:blur(12px);transition:var(--transition);">👥</button>
                    <button class="theme-toggle" onclick="handleLogout()" title="Logout" style="background:var(--card);border:1px solid var(--card-border);border-radius:10px;color:var(--red);padding:8px 12px;cursor:pointer;font-size:16px;backdrop-filter:blur(12px);transition:var(--transition);">🚪</button>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: SETUP -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page active" id="page-setup">
                <div class="card">
                    <div class="flex-between"><div class="title"><span class="icon">⚙️</span> Store Configuration</div><button class="btn btn-gold" onclick="saveSetup()">💾 Save Settings</button></div>
                    <div class="form-row">
                        <div class="form-group"><label>Store Name</label><input class="form-control iy" id="setName" value="CORE Coffee & Roastery" /></div>
                        <div class="form-group"><label>Store Code</label><input class="form-control iy" id="setCode" value="CORE-001" /></div>
                        <div class="form-group"><label>Month</label><select class="form-control iy" id="setMonth"><option value="1">January</option><option value="2">February</option><option value="3">March</option><option value="4">April</option><option value="5">May</option><option value="6">June</option><option value="7">July</option><option value="8" selected>August</option><option value="9">September</option><option value="10">October</option><option value="11">November</option><option value="12">December</option></select></div>
                        <div class="form-group"><label>Year</label><input class="form-control iy" type="number" id="setYear" value="2026" /></div>
                        <div class="form-group"><label>Monthly Target (SAR)</label><input class="form-control iy" type="number" id="setTarget" value="85000" /></div>
                        <div class="form-group"><label>Tax Rate (%)</label><input class="form-control iy" type="number" step="0.1" id="setTax" value="0" /></div>
                        <div class="form-group"><label>Service Charge (%)</label><input class="form-control iy" type="number" step="0.1" id="setSvc" value="0" /></div>
                        <div class="form-group"><label>Operating Hours</label><input class="form-control iy" id="setHrs" value="06:00 - 01:00" /></div>
                        <div class="form-group"><label>Peak Hours</label><input class="form-control iy" id="setPeak" value="08:00 - 11:00, 18:00 - 21:00" /></div>
                        <div class="form-group"><label>Target Avg Check (SAR)</label><input class="form-control iy" type="number" id="setAvg" value="24" /></div>
                        <div class="form-group"><label>Target Labor %</label><input class="form-control iy" type="number" step="0.1" id="setLabTgt" value="30" /></div>
                    </div>
                    <div style="margin-top:18px;padding:16px;background:var(--bg3);border-radius:var(--radius-sm)">
                        <h4 style="margin-bottom:10px;color:var(--gold);">📋 How to Use — ONLY Yellow Cells Are Manual</h4>
                        <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:10px;font-size:12px;line-height:1.6">
                            <div><strong style="color:var(--gold);">STEP 1:</strong> Setup above: store name, target, month.</div>
                            <div><strong style="color:var(--gold);">STEP 2:</strong> <strong>Daily Sales</strong> → Enter ONLY yellow: Sales, Guests, Delivery, Core App. Dine-In auto-calculates!</div>
                            <div><strong style="color:var(--gold);">STEP 3:</strong> <strong>Products</strong> → Add items. Sold auto-calculates from Daily Products qty.</div>
                            <div><strong style="color:var(--gold);">STEP 4:</strong> <strong>Staff</strong> → Edit hours. Pay auto-calculates.</div>
                            <div><strong style="color:var(--gold);">STEP 5:</strong> <strong>Financials</strong> → Edit Rent/Marketing/Supplies only. P&L auto-calculates.</div>
                        </div>
                        <div style="margin-top:12px;display:flex;gap:14px;flex-wrap:wrap;font-size:11px">
                            <span>🟡 <strong>YELLOW</strong> = Manual Input</span>
                            <span>🔵 <strong>BLUE</strong> = Auto-Calculated</span>
                            <span>🟢 <strong>GREEN</strong> = Last Month Data</span>
                            <span>🟠 <strong>ORANGE</strong> = Last Year Data</span>
                        </div>
                    </div>
                    <div style="margin-top:16px;display:flex;gap:8px;flex-wrap:wrap">
                        <button class="btn btn-green" onclick="exportFullData()">📤 Export JSON</button>
                        <button class="btn btn-gold" onclick="openReportGenerator()">📄 Generate Report</button>
                        <button class="btn btn-blue" onclick="openExportModal()">📤 Export Report</button>
                        <button class="btn btn-outline" onclick="document.getElementById('importFile').click()">📥 Import JSON</button>
                        <input type="file" id="importFile" style="display:none" accept=".json" onchange="importData(event)" />
                        <button class="btn btn-outline" onclick="openImportModal()">📥 Import LM/LY</button>
                        <button class="btn btn-outline" onclick="loadDemo()">🎲 Load Demo</button>
                        <button class="btn btn-red" onclick="resetAll()">🗑️ Reset All</button>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: DASHBOARD -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-dashboard">
                <div class="kpi-grid" id="widget-kpis">
                    <div class="kpi-card"><div class="label">💰 MTD Sales</div><div class="value" id="kd-sales">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">📊 Achieve %</div><div class="value" id="kd-ach">0%</div><div class="bar"><div class="fill gold" id="kd-achb" style="width:0%"></div></div></div>
                    <div class="kpi-card"><div class="label">👥 MTD Guests</div><div class="value" id="kd-gst">0</div></div>
                    <div class="kpi-card"><div class="label">🎯 Remaining Target</div><div class="value" id="kd-rem">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">📈 Need/Day</div><div class="value" id="kd-need">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">📦 Alerts</div><div class="value" id="kd-alr">0</div></div>
                </div>

                <!-- World Clock Widget -->
                <div id="widget-clock">
                    <div class="card">
                        <div class="title"><span class="icon">🕐</span> World Clock <span style="font-size:10px;font-weight:400;color:var(--text3);" id="clockRefreshTime"></span></div>
                        <div class="world-clock-grid" id="worldClockGrid"></div>
                    </div>
                </div>

                <!-- AI Intelligence -->
                <div id="widget-ai">
                    <div class="card">
                        <div class="title"><span class="icon">🧠</span> AI Executive Intelligence</div>
                        <div class="grid-3">
                            <div class="ai-card">
                                <div class="head">📊 Health Score</div>
                                <div style="font-size:32px;font-weight:800" id="aiHealth">85/100</div>
                                <div class="text-muted" id="aiHealthDesc">Store performance is strong</div>
                            </div>
                            <div class="ai-card">
                                <div class="head">📈 Performance</div>
                                <div style="font-size:32px;font-weight:800" id="aiPerf">92/100</div>
                                <div class="text-muted" id="aiPerfDesc">Sales velocity above forecast</div>
                            </div>
                            <div class="ai-card">
                                <div class="head">💡 Recommendations</div>
                                <div id="aiRecs" style="font-size:13px;line-height:1.8">• No recommendations at this time</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="widget-charts">
                    <div class="grid-2">
                        <div class="card"><div class="title"><span class="icon">📊</span> Sales Trend — Current vs Budget vs LM</div><div class="chart-wrap tall"><canvas id="chart-trend"></canvas></div></div>
                        <div class="card"><div class="title"><span class="icon">📈</span> Current vs LM Bar</div><div class="chart-wrap tall"><canvas id="chart-bar"></canvas></div></div>
                    </div>
                    <div class="grid-2">
                        <div class="card"><div class="title"><span class="icon">📈</span> Current vs LY Bar</div><div class="chart-wrap tall"><canvas id="chart-lybar"></canvas></div></div>
                        <div class="card"><div class="title"><span class="icon">📊</span> Monthly Trend vs LY</div><div class="chart-wrap tall"><canvas id="chart-lytrend"></canvas></div></div>
                    </div>
                </div>

                <div id="widget-cat-charts">
                    <div class="grid-2">
                        <div class="card"><div class="title"><span class="icon">📦</span> Sales Channel Mix</div><div class="chart-wrap"><canvas id="chart-pie"></canvas></div></div>
                        <div class="card"><div class="title"><span class="icon">🏆</span> Top 5 Products</div><div class="cb"><div class="table-wrap"><table><thead><tr><th>Rank</th><th>Product</th><th>Units</th><th>Revenue</th><th>Margin</th></tr></thead><tbody id="tb-dtop5"></tbody></table></div></div></div>
                    </div>
                </div>

                <div id="widget-bottom-charts">
                    <div class="grid-2">
                        <div class="card"><div class="title"><span class="icon">📊</span> Current vs Last Month</div><div class="cb" id="kd-vlm"></div></div>
                        <div class="card"><div class="title"><span class="icon">📈</span> Current vs Last Year</div><div class="cb" id="kd-vly"></div></div>
                    </div>
                </div>

                <div class="card"><div class="title"><span class="icon">📅</span> Weekly Performance Snapshot</div><div class="table-wrap"><table><thead><tr><th>Week</th><th>Current</th><th>vs LM</th><th>vs LY</th><th>Status</th></tr></thead><tbody id="tb-dwk"></tbody></table></div></div>
                <div class="card"><div class="title"><span class="icon">🔮</span> Forecast & Action Items</div><div class="cb" id="kd-fc"></div></div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: DAILY SALES (ENHANCED with LM/LY Avg Check + Filters) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-daily">
                <div class="flex-between mb-2">
                    <h2 style="font-size:18px;font-weight:700;">📊 Daily Sales Input — <span id="dailyPeriodLabel">August 2026</span></h2>
                    <div class="flex">
                        <button class="btn btn-gold btn-sm" onclick="openSalesModal()">➕ Quick Entry</button>
                        <button class="btn btn-outline btn-sm" onclick="clearDaily()">🧹 Clear Current</button>
                        <button class="btn btn-outline btn-sm" onclick="openImportModal()">📥 Import LM/LY</button>
                    </div>
                </div>

                <!-- Filter Bar -->
                <div class="filter-bar" id="dailyFilterBar">
                    <div class="filter-group">
                        <label>📅 From</label>
                        <input type="number" id="dailyFilterFrom" placeholder="Day" min="1" max="31" style="width:70px;" onchange="applyDailyFilters()" />
                    </div>
                    <div class="filter-group">
                        <label>To</label>
                        <input type="number" id="dailyFilterTo" placeholder="Day" min="1" max="31" style="width:70px;" onchange="applyDailyFilters()" />
                    </div>
                    <div class="filter-group">
                        <label>🔍 Notes</label>
                        <input type="text" id="dailyFilterNotes" placeholder="Search notes..." oninput="applyDailyFilters()" />
                        <button class="clear-btn" onclick="document.getElementById('dailyFilterNotes').value='';applyDailyFilters();" title="Clear">✕</button>
                    </div>
                    <div class="filter-group">
                        <label>📊 Status</label>
                        <select id="dailyFilterStatus" onchange="applyDailyFilters()">
                            <option value="">All</option>
                            <option value="exceed">✅ Exceed</option>
                            <option value="close">⚠️ Close</option>
                            <option value="behind">🔴 Behind</option>
                            <option value="zero">⭕ No Sales</option>
                        </select>
                    </div>
                    <div class="filter-count" id="dailyFilterCount">Showing <strong>0</strong> days</div>
                </div>

                <div class="card">
                    <div class="title"><span class="icon">📋</span> Daily Sales Log — Now with LM/LY Avg Check</div>
                    <div style="font-size:11px;color:var(--text3);margin-bottom:10px;">
                        🟡 <strong>Yellow</strong> = Type here | 🔵 <strong>Blue</strong> = Auto | 🟢 Green = Last Month | 🟠 Orange = Last Year | 💜 Purple = Avg Check
                    </div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr>
                                    <th>Day</th><th>Date</th><th>Budget</th>
                                    <th style="background:rgba(243,156,18,0.2);color:var(--text)">Net Sales 🟡</th>
                                    <th style="background:rgba(243,156,18,0.2);color:var(--text)">Guests 🟡</th>
                                    <th style="background:rgba(243,156,18,0.2);color:var(--text)">Delivery 🟡</th>
                                    <th style="background:rgba(243,156,18,0.2);color:var(--text)">Core App 🟡</th>
                                    <th style="background:rgba(58,123,213,0.2);color:var(--text)">Dine-In 🔵</th>
                                    <th style="background:rgba(58,123,213,0.2);color:var(--text)">Variance 🔵</th>
                                    <th style="background:rgba(58,123,213,0.2);color:var(--text)">Achieve% 🔵</th>
                                    <th style="background:rgba(58,123,213,0.2);color:var(--text)">Avg Check 🔵</th>
                                    <th>Notes</th>
                                    <th style="background:rgba(46,204,113,0.15);color:var(--text)">LM Sales 🟢</th>
                                    <th style="background:rgba(46,204,113,0.15);color:var(--text)">LM Guests 🟢</th>
                                    <th style="background:rgba(155,89,182,0.15);color:var(--text)">LM Avg Check 💜</th>
                                    <th style="background:rgba(243,156,18,0.15);color:var(--text)">LY Sales 🟠</th>
                                    <th style="background:rgba(243,156,18,0.15);color:var(--text)">LY Guests 🟠</th>
                                    <th style="background:rgba(155,89,182,0.15);color:var(--text)">LY Avg Check 💜</th>
                                </tr></thead>
                            <tbody id="tb-daily"></tbody>
                        </table>
                    </div>
                </div>
                <div class="card">
                    <div class="title"><span class="icon">📦</span> Product Quantity Sold — Units Per Day</div>
                    <div class="table-wrap" style="max-height:400px;overflow-y:auto;">
                        <table id="tbl-dprod"><thead id="th-dprod"></thead><tbody id="tb-dprod"></tbody></table>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: PRODUCTS (already has search) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-products">
                <div class="kpi-grid">
                    <div class="kpi-card"><div class="label">Total Products</div><div class="value" id="kp-count">0</div></div>
                    <div class="kpi-card"><div class="label">Categories</div><div class="value" id="kp-cats">0</div></div>
                    <div class="kpi-card"><div class="label">Avg Margin</div><div class="value" id="kp-avgmar">0%</div></div>
                    <div class="kpi-card"><div class="label">Need Reorder</div><div class="value" id="kp-reord">0</div></div>
                </div>
                <div class="card">
                    <div class="flex-between"><div class="title"><span class="icon">🍰</span> Product Catalog</div>
                        <div class="flex">
                            <button class="btn btn-gold btn-sm" onclick="openProdModal()">➕ Add Product</button>
                            <button class="btn btn-outline btn-sm" onclick="openCategoryModal()">🏷️ Categories</button>
                        </div>
                    </div>
                    <div class="flex mb-2">
                        <div class="form-group" style="flex:1;min-width:160px;margin:0;"><input class="form-control" id="kp-search" placeholder="Search products..." oninput="renderProducts()" /></div>
                        <div class="form-group" style="min-width:140px;margin:0;"><select class="form-control" id="kp-fcat" onchange="renderProducts()"><option value="">All Categories</option></select></div>
                    </div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr><th>Code</th><th>Name</th><th>Category</th><th>Cost🟡</th><th>Price🟡</th><th>Margin%🔵</th><th>Open🟡</th><th>Recv🟡</th><th>Sold🔵</th><th>Closing🔵</th><th>Reorder🟡</th><th>Status🔵</th><th>Revenue🔵</th><th>COGS🔵</th><th>Profit🔵</th><th>Actions</th></tr></thead>
                            <tbody id="tb-prod"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: STAFF (with Search & Filter) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-staff">
                <div class="kpi-grid">
                    <div class="kpi-card"><div class="label">Total Staff</div><div class="value" id="ks-count">0</div></div>
                    <div class="kpi-card"><div class="label">Labor Cost %</div><div class="value" id="ks-labp">0%</div></div>
                    <div class="kpi-card"><div class="label">Total Payroll</div><div class="value" id="ks-pay">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">Target Labor %</div><div class="value" id="ks-ltgt">30%</div></div>
                </div>
                <div class="card">
                    <div class="flex-between"><div class="title"><span class="icon">👥</span> Staff Management</div><button class="btn btn-gold btn-sm" onclick="openStaffModal()">➕ Add Employee</button></div>
                    <!-- Filter Bar -->
                    <div class="filter-bar">
                        <div class="filter-group">
                            <label>🔍 Name</label>
                            <input type="text" id="staffFilterName" placeholder="Search name..." oninput="renderStaff()" />
                            <button class="clear-btn" onclick="document.getElementById('staffFilterName').value='';renderStaff();" title="Clear">✕</button>
                        </div>
                        <div class="filter-group">
                            <label>🎯 Role</label>
                            <select id="staffFilterRole" onchange="renderStaff()">
                                <option value="">All Roles</option>
                                <option value="Barista">Barista</option>
                                <option value="Supervisor">Supervisor</option>
                                <option value="Manager">Manager</option>
                                <option value="Cleaner">Cleaner</option>
                                <option value="Cashier">Cashier</option>
                                <option value="Chef">Chef</option>
                            </select>
                        </div>
                        <div class="filter-group">
                            <label>📊 Status</label>
                            <select id="staffFilterStatus" onchange="renderStaff()">
                                <option value="">All</option>
                                <option value="Active">Active</option>
                                <option value="TNSFR">TNSFR</option>
                                <option value="Leave">Leave</option>
                                <option value="Inactive">Inactive</option>
                            </select>
                        </div>
                        <div class="filter-count" id="staffFilterCount">Showing <strong>0</strong> employees</div>
                    </div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr><th>ID</th><th>Name</th><th>Role</th><th>Rate/Hr🟡</th><th>Joined</th><th>Status</th><th>MTD Hrs🟡</th><th>Base Pay🔵</th><th>OT Hrs🟡</th><th>OT Pay🔵</th><th>Total Pay🔵</th><th>Labor%🔵</th><th>Rating</th><th>Actions</th></tr></thead>
                            <tbody id="tb-staff"></tbody>
                        </table>
                    </div>
                    <div style="margin-top:16px;padding:14px;background:var(--bg3);border-radius:var(--radius-sm)">
                        <h4 style="margin-bottom:8px;">📊 Labor Cost Summary (ALL AUTO)</h4>
                        <div class="grid-4" style="font-size:12px">
                            <div><strong>Total Labor Cost:</strong> <span id="ls-total" style="font-weight:700;">﷼ 0.00</span></div>
                            <div><strong>Labor % of Sales:</strong> <span id="ls-pct" style="font-weight:700;">0%</span></div>
                            <div><strong>Avg Hours/Emp:</strong> <span id="ls-avgh" style="font-weight:700;">0</span></div>
                            <div><strong>Avg Hourly Rate:</strong> <span id="ls-avgr" style="font-weight:700;">﷼ 0.00</span></div>
                            <div><strong>Total OT Cost:</strong> <span id="ls-ot" style="font-weight:700;">﷼ 0.00</span></div>
                            <div><strong>Target Labor %:</strong> <span id="ls-tgt" style="font-weight:700;">30%</span></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: INVENTORY (with Search & Filter) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-inventory">
                <div class="kpi-grid">
                    <div class="kpi-card"><div class="label">Total Stock Value</div><div class="value" id="ki-val">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">Need Reorder</div><div class="value" id="ki-reo">0</div></div>
                    <div class="kpi-card"><div class="label">Items OK</div><div class="value" id="ki-ok">0</div></div>
                    <div class="kpi-card"><div class="label">Avg Days Stock</div><div class="value" id="ki-days">0</div></div>
                </div>
                <div class="card">
                    <div class="title"><span class="icon">📦</span> Inventory Management (ALL AUTO)</div>
                    <!-- Filter Bar -->
                    <div class="filter-bar">
                        <div class="filter-group">
                            <label>🔍 Product</label>
                            <input type="text" id="invFilterName" placeholder="Search product..." oninput="renderInventory()" />
                            <button class="clear-btn" onclick="document.getElementById('invFilterName').value='';renderInventory();" title="Clear">✕</button>
                        </div>
                        <div class="filter-group">
                            <label>🏷️ Category</label>
                            <select id="invFilterCat" onchange="renderInventory()">
                                <option value="">All Categories</option>
                            </select>
                        </div>
                        <div class="filter-group">
                            <label>📊 Status</label>
                            <select id="invFilterStatus" onchange="renderInventory()">
                                <option value="">All</option>
                                <option value="low">🔴 LOW</option>
                                <option value="ok">🟢 OK</option>
                            </select>
                        </div>
                        <div class="filter-count" id="invFilterCount">Showing <strong>0</strong> items</div>
                    </div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr><th>Code</th><th>Product</th><th>Category</th><th>Unit Cost🟡</th><th>Unit Price🟡</th><th>Margin🔵</th><th>Open🟡</th><th>Received🟡</th><th>Sold🔵</th><th>Closing🔵</th><th>Reorder🟡</th><th>Status🔵</th><th>Value🔵</th><th>Reorder Qty🔵</th><th>Days Left🔵</th></tr></thead>
                            <tbody id="tb-inv"></tbody>
                        </table>
                    </div>
                    <div style="margin-top:14px;display:flex;gap:14px;flex-wrap:wrap;font-size:12px">
                        <div><strong>Total Stock Value:</strong> <span id="kis-val">﷼ 0.00</span></div>
                        <div><strong>Items Needing Reorder:</strong> <span id="kis-reo">0</span></div>
                        <div><strong>Items OK:</strong> <span id="kis-ok">0</span></div>
                        <div><strong>Avg Days of Stock:</strong> <span id="kis-days">0</span></div>
                        <div><strong>Total Reorder Value:</strong> <span id="kis-rval">﷼ 0.00</span></div>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: FINANCIALS -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-financials">
                <div class="card">
                    <div class="title"><span class="icon">💰</span> Profit & Loss Statement — EVERYTHING AUTO EXCEPT OpEx</div>
                    <div class="grid-2">
                        <div>
                            <div style="background:var(--bg3);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--gold);">💰 REVENUE (AUTO)</h4>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed var(--card-border);"><span>Gross Sales (MTD)</span><strong id="f-gross">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed var(--card-border);"><span>+ Service Charge</span><strong id="f-svc">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:15px;font-weight:700;color:var(--green);"><span>= TOTAL REVENUE</span><span id="f-rev">﷼ 0.00</span></div>
                            </div>
                            <div style="background:rgba(231,76,60,0.08);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--red);">📦 COGS (AUTO FROM PRODUCTS)</h4>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(231,76,60,0.2);"><span>Food COGS</span><strong id="f-fcogs">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(231,76,60,0.2);"><span>Dessert COGS</span><strong id="f-dcogs">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(231,76,60,0.2);"><span>Promo COGS</span><strong id="f-pcogs">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(231,76,60,0.2);"><span>CUPS COGS</span><strong id="f-ccogs">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:15px;font-weight:700;color:var(--red);"><span>= TOTAL COGS</span><span id="f-tcogs">﷼ 0.00</span></div>
                            </div>
                            <div style="background:rgba(46,204,113,0.08);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--green);">📊 GROSS PROFIT (AUTO)</h4>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:17px;font-weight:800;"><span>Gross Profit</span><span id="f-gp">﷼ 0.00</span></div>
                            </div>
                        </div>
                        <div>
                            <div style="background:rgba(243,156,18,0.08);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--orange);">💼 OPERATING EXPENSES (EDITABLE)</h4>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(243,156,18,0.2);"><span>Labor Cost (AUTO)</span><strong id="f-lab">﷼ 0.00</strong></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(243,156,18,0.2);"><span>Rent & Utilities 🟡</span><input type="number" id="f-rent" class="form-control iy" style="width:100px;text-align:right;padding:4px 8px;" value="4000" onchange="setFin('rent',this.value)" /></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(243,156,18,0.2);"><span>Marketing 🟡</span><input type="number" id="f-mkt" class="form-control iy" style="width:100px;text-align:right;padding:4px 8px;" value="0" onchange="setFin('mkt',this.value)" /></div>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(243,156,18,0.2);"><span>Supplies & Misc 🟡</span><input type="number" id="f-sup" class="form-control iy" style="width:100px;text-align:right;padding:4px 8px;" value="2000" onchange="setFin('sup',this.value)" /></div>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:15px;font-weight:700;color:var(--orange);"><span>= TOTAL OpEx</span><span id="f-tx">﷼ 0.00</span></div>
                            </div>
                            <div style="background:rgba(58,123,213,0.08);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--blue);">📈 OPERATING PROFIT (EBIT) (AUTO)</h4>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:17px;font-weight:800;"><span>EBIT</span><span id="f-ebit">﷼ 0.00</span></div>
                            </div>
                            <div style="background:rgba(155,89,182,0.08);padding:16px;border-radius:var(--radius-sm);margin-bottom:14px;">
                                <h4 style="margin-bottom:10px;color:var(--purple);">💸 TAXES (AUTO)</h4>
                                <div style="display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px dashed rgba(155,89,182,0.2);"><span>Tax (5%)</span><strong id="f-tax">﷼ 0.00</strong></div>
                            </div>
                            <div style="background:linear-gradient(135deg,var(--gold3),var(--gold));padding:20px;border-radius:var(--radius-sm);color:#0b0e14;">
                                <h4 style="margin-bottom:10px;">🏆 NET PROFIT (AUTO)</h4>
                                <div style="display:flex;justify-content:space-between;padding:8px 0;font-size:22px;font-weight:800;"><span>Net Profit</span><span id="f-net">﷼ 0.00</span></div>
                            </div>
                        </div>
                    </div>
                    <div style="margin-top:16px;padding:16px;background:var(--bg3);border-radius:var(--radius-sm)">
                        <h4 style="margin-bottom:10px;">📊 Key Financial Ratios (ALL AUTO)</h4>
                        <div class="grid-4" style="font-size:12px">
                            <div><strong>Gross Margin:</strong> <span id="f-gpm">0%</span></div>
                            <div><strong>Operating Margin:</strong> <span id="f-opm">0%</span></div>
                            <div><strong>Net Margin:</strong> <span id="f-npm">0%</span></div>
                            <div><strong>COGS % Rev:</strong> <span id="f-cp">0%</span></div>
                            <div><strong>Labor % Rev:</strong> <span id="f-lp">0%</span></div>
                            <div><strong>OpEx % Rev:</strong> <span id="f-op">0%</span></div>
                            <div><strong>Break-Even:</strong> <span id="f-be">﷼ 0.00</span></div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: COMPARE -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-compare">
                <div class="card">
                    <div class="title"><span class="icon">📈</span> Daily Comparison — Current vs Last Month vs Last Year (ALL AUTO)</div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr>
                                    <th>Day</th><th>Date</th><th>Curr Sales</th><th>LM Sales</th><th>Sales Δ</th><th>Sales %</th>
                                    <th>Curr Guests</th><th>LM Guests</th><th>Guest Δ</th><th>Guest %</th>
                                    <th>Curr AvgCk</th><th>LM AvgCk</th><th>AvgCk Δ</th>
                                    <th>LY Sales</th><th>LY Guests</th><th>LY AvgCk</th><th>vs LY Δ</th><th>vs LY %</th>
                                    <th>Trend</th><th>vs Budget</th><th>Achieve%</th><th>Status</th>
                                </tr></thead>
                            <tbody id="tb-comp"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: MTD (ENHANCED) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-mtd">
                <div class="kpi-grid">
                    <div class="kpi-card"><div class="label">MTD Sales</div><div class="value" id="km-sales">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">MTD Budget</div><div class="value" id="km-bud">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">Variance</div><div class="value" id="km-var">﷼ 0.00</div><div class="change neutral" id="kmv-ch">0%</div></div>
                    <div class="kpi-card"><div class="label">Achievement %</div><div class="value" id="km-ach">0%</div><div class="bar"><div class="fill gold" id="km-achb" style="width:0%"></div></div></div>
                    <div class="kpi-card"><div class="label">MTD Guests</div><div class="value" id="km-gst">0</div></div>
                    <div class="kpi-card"><div class="label">Avg Check</div><div class="value" id="km-avg">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">Remaining Target</div><div class="value" id="km-rem">﷼ 0.00</div></div>
                    <div class="kpi-card"><div class="label">Required Daily</div><div class="value" id="km-req">﷼ 0.00</div></div>
                </div>

                <!-- Enhanced MTD Metrics -->
                <div class="mtd-metric-grid">
                    <div class="mtd-metric highlight"><div class="mtd-label">📈 MTD vs LM</div><div class="mtd-value" id="km-vslm">0%</div><div class="mtd-change" id="km-vslm-ch">—</div></div>
                    <div class="mtd-metric"><div class="mtd-label">📊 MTD vs LY</div><div class="mtd-value" id="km-vsly">0%</div><div class="mtd-change" id="km-vsly-ch">—</div></div>
                    <div class="mtd-metric"><div class="mtd-label">👥 Avg Guests/Day</div><div class="mtd-value" id="km-avgday">0</div></div>
                    <div class="mtd-metric"><div class="mtd-label">💰 Avg Daily Sales</div><div class="mtd-value" id="km-avgdaily">﷼ 0.00</div></div>
                    <div class="mtd-metric"><div class="mtd-label">📦 Channel Mix</div><div class="mtd-value" style="font-size:14px;" id="km-chmix">D:0% A:0% I:0%</div></div>
                    <div class="mtd-metric"><div class="mtd-label">📊 Projected EOM</div><div class="mtd-value" id="km-proj">﷼ 0.00</div></div>
                </div>

                <div class="grid-2">
                    <div class="card"><div class="title"><span class="icon">📦</span> Channel Breakdown</div><div class="cb"><div id="km-chdiv"></div><div class="chart-wrap"><canvas id="ch-chart"></canvas></div></div></div>
                    <div class="card"><div class="title"><span class="icon">📈</span> Comparison Metrics</div><div class="cb" id="km-compdiv"></div></div>
                </div>
                <div class="card">
                    <div class="title"><span class="icon">📅</span> Weekly Sales Tracking</div>
                    <div class="table-wrap"><table><thead><tr><th>Week</th><th>Current Sales</th><th>LM Sales</th><th>vs LM %</th><th>LY Sales</th><th>vs LY %</th><th>Status</th></tr></thead><tbody id="tb-week"></tbody></table></div>
                </div>
                <div class="card">
                    <div class="title"><span class="icon">📊</span> MTD Performance Summary</div>
                    <div id="mtd-summary" style="font-size:13px;line-height:2;padding:12px;background:var(--bg3);border-radius:var(--radius-sm);"></div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: MONTHLY (ENHANCED Calendar + Full Table with Totals) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-monthly">
                <div class="card">
                    <div class="title"><span class="icon">📅</span> Monthly Calendar View — <span id="calMonthLabel">August 2026</span></div>
                    <div class="cal-header">
                        <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
                    </div>
                    <div class="cal-grid" id="cal-grid"></div>
                    <div class="cal-stat-row" id="calStats">
                        <div class="stat-item"><span class="stat-label">📊 Month Total:</span><span class="stat-value" id="calTotalSales">﷼ 0.00</span></div>
                        <div class="stat-item"><span class="stat-label">👥 Total Guests:</span><span class="stat-value" id="calTotalGuests">0</span></div>
                        <div class="stat-item"><span class="stat-label">📈 Avg Daily:</span><span class="stat-value" id="calAvgDaily">﷼ 0.00</span></div>
                        <div class="stat-item"><span class="stat-label">🎯 Achievement:</span><span class="stat-value" id="calAchieve">0%</span></div>
                        <div class="stat-item"><span class="stat-label">📊 Best Day:</span><span class="stat-value" id="calBestDay">-</span></div>
                        <div class="stat-item"><span class="stat-label">📉 Worst Day:</span><span class="stat-value" id="calWorstDay">-</span></div>
                    </div>
                </div>
                <div class="card">
                    <div class="title"><span class="icon">📊</span> Monthly Table View — Full Breakdown with Totals</div>
                    <div class="table-wrap">
                        <table>
                            <thead><tr>
                                    <th>Day</th><th>Date</th><th>Budget</th><th>Sales</th><th>Variance</th><th>Achieve%</th>
                                    <th>Guests</th><th>AvgCk</th><th>Trend</th><th>Channel Mix</th>
                                    <th>LM Sales</th><th>vs LM Δ</th><th>vs LM %</th>
                                    <th>LY Sales</th><th>vs LY Δ</th><th>vs LY %</th>
                                </tr></thead>
                            <tbody id="tb-mon"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: PRODUCT SALES -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-prodsales">
                <div class="card"><div class="title"><span class="icon">🏆</span> Product Performance Ranking (AUTO-RANKED)</div>
                    <div class="table-wrap"><table><thead><tr><th>Rank</th><th>Code</th><th>Product</th><th>Category</th><th>Units🔵</th><th>Revenue🔵</th><th>COGS🔵</th><th>Profit🔵</th><th>Margin%🔵</th><th>Share%🔵</th><th>Avg/Day🔵</th><th>Stock🔵</th></tr></thead><tbody id="tb-prank"></tbody></table></div>
                </div>
                <div class="grid-2">
                    <div class="card"><div class="title"><span class="icon">📊</span> Category Performance</div><div class="table-wrap"><table><thead><tr><th>Category</th><th>Items</th><th>Units Sold🔵</th><th>Revenue🔵</th><th>COGS🔵</th><th>Gross Profit🔵</th><th>Avg Margin🔵</th><th>Share%🔵</th></tr></thead><tbody id="tb-cat"></tbody></table></div></div>
                    <div class="card"><div class="title"><span class="icon">📈</span> Top Products Chart</div><div class="chart-wrap"><canvas id="chart-top5"></canvas></div></div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: AI EXECUTIVE -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-ai">
                <div class="card">
                    <div class="title"><span class="icon">🧠</span> AI Executive Center</div>
                    <div class="ai-card"><div class="head">📋 Daily Executive Summary</div><div class="body" id="aiDailySummary">Loading...</div></div>
                    <div class="ai-card"><div class="head">📊 Weekly Executive Summary</div><div class="body" id="aiWeeklySummary">Loading...</div></div>
                    <div class="ai-card"><div class="head">📈 Monthly Executive Summary</div><div class="body" id="aiMonthlySummary">Loading...</div></div>
                    <div class="grid-3">
                        <div class="card"><div class="title">📊 Sales Forecast</div><div id="aiSalesForecast" class="text-muted text-sm">Calculating...</div></div>
                        <div class="card"><div class="title">📦 Inventory Prediction</div><div id="aiInventoryPrediction" class="text-muted text-sm">Calculating...</div></div>
                        <div class="card"><div class="title">⚠️ Risk Alerts</div><div id="aiRiskAlerts" class="text-muted text-sm">No risks detected.</div></div>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: REPORTS -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-reports">
                <div class="card">
                    <div class="flex-between"><div class="title"><span class="icon">📋</span> Monthly Performance Report <span style="font-size:10px;font-weight:400;color:var(--text3);">(auto-updates)</span></div>
                        <div class="flex">
                            <button class="btn btn-gold btn-sm" onclick="openReportGenerator()">📄 Generate Report</button>
                            <div class="export-dropdown">
                                <button class="btn btn-blue btn-sm" onclick="toggleExportMenu(event, this)">📤 Export ▾</button>
                                <div class="dropdown-menu">
                                    <button onclick="exportReport('pdf')"><span class="icon">📕</span> PDF</button>
                                    <button onclick="exportReport('csv')"><span class="icon">📄</span> CSV</button>
                                    <button onclick="exportReport('excel')"><span class="icon">📊</span> Excel</button>
                                    <button onclick="exportReport('json')"><span class="icon">📋</span> JSON</button>
                                    <button onclick="window.print()"><span class="icon">🖨️</span> Print</button>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="cb">
                        <div class="kpi-grid">
                            <div class="kpi-card info"><div class="label">Report Period</div><div class="value" id="rp-period" style="font-size:16px;">-</div></div>
                            <div class="kpi-card ok"><div class="label">Total Sales</div><div class="value" id="rp-sales">﷼ 0.00</div></div>
                            <div class="kpi-card"><div class="label">Total Guests</div><div class="value" id="rp-guests">0</div></div>
                            <div class="kpi-card warn"><div class="label">vs Budget</div><div class="value" id="rp-var">﷼ 0.00</div><div class="change neutral" id="rpv-ch">0%</div></div>
                            <div class="kpi-card ok"><div class="label">Net Profit</div><div class="value" id="rp-net">﷼ 0.00</div></div>
                            <div class="kpi-card info"><div class="label">Labor %</div><div class="value" id="rp-lab">0%</div></div>
                        </div>

                        <div class="grid-2">
                            <div class="card" style="margin-bottom:0;padding:16px;">
                                <div class="title" style="font-size:11px;">📊 Weekly Breakdown</div>
                                <div class="table-wrap"><table><thead><tr><th>Week</th><th>Sales</th><th>Budget</th><th>Variance</th><th>Achieve%</th><th>Guests</th><th>Avg Check</th><th>Status</th></tr></thead><tbody id="tb-rweek"></tbody></table></div>
                            </div>
                            <div class="card" style="margin-bottom:0;padding:16px;">
                                <div class="title" style="font-size:11px;">📈 Channel Performance</div>
                                <div class="table-wrap"><table><thead><tr><th>Channel</th><th>Sales</th><th>Share%</th><th>vs LM</th><th>vs LY</th></tr></thead><tbody id="tb-rchan"></tbody></table></div>
                            </div>
                        </div>

                        <div style="margin-top:18px;padding:16px;background:var(--bg3);border-radius:var(--radius-sm)">
                            <h4 style="margin-bottom:10px;color:var(--gold);">🎯 Executive Summary & Action Items</h4>
                            <div id="rp-summary" style="font-size:13px;line-height:1.8;"></div>
                        </div>

                        <div style="margin-top:18px;padding:16px;background:linear-gradient(135deg,var(--gold3),var(--gold));border-radius:var(--radius-sm);color:#0b0e14;">
                            <h4 style="margin-bottom:10px;">🏆 Top 5 Products This Month</h4>
                            <div class="table-wrap"><table><thead><tr><th>Rank</th><th>Product</th><th>Units</th><th>Revenue</th><th>Margin</th><th>Status</th></tr></thead><tbody id="tb-rprod"></tbody></table></div>
                        </div>

                        <div style="margin-top:18px;padding:16px;background:rgba(58,123,213,0.08);border-radius:var(--radius-sm)">
                            <h4 style="margin-bottom:10px;color:var(--blue);">👥 Labor & Staff Summary</h4>
                            <div id="rp-staff" style="font-size:13px;line-height:1.8;"></div>
                        </div>
                    </div>
                </div>
                <div id="reportContent" style="margin-top:20px;">
                    <div class="report-container" id="reportPreview">
                        <!-- Report generated here -->
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: EXPORT HUB -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-exports">
                <div class="card">
                    <div class="title"><span class="icon">📤</span> Export Hub — One-Click Data Export</div>
                    <div class="grid-2">
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">📊 Daily Sales</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('daily','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('daily','json')">⬇️ JSON</button>
                                <button class="btn btn-sm btn-gold" onclick="exportTabData('daily','excel')">⬇️ Excel</button>
                                <button class="btn btn-sm btn-red" onclick="exportTabData('daily','pdf')">⬇️ PDF</button>
                            </div>
                        </div>
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">🍰 Products</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('products','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('products','json')">⬇️ JSON</button>
                                <button class="btn btn-sm btn-gold" onclick="exportTabData('products','excel')">⬇️ Excel</button>
                                <button class="btn btn-sm btn-red" onclick="exportTabData('products','pdf')">⬇️ PDF</button>
                            </div>
                        </div>
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">📦 Inventory</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('inventory','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('inventory','json')">⬇️ JSON</button>
                                <button class="btn btn-sm btn-gold" onclick="exportTabData('inventory','excel')">⬇️ Excel</button>
                                <button class="btn btn-sm btn-red" onclick="exportTabData('inventory','pdf')">⬇️ PDF</button>
                            </div>
                        </div>
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">📈 Monthly Report</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('monthly','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('monthly','json')">⬇️ JSON</button>
                                <button class="btn btn-sm btn-gold" onclick="exportTabData('monthly','excel')">⬇️ Excel</button>
                                <button class="btn btn-sm btn-red" onclick="exportTabData('monthly','pdf')">⬇️ PDF</button>
                            </div>
                        </div>
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">👥 Staff</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('staff','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('staff','json')">⬇️ JSON</button>
                            </div>
                        </div>
                        <div class="card" style="margin-bottom:0;">
                            <div class="title" style="font-size:11px;">💰 Financials</div>
                            <div style="display:flex;gap:6px;flex-wrap:wrap">
                                <button class="btn btn-sm btn-green" onclick="exportTabData('financials','csv')">⬇️ CSV</button>
                                <button class="btn btn-sm btn-blue" onclick="exportTabData('financials','json')">⬇️ JSON</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: SETTINGS (ERP Settings) -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-settings">
                <div class="card">
                    <div class="title"><span class="icon">⚙️</span> System Settings</div>
                    <div class="form-row">
                        <div class="form-group"><label>Store Name</label><input class="form-control" id="setStoreName" value="CORE Coffee & Roastery" onchange="saveSystemSettings()" /></div>
                        <div class="form-group"><label>Store Code</label><input class="form-control" id="setStoreCode" value="CORE-001" onchange="saveSystemSettings()" /></div>
                        <div class="form-group"><label>Currency Symbol</label><input class="form-control" id="setSymbol" value="SAR" onchange="saveSystemSettings()" /></div>
                        <div class="form-group"><label>Fiscal Year Start</label><input class="form-control" type="date" id="setFiscal" value="2026-01-01" onchange="saveSystemSettings()" /></div>
                        <div class="form-group"><label>Exchange Rate (USD)</label><input class="form-control" type="number" id="setRate" value="3.75" step="0.01" onchange="saveSystemSettings()" /></div>
                    </div>
                    <button class="btn btn-gold" onclick="saveSystemSettings()">💾 Save Settings</button>
                </div>
            </div>

            <!-- ════════════════════════════════════════════════════════════════ -->
            <!-- PAGE: DATA MANAGEMENT -->
            <!-- ════════════════════════════════════════════════════════════════ -->
            <div class="page" id="page-data">
                <div class="card">
                    <div class="title"><span class="icon">💾</span> Data Management</div>
                    <div class="grid-2">
                        <div class="card" style="margin-bottom:0;padding:16px;">
                            <h4>💾 Backup to File</h4>
                            <p style="font-size:12px;color:var(--text3);margin:8px 0;">Download a complete backup of all ERP data.</p>
                            <button class="btn btn-green" onclick="backupData()">💾 Backup Now</button>
                        </div>
                        <div class="card" style="margin-bottom:0;padding:16px;">
                            <h4>↩️ Restore from File</h4>
                            <p style="font-size:12px;color:var(--text3);margin:8px 0;">Restore ERP data from a previous backup.</p>
                            <button class="btn btn-blue" onclick="document.getElementById('restoreFile').click()">↩️ Restore</button>
                            <input type="file" id="restoreFile" style="display:none" accept=".json" onchange="restoreData(event)" />
                        </div>
                        <div class="card" style="margin-bottom:0;padding:16px;">
                            <h4>🗑️ Reset All Data</h4>
                            <p style="font-size:12px;color:var(--text3);margin:8px 0;">Clear all data and restore factory defaults.</p>
                            <button class="btn btn-red" onclick="resetAllData()">🗑️ Reset All</button>
                        </div>
                        <div class="card" style="margin-bottom:0;padding:16px;">
                            <h4>📊 Storage Info</h4>
                            <div id="storageInfo" style="font-size:13px;line-height:1.8;">Calculating...</div>
                        </div>
                    </div>
                </div>
            </div>

            <footer style="background:var(--bg2);padding:16px 20px;margin-top:20px;text-align:center;font-size:11px;color:var(--text3);border-top:1px solid var(--card-border);border-radius:var(--radius-sm)">
                CORE Coffee & Roastery — Enterprise ERP Pro &bull; Developed by <strong style="color:var(--gold);" id="footerDev">SAIDUR RAHAMAN</strong> &bull; © 2026
            </footer>
        </div>
    </div>

    <!-- ════════════════════════════════════════════════════════════════
    MODALS
    ════════════════════════════════════════════════════════════════ -->

    <!-- Product Modal -->
    <div class="modal-overlay erp-modal" id="modalProd">
        <div class="modal-box">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 id="modalProdTitle" style="font-size:18px;font-weight:700;color:var(--gold);">➕ Add Product</h2>
                <button class="close" onclick="closeModal('modalProd')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <input type="hidden" id="pe-idx" />
                <div class="form-row">
                    <div class="form-group"><label>Code</label><input class="form-control" id="p-code" placeholder="ITM016" /></div>
                    <div class="form-group"><label>Name</label><input class="form-control" id="p-name" placeholder="Cappuccino" /></div>
                    <div class="form-group"><label>Category</label><select class="form-control" id="p-cat"><option>Food</option><option>Dessert</option><option>Promo</option><option>Beverage</option><option>CUPS</option></select></div>
                    <div class="form-group"><label>Unit Cost 🟡</label><input class="form-control iy" type="number" step="0.01" id="p-cost" value="0" /></div>
                    <div class="form-group"><label>Unit Price 🟡</label><input class="form-control iy" type="number" step="0.01" id="p-price" value="0" /></div>
                    <div class="form-group"><label>Open Stock 🟡</label><input class="form-control iy" type="number" id="p-open" value="0" /></div>
                    <div class="form-group"><label>Received 🟡</label><input class="form-control iy" type="number" id="p-recv" value="0" /></div>
                    <div class="form-group"><label>Reorder Level 🟡</label><input class="form-control iy" type="number" id="p-reo" value="10" /></div>
                </div>
                <div style="display:flex;gap:10px;margin-top:8px;">
                    <button class="btn btn-gold" onclick="saveProduct()">💾 Save Product</button>
                    <button class="btn btn-outline" onclick="closeModal('modalProd')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Staff Modal -->
    <div class="modal-overlay erp-modal" id="modalStaff">
        <div class="modal-box">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 id="modalStaffTitle" style="font-size:18px;font-weight:700;color:var(--gold);">➕ Add Employee</h2>
                <button class="close" onclick="closeModal('modalStaff')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <input type="hidden" id="se-idx" />
                <div class="form-row">
                    <div class="form-group"><label>ID</label><input class="form-control" id="s-id" placeholder="EMP009" /></div>
                    <div class="form-group"><label>Name</label><input class="form-control" id="s-name2" placeholder="John Doe" /></div>
                    <div class="form-group"><label>Role</label><select class="form-control" id="s-role"><option>Barista</option><option>Supervisor</option><option>Manager</option><option>Cleaner</option><option>Cashier</option><option>Chef</option></select></div>
                    <div class="form-group"><label>Rate/Hr 🟡</label><input class="form-control iy" type="number" step="0.01" id="s-rate" value="15" /></div>
                    <div class="form-group"><label>Joined</label><input class="form-control" type="date" id="s-joined" value="2026-01-01" /></div>
                    <div class="form-group"><label>Status</label><select class="form-control" id="s-stat"><option>Active</option><option>TNSFR</option><option>Leave</option><option>Inactive</option></select></div>
                    <div class="form-group"><label>MTD Hrs 🟡</label><input class="form-control iy" type="number" id="s-hrs" value="192" /></div>
                    <div class="form-group"><label>OT Hrs 🟡</label><input class="form-control iy" type="number" id="s-ot" value="0" /></div>
                    <div class="form-group"><label>Rating</label><select class="form-control" id="s-rat"><option>⭐</option><option>⭐⭐</option><option>⭐⭐⭐</option><option selected>⭐⭐⭐⭐</option><option>⭐⭐⭐⭐⭐</option></select></div>
                </div>
                <div style="display:flex;gap:10px;margin-top:8px;">
                    <button class="btn btn-gold" onclick="saveStaffMember()">💾 Save Employee</button>
                    <button class="btn btn-outline" onclick="closeModal('modalStaff')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Quick Entry Modal -->
    <div class="modal-overlay erp-modal" id="modalSales">
        <div class="modal-box">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 style="font-size:18px;font-weight:700;color:var(--gold);">⚡ Quick Sales Entry</h2>
                <button class="close" onclick="closeModal('modalSales')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <div class="form-row">
                    <div class="form-group"><label>Day</label><input class="form-control" type="number" id="saleDay" value="1" min="1" max="31" /></div>
                    <div class="form-group"><label>Net Sales (SAR)</label><input class="form-control iy" type="number" step="0.01" id="saleNet" value="0" /></div>
                    <div class="form-group"><label>Guests</label><input class="form-control iy" type="number" step="1" id="saleGuests" value="0" /></div>
                    <div class="form-group"><label>Delivery (SAR)</label><input class="form-control iy" type="number" step="0.01" id="saleDel" value="0" /></div>
                    <div class="form-group"><label>Core App (SAR)</label><input class="form-control iy" type="number" step="0.01" id="saleApp" value="0" /></div>
                </div>
                <div style="margin-top:12px;padding:12px;background:var(--bg3);border-radius:8px;font-size:13px" id="qePreview">Dine-In: ﷼ 0.00 | Variance: ﷼ 0.00 | Achieve: 0% | Avg Check: ﷼ 0.00</div>
                <div style="display:flex;gap:10px;margin-top:8px;">
                    <button class="btn btn-gold" onclick="saveSaleEntry()">💾 Save Entry</button>
                    <button class="btn btn-outline" onclick="closeModal('modalSales')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Import LM/LY Modal -->
    <div class="modal-overlay erp-modal" id="modalImport">
        <div class="modal-box">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 style="font-size:18px;font-weight:700;color:var(--gold);">📥 Import Last Month / Last Year Data</h2>
                <button class="close" onclick="closeModal('modalImport')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <p style="font-size:12px;margin-bottom:12px;color:var(--text3);">Paste data in format: <code>Day,Sales,Guests</code> (one per line). Example: <code>1,1740,133</code></p>
                <div class="form-row">
                    <div class="form-group"><label>Data Type</label><select class="form-control" id="imp-type"><option value="lm">Last Month</option><option value="ly">Last Year</option></select></div>
                </div>
                <div class="form-group"><label>Paste Data Here</label><textarea class="form-control" id="imp-data" rows="6" placeholder="1,1740,133&#10;2,2576,138&#10;..."></textarea></div>
                <div style="font-size:11px;color:var(--text3);margin-top:8px;">
                    <strong>Or use pre-loaded data:</strong>
                    <button class="btn btn-sm btn-outline" onclick="loadPreLM()">Load July 2026 (LM)</button>
                    <button class="btn btn-sm btn-outline" onclick="loadPreLY()">Load July 2025 (LY)</button>
                </div>
                <div style="display:flex;gap:10px;margin-top:14px;">
                    <button class="btn btn-gold" onclick="doImportLM()">Import Data</button>
                    <button class="btn btn-outline" onclick="closeModal('modalImport')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Export Modal -->
    <div class="modal-overlay erp-modal" id="modalExport">
        <div class="modal-box" style="max-width:700px;">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 style="font-size:18px;font-weight:700;color:var(--gold);">📤 Export & Reports</h2>
                <button class="close" onclick="closeModal('modalExport')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <div style="margin-bottom:16px;"><h4 style="margin-bottom:8px;color:var(--gold);">Select Data to Export</h4>
                    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:8px;font-size:12px;">
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-daily" checked /> 📊 Daily Sales</label>
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-prod" checked /> 🍰 Products</label>
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-staff" checked /> 👥 Staff</label>
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-inv" checked /> 📦 Inventory</label>
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-fin" checked /> 💰 Financials</label>
                        <label style="display:flex;align-items:center;gap:6px;cursor:pointer;padding:8px;background:var(--bg3);border-radius:8px;"><input type="checkbox" id="ex-comp" checked /> 📈 Comparison</label>
                    </div>
                </div>
                <div style="margin-bottom:16px;"><h4 style="margin-bottom:8px;color:var(--gold);">Export Format</h4>
                    <div style="display:flex;gap:8px;flex-wrap:wrap;">
                        <button class="btn btn-green" onclick="doExport('json')">📄 JSON (Full Backup)</button>
                        <button class="btn btn-gold" onclick="doExport('csv')">📊 CSV (Excel)</button>
                        <button class="btn btn-blue" onclick="doExport('pdf')">📝 PDF Report</button>
                        <button class="btn btn-outline" onclick="doExport('print')">🖨️ Print View</button>
                    </div>
                </div>
                <div style="background:var(--bg3);padding:12px;border-radius:8px;font-size:11px;color:var(--text3);line-height:1.6;">
                    <strong>💡 Tips:</strong><br />
                    • <strong>JSON</strong> = Complete backup with all data. Best for restore later.<br />
                    • <strong>CSV</strong> = Opens in Excel. One sheet per section. Great for analysis.<br />
                    • <strong>PDF</strong> = Professional printable report with charts & summary.<br />
                    • <strong>Print</strong> = Optimized print layout of current view.
                </div>
                <div style="display:flex;gap:10px;margin-top:14px;">
                    <button class="btn btn-outline" onclick="closeModal('modalExport')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Report Generator Modal -->
    <div class="modal-overlay erp-modal" id="modalReport">
        <div class="modal-box" style="max-width:900px;">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 style="font-size:18px;font-weight:700;color:var(--gold);">📄 Generate Professional Report</h2>
                <button class="close" onclick="closeModal('modalReport')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <div style="display:grid;grid-template-columns:1fr 1fr 1fr 1fr;gap:12px;margin-bottom:16px;">
                    <div class="opt-card" style="background:var(--bg3);border-radius:10px;padding:16px;cursor:pointer;border:2px solid var(--gold);text-align:center;transition:var(--transition);" onclick="selectReportType(this,'sales')" data-type="sales">
                        <div style="font-size:28px;">📊</div>
                        <div style="font-size:13px;font-weight:600;">Sales Report</div>
                        <div style="font-size:11px;color:var(--text3);">Full sales breakdown with KPIs</div>
                    </div>
                    <div class="opt-card" style="background:var(--bg3);border-radius:10px;padding:16px;cursor:pointer;border:2px solid transparent;text-align:center;transition:var(--transition);" onclick="selectReportType(this,'monthly')" data-type="monthly">
                        <div style="font-size:28px;">📅</div>
                        <div style="font-size:13px;font-weight:600;">Monthly Summary</div>
                        <div style="font-size:11px;color:var(--text3);">Month-over-month comparison</div>
                    </div>
                    <div class="opt-card" style="background:var(--bg3);border-radius:10px;padding:16px;cursor:pointer;border:2px solid transparent;text-align:center;transition:var(--transition);" onclick="selectReportType(this,'product')" data-type="product">
                        <div style="font-size:28px;">🏆</div>
                        <div style="font-size:13px;font-weight:600;">Product Performance</div>
                        <div style="font-size:11px;color:var(--text3);">Top products and margins</div>
                    </div>
                    <div class="opt-card" style="background:var(--bg3);border-radius:10px;padding:16px;cursor:pointer;border:2px solid transparent;text-align:center;transition:var(--transition);" onclick="selectReportType(this,'executive')" data-type="executive">
                        <div style="font-size:28px;">🎯</div>
                        <div style="font-size:13px;font-weight:600;">Executive Summary</div>
                        <div style="font-size:11px;color:var(--text3);">High-level KPIs and insights</div>
                    </div>
                </div>
                <div class="form-group"><label>Report Period</label>
                    <select class="form-control" id="reportPeriod" style="max-width:300px;">
                        <option value="current">Current Month (MTD)</option>
                        <option value="last">Last Month</option>
                        <option value="quarter">Current Quarter</option>
                    </select>
                </div>
                <div style="display:flex;gap:10px;margin-top:12px;flex-wrap:wrap;">
                    <button class="btn btn-gold" onclick="generateReportNow()">📄 Generate Report</button>
                    <button class="btn btn-outline" onclick="closeModal('modalReport')">Cancel</button>
                </div>
                <div id="reportGenPreview" style="margin-top:16px;display:none;">
                    <div style="background:var(--bg3);border-radius:var(--radius-sm);padding:16px;max-height:400px;overflow-y:auto;" id="reportGenBody"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- Customization Modal -->
    <div class="modal-overlay erp-modal" id="modalCustom">
        <div class="modal-box" style="max-width:640px;">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid var(--card-border);">
                <h2 style="font-size:18px;font-weight:700;color:var(--gold);">🎨 Customization</h2>
                <button class="close" onclick="closeModal('modalCustom')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <h4 style="margin:12px 0 8px 0;color:var(--text3);">Accent Color</h4>
                <div class="color-options" id="colorOptions">
                    <div class="color-swatch active" style="background:#d4a843;" onclick="setAccentColor('#d4a843')"></div>
                    <div class="color-swatch" style="background:#e67e22;" onclick="setAccentColor('#e67e22')"></div>
                    <div class="color-swatch" style="background:#3498db;" onclick="setAccentColor('#3498db')"></div>
                    <div class="color-swatch" style="background:#2ecc71;" onclick="setAccentColor('#2ecc71')"></div>
                    <div class="color-swatch" style="background:#9b59b6;" onclick="setAccentColor('#9b59b6')"></div>
                    <div class="color-swatch" style="background:#e74c3c;" onclick="setAccentColor('#e74c3c')"></div>
                    <div class="color-swatch" style="background:#1abc9c;" onclick="setAccentColor('#1abc9c')"></div>
                    <div class="color-swatch" style="background:#f39c12;" onclick="setAccentColor('#f39c12')"></div>
                </div>

                <h4 style="margin:16px 0 8px 0;color:var(--text3);">Date Format</h4>
                <select class="form-control" id="dateFormatSelect" style="max-width:200px;" onchange="setDateFormat(this.value)">
                    <option value="MM/DD/YYYY">MM/DD/YYYY</option>
                    <option value="DD/MM/YYYY">DD/MM/YYYY</option>
                    <option value="YYYY-MM-DD">YYYY-MM-DD</option>
                </select>

                <h4 style="margin:16px 0 8px 0;color:var(--text3);">Visible Time Zones</h4>
                <div id="tzOptionsContainer"></div>

                <h4 style="margin:16px 0 8px 0;color:var(--text3);">Dashboard Widgets</h4>
                <div id="widgetToggles"></div>

                <div style="display:flex;gap:10px;margin-top:16px;">
                    <button class="btn btn-gold" onclick="closeModal('modalCustom');toast('Customization saved','success')">Save & Close</button>
                    <button class="btn btn-outline" onclick="closeModal('modalCustom')">Cancel</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ════════════════════════════════════════════════════════════════
    USER MANAGEMENT MODAL
    ════════════════════════════════════════════════════════════════ -->
    <div class="modal-overlay" id="userManagementModal">
        <div class="modal-box">
            <div class="modal-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:18px;padding-bottom:12px;border-bottom:1px solid rgba(255,255,255,0.08);">
                <h2 style="font-size:24px;font-weight:700;color:var(--gold);">👥 User Management</h2>
                <button class="close" onclick="closeModal('userManagementModal')" style="background:none;border:none;color:var(--text3);font-size:24px;cursor:pointer;transition:var(--transition);">&times;</button>
            </div>
            <div>
                <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:6px;">
                    <label style="margin-top:0;margin-bottom:0;font-size:12px;font-weight:600;color:rgba(255,255,255,0.5);text-transform:uppercase;letter-spacing:0.5px;">👥 User Accounts</label>
                    <span style="font-size:12px;color:rgba(255,255,255,0.3);" id="umUserCount">0 users</span>
                </div>

                <div class="user-list" id="umUserList">
                    <div class="empty-state">No users yet. Add one below.</div>
                </div>

                <div class="add-user-row">
                    <input type="text" id="umNewUsername" placeholder="Username" />
                    <input type="text" id="umNewPassword" placeholder="Password" />
                    <select id="umNewRole">
                        <option value="admin">Admin</option>
                        <option value="developer">Developer</option>
                        <option value="manager">Manager</option>
                        <option value="staff">Staff</option>
                    </select>
                    <button class="add-btn" onclick="umAddUser()">➕ Add</button>
                </div>

                <div class="modal-actions" style="margin-top:20px;">
                    <button class="close-btn" onclick="closeModal('userManagementModal')" style="width:100%;padding:15px;border:none;border-radius:14px;cursor:pointer;background:rgba(255,255,255,0.06);color:rgba(255,255,255,0.6);font-weight:600;font-size:15px;transition:background 0.2s;font-family:'Poppins',sans-serif;">Close</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ════════════════════════════════════════════════════════════════
    JAVASCRIPT — INTEGRATED ERP + LOGIN SYSTEM
    ════════════════════════════════════════════════════════════════ -->
    <script>
        // ════════════════════════════════════════════════════════════════
        // 1. LOGIN SYSTEM
        // ════════════════════════════════════════════════════════════════

        const DEFAULT_SETTINGS = {
            storeName: 'CORE COFFEE ERP PRO',
            appName: 'CORE COFFEE ERP PRO',
            welcomeName: 'SAIDUR RAHAMAN',
            username: 'admin',
            password: '123456',
            logo: '☕',
            developer: 'SAIDUR RAHAMAN',
            version: '3.0 Enterprise'
        };

        const DEFAULT_USERS = [
            { username: 'admin', password: '123456', role: 'admin' },
            { username: 'developer', password: 'core2026', role: 'developer' },
            { username: 'manager', password: 'manager123', role: 'manager' },
            { username: 'staff', password: 'staff123', role: 'staff' }
        ];

        let currentRole = '';
        let loginAttempts = 0;
        const MAX_ATTEMPTS = 5;
        let currentUser = '';

        // ─── LOGIN SETTINGS STORAGE ───
        function getLoginSettings() {
            try {
                const raw = localStorage.getItem('erpSettings');
                return raw ? JSON.parse(raw) : { ...DEFAULT_SETTINGS };
            } catch { return { ...DEFAULT_SETTINGS }; }
        }

        function saveLoginSettings(settings) {
            localStorage.setItem('erpSettings', JSON.stringify(settings));
        }

        function getUsers() {
            try {
                const raw = localStorage.getItem('erpUsers');
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (Array.isArray(parsed) && parsed.length > 0) return parsed;
                }
            } catch (_) {}
            return [...DEFAULT_USERS];
        }

        function saveUsers(users) {
            localStorage.setItem('erpUsers', JSON.stringify(users));
        }

        // ─── LOGIN UI ───
        function loadLoginUI() {
            const s = getLoginSettings();
            document.getElementById('loginStoreTitle').textContent = s.appName || s.storeName;
            document.getElementById('loginWelcome').textContent = 'Welcome ' + s.welcomeName;
            document.getElementById('loginLogo').textContent = s.logo || '☕';
            document.getElementById('loginVersion').textContent = 'Version ' + s.version;
            document.getElementById('loginDeveloper').textContent = s.developer;
        }

        function toggleLoginPassword() {
            const pass = document.getElementById('loginPassword');
            pass.type = pass.type === 'password' ? 'text' : 'password';
        }

        function updateLoginClock() {
            const now = new Date();
            document.getElementById('loginClock').textContent = now.toLocaleTimeString();
            document.getElementById('loginDate').textContent = now.toDateString();
        }

        // ─── LOGIN HANDLER ───
        function handleLogin() {
            const username = document.getElementById('loginUsername').value.trim();
            const password = document.getElementById('loginPassword').value;

            if (!username || !password) {
                toast('Please enter username and password.', 'error');
                return;
            }

            if (loginAttempts >= MAX_ATTEMPTS) {
                toast('Too many failed attempts. Try again later.', 'error');
                return;
            }

            const btn = document.getElementById('loginBtn');
            btn.classList.add('loading');
            btn.disabled = true;

            setTimeout(() => {
                btn.classList.remove('loading');
                btn.disabled = false;

                const settings = getLoginSettings();
                const users = getUsers();
                let matchedUser = null;

                if (username === settings.username && password === settings.password) {
                    matchedUser = { username, role: 'admin' };
                } else {
                    matchedUser = users.find(u => u.username === username && u.password === password) || null;
                }

                if (matchedUser) {
                    loginAttempts = 0;
                    currentRole = matchedUser.role;
                    currentUser = matchedUser.username;

                    if (document.getElementById('loginRemember').checked) {
                        try {
                            localStorage.setItem('erpRemember', JSON.stringify({
                                username: matchedUser.username,
                                role: matchedUser.role
                            }));
                        } catch (_) {}
                    } else {
                        localStorage.removeItem('erpRemember');
                    }

                    toast('Welcome, ' + matchedUser.username + '!', 'success');
                    showERP();
                } else {
                    loginAttempts++;
                    const remaining = MAX_ATTEMPTS - loginAttempts;
                    toast('Invalid credentials. ' + remaining + ' attempt(s) left.', 'error');
                    if (loginAttempts >= MAX_ATTEMPTS) {
                        toast('Account locked due to too many failed attempts.', 'error');
                    }
                }
            }, 800);
        }

        // ─── CHECK REMEMBERED ───
        function checkRemembered() {
            try {
                const raw = localStorage.getItem('erpRemember');
                if (!raw) return;
                const data = JSON.parse(raw);
                if (data && data.username) {
                    document.getElementById('loginUsername').value = data.username;
                    document.getElementById('loginRemember').checked = true;
                }
            } catch (_) {}
        }

        // ─── SHOW ERP ───
        function showERP() {
            document.getElementById('loginWrapper').classList.add('hidden');
            document.getElementById('erpApp').classList.add('active');
            document.getElementById('roleBadge').textContent = currentRole.toUpperCase();

            const s = getLoginSettings();
            document.getElementById('sideLogo').textContent = s.logo || '☕';
            document.getElementById('sideName').textContent = (s.appName || 'CORE ERP').replace('ERP', '').trim() || 'CORE ERP';
            document.getElementById('sideSub').textContent = 'Enterprise Pro';
            document.getElementById('sideFooterName').textContent = s.developer || 'SAIDUR RAHAMAN';
            document.getElementById('sideFooterStore').textContent = s.storeName || 'CORE Coffee & Roastery';
            document.getElementById('footerDev').textContent = s.developer || 'SAIDUR RAHAMAN';

            initERP();
        }

        // ─── LOGOUT ───
        function handleLogout() {
            if (!confirm('Are you sure you want to logout?')) return;
            currentRole = '';
            currentUser = '';
            document.getElementById('erpApp').classList.remove('active');
            document.getElementById('loginWrapper').classList.remove('hidden');
            document.getElementById('loginPassword').value = '';
            toast('Logged out successfully.', 'success');
        }

        // ─── USER MANAGEMENT ───
        function openUserManagementModal() {
            if (currentRole !== 'admin' && currentRole !== 'developer') {
                toast('Access Denied — Admin or Developer only.', 'error');
                return;
            }
            if (currentRole === 'developer') {
                const pin = prompt('Enter Developer PIN:');
                if (pin !== '2026') {
                    toast('Invalid PIN.', 'error');
                    return;
                }
            }
            renderUMUserList();
            document.getElementById('userManagementModal').style.display = 'flex';
        }

        function renderUMUserList() {
            const users = getUsers();
            const container = document.getElementById('umUserList');
            document.getElementById('umUserCount').textContent = users.length + ' user' + (users.length !== 1 ? 's' : '');

            if (users.length === 0) {
                container.innerHTML = '<div class="empty-state">No users yet. Add one below.</div>';
                return;
            }

            let html = '';
            users.forEach((u, index) => {
                const isCurrentUser = u.username === currentUser;
                const isAdmin = u.role === 'admin';
                const isLastAdmin = users.filter(x => x.role === 'admin').length === 1 && isAdmin;
                const roleClass = u.role + '-role';

                html += `
                        <div class="user-item">
                            <div class="user-info">
                                <span class="uname">${u.username}</span>
                                <span class="urole ${roleClass}">${u.role}</span>
                                ${isCurrentUser ? '<span style="font-size:10px;color:rgba(255,255,255,0.25);">(you)</span>' : ''}
                            </div>
                            <button class="remove-user-btn" 
                                    onclick="umRemoveUser(${index})" 
                                    title="Remove user"
                                    ${isLastAdmin || isCurrentUser ? 'disabled' : ''}>
                                ✕
                            </button>
                        </div>
                    `;
            });
            container.innerHTML = html;
        }

        function umAddUser() {
            const username = document.getElementById('umNewUsername').value.trim();
            const password = document.getElementById('umNewPassword').value.trim();
            const role = document.getElementById('umNewRole').value;

            if (!username || !password) {
                toast('Please enter both username and password.', 'error');
                return;
            }
            if (username.length < 3) {
                toast('Username must be at least 3 characters.', 'error');
                return;
            }

            const users = getUsers();
            if (users.some(u => u.username.toLowerCase() === username.toLowerCase())) {
                toast('Username "' + username + '" already exists.', 'error');
                return;
            }

            users.push({ username, password, role });
            saveUsers(users);
            renderUMUserList();
            document.getElementById('umNewUsername').value = '';
            document.getElementById('umNewPassword').value = '';
            toast('User "' + username + '" added successfully!', 'success');
        }

        function umRemoveUser(index) {
            const users = getUsers();
            const user = users[index];
            if (!user) return;

            const adminCount = users.filter(u => u.role === 'admin').length;
            if (user.role === 'admin' && adminCount === 1) {
                toast('Cannot remove the only admin user.', 'error');
                return;
            }
            if (user.username === currentUser) {
                toast('You cannot remove your own account.', 'error');
                return;
            }
            if (confirm('Remove user "' + user.username + '"?')) {
                users.splice(index, 1);
                saveUsers(users);
                renderUMUserList();
                toast('User "' + user.username + '" removed.', 'success');
            }
        }

        // ─── LOGIN ENTER KEY ───
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Enter' && !document.getElementById('loginWrapper').classList.contains('hidden')) {
                handleLogin();
            }
            if (e.key === 'Enter' && document.getElementById('userManagementModal').style.display === 'flex') {
                const active = document.activeElement;
                if (active && (active.id === 'umNewUsername' || active.id === 'umNewPassword' || active.id ===
                        'umNewRole')) {
                    umAddUser();
                }
            }
        });

        // ─── INIT LOGIN ───
        loadLoginUI();
        updateLoginClock();
        setInterval(updateLoginClock, 1000);
        checkRemembered();

        if (!localStorage.getItem('erpUsers')) {
            saveUsers([...DEFAULT_USERS]);
        }

        // ════════════════════════════════════════════════════════════════
        // 2. ERP SYSTEM
        // ════════════════════════════════════════════════════════════════

        const APP_VERSION = '3.9.0';
        const STORE_KEY = 'core_erp_unified_v3';
        const CURRENCY_SYMBOLS = { SAR: 'SAR', USD: '$', EUR: '€', GBP: '£', AED: 'د.إ' };

        const TIMEZONES = [
            { id: 'local', label: 'Local Time', flag: '📍', offset: 0 },
            { id: 'America/New_York', label: 'New York', flag: '🗽', offset: -4 },
            { id: 'Europe/London', label: 'London', flag: '🇬🇧', offset: 1 },
            { id: 'Europe/Paris', label: 'Paris', flag: '🇫🇷', offset: 2 },
            { id: 'Asia/Dubai', label: 'Dubai', flag: '🇦🇪', offset: 4 },
            { id: 'Asia/Tokyo', label: 'Tokyo', flag: '🇯🇵', offset: 9 },
            { id: 'Asia/Kolkata', label: 'Mumbai', flag: '🇮🇳', offset: 5.5 },
            { id: 'Australia/Sydney', label: 'Sydney', flag: '🇦🇺', offset: 10 },
        ];

        const PRE_LM = [{ d: 1, s: 1740, g: 133 }, { d: 2, s: 2576, g: 138 }, { d: 3, s: 2187, g: 145 }, { d: 4, s: 2700,
                g: 153 }, { d: 5, s: 3056, g: 151 }, { d: 6, s: 2661, g: 138 }, { d: 7, s: 1932, g: 140 }, { d: 8,
                s: 2011, g: 149 }, { d: 9, s: 1992, g: 138 }, { d: 10, s: 2100, g: 133 }, { d: 11, s: 2320, g: 147 },
            { d: 12, s: 3425, g: 158 }, { d: 13, s: 2292, g: 149 }, { d: 14, s: 1995, g: 139 }, { d: 15, s: 2468,
                g: 133 }, { d: 16, s: 2440, g: 148 }, { d: 17, s: 1629, g: 117 }, { d: 18, s: 2517, g: 155 },
            { d: 19, s: 2460, g: 117 }, { d: 20, s: 1564, g: 117 }, { d: 21, s: 1882, g: 129 }, { d: 22, s: 1291,
                g: 80 }, { d: 23, s: 1919, g: 128 }, { d: 24, s: 1775, g: 129 }, { d: 25, s: 2122, g: 126 },
            { d: 26, s: 2002, g: 120 }, { d: 27, s: 2400, g: 111 }, { d: 28, s: 1613, g: 96 }, { d: 29, s: 1844,
                g: 107 }, { d: 30, s: 1887, g: 118 }, { d: 31, s: 0, g: 0 }
        ];
        const PRE_LY = [{ d: 1, s: 2359, g: 125 }, { d: 2, s: 2591, g: 133 }, { d: 3, s: 2678, g: 153 }, { d: 4,
                s: 2713, g: 121 }, { d: 5, s: 2153, g: 126 }, { d: 6, s: 1880, g: 136 }, { d: 7, s: 2197, g: 134 },
            { d: 8, s: 2003, g: 111 }, { d: 9, s: 1881, g: 112 }, { d: 10, s: 2877, g: 158 }, { d: 11, s: 2964,
                g: 153 }, { d: 12, s: 1848, g: 122 }, { d: 13, s: 1960, g: 115 }, { d: 14, s: 2063, g: 124 },
            { d: 15, s: 2294, g: 150 }, { d: 16, s: 2346, g: 141 }, { d: 17, s: 2326, g: 143 }, { d: 18, s: 2383,
                g: 116 }, { d: 19, s: 2704, g: 139 }, { d: 20, s: 1967, g: 119 }, { d: 21, s: 1673, g: 119 },
            { d: 22, s: 1666, g: 112 }, { d: 23, s: 2159, g: 122 }, { d: 24, s: 2969, g: 158 }, { d: 25, s: 2676,
                g: 117 }, { d: 26, s: 1414, g: 89 }, { d: 27, s: 1933, g: 125 }, { d: 28, s: 2113, g: 127 },
            { d: 29, s: 2970, g: 129 }, { d: 30, s: 2485, g: 128 }, { d: 31, s: 3398, g: 151 }
        ];

        let S = null;

        // ─── ERP HELPERS ───
        function daysInMonth(y, m) { return new Date(y, m, 0).getDate(); }

        function dim(m, y) { return daysInMonth(y || new Date().getFullYear(), m); }

        function fmt(n) {
            const code = S?.cfg?.currSym || 'SAR';
            const sym = CURRENCY_SYMBOLS[code] || code;
            if (n === undefined || n === null || isNaN(n)) return sym + ' 0.00';
            return sym + ' ' + Number(n).toFixed(2);
        }

        function fmtPct(n) { return Number(n).toFixed(1) + '%'; }

        function fmtInt(n) { return Number(n).toFixed(0); }

        function formatDate(y, m, d) {
            const fmt2 = S?.customization?.dateFormat || 'MM/DD/YYYY';
            const mm = String(m).padStart(2, '0');
            const dd = String(d).padStart(2, '0');
            const yyyy = String(y);
            if (fmt2 === 'DD/MM/YYYY') return dd + '/' + mm + '/' + yyyy;
            if (fmt2 === 'YYYY-MM-DD') return yyyy + '-' + mm + '-' + dd;
            return mm + '/' + dd + '/' + yyyy;
        }

        function today() { return new Date().toISOString().slice(0, 10); }

        function getMonthDays(year, month) {
            const days = [];
            const count = daysInMonth(year, month);
            for (let i = 1; i <= count; i++) {
                days.push(year + '-' + String(month).padStart(2, '0') + '-' + String(i).padStart(2, '0'));
            }
            return days;
        }

        function getSalesForDate(date) {
            const parts = date.split('-');
            const day = parseInt(parts[2]);
            const d = S.daily.find(x => x.day === day);
            return d ? d.sales : 0;
        }

        function getGuestsForDate(date) {
            const parts = date.split('-');
            const day = parseInt(parts[2]);
            const d = S.daily.find(x => x.day === day);
            return d ? d.guests : 0;
        }

        function getTotalSalesForDate(date) { return getSalesForDate(date); }

        function getTotalGuestsForDate(date) { return getGuestsForDate(date); }

        function getMTDSales(year, month) {
            const days = getMonthDays(year, month);
            let total = 0;
            days.forEach(d => { total += getTotalSalesForDate(d); });
            return total;
        }

        function getMTDGuests(year, month) {
            const days = getMonthDays(year, month);
            let total = 0;
            days.forEach(d => { total += getTotalGuestsForDate(d); });
            return total;
        }

        function getClosing(p) { return (p.open || 0) + (p.recv || 0) - (p.sold || 0); }

        function getProductValue(p) { return getClosing(p) * (p.cost || 0); }

        function getInventoryValue() { return S.prod.reduce((sum, p) => sum + getProductValue(p), 0); }

        function getCriticalCount() { return S.prod.filter(p => getClosing(p) < (p.reo || 10)).length; }

        // ─── TOAST ───
        function toast(msg, type) {
            type = type || 'success';
            const container = document.getElementById('toastContainer');
            const el = document.createElement('div');
            el.className = 'toast ' + type;
            const icons = { success: '✅', error: '❌', warning: '⚠️', info: 'ℹ️' };
            el.innerHTML = (icons[type] || 'ℹ️') + ' ' + msg;
            container.appendChild(el);
            setTimeout(() => { el.style.opacity = '0';
                el.style.transform = 'translateX(40px)';
                setTimeout(() => el.remove(), 300); }, 3000);
        }

        // ─── MODAL HELPERS ───
        function openModal(id) { document.getElementById(id).classList.add('active'); }

        function closeModal(id) { document.getElementById(id).classList.remove('active'); }

        // ─── DEFAULT ERP DATA ───
        function defaultERPData() {
            const now = new Date();
            const year = now.getFullYear();
            const month = now.getMonth() + 1;
            const dm = daysInMonth(year, month);
            const daily = [];
            for (let i = 1; i <= dm; i++) {
                const lm = PRE_LM[i - 1] || { d: i, s: 0, g: 0 };
                const ly = PRE_LY[i - 1] || { d: i, s: 0, g: 0 };
                daily.push({ day: i, sales: 0, guests: 0, del: 0, cApp: 0, dineIn: 0, lmS: lm.s, lmG: lm.g, lyS: ly.s,
                    lyG: ly.g });
            }
            const pq = [];
            for (let i = 1; i <= dm; i++) { pq.push({ day: i }); }
            return {
                cfg: {
                    name: 'CORE Coffee & Roastery',
                    code: 'CORE-001',
                    month: month,
                    year: year,
                    target: 85000,
                    curr: 'SAR',
                    currSym: 'SAR',
                    tax: 0,
                    svc: 0,
                    hrs: '06:00 - 01:00',
                    peak: '08:00 - 11:00, 18:00 - 21:00',
                    avg: 24,
                    labTgt: 30,
                    rent: 4000,
                    mkt: 0,
                    sup: 2000
                },
                categories: ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'],
                prod: [
                    { c: 'ITM001', n: 'Waffles', cat: 'Food', cost: 3.5, price: 8, open: 50, recv: 100, reo: 20 },
                    { c: 'ITM002', n: 'Soft Ice Cream', cat: 'Dessert', cost: 1.2, price: 3.5, open: 80, recv: 150,
                        reo: 30 },
                    { c: 'ITM003', n: 'Ice Cream Stick', cat: 'Dessert', cost: 1, price: 2.5, open: 60, recv: 120,
                        reo: 25 },
                    { c: 'ITM004', n: 'New Sandwiches', cat: 'Food', cost: 4, price: 9.5, open: 40, recv: 80,
                        reo: 15 },
                    { c: 'ITM005', n: 'Salads', cat: 'Food', cost: 3.8, price: 8.5, open: 35, recv: 70, reo: 15 },
                    { c: 'ITM006', n: 'Tiramisu', cat: 'Dessert', cost: 2.5, price: 6, open: 30, recv: 60, reo: 12 },
                    { c: 'ITM007', n: 'London Cake', cat: 'Dessert', cost: 3, price: 7, open: 25, recv: 50, reo: 10 },
                    { c: 'ITM008', n: 'Turkey & Cheese', cat: 'Food', cost: 4.5, price: 10, open: 30, recv: 60,
                        reo: 15 },
                    { c: 'ITM009', n: 'Halloumi Zatar', cat: 'Food', cost: 3.5, price: 8.5, open: 28, recv: 55,
                        reo: 12 },
                    { c: 'ITM010', n: 'Chicken Pesto', cat: 'Food', cost: 4.2, price: 9.8, open: 32, recv: 65,
                        reo: 15 },
                    { c: 'ITM011', n: 'Protein Salad', cat: 'Food', cost: 4.8, price: 11, open: 20, recv: 45,
                        reo: 10 },
                    { c: 'ITM012', n: 'Beets & Notes', cat: 'Food', cost: 3.2, price: 7.5, open: 25, recv: 50,
                        reo: 12 },
                    { c: 'ITM013', n: 'Chocolate Chip Cookies', cat: 'Dessert', cost: 1.5, price: 4, open: 100,
                        recv: 200, reo: 40 },
                    { c: 'ITM014', n: 'LTO Sales', cat: 'Promo', cost: 2, price: 5, open: 50, recv: 100, reo: 20 },
                    { c: 'ITM015', n: 'Combo Sales', cat: 'Promo', cost: 5, price: 12, open: 40, recv: 80, reo: 15 },
                    { c: 'ITM016', n: 'CUPS Hot Coffee', cat: 'CUPS', cost: 1.8, price: 4.5, open: 200, recv: 500,
                        reo: 100 },
                    { c: 'ITM017', n: 'CUPS Iced Coffee', cat: 'CUPS', cost: 2.0, price: 5.0, open: 150, recv: 400,
                        reo: 80 },
                    { c: 'ITM018', n: 'CUPS Espresso', cat: 'CUPS', cost: 1.2, price: 3.0, open: 180, recv: 450,
                        reo: 90 }
                ],
                staff: [
                    { id: 'EMP001', n: 'BOK', role: 'Barista', rate: 15.625, joined: '2022-09-01', stat: 'TNSFR',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP002', n: 'FRANCR', role: 'Barista', rate: 15.625, joined: '2022-09-01', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP003', n: 'SHREEDAR', role: 'Supervisor', rate: 19.27, joined: '2021-09-01',
                        stat: 'Active', hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP004', n: 'NADA', role: 'Barista', rate: 15.625, joined: '2022-03-15', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP005', n: 'ASMA', role: 'Barista', rate: 15.625, joined: '2024-12-01', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP006', n: 'ASWAQ', role: 'Barista', rate: 15.625, joined: '2026-02-14', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP007', n: 'SAIDUR', role: 'Manager', rate: 23.4375, joined: '2026-07-01', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' },
                    { id: 'EMP008', n: 'JOY', role: 'Cleaner', rate: 10.41666, joined: '2026-06-06', stat: 'Active',
                        hrs: 192, ot: 0, rat: '⭐⭐⭐⭐' }
                ],
                daily: daily,
                pq: pq,
                notes: {},
                customization: {
                    accentColor: '#d4a843',
                    dateFormat: 'MM/DD/YYYY',
                    clockTimezones: ['local', 'America/New_York', 'Europe/London', 'Asia/Dubai', 'Asia/Tokyo'],
                    widgets: { clock: true, kpis: true, ai: true, charts: true, catCharts: true, bottomCharts: true }
                },
                _meta: { version: APP_VERSION, updated: new Date().toISOString() }
            };
        }

        // ─── LOAD ERP STORE ───
        function loadERPStore() {
            try {
                const raw = localStorage.getItem(STORE_KEY);
                if (raw) {
                    const data = JSON.parse(raw);
                    const def = defaultERPData();
                    for (const key in def) { if (!(key in data)) data[key] = def[key]; }
                    const now = new Date();
                    const y = data.cfg?.year || now.getFullYear();
                    const m = data.cfg?.month || (now.getMonth() + 1);
                    const dm = daysInMonth(y, m);
                    if (!data.daily || data.daily.length !== dm) {
                        const newDaily = [];
                        for (let i = 1; i <= dm; i++) {
                            const old = data.daily && data.daily[i - 1] ? data.daily[i - 1] : {};
                            const lm = PRE_LM[i - 1] || { d: i, s: 0, g: 0 };
                            const ly = PRE_LY[i - 1] || { d: i, s: 0, g: 0 };
                            newDaily.push({
                                day: i,
                                sales: old.sales || 0,
                                guests: old.guests || 0,
                                del: old.del || 0,
                                cApp: old.cApp || 0,
                                dineIn: old.dineIn || 0,
                                lmS: old.lmS || lm.s,
                                lmG: old.lmG || lm.g,
                                lyS: old.lyS || ly.s,
                                lyG: old.lyG || ly.g
                            });
                        }
                        data.daily = newDaily;
                        const newPq = [];
                        for (let i = 1; i <= dm; i++) {
                            const old = data.pq && data.pq[i - 1] ? data.pq[i - 1] : {};
                            const r = { day: i };
                            (data.prod || []).forEach(p => { r[p.c] = old[p.c] || 0; });
                            newPq.push(r);
                        }
                        data.pq = newPq;
                    }
                    if (data.cfg) { data.cfg.curr = 'SAR';
                        data.cfg.currSym = 'SAR'; }
                    if (!data.categories) data.categories = ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
                    if (!data.customization) data.customization = { accentColor: '#d4a843', dateFormat: 'MM/DD/YYYY',
                        clockTimezones: ['local', 'America/New_York', 'Europe/London', 'Asia/Dubai', 'Asia/Tokyo'],
                        widgets: { clock: true, kpis: true, ai: true, charts: true, catCharts: true,
                            bottomCharts: true } };
                    return data;
                }
            } catch (e) { console.warn('ERP Store load error', e); }
            return defaultERPData();
        }

        function saveERPStore() {
            if (!S) return;
            S._meta.updated = new Date().toISOString();
            try { localStorage.setItem(STORE_KEY, JSON.stringify(S)); } catch (e) { console.warn('Save error', e); }
            updateStorageInfo();
        }

        // ─── REFRESH APP ───
        function refreshApp() {
            toast('🔄 Refreshing data...', 'info');
            // Reload from localStorage
            const fresh = loadERPStore();
            if (fresh) {
                // Preserve current currency selection
                const curr = S?.cfg?.currSym || 'SAR';
                S = fresh;
                S.cfg.currSym = curr;
                S.cfg.curr = curr;
                // Re-apply accent color
                const accent = S.customization?.accentColor || '#d4a843';
                document.documentElement.style.setProperty('--gold', accent);
                document.documentElement.style.setProperty('--gold2', accent + '80');
                document.documentElement.style.setProperty('--gold3', accent);
                // Re-render everything
                renderAllERP();
                toast('✅ Data refreshed successfully!', 'success');
            } else {
                toast('⚠️ Failed to refresh data.', 'error');
            }
        }

        // ─── ERP CALC ENGINE ───
        function calcEngine() {
            const dm = dim(S.cfg.month, S.cfg.year);
            const db = S.cfg.target / dm;
            let mtdS = 0,
                mtdG = 0,
                mtdD = 0,
                mtdC = 0,
                mtdDi = 0;
            S.daily.forEach((d, i) => {
                if (i >= dm) return;
                d.dineIn = d.sales - d.del - d.cApp;
                if (d.dineIn < 0) d.dineIn = 0;
                d.var = d.sales - db;
                d.ach = db > 0 ? d.sales / db : 0;
                d.avg = d.guests > 0 ? d.sales / d.guests : 0;
                d.lmAvg = d.lmG > 0 ? d.lmS / d.lmG : 0;
                d.lyAvg = d.lyG > 0 ? d.lyS / d.lyG : 0;
                mtdS += d.sales;
                mtdG += d.guests;
                mtdD += d.del;
                mtdC += d.cApp;
                mtdDi += d.dineIn;
            });
            S.prod.forEach(p => {
                p.sold = 0;
                S.pq.forEach((r, i) => { if (i < dm) p.sold += (r[p.c] || 0); });
                p.close = p.open + p.recv - p.sold;
                p.rev = p.sold * p.price;
                p.cogs = p.sold * p.cost;
                p.prof = p.rev - p.cogs;
                p.mar = p.price > 0 ? (p.price - p.cost) / p.price : 0;
            });
            let tPay = 0,
                tOT = 0,
                tHrs = 0;
            S.staff.forEach(s => {
                s.base = s.hrs * s.rate;
                s.otPay = s.ot * s.rate * 1.5;
                s.tot = s.base + s.otPay;
                s.lab = mtdS > 0 ? s.tot / mtdS : 0;
                tPay += s.tot;
                tOT += s.otPay;
                tHrs += s.hrs;
            });
            return { dm, db, mtdS, mtdG, mtdD, mtdC, mtdDi, tPay, tOT, tHrs };
        }

        // ─── ERP NAVIGATION ───
        function navigateERP(page) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('.sidebar-nav .item').forEach(i => i.classList.remove('active'));
            const target = document.getElementById('page-' + page);
            if (target) target.classList.add('active');
            const btn = document.querySelector('.sidebar-nav .item[data-page="' + page + '"]');
            if (btn) btn.classList.add('active');
            const titles = {
                setup: 'System Setup',
                dashboard: 'Executive Dashboard',
                daily: 'Daily Sales',
                products: 'Product Catalog',
                staff: 'Staff Management',
                inventory: 'Inventory Management',
                financials: 'Financials',
                compare: 'Compare Dashboard',
                mtd: 'MTD Analytics',
                monthly: 'Monthly View',
                prodsales: 'Product Sales',
                ai: 'AI Executive Center',
                reports: 'Reports Center',
                exports: 'Export Hub',
                settings: 'System Settings',
                data: 'Data Management'
            };
            document.getElementById('pageTitle').textContent = titles[page] || 'Dashboard';
            document.getElementById('pageSub').textContent = 'Enterprise-grade management system';
            document.getElementById('sidebar').classList.remove('open');
            setTimeout(() => {
                renderAllERP();
                if (page === 'ai') generateAI();
                if (page === 'compare') renderCompare();
                if (page === 'monthly') renderMonthly();
                if (page === 'mtd') renderMTD();
                if (page === 'prodsales') renderProdSales();
                if (page === 'dashboard') renderDashboard();
                if (page === 'reports') renderReports();
                if (page === 'daily') renderDaily();
                if (page === 'products') renderProducts();
                if (page === 'staff') renderStaff();
                if (page === 'inventory') renderInventory();
                if (page === 'financials') renderFinancials();
                if (page === 'data') { updateStorageInfo(); }
            }, 100);
        }

        // ─── SIDEBAR EVENTS ───
        function setupSidebar() {
            document.getElementById('sidebarToggle').addEventListener('click', () => {
                document.getElementById('sidebar').classList.toggle('open');
            });
            document.querySelectorAll('.sidebar-nav .item').forEach(el => {
                el.addEventListener('click', () => {
                    navigateERP(el.dataset.page);
                });
            });
            document.getElementById('fabButton').addEventListener('click', function() {
                openSalesModal();
                this.style.transform = 'scale(0.85)';
                setTimeout(() => { this.style.transform = ''; }, 200);
            });
        }

        // ─── THEME ───
        let darkMode = true;

        function toggleTheme() {
            darkMode = !darkMode;
            document.documentElement.setAttribute('data-theme', darkMode ? '' : 'light');
            document.getElementById('themeToggle').textContent = darkMode ? '🌓' : '🌞';
            saveERPStore();
        }

        // ─── CLOCK ───
        function updateClockERP() {
            const now2 = new Date();
            document.getElementById('clockDisplay').textContent = '🕐 ' + now2.toLocaleTimeString('en', { hour12: false });
        }
        setInterval(updateClockERP, 1000);

        // ─── STORAGE INFO ───
        function updateStorageInfo() {
            try {
                const size = new Blob([localStorage.getItem(STORE_KEY) || '']).size;
                const kb = (size / 1024).toFixed(1);
                const el = document.getElementById('storageInfo');
                if (el) {
                    el.innerHTML =
                        `Current data size: <strong>${kb} KB</strong><br>Products: ${S.prod.length} | Staff: ${S.staff.length} | Days: ${S.daily.length}`;
                }
            } catch (e) { const el = document.getElementById('storageInfo'); if (el) el.textContent = 'Unable to calculate'; }
        }

        // ─── STYLE SWITCHER ───
        function setStyle(style) {
            document.body.className = 'style-' + style;
            document.querySelectorAll('.style-btn').forEach(b => {
                b.classList.toggle('active', b.dataset.style === style);
            });
            localStorage.setItem('core_style', style);
            toast('Style switched to ' + style, 'info');
        }

        // ─── CURRENCY ───
        function changeCurrency(val) {
            S.cfg.currSym = val;
            S.cfg.curr = val;
            saveERPStore();
            toast('Currency: ' + val + ' ' + (CURRENCY_SYMBOLS[val] || val));
            renderAllERP();
        }

        // ─── WORLD CLOCK ───
        function renderWorldClock() {
            const container = document.getElementById('worldClockGrid');
            if (!container) return;
            const timezones = S.customization?.clockTimezones || ['local', 'America/New_York', 'Europe/London', 'Asia/Dubai',
                'Asia/Tokyo'
            ];
            const selected = TIMEZONES.filter(tz => timezones.includes(tz.id) || tz.id === 'local');
            if (!selected.find(tz => tz.id === 'local')) {
                selected.unshift(TIMEZONES.find(tz => tz.id === 'local'));
            }
            container.innerHTML = selected.map(tz => {
                const offset = tz.id === 'local' ? -(new Date().getTimezoneOffset()) / 60 : tz.offset;
                const d = new Date(Date.now() + offset * 3600000);
                const timeStr = d.toLocaleTimeString('en', { hour: '2-digit', minute: '2-digit', second: '2-digit',
                    hour12: false });
                const dateStr = d.toLocaleDateString('en', { month: 'short', day: 'numeric', year: 'numeric' });
                const offsetStr = offset >= 0 ? 'UTC+' + offset : 'UTC' + offset;
                const label = tz.id === 'local' ? 'Local Time' : tz.label;
                const flag = tz.id === 'local' ? '📍' : tz.flag;
                return `<div class="clock-card">
                            <span class="flag">${flag}</span>
                            <div class="city">${label}</div>
                            <div class="time">${timeStr}</div>
                            <div class="date">${dateStr}</div>
                            <div class="offset">${offsetStr}</div>
                        </div>`;
            }).join('');
            const ref = document.getElementById('clockRefreshTime');
            if (ref) ref.textContent = '🔄 ' + new Date().toLocaleTimeString();
        }

        // ─── CUSTOMIZATION ───
        function openCustomizationModal() {
            const cust = S.customization || {};
            const accentColors = ['#d4a843', '#e67e22', '#3498db', '#2ecc71', '#9b59b6', '#e74c3c', '#1abc9c', '#f39c12'];
            const swatches = accentColors.map(c =>
                `<div class="color-swatch ${c === (cust.accentColor || '#d4a843') ? 'active' : ''}" style="background:${c}" onclick="setAccentColor('${c}')"></div>`
            ).join('');
            document.getElementById('colorOptions').innerHTML = swatches;

            const dateFmt = document.getElementById('dateFormatSelect');
            if (dateFmt) dateFmt.value = cust.dateFormat || 'MM/DD/YYYY';

            const tzContainer = document.getElementById('tzOptionsContainer');
            if (tzContainer) {
                const tzList = cust.clockTimezones || ['local', 'America/New_York', 'Europe/London', 'Asia/Dubai',
                    'Asia/Tokyo'
                ];
                tzContainer.innerHTML = TIMEZONES.map(tz =>
                    `<label style="display:flex;align-items:center;gap:8px;cursor:pointer;padding:4px 0;font-size:13px;">
                                <input type="checkbox" ${tzList.includes(tz.id) ? 'checked' : ''} 
                                       onchange="toggleTimezone('${tz.id}', this.checked)" />
                                ${tz.flag} ${tz.label} (${tz.id === 'local' ? 'Local' : 'UTC' + (tz.offset >= 0 ? '+' : '') + tz.offset})
                            </label>`
                ).join('');
            }

            const widgetContainer = document.getElementById('widgetToggles');
            if (widgetContainer) {
                const widgets = [
                    { id: 'clock', label: 'World Clock', desc: 'Show world clock on dashboard' },
                    { id: 'kpis', label: 'KPI Cards', desc: 'Show revenue, budget, achievement KPIs' },
                    { id: 'ai', label: 'AI Intelligence', desc: 'Show AI health score and recommendations' },
                    { id: 'charts', label: 'Trend Charts', desc: 'Show sales trend and comparison charts' },
                    { id: 'catCharts', label: 'Category Charts', desc: 'Show channel mix and top products' },
                    { id: 'bottomCharts', label: 'Bottom Charts', desc: 'Show vs LM and vs LY comparisons' }
                ];
                const w = cust.widgets || {};
                widgetContainer.innerHTML = widgets.map(wg =>
                    `<div class="widget-toggle">
                                <div class="toggle-track ${w[wg.id] !== false ? 'active' : ''}" onclick="toggleWidget('${wg.id}')">
                                    <div class="toggle-thumb"></div>
                                </div>
                                <div class="toggle-label">${wg.label}</div>
                                <div class="toggle-desc">${wg.desc}</div>
                            </div>`
                ).join('');
            }

            openModal('modalCustom');
        }

        function setAccentColor(color) {
            if (!S.customization) S.customization = {};
            S.customization.accentColor = color;
            document.documentElement.style.setProperty('--gold', color);
            document.documentElement.style.setProperty('--gold2', color + '80');
            document.documentElement.style.setProperty('--gold3', color);
            saveERPStore();
            document.querySelectorAll('.color-swatch').forEach(el => {
                el.classList.toggle('active', el.style.background === color);
            });
            toast('Accent color updated', 'success');
        }

        function setDateFormat(format) {
            if (!S.customization) S.customization = {};
            S.customization.dateFormat = format;
            saveERPStore();
            renderWorldClock();
            toast('Date format updated', 'success');
        }

        function toggleTimezone(id, checked) {
            if (!S.customization) S.customization = {};
            if (!S.customization.clockTimezones) {
                S.customization.clockTimezones = ['local', 'America/New_York', 'Europe/London', 'Asia/Dubai',
                    'Asia/Tokyo'
                ];
            }
            if (checked && !S.customization.clockTimezones.includes(id)) {
                S.customization.clockTimezones.push(id);
            } else if (!checked && id !== 'local') {
                S.customization.clockTimezones = S.customization.clockTimezones.filter(t => t !== id);
            }
            saveERPStore();
            renderWorldClock();
        }

        function toggleWidget(id) {
            if (!S.customization) S.customization = {};
            if (!S.customization.widgets) S.customization.widgets = {};
            const current = S.customization.widgets[id] !== false;
            S.customization.widgets[id] = !current;
            saveERPStore();
            applyWidgetVisibility();
            toast((S.customization.widgets[id] ? 'Showing' : 'Hiding') + ' ' + id, 'info');
        }

        function applyWidgetVisibility() {
            const w = S.customization?.widgets || {};
            const map = {
                clock: 'widget-clock',
                kpis: 'widget-kpis',
                ai: 'widget-ai',
                charts: 'widget-charts',
                catCharts: 'widget-cat-charts',
                bottomCharts: 'widget-bottom-charts'
            };
            Object.keys(map).forEach(key => {
                const el = document.getElementById(map[key]);
                if (el) el.style.display = w[key] !== false ? '' : 'none';
            });
        }

        // ─── GLOBAL SEARCH ───
        function globalSearch(query) {
            const results = document.getElementById('globalSearchResults');
            const input = document.getElementById('globalSearchInput');
            if (!query || query.length < 1) {
                results.classList.remove('open');
                return;
            }
            const q = query.toLowerCase().trim();
            const items = [];

            // Search products
            S.prod.forEach(p => {
                if (p.n.toLowerCase().includes(q) || p.c.toLowerCase().includes(q) || p.cat.toLowerCase()
                    .includes(q)) {
                    items.push({ label: p.n, sub: 'Product · ' + p.cat, icon: '🍰', page: 'products' });
                }
            });
            // Search staff
            S.staff.forEach(s => {
                if (s.n.toLowerCase().includes(q) || s.role.toLowerCase().includes(q)) {
                    items.push({ label: s.n, sub: 'Staff · ' + s.role, icon: '👤', page: 'staff' });
                }
            });
            // Search daily notes
            S.daily.forEach((d, i) => {
                const note = S.notes[d.day] || '';
                if (note.toLowerCase().includes(q)) {
                    items.push({ label: 'Day ' + d.day + ' · ' + fmt(d.sales), sub: 'Note: ' + note.slice(0, 30),
                        icon: '📊', page: 'daily' });
                }
            });
            // Search categories
            (S.categories || []).forEach(c => {
                if (c.toLowerCase().includes(q)) {
                    items.push({ label: c, sub: 'Category', icon: '🏷️', page: 'products' });
                }
            });

            if (items.length === 0) {
                results.innerHTML = '<div class="result-empty">No results found for "' + query + '"</div>';
                results.classList.add('open');
                return;
            }

            let html = '';
            const maxResults = 12;
            items.slice(0, maxResults).forEach(item => {
                html += `<div class="result-item" onclick="navigateERP('${item.page}');document.getElementById('globalSearchResults').classList.remove('open');document.getElementById('globalSearchInput').value='';">
                            <span class="result-icon">${item.icon}</span>
                            <span class="result-label">${item.label}</span>
                            <span class="result-sub">${item.sub}</span>
                        </div>`;
            });
            if (items.length > maxResults) {
                html +=
                    `<div class="result-item" style="color:var(--text3);justify-content:center;">+ ${items.length - maxResults} more results</div>`;
            }
            results.innerHTML = html;
            results.classList.add('open');
        }

        // Close search on click outside
        document.addEventListener('click', (e) => {
            const search = document.querySelector('.global-search');
            if (search && !search.contains(e.target)) {
                document.getElementById('globalSearchResults').classList.remove('open');
            }
        });

        // ─── SETUP ───
        function saveSetup() {
            const oldMonth = S.cfg.month,
                oldYear = S.cfg.year;
            S.cfg.name = document.getElementById('setName').value;
            S.cfg.code = document.getElementById('setCode').value;
            S.cfg.month = parseInt(document.getElementById('setMonth').value);
            S.cfg.year = parseInt(document.getElementById('setYear').value);
            S.cfg.target = parseFloat(document.getElementById('setTarget').value) || 85000;
            S.cfg.tax = parseFloat(document.getElementById('setTax').value) || 0;
            S.cfg.svc = parseFloat(document.getElementById('setSvc').value) || 0;
            S.cfg.hrs = document.getElementById('setHrs').value;
            S.cfg.peak = document.getElementById('setPeak').value;
            S.cfg.avg = parseFloat(document.getElementById('setAvg').value) || 24;
            S.cfg.labTgt = parseFloat(document.getElementById('setLabTgt').value) || 30;
            S.cfg.curr = 'SAR';
            S.cfg.currSym = document.getElementById('currencySelect')?.value || 'SAR';

            const newDm = dim(S.cfg.month, S.cfg.year);
            if (oldMonth !== S.cfg.month || oldYear !== S.cfg.year || newDm !== S.daily.length) {
                const newDaily = [];
                const newPq = [];
                for (let i = 1; i <= newDm; i++) {
                    const old = S.daily[i - 1] || {};
                    const lm = PRE_LM[i - 1] || { d: i, s: 0, g: 0 };
                    const ly = PRE_LY[i - 1] || { d: i, s: 0, g: 0 };
                    newDaily.push({
                        day: i,
                        sales: old.sales || 0,
                        guests: old.guests || 0,
                        del: old.del || 0,
                        cApp: old.cApp || 0,
                        dineIn: old.dineIn || 0,
                        lmS: old.lmS || lm.s,
                        lmG: old.lmG || lm.g,
                        lyS: old.lyS || ly.s,
                        lyG: old.lyG || ly.g
                    });
                    const r = { day: i };
                    S.prod.forEach(p => { r[p.c] = (S.pq[i - 1] && S.pq[i - 1][p.c]) || 0; });
                    newPq.push(r);
                }
                S.daily = newDaily;
                S.pq = newPq;
                toast('Auto-generated ' + newDm + ' days for ' + S.cfg.month + '/' + S.cfg.year, 'info');
            }
            saveERPStore();
            toast('Settings saved successfully', 'success');
            renderAllERP();
        }

        // ─── SYSTEM SETTINGS ───
        function saveSystemSettings() {
            S.cfg.name = document.getElementById('setStoreName').value;
            S.cfg.code = document.getElementById('setStoreCode').value;
            S.cfg.currSym = document.getElementById('setSymbol').value || 'SAR';
            S.cfg.curr = document.getElementById('setSymbol').value || 'SAR';
            saveERPStore();
            toast('System settings saved', 'success');
            renderAllERP();
        }

        // ─── EXPORT / IMPORT ───
        function exportFullData() {
            const b = new Blob([JSON.stringify(S, null, 2)], { type: 'application/json' });
            const u = URL.createObjectURL(b);
            const a = document.createElement('a');
            a.href = u;
            a.download = 'CORE_ERP_' + S.cfg.month + '_' + S.cfg.year + '.json';
            a.click();
            URL.revokeObjectURL(u);
            toast('Data exported', 'success');
        }

        function importData(event) {
            const f = event.target.files[0];
            if (!f) return;
            const r = new FileReader();
            r.onload = function(e) {
                try {
                    const data = JSON.parse(e.target.result);
                    if (data.cfg && data.prod) {
                        S = data;
                        saveERPStore();
                        renderAllERP();
                        toast('Data imported successfully', 'success');
                    } else {
                        toast('Invalid data file', 'error');
                    }
                } catch (err) { toast('Error parsing file', 'error'); }
            };
            r.readAsText(f);
            event.target.value = '';
        }

        function backupData() { exportFullData(); }

        function restoreData(event) { importData(event); }

        function resetAll() {
            if (!confirm('⚠️ WARNING: This will erase ALL data. Continue?')) return;
            localStorage.removeItem(STORE_KEY);
            S = defaultERPData();
            saveERPStore();
            toast('All data reset', 'warning');
            renderAllERP();
        }

        function resetAllData() { resetAll(); }

        function loadDemo() {
            const dm = dim(S.cfg.month, S.cfg.year);
            const db = S.cfg.target / dm;
            for (let i = 0; i < dm; i++) {
                const v = (Math.random() - 0.4) * db * 0.6;
                const sales = Math.max(0, Math.round((db + v) * 100) / 100);
                const guests = Math.max(1, Math.round(sales / (15 + Math.random() * 15)));
                const delivery = Math.round(sales * (0.05 + Math.random() * 0.15) * 100) / 100;
                const coreApp = Math.round(sales * (0.02 + Math.random() * 0.08) * 100) / 100;
                S.daily[i].sales = sales;
                S.daily[i].guests = guests;
                S.daily[i].del = delivery;
                S.daily[i].cApp = coreApp;
                S.prod.forEach(p => {
                    if (!S.pq[i]) S.pq[i] = { day: i + 1 };
                    S.pq[i][p.c] = Math.floor(Math.random() * 20) + 2;
                });
            }
            saveERPStore();
            renderAllERP();
            toast('Demo data loaded', 'success');
        }

        // ─── IMPORT LM/LY ───
        function openImportModal() { openModal('modalImport'); }

        function loadPreLM() {
            document.getElementById('imp-type').value = 'lm';
            document.getElementById('imp-data').value = PRE_LM.map(x => x.d + ',' + x.s + ',' + x.g).join('\n');
        }

        function loadPreLY() {
            document.getElementById('imp-type').value = 'ly';
            document.getElementById('imp-data').value = PRE_LY.map(x => x.d + ',' + x.s + ',' + x.g).join('\n');
        }

        function doImportLM() {
            const type = document.getElementById('imp-type').value;
            const lines = document.getElementById('imp-data').value.trim().split('\n');
            let count = 0;
            lines.forEach(line => {
                const parts = line.trim().split(',');
                if (parts.length >= 3) {
                    const day = parseInt(parts[0]) - 1;
                    const sales = parseFloat(parts[1]) || 0;
                    const guests = parseInt(parts[2]) || 0;
                    if (day >= 0 && day < S.daily.length) {
                        if (type === 'lm') { S.daily[day].lmS = sales;
                            S.daily[day].lmG = guests; } else { S.daily[day].lyS = sales;
                            S.daily[day].lyG = guests; }
                        count++;
                    }
                }
            });
            saveERPStore();
            closeModal('modalImport');
            renderAllERP();
            toast('Imported ' + count + ' days of ' + (type === 'lm' ? 'Last Month' : 'Last Year') + ' data', 'success');
        }

        // ─── EXPORT DROPDOWN ───
        function toggleExportMenu(e, btn) {
            e.stopPropagation();
            const menu = btn.parentElement.querySelector('.dropdown-menu');
            document.querySelectorAll('.dropdown-menu').forEach(m => { if (m !== menu) m.classList.remove('open'); });
            menu.classList.toggle('open');
        }
        document.addEventListener('click', () => {
            document.querySelectorAll('.dropdown-menu').forEach(m => m.classList.remove('open'));
        });

        // ─── EXPORT MODAL ───
        function openExportModal() { openModal('modalExport'); }

        function doExport(fmt) {
            calcEngine();
            const sections = [];
            if (document.getElementById('ex-daily').checked) sections.push('daily');
            if (document.getElementById('ex-prod').checked) sections.push('prod');
            if (document.getElementById('ex-staff').checked) sections.push('staff');
            if (document.getElementById('ex-inv').checked) sections.push('inv');
            if (document.getElementById('ex-fin').checked) sections.push('fin');
            if (document.getElementById('ex-comp').checked) sections.push('comp');
            if (sections.length === 0) { toast('Select at least one section', 'warning'); return; }
            const dailyData = S.daily.map(d => ({ ...d }));
            const prodData = S.prod.map(p => ({ ...p }));
            const staffData = S.staff.map(s => ({ ...s }));
            const notesData = { ...S.notes };

            if (fmt === 'json') {
                const payload = { meta: { exported: new Date().toISOString(), store: S.cfg.name, period: S.cfg
                        .month + '/' + S.cfg.year, currency: S.cfg.currSym || 'SAR', sections: sections },
                    data: {} };
                if (sections.includes('daily')) payload.data.daily = dailyData;
                if (sections.includes('prod')) payload.data.products = prodData;
                if (sections.includes('staff')) payload.data.staff = staffData;
                if (sections.includes('inv')) payload.data.inventory = prodData.map(p => ({ code: p.c, name: p.n,
                        cat: p.cat, open: p.open, recv: p.recv, sold: p.sold, close: p.close, reo: p.reo,
                        status: p.close <= p.reo ? 'LOW' : 'OK', value: p.close * p.cost }));
                if (sections.includes('fin')) { const ce = calcEngine();
                    payload.data.financials = { mtdSales: ce.mtdS, mtdGuests: ce.mtdG, laborCost: ce.tPay,
                        target: S.cfg.target }; }
                if (sections.includes('comp')) payload.data.comparison = dailyData.map(d => ({ day: d.day,
                        currSales: d.sales, lmSales: d.lmS, lySales: d.lyS, currGuests: d.guests,
                        lmGuests: d.lmG }));
                const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'CORE_Report_' + S.cfg.month + '_' + S.cfg.year + '_' + Date.now() + '.json';
                a.click();
                URL.revokeObjectURL(url);
                toast('JSON exported', 'success');
            } else if (fmt === 'csv') {
                let csv = '';
                const dm = dim(S.cfg.month, S.cfg.year);
                const db = S.cfg.target / dm;
                const sym = CURRENCY_SYMBOLS[S.cfg.currSym] || S.cfg.currSym || 'SAR';
                csv += 'CORE COFFEE ERP PRO REPORT\n';
                csv += 'Store: ' + S.cfg.name + ' | Period: ' + new Date(S.cfg.year, S.cfg.month - 1, 1).toLocaleString(
                    'en', { month: 'long', year: 'numeric' }) + ' | Currency: ' + sym + '\n\n';
                if (sections.includes('daily')) {
                    csv +=
                        'DAILY SALES\nDay,Date,Budget,Sales,Guests,Delivery,CoreApp,DineIn,Variance,Achieve%,AvgCheck,Notes,LM_Sales,LM_Guests,LM_AvgCheck,LY_Sales,LY_Guests,LY_AvgCheck\n';
                    dailyData.forEach(d => {
                        const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                        csv += d.day + ',' + dateStr + ',' + db + ',' + d.sales + ',' + d.guests + ',' +
                            d.del + ',' + d.cApp + ',' + d.dineIn + ',' + (d.sales - db) + ',' + ((d
                                .ach || 0) * 100).toFixed(1) + '%,' + (d.avg || 0).toFixed(2) +
                            ',"' + (notesData[d.day] || '') + '",' + d.lmS + ',' + d.lmG + ',' + (d
                                .lmAvg || 0).toFixed(2) + ',' + d.lyS + ',' + d.lyG + ',' + (d
                                .lyAvg || 0).toFixed(2) + '\n';
                    });
                    csv += '\n';
                }
                if (sections.includes('prod')) {
                    csv +=
                        'PRODUCTS\nCode,Name,Category,Cost,Price,Margin%,Open,Recv,Sold,Close,Reorder,Status,Revenue,COGS,Profit\n';
                    prodData.forEach(p => {
                        csv += p.c + ',' + p.n + ',' + p.cat + ',' + p.cost + ',' + p.price + ',' +
                            ((p.mar || 0) * 100).toFixed(1) + '%,' + p.open + ',' + p.recv + ',' + p
                            .sold + ',' + p.close + ',' + p.reo + ',' + (p.close <= p.reo ? 'LOW' :
                                'OK') + ',' + p.rev + ',' + p.cogs + ',' + p.prof + '\n';
                    });
                    csv += '\n';
                }
                if (sections.includes('staff')) {
                    csv += 'STAFF\nID,Name,Role,Rate,Status,MTD_Hrs,Base_Pay,OT_Hrs,OT_Pay,Total_Pay,Labor%\n';
                    staffData.forEach(s => {
                        csv += s.id + ',' + s.n + ',' + s.role + ',' + s.rate + ',' + s.stat + ',' +
                            s.hrs + ',' + s.base + ',' + s.ot + ',' + s.otPay + ',' + s.tot + ',' +
                            ((s.lab || 0) * 100).toFixed(2) + '%\n';
                    });
                    csv += '\n';
                }
                if (sections.includes('inv')) {
                    csv +=
                        'INVENTORY\nCode,Name,Category,UnitCost,Open,Recv,Sold,Close,Reorder,Status,StockValue,ReorderQty,DaysLeft\n';
                    prodData.forEach(p => {
                        const dl = p.sold > 0 ? Math.round(p.close / (p.sold / dm)) : 99;
                        const rq = Math.max(0, p.reo * 2 - p.close);
                        csv += p.c + ',' + p.n + ',' + p.cat + ',' + p.cost + ',' + p.open + ',' + p
                            .recv + ',' + p.sold + ',' + p.close + ',' + p.reo + ',' + (p.close <=
                                p.reo ? 'LOW' : 'OK') + ',' + (p.close * p.cost) + ',' + rq + ',' +
                            dl + '\n';
                    });
                    csv += '\n';
                }
                if (sections.includes('fin')) {
                    const ce = calcEngine();
                    const rev = ce.mtdS + (ce.mtdS * (S.cfg.svc / 100));
                    let tc = 0;
                    prodData.forEach(p => tc += p.cogs);
                    const gp = rev - tc;
                    const opex = ce.tPay + (S.cfg.rent || 4000) + (S.cfg.mkt || 0) + (S.cfg.sup || 2000);
                    const ebit = gp - opex;
                    const tax = ebit > 0 ? ebit * 0.05 : 0;
                    const net = ebit - tax;
                    csv += 'FINANCIALS\nItem,Amount\n';
                    csv += 'Gross Sales,' + ce.mtdS + '\nService Charge,' + (ce.mtdS * (S.cfg.svc / 100)) +
                        '\nTotal Revenue,' + rev + '\n';
                    csv += 'Total COGS,' + tc + '\nGross Profit,' + gp + '\n';
                    csv += 'Labor Cost,' + ce.tPay + '\nRent,' + (S.cfg.rent || 4000) + '\nMarketing,' + (S
                        .cfg.mkt || 0) + '\nSupplies,' + (S.cfg.sup || 2000) + '\nTotal OpEx,' + opex +
                        '\n';
                    csv += 'EBIT,' + ebit + '\nTax (5%),' + tax + '\nNet Profit,' + net + '\n\n';
                }
                if (sections.includes('comp')) {
                    csv +=
                        'COMPARISON\nDay,Date,CurrSales,LMSales,LYSales,CurrGuests,LMGuests,LYGuests,SalesVsLM%,SalesVsLY%\n';
                    dailyData.forEach(d => {
                        const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                        const spLM = d.lmS > 0 ? ((d.sales - d.lmS) / d.lmS) * 100 : 0;
                        const spLY = d.lyS > 0 ? ((d.sales - d.lyS) / d.lyS) * 100 : 0;
                        csv += d.day + ',' + dateStr + ',' + d.sales + ',' + d.lmS + ',' + d.lyS + ',' +
                            d.guests + ',' + d.lmG + ',' + d.lyG + ',' + spLM.toFixed(1) + '%,' +
                            spLY.toFixed(1) + '%\n';
                    });
                }
                const blob = new Blob([csv], { type: 'text/csv' });
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = 'CORE_Report_' + S.cfg.month + '_' + S.cfg.year + '_' + Date.now() + '.csv';
                a.click();
                URL.revokeObjectURL(url);
                toast('CSV exported', 'success');
            } else if (fmt === 'pdf') {
                const win = window.open('', '_blank');
                if (!win) { toast('Please allow popups', 'warning'); return; }
                const ce = calcEngine();
                const dm = dim(S.cfg.month, S.cfg.year);
                const rev = ce.mtdS + (ce.mtdS * (S.cfg.svc / 100));
                let tc = 0;
                prodData.forEach(p => tc += p.cogs);
                const gp = rev - tc;
                const opex = ce.tPay + (S.cfg.rent || 4000) + (S.cfg.mkt || 0) + (S.cfg.sup || 2000);
                const ebit = gp - opex;
                const tax = ebit > 0 ? ebit * 0.05 : 0;
                const net = ebit - tax;
                const ach = (S.cfg.target > 0 ? ce.mtdS / S.cfg.target : 0) * 100;
                const sym = CURRENCY_SYMBOLS[S.cfg.currSym] || S.cfg.currSym || 'SAR';
                let html2 =
                    '<html><head><title>CORE Report</title><style>body{font-family:Arial,sans-serif;padding:40px;max-width:900px;margin:0 auto}h1{color:#2C1810;border-bottom:3px solid #C9A227;padding-bottom:10px}h2{color:#5D4037;margin-top:30px}table{width:100%;border-collapse:collapse;margin:15px 0;font-size:12px}th{background:#2C1810;color:#fff;padding:8px;text-align:left}td{padding:6px 8px;border-bottom:1px solid #ddd}.num{text-align:right}.ok{color:#2E7D32;font-weight:bold}.bad{color:#C62828;font-weight:bold}.summary{background:#F5F0EB;padding:20px;border-radius:8px;margin:20px 0}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px;margin:20px 0}.card{background:#fff;border:1px solid #E8DDD4;padding:15px;border-radius:8px;text-align:center}.card h3{margin:0;color:#5D4037;font-size:12px;text-transform:uppercase}.card .big{font-size:22px;font-weight:bold;color:#2C1810;margin-top:5px}@media print{body{padding:20px}}</style></head><body>';
                html2 += '<h1>☕ ' + S.cfg.name + '</h1><p style="color:#666">Monthly Performance Report — ' + new Date(
                    S.cfg.year, S.cfg.month - 1, 1).toLocaleString('en', { month: 'long', year: 'numeric' }) +
                    '<br>Currency: ' + sym + '<br>Generated: ' + new Date().toLocaleString() + '</p>';
                html2 +=
                    '<div class="grid"><div class="card"><h3>MTD Sales</h3><div class="big">' + fmt(ce.mtdS) +
                    '</div></div><div class="card"><h3>Guests</h3><div class="big">' + ce.mtdG +
                    '</div></div><div class="card"><h3>Achievement</h3><div class="big">' + ach.toFixed(1) +
                    '%</div></div><div class="card"><h3>Net Profit</h3><div class="big">' + fmt(net) +
                    '</div></div><div class="card"><h3>Labor %</h3><div class="big">' + (ce.mtdS > 0 ? (ce.tPay /
                        ce.mtdS * 100).toFixed(1) : 0) + '%</div></div><div class="card"><h3>Avg Check</h3><div class="big">' +
                    fmt(ce.mtdG > 0 ? ce.mtdS / ce.mtdG : 0) + '</div></div></div>';
                if (sections.includes('daily')) {
                    html2 +=
                        '<h2>📊 Daily Sales</h2><table><thead><tr><th>Day</th><th>Date</th><th>Sales</th><th>Guests</th><th>Delivery</th><th>Core App</th><th>Dine-In</th><th>Avg Check</th><th>LM Avg Check</th><th>LY Avg Check</th><th>vs Budget</th></tr></thead><tbody>';
                    dailyData.forEach(d => {
                        const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                        html2 += '<tr><td>' + d.day + '</td><td>' + dateStr + '</td><td class="num">' +
                            fmt(d.sales) + '</td><td class="num">' + d.guests +
                            '</td><td class="num">' + fmt(d.del) + '</td><td class="num">' + fmt(d
                                .cApp) + '</td><td class="num">' + fmt(d.dineIn) +
                            '</td><td class="num">' + fmt(d.avg) + '</td><td class="num">' + fmt(d
                                .lmAvg || 0) + '</td><td class="num">' + fmt(d.lyAvg || 0) +
                            '</td><td class="num ' + (d.var >= 0 ? 'ok' : 'bad') + '">' + fmt(d
                                .var) + '</td></tr>';
                    });
                    html2 += '</tbody></table>';
                }
                if (sections.includes('prod')) {
                    html2 +=
                        '<h2>🍰 Product Performance</h2><table><thead><tr><th>Rank</th><th>Code</th><th>Product</th><th>Category</th><th>Units</th><th>Revenue</th><th>COGS</th><th>Profit</th><th>Margin</th></tr></thead><tbody>';
                    const stats = prodData.map(p => ({ ...p })).sort((a, b) => b.rev - a.rev);
                    stats.forEach((p, i) => {
                        html2 += '<tr><td>' + (i + 1) + '</td><td>' + p.c + '</td><td>' + p.n +
                            '</td><td>' + p.cat + '</td><td class="num">' + p.sold +
                            '</td><td class="num">' + fmt(p.rev) + '</td><td class="num">' + fmt(
                                p.cogs) + '</td><td class="num">' + fmt(p.prof) +
                            '</td><td class="num">' + ((p.mar || 0) * 100).toFixed(1) +
                            '%</td></tr>';
                    });
                    html2 += '</tbody></table>';
                }
                if (sections.includes('staff')) {
                    html2 +=
                        '<h2>👥 Staff Summary</h2><table><thead><tr><th>ID</th><th>Name</th><th>Role</th><th>Status</th><th>Hours</th><th>OT</th><th>Base Pay</th><th>OT Pay</th><th>Total Pay</th></tr></thead><tbody>';
                    staffData.forEach(s => {
                        html2 += '<tr><td>' + s.id + '</td><td>' + s.n + '</td><td>' + s.role +
                            '</td><td>' + s.stat + '</td><td class="num">' + s.hrs +
                            '</td><td class="num">' + s.ot + '</td><td class="num">' + fmt(s
                            .base) + '</td><td class="num">' + fmt(s.otPay) +
                            '</td><td class="num">' + fmt(s.tot) + '</td></tr>';
                    });
                    html2 += '</tbody></table>';
                }
                if (sections.includes('fin')) {
                    html2 += '<h2>💰 Financial Summary</h2><div class="summary"><table>';
                    html2 += '<tr><td>Gross Sales</td><td class="num">' + fmt(ce.mtdS) + '</td></tr>';
                    html2 += '<tr><td>Service Charge</td><td class="num">' + fmt(ce.mtdS * (S.cfg.svc / 100)) +
                        '</td></tr>';
                    html2 += '<tr><td><strong>Total Revenue</strong></td><td class="num"><strong>' + fmt(rev) +
                        '</strong></td></tr>';
                    html2 += '<tr><td>Total COGS</td><td class="num">' + fmt(tc) + '</td></tr>';
                    html2 += '<tr><td><strong>Gross Profit</strong></td><td class="num"><strong>' + fmt(gp) +
                        '</strong></td></tr>';
                    html2 += '<tr><td>Labor Cost</td><td class="num">' + fmt(ce.tPay) + '</td></tr>';
                    html2 += '<tr><td>Rent & Utilities</td><td class="num">' + fmt(S.cfg.rent || 4000) +
                        '</td></tr>';
                    html2 += '<tr><td>Marketing</td><td class="num">' + fmt(S.cfg.mkt || 0) + '</td></tr>';
                    html2 += '<tr><td>Supplies & Misc</td><td class="num">' + fmt(S.cfg.sup || 2000) +
                        '</td></tr>';
                    html2 += '<tr><td><strong>Total OpEx</strong></td><td class="num"><strong>' + fmt(opex) +
                        '</strong></td></tr>';
                    html2 += '<tr><td><strong>EBIT</strong></td><td class="num"><strong>' + fmt(ebit) +
                        '</strong></td></tr>';
                    html2 += '<tr><td>Tax (5%)</td><td class="num">' + fmt(tax) + '</td></tr>';
                    html2 += '<tr><td><strong>NET PROFIT</strong></td><td class="num"><strong style="color:#2E7D32;font-size:16px">' +
                        fmt(net) + '</strong></td></tr>';
                    html2 += '</table></div>';
                }
                html2 +=
                    '<div style="margin-top:40px;padding-top:20px;border-top:2px solid #E8DDD4;color:#999;font-size:11px;text-align:center">Developed by SAIDUR RAHAMAN | CORE Coffee ERP Pro | Confidential Report</div>';
                html2 += '</body></html>';
                win.document.write(html2);
                win.document.close();
                win.focus();
                setTimeout(() => win.print(), 500);
                toast('PDF report generated', 'success');
            } else if (fmt === 'print') {
                window.print();
                toast('Print view opened', 'info');
            }
            closeModal('modalExport');
        }

        // ─── EXPORT TAB DATA ───
        function exportTabData(tab, format) {
            let data = [];
            let headers = [];
            let filename = tab + '_export';

            const dailyData = S.daily.map(d => ({ ...d }));

            switch (tab) {
                case 'daily':
                    data = dailyData;
                    headers = ['Day', 'Date', 'Budget', 'Sales', 'Guests', 'Delivery', 'CoreApp', 'DineIn', 'Variance',
                        'Achieve%', 'AvgCheck', 'Notes', 'LM_Sales', 'LM_Guests', 'LM_AvgCheck', 'LY_Sales',
                        'LY_Guests', 'LY_AvgCheck'
                    ];
                    break;
                case 'products':
                    data = S.prod;
                    headers = ['Code', 'Name', 'Category', 'Cost', 'Price', 'Margin%', 'Open', 'Received', 'Sold',
                        'Closing', 'Reorder', 'Status', 'Revenue', 'COGS', 'Profit'
                    ];
                    break;
                case 'inventory':
                    data = S.prod.map(p => {
                        const closing = p.open + p.recv - p.sold;
                        return { ...p, closing, status: closing < p.reo ? 'Critical' : closing < p.reo * 2 ?
                                'Low' : 'OK', value: closing * p.cost, reorderQty: Math.max(0, p.reo * 2 -
                                closing), daysLeft: p.sold > 0 ? Math.round(closing / (p.sold / 30)) :
                                '∞' };
                    });
                    headers = ['Code', 'Name', 'Category', 'UnitCost', 'UnitPrice', 'Margin%', 'Open', 'Received',
                        'Sold', 'Closing', 'Reorder', 'Status', 'Value', 'ReorderQty', 'DaysLeft'
                    ];
                    break;
                case 'monthly':
                    data = dailyData.map(d => ({ Date: d.day, Day: formatDate(S.cfg.year, S.cfg.month, d.day),
                        Sales: d.sales, Budget: S.cfg.target / S.daily.length, Variance: d.var, Achieve: (d
                            .ach || 0) * 100, Guests: d.guests, AvgCheck: d.avg, DineIn: d.dineIn,
                        Delivery: d.del, App: d.cApp, LmSales: d.lmS, VsLm: d.lmS > 0 ? ((d.sales - d
                            .lmS) / d.lmS) * 100 : 0, LySales: d.lyS, VsLy: d.lyS > 0 ? ((d.sales - d
                            .lyS) / d.lyS) * 100 : 0 }));
                    headers = ['Date', 'Day', 'Sales', 'Budget', 'Variance', 'Achieve%', 'Guests', 'AvgCheck',
                        'DineIn', 'Delivery', 'App', 'LmSales', 'VsLm%', 'LySales', 'VsLy%'
                    ];
                    break;
                case 'staff':
                    data = S.staff;
                    headers = ['ID', 'Name', 'Role', 'Rate/Hr', 'Joined', 'Status', 'MTD Hrs', 'Base Pay', 'OT Hrs',
                        'OT Pay', 'Total Pay', 'Labor%'
                    ];
                    break;
                case 'financials':
                    const rev = S.prod.reduce((s, p) => s + p.sold * p.price, 0);
                    const cogs = S.prod.reduce((s, p) => s + p.sold * p.cost, 0);
                    const gp = rev - cogs;
                    data = [{ Item: 'Gross Revenue', Amount: rev, Pct: 100 },
                    { Item: 'COGS', Amount: cogs, Pct: rev > 0 ? (cogs / rev) * 100 : 0 },
                    { Item: 'Gross Profit', Amount: gp, Pct: rev > 0 ? (gp / rev) * 100 : 0 },
                    { Item: 'Est. Waste (3%)', Amount: rev * 0.03, Pct: 3 },
                    { Item: 'Net Profit', Amount: gp - rev * 0.03, Pct: rev > 0 ? ((gp - rev * 0.03) / rev) *
                            100 : 0 }];
                    headers = ['Item', 'Amount', 'Pct of Revenue'];
                    break;
                default:
                    toast('Export not available for this section', 'warning');
                    return;
            }

            switch (format) {
                case 'csv':
                    let csv = headers.join(',') + '\n';
                    data.forEach(row => {
                        const vals = headers.map(h => {
                            let v = row[h] !== undefined ? row[h] : '';
                            if (typeof v === 'string' && (v.includes(',') || v.includes('"'))) v = '"' +
                                v.replace(/"/g, '""') + '"';
                            return v;
                        });
                        csv += vals.join(',') + '\n';
                    });
                    const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8' });
                    downloadBlob(blob, filename + '.csv');
                    toast('CSV exported', 'success');
                    break;
                case 'json':
                    const blob2 = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                    downloadBlob(blob2, filename + '.json');
                    toast('JSON exported', 'success');
                    break;
                case 'excel':
                    try {
                        const wsData = [headers];
                        data.forEach(row => {
                            wsData.push(headers.map(h => row[h] !== undefined ? row[h] : ''));
                        });
                        const wb = XLSX.utils.book_new();
                        const ws = XLSX.utils.aoa_to_sheet(wsData);
                        XLSX.utils.book_append_sheet(wb, ws, 'Data');
                        const wbout = XLSX.write(wb, { bookType: 'xlsx', type: 'array' });
                        const blob3 = new Blob([wbout],
                        { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
                        downloadBlob(blob3, filename + '.xlsx');
                        toast('Excel exported', 'success');
                    } catch (e) {
                        toast('Excel export failed, try CSV', 'error');
                        console.error(e);
                    }
                    break;
                case 'pdf':
                    const win = window.open('', '_blank');
                    if (!win) { toast('Please allow popups for PDF export', 'warning'); return; }
                    let html =
                        `<html><head><title>${filename}</title><style>body{font-family:'Segoe UI',sans-serif;padding:20px;background:#fff;color:#222}h1{font-size:20px;color:#2C1810;border-bottom:2px solid #C9A227;padding-bottom:10px}table{width:100%;border-collapse:collapse;font-size:11px;margin-top:16px}th{background:#5D4037;color:#fff;padding:8px 10px;text-align:left;font-size:10px;text-transform:uppercase}td{padding:6px 10px;border-bottom:1px solid #ddd}.footer{margin-top:24px;font-size:10px;color:#888;text-align:center}</style></head><body>
                    <h1>📊 ${filename.replace('_',' ').toUpperCase()}</h1>
                    <p style="color:#666;font-size:12px">Generated: ${new Date().toLocaleString()}</p>
                    <table><thead><tr>`;
                    headers.forEach(h => html += `<th>${h}</th>`);
                    html += `</tr></thead><tbody>`;
                    data.forEach(row => {
                        html += `<tr>`;
                        headers.forEach(h => {
                            const v = row[h] !== undefined ? row[h] : '';
                            html += `<td>${v}</td>`;
                        });
                        html += `</tr>`;
                    });
                    html += `</tbody></table>
                        <div class="footer">CORE Coffee & Roastery — Enterprise ERP Pro</div>
                    </body></html>`;
                    win.document.write(html);
                    win.document.close();
                    setTimeout(() => { win.print();
                        setTimeout(() => win.close(), 1000); }, 300);
                    toast('PDF export opened', 'info');
                    break;
                default:
                    toast('Unknown format', 'error');
            }
        }

        function downloadBlob(blob, filename) {
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            setTimeout(() => URL.revokeObjectURL(url), 1000);
        }

        // ─── REPORT GENERATOR ───
        let selectedReportType = 'sales';
        let reportChartInstances = {};

        function openReportGenerator() {
            document.querySelectorAll('.opt-card').forEach(el => el.style.borderColor = 'transparent');
            const first = document.querySelector('.opt-card[data-type="sales"]');
            if (first) { first.style.borderColor = 'var(--gold)';
                selectedReportType = 'sales'; }
            document.getElementById('reportGenPreview').style.display = 'none';
            openModal('modalReport');
        }

        function selectReportType(el, type) {
            document.querySelectorAll('.opt-card').forEach(c => c.style.borderColor = 'transparent');
            el.style.borderColor = 'var(--gold)';
            selectedReportType = type;
        }

        function generateReportNow() {
            const period = document.getElementById('reportPeriod').value;
            const html = generateReportHTML(selectedReportType, period);
            const preview = document.getElementById('reportGenPreview');
            const body = document.getElementById('reportGenBody');
            preview.style.display = 'block';
            body.innerHTML = html;
            document.getElementById('reportPreview').innerHTML = html;
            setTimeout(() => initReportCharts(), 300);
            toast('✅ Report generated successfully!', 'success');
        }

        function generateReportHTML(type, period) {
            const now2 = new Date();
            const monthName = now2.toLocaleString('en', { month: 'long' });
            const year = now2.getFullYear();
            const storeName = S.cfg.name || 'CORE Coffee & Roastery';
            const totalSales = S.daily.reduce((s, d) => s + d.sales, 0);
            const totalBudget = S.daily.reduce((s, d) => s + d.budget ? d.budget : S.cfg.target / S.daily.length, 0);
            const variance = totalSales - totalBudget;
            const achieve = totalBudget > 0 ? (totalSales / totalBudget) * 100 : 0;
            const totalGuests = S.daily.reduce((s, d) => s + d.guests, 0);
            const avgCheck = totalGuests > 0 ? totalSales / totalGuests : 0;
            const totalDine = S.daily.reduce((s, d) => s + d.dineIn, 0);
            const totalDel = S.daily.reduce((s, d) => s + d.del, 0);
            const totalApp = S.daily.reduce((s, d) => s + d.cApp, 0);
            const dinePct = totalSales > 0 ? (totalDine / totalSales) * 100 : 0;
            const delPct = totalSales > 0 ? (totalDel / totalSales) * 100 : 0;
            const appPct = totalSales > 0 ? (totalApp / totalSales) * 100 : 0;
            const daysWithData = S.daily.filter(d => d.sales > 0).length;
            const avgDaily = daysWithData > 0 ? totalSales / daysWithData : 0;
            const lmTotal = S.daily.reduce((s, d) => s + d.lmS, 0);
            const vsLm = lmTotal > 0 ? ((totalSales - lmTotal) / lmTotal) * 100 : 0;
            const lyTotal = S.daily.reduce((s, d) => s + d.lyS, 0);
            const vsLy = lyTotal > 0 ? ((totalSales - lyTotal) / lyTotal) * 100 : 0;
            const invVal = getInventoryValue();
            const topProducts = [...S.prod].sort((a, b) => (b.sold * b.price) - (a.sold * a.price)).slice(0, 5);

            let html = `
                <div class="report-container">
                    <div class="report-header">
                        <div class="report-header-left">
                            <h1>☕ ${storeName}</h1>
                            <div class="sub">${monthName} ${year} — ${type.charAt(0).toUpperCase() + type.slice(1)} Report</div>
                        </div>
                        <div class="report-header-right">
                            <div><span class="badge">${type.toUpperCase()}</span></div>
                            <div>Generated: ${now2.toLocaleString()}</div>
                            <div>Currency: ${S.cfg.currSym || 'SAR'}</div>
                            <div>Period: ${period === 'current' ? 'Month-to-Date' : period === 'last' ? 'Last Month' : 'Current Quarter'}</div>
                        </div>
                    </div>
                    <div class="report-grid">
                        <div class="report-card ok"><div class="label">Total Revenue</div><div class="value">${fmt(totalSales)}</div><div class="change up">▲ vs LM: ${fmtPct(vsLm)}</div></div>
                        <div class="report-card"><div class="label">Budget</div><div class="value">${fmt(totalBudget)}</div><div class="change ${variance>=0?'up':'dn'}">${variance>=0?'▲':'▼'} ${fmt(variance)}</div></div>
                        <div class="report-card ${achieve>=100?'ok':'warn'}"><div class="label">Achievement</div><div class="value">${fmtPct(achieve)}</div><div class="change ${achieve>=100?'up':'dn'}">${achieve>=100?'✅ On Target':'⚠️ Below Target'}</div></div>
                        <div class="report-card info"><div class="label">Avg Daily Sales</div><div class="value">${fmt(avgDaily)}</div><div class="change">${daysWithData} days</div></div>
                        <div class="report-card ok"><div class="label">Total Guests</div><div class="value">${fmtInt(totalGuests)}</div><div class="change">Avg Check: ${fmt(avgCheck)}</div></div>
                        <div class="report-card info"><div class="label">Inventory Value</div><div class="value">${fmt(invVal)}</div><div class="change">${S.prod.length} products</div></div>
                        <div class="report-card warn"><div class="label">vs Last Year</div><div class="value">${vsLy>=0?'▲':'▼'} ${fmtPct(Math.abs(vsLy))}</div><div class="change ${vsLy>=0?'up':'dn'}">${vsLy>=0?'Growth':'Decline'}</div></div>
                        <div class="report-card"><div class="label">Channel Mix</div><div class="value" style="font-size:16px">🍽️ ${fmtPct(dinePct)} | 🛵 ${fmtPct(delPct)} | 📱 ${fmtPct(appPct)}</div><div class="change">Dine-In / Delivery / App</div></div>
                    </div>
                    <div class="report-chart-grid">
                        <div class="report-chart-box"><h4>📈 Daily Sales Trend</h4><div class="chart-wrap"><canvas id="reportTrendChart"></canvas></div></div>
                        <div class="report-chart-box"><h4>📊 Channel Distribution</h4><div class="chart-wrap"><canvas id="reportChannelChart"></canvas></div></div>
                    </div>
                    <div class="report-section-title">📅 Weekly Performance</div>
                    <table class="report-table"><thead><tr><th>Week</th><th>Sales</th><th>Budget</th><th>Variance</th><th>Achieve%</th><th>Guests</th><th>Avg Check</th><th>Status</th></tr></thead><tbody>`;

            const dm = S.daily.length;
            for (let w = 0; w < 5; w++) {
                const start = w * 7;
                const end = Math.min(start + 7, dm);
                if (start >= dm) break;
                const wData = S.daily.slice(start, end);
                const ws = wData.reduce((s, d) => s + d.sales, 0);
                const wb = wData.reduce((s, d) => s + (d.budget || S.cfg.target / dm), 0);
                const wv = ws - wb;
                const wa = wb > 0 ? (ws / wb) * 100 : 0;
                const wg = wData.reduce((s, d) => s + d.guests, 0);
                const wac = wg > 0 ? ws / wg : 0;
                const status = wa >= 100 ? 'good' : wa >= 80 ? 'avg' : 'poor';
                const statusLabel = wa >= 100 ? '✅ Good' : wa >= 80 ? '⚠️ Avg' : '❌ Poor';
                html += `<tr><td>Week ${w+1}</td><td class="num">${fmt(ws)}</td><td class="num">${fmt(wb)}</td><td class="num ${wv>=0?'up':'dn'}">${fmt(wv)}</td><td class="num">${fmtPct(wa)}</td><td class="num">${fmtInt(wg)}</td><td class="num">${fmt(wac)}</td><td><span class="status-badge ${status}">${statusLabel}</span></td></tr>`;
            }

            html += `</tbody></table>
                    <div class="report-section-title">📋 Daily Breakdown <span class="badge-count">${S.daily.length} days</span></div>
                    <table class="report-table"><thead><tr><th>Day</th><th>Date</th><th>Sales</th><th>Budget</th><th>Var</th><th>Ach%</th><th>Guests</th><th>AvgCk</th><th>Dine-In</th><th>Delivery</th><th>App</th><th>vs LM%</th><th>vs LY%</th></tr></thead><tbody>`;

            S.daily.forEach(d => {
                const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                const vsLmDay = d.lmS > 0 ? ((d.sales - d.lmS) / d.lmS) * 100 : 0;
                const vsLyDay = d.lyS > 0 ? ((d.sales - d.lyS) / d.lyS) * 100 : 0;
                html += `<tr>
                            <td>${d.day}</td><td>${dateStr}</td>
                            <td class="num">${fmt(d.sales)}</td><td class="num">${fmt(d.budget || S.cfg.target / dm)}</td>
                            <td class="num ${d.var>=0?'up':'dn'}">${fmt(d.var)}</td>
                            <td class="num">${fmtPct(d.ach*100)}</td>
                            <td class="num">${d.guests}</td><td class="num">${fmt(d.avg)}</td>
                            <td class="num">${fmt(d.dineIn)}</td><td class="num">${fmt(d.del)}</td>
                            <td class="num">${fmt(d.cApp)}</td>
                            <td class="num ${vsLmDay>=0?'up':'dn'}">${fmtPct(vsLmDay)}</td>
                            <td class="num ${vsLyDay>=0?'up':'dn'}">${fmtPct(vsLyDay)}</td>
                        </tr>`;
            });

            html += `</tbody></table>
                    <div class="report-section-title">🏆 Top 5 Products</div>
                    <table class="report-table"><thead><tr><th>Rank</th><th>Product</th><th>Category</th><th>Units</th><th>Revenue</th><th>Margin</th></tr></thead><tbody>`;
            topProducts.forEach((p, i) => {
                const margin = p.price > 0 ? ((p.price - p.cost) / p.price) * 100 : 0;
                html +=
                    `<tr><td>#${i+1}</td><td><strong>${p.n}</strong></td><td>${p.cat}</td><td class="num">${p.sold}</td><td class="num">${fmt(p.sold * p.price)}</td><td class="num">${fmtPct(margin)}</td></tr>`;
            });
            html += `</tbody></table>
                    <div class="report-footer">
                        <div><strong>${storeName}</strong> — ${monthName} ${year}</div>
                        <div>Generated by CORE Coffee ERP Pro v${APP_VERSION}</div>
                        <div>Developed by <strong>SAIDUR RAHAMAN</strong></div>
                    </div>
                </div>`;
            return html;
        }

        function initReportCharts() {
            const ctx1 = document.getElementById('reportTrendChart')?.getContext('2d');
            if (ctx1) {
                if (reportChartInstances.trend) reportChartInstances.trend.destroy();
                const labels = S.daily.map(d => d.day);
                const sales = S.daily.map(d => d.sales);
                const budgets = S.daily.map(d => d.budget || S.cfg.target / S.daily.length);
                const lm = S.daily.map(d => d.lmS);
                reportChartInstances.trend = new Chart(ctx1, {
                    type: 'line',
                    data: {
                        labels,
                        datasets: [
                            { label: 'Actual', data: sales, borderColor: '#d4a843',
                                backgroundColor: 'rgba(212,168,67,0.1)', fill: true, tension: 0.3 },
                            { label: 'Budget', data: budgets, borderColor: '#5D4037', borderDash: [5, 5],
                                pointRadius: 0, tension: 0.3 },
                            { label: 'Last Month', data: lm, borderColor: '#2ecc71', borderDash: [3, 3],
                                pointRadius: 0, tension: 0.3 }
                        ]
                    },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'top',
                                labels: { boxWidth: 12, font: { size: 9 } } } }, scales: { y: { beginAtZero: true } } }
                });
            }

            const ctx2 = document.getElementById('reportChannelChart')?.getContext('2d');
            if (ctx2) {
                if (reportChartInstances.channel) reportChartInstances.channel.destroy();
                const totalDine = S.daily.reduce((s, d) => s + d.dineIn, 0);
                const totalDel = S.daily.reduce((s, d) => s + d.del, 0);
                const totalApp = S.daily.reduce((s, d) => s + d.cApp, 0);
                reportChartInstances.channel = new Chart(ctx2, {
                    type: 'doughnut',
                    data: { labels: ['Dine-In', 'Delivery', 'Core App'], datasets: [{ data: [totalDine, totalDel,
                            totalApp
                        ], backgroundColor: ['#d4a843', '#5D4037', '#2ecc71'] }] },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'right',
                                labels: { boxWidth: 12, font: { size: 9 } } } } }
                });
            }
        }

        // ─── EXPORT REPORT ───
        function exportReport(format) {
            const content = document.getElementById('reportPreview');
            if (!content || !content.innerHTML || content.innerHTML.trim() === '') {
                toast('Generating report first...', 'info');
                const html = generateReportHTML('sales', 'current');
                content.innerHTML = html;
                setTimeout(() => initReportCharts(), 200);
                setTimeout(() => exportReport(format), 400);
                return;
            }

            const now2 = new Date();
            const filename = 'CORE_Report_' + now2.toISOString().slice(0, 10);

            if (format === 'pdf') {
                const win = window.open('', '_blank');
                if (!win) { toast('Please allow popups for PDF export', 'warning'); return; }
                const html = `
                    <html><head><title>CORE Sales Report</title>
                    <style>body{font-family:'Segoe UI',sans-serif;padding:20px;background:#fff;color:#1a0f0a;max-width:1200px;margin:0 auto}
                    .report-container{background:#fff;padding:20px}
                    .report-header{display:flex;justify-content:space-between;align-items:center;padding-bottom:20px;border-bottom:3px solid #C9A227;margin-bottom:24px}
                    .report-header-left h1{font-size:24px;font-weight:800;color:#1a0f0a}
                    .report-header-left .sub{font-size:13px;color:#666}
                    .report-header-right{text-align:right;font-size:12px;color:#666;line-height:1.6}
                    .report-header-right .badge{background:#C9A227;color:#fff;padding:4px 14px;border-radius:20px;font-weight:700;font-size:11px;display:inline-block}
                    .report-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-bottom:24px}
                    .report-card{background:#f8f5f0;border-radius:10px;padding:16px 18px;border-left:4px solid #C9A227}
                    .report-card .label{font-size:10px;text-transform:uppercase;letter-spacing:0.8px;color:#666;font-weight:600}
                    .report-card .value{font-size:22px;font-weight:800;color:#1a0f0a}
                    .report-card .change{font-size:11px;font-weight:600;margin-top:4px}
                    .report-card .change.up{color:#2E7D32}
                    .report-card .change.dn{color:#C62828}
                    .report-card.ok{border-left-color:#2E7D32}
                    .report-card.warn{border-left-color:#F57F17}
                    .report-card.info{border-left-color:#1565C0}
                    .report-section-title{font-size:16px;font-weight:700;color:#1a0f0a;margin:24px 0 12px 0;padding-bottom:6px;border-bottom:2px solid #ebe5dd}
                    .report-section-title .badge-count{background:#C9A227;color:#fff;font-size:10px;padding:2px 10px;border-radius:12px;font-weight:600}
                    .report-table{width:100%;border-collapse:collapse;font-size:11px;margin-bottom:16px}
                    .report-table th{background:#1a0f0a;color:#fff;padding:8px 12px;text-align:left;font-weight:600;font-size:9px;text-transform:uppercase;letter-spacing:0.5px}
                    .report-table td{padding:6px 12px;border-bottom:1px solid #ebe5dd}
                    .report-table .num{text-align:right}
                    .report-table .up{color:#2E7D32}
                    .report-table .dn{color:#C62828}
                    .status-badge{display:inline-block;padding:2px 10px;border-radius:12px;font-size:9px;font-weight:700;text-transform:uppercase}
                    .status-badge.good{background:rgba(46,125,50,0.12);color:#2E7D32}
                    .status-badge.avg{background:rgba(245,127,23,0.12);color:#F57F17}
                    .status-badge.poor{background:rgba(198,40,40,0.12);color:#C62828}
                    .report-footer{margin-top:24px;padding-top:16px;border-top:2px solid #ebe5dd;display:flex;justify-content:space-between;font-size:10px;color:#888}
                    .report-chart-grid{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin:16px 0 24px 0}
                    .report-chart-box{background:#f8f5f0;border-radius:10px;padding:14px;border:1px solid #ebe5dd}
                    .report-chart-box h4{font-size:11px;font-weight:600;color:#666;text-transform:uppercase;letter-spacing:0.5px;margin-bottom:8px}
                    .report-chart-box .chart-wrap{height:200px}
                    @media print{body{padding:20px}.report-chart-box .chart-wrap{height:180px}}
                    </style>
                    </head><body>
                    ${content.innerHTML}
                    <script>setTimeout(() => { window.print(); }, 500);<\/script>
                    </body></html>`;
                win.document.write(html);
                win.document.close();
                toast('📕 PDF report opened for printing', 'info');
            } else if (format === 'csv') {
                const rows = [
                    ['Day', 'Date', 'Sales', 'Budget', 'Variance', 'Achieve%', 'Guests', 'AvgCheck', 'DineIn',
                        'Delivery', 'App', 'VsLM%', 'VsLY%'
                    ]
                ];
                S.daily.forEach(d => {
                    const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                    const vsLm = d.lmS > 0 ? ((d.sales - d.lmS) / d.lmS) * 100 : 0;
                    const vsLy = d.lyS > 0 ? ((d.sales - d.lyS) / d.lyS) * 100 : 0;
                    rows.push([d.day, dateStr, d.sales, d.budget || S.cfg.target / S.daily.length, d
                        .var, d.ach * 100, d.guests, d.avg, d.dineIn, d.del, d.cApp, vsLm, vsLy
                    ]);
                });
                let csv = rows.map(r => r.join(',')).join('\n');
                const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8' });
                downloadBlob(blob, filename + '.csv');
                toast('📄 CSV exported', 'success');
            } else if (format === 'excel') {
                const wsData = [
                    ['Day', 'Date', 'Sales', 'Budget', 'Variance', 'Achieve%', 'Guests', 'AvgCheck', 'DineIn',
                        'Delivery', 'App', 'VsLM%', 'VsLY%'
                    ]
                ];
                S.daily.forEach(d => {
                    const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                    const vsLm = d.lmS > 0 ? ((d.sales - d.lmS) / d.lmS) * 100 : 0;
                    const vsLy = d.lyS > 0 ? ((d.sales - d.lyS) / d.lyS) * 100 : 0;
                    wsData.push([d.day, dateStr, d.sales, d.budget || S.cfg.target / S.daily
                        .length, d.var, d.ach * 100, d.guests, d.avg, d.dineIn, d.del, d
                        .cApp, vsLm, vsLy
                    ]);
                });
                const wb = XLSX.utils.book_new();
                const ws = XLSX.utils.aoa_to_sheet(wsData);
                XLSX.utils.book_append_sheet(wb, ws, 'Report');
                const wbout = XLSX.write(wb, { bookType: 'xlsx', type: 'array' });
                const blob = new Blob([wbout],
                { type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet' });
                downloadBlob(blob, filename + '.xlsx');
                toast('📊 Excel exported', 'success');
            } else if (format === 'json') {
                const data = S.daily.map(d => ({ day: d.day, date: formatDate(S.cfg.year, S.cfg.month, d.day),
                        sales: d.sales, budget: d.budget || S.cfg.target / S.daily.length, variance: d
                        .var, achieve: d.ach * 100, guests: d.guests, avgCheck: d.avg, dineIn: d
                        .dineIn, delivery: d.del, app: d.cApp, vsLm: d.lmS > 0 ? ((d.sales - d
                        .lmS) / d.lmS) * 100 : 0, vsLy: d.lyS > 0 ? ((d.sales - d.lyS) / d.lyS) *
                        100 : 0 }));
                const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
                downloadBlob(blob, filename + '.json');
                toast('📋 JSON exported', 'success');
            }
            document.querySelectorAll('.dropdown-menu').forEach(m => m.classList.remove('open'));
        }

        // ─── QUICK ENTRY ───
        function openSalesModal() {
            const dm = dim(S.cfg.month, S.cfg.year);
            document.getElementById('saleDay').value = 1;
            document.getElementById('saleNet').value = '';
            document.getElementById('saleGuests').value = '';
            document.getElementById('saleDel').value = '';
            document.getElementById('saleApp').value = '';
            document.getElementById('saleDay').max = dm;
            ['saleNet', 'saleGuests', 'saleDel', 'saleApp'].forEach(id => {
                document.getElementById(id).oninput = updateQuickPreview;
            });
            updateQuickPreview();
            openModal('modalSales');
        }

        function updateQuickPreview() {
            const sales = parseFloat(document.getElementById('saleNet').value) || 0;
            const guests = parseInt(document.getElementById('saleGuests').value) || 0;
            const delivery = parseFloat(document.getElementById('saleDel').value) || 0;
            const coreapp = parseFloat(document.getElementById('saleApp').value) || 0;
            const dineIn = sales - delivery - coreapp;
            const day = parseInt(document.getElementById('saleDay').value) || 1;
            const d = S.daily[day - 1];
            const budget = d ? d.budget || S.cfg.target / S.daily.length : 0;
            const variance = sales - budget;
            const achieve = budget > 0 ? (sales / budget) * 100 : 0;
            const avgCheck = guests > 0 ? sales / guests : 0;
            document.getElementById('qePreview').innerHTML =
                `Dine-In: ${fmt(dineIn)} | Variance: ${fmt(variance)} | Achieve: ${fmtPct(achieve)} | Avg Check: ${fmt(avgCheck)}`;
        }

        function saveSaleEntry() {
            const day = parseInt(document.getElementById('saleDay').value);
            const sales = parseFloat(document.getElementById('saleNet').value) || 0;
            const guests = parseInt(document.getElementById('saleGuests').value) || 0;
            const del = parseFloat(document.getElementById('saleDel').value) || 0;
            const cApp = parseFloat(document.getElementById('saleApp').value) || 0;
            const dm = dim(S.cfg.month, S.cfg.year);
            if (day < 1 || day > dm) { toast('Invalid day. Must be between 1 and ' + dm, 'warning'); return; }
            const idx = day - 1;
            S.daily[idx].sales = sales;
            S.daily[idx].guests = guests;
            S.daily[idx].del = del;
            S.daily[idx].cApp = cApp;
            saveERPStore();
            closeModal('modalSales');
            renderAllERP();
            toast('Sales entry for day ' + day + ' saved', 'success');
        }

        function clearDaily() {
            if (!confirm('Clear current month sales data?')) return;
            S.daily.forEach(d => { d.sales = 0;
                d.guests = 0;
                d.del = 0;
                d.cApp = 0;
                d.dineIn = 0; });
            S.pq.forEach(r => S.prod.forEach(p => r[p.c] = 0));
            saveERPStore();
            renderAllERP();
            toast('Current month data cleared', 'warning');
        }

        // ─── DAILY FILTERS ───
        let dailyFilteredIndices = [];

        function applyDailyFilters() {
            const from = parseInt(document.getElementById('dailyFilterFrom').value) || 1;
            const to = parseInt(document.getElementById('dailyFilterTo').value) || 999;
            const notesQuery = document.getElementById('dailyFilterNotes').value.toLowerCase().trim();
            const statusFilter = document.getElementById('dailyFilterStatus').value;
            const dm = dim(S.cfg.month, S.cfg.year);

            dailyFilteredIndices = [];
            for (let i = 0; i < dm; i++) {
                const d = S.daily[i];
                const dayNum = i + 1;
                if (dayNum < from || dayNum > to) continue;
                if (notesQuery) {
                    const note = (S.notes[d.day] || '').toLowerCase();
                    if (!note.includes(notesQuery)) continue;
                }
                if (statusFilter) {
                    const ach = d.ach || 0;
                    if (statusFilter === 'exceed' && ach < 1) continue;
                    if (statusFilter === 'close' && (ach < 0.9 || ach >= 1)) continue;
                    if (statusFilter === 'behind' && (ach >= 0.75 || ach === 0)) continue;
                    if (statusFilter === 'zero' && d.sales > 0) continue;
                }
                dailyFilteredIndices.push(i);
            }
            document.getElementById('dailyFilterCount').innerHTML = 'Showing <strong>' + dailyFilteredIndices.length +
                '</strong> days';
            renderDailyFiltered();
        }

        function renderDailyFiltered() {
            const tb = document.getElementById('tb-daily');
            if (!tb) return;
            const { dm, db } = calcEngine();
            if (dailyFilteredIndices.length === 0) {
                // Show all if no filter
                for (let i = 0; i < dm; i++) dailyFilteredIndices.push(i);
            }
            let h = '',
                ts = 0,
                tg = 0,
                td = 0,
                tc = 0,
                tdi = 0,
                tv = 0,
                tb2 = 0,
                tlmS = 0,
                tlmG = 0,
                tlyS = 0,
                tlyG = 0;
            dailyFilteredIndices.forEach(idx => {
                const d = S.daily[idx];
                ts += d.sales;
                tg += d.guests;
                td += d.del;
                tc += d.cApp;
                tdi += d.dineIn;
                tv += d.var;
                tb2 += db;
                tlmS += d.lmS;
                tlmG += d.lmG;
                tlyS += d.lyS;
                tlyG += d.lyG;
                const n = S.notes[d.day] || '';
                const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                h += `<tr>
                    <td>${d.day}</td><td>${dateStr}</td><td class="num">${fmt(db)}</td>
                    <td><input type="number" class="form-control iy" style="width:70px;padding:4px 6px;" value="${d.sales}" onchange="ud(${idx},'sales',this.value)"></td>
                    <td><input type="number" class="form-control iy" style="width:55px;padding:4px 6px;" value="${d.guests}" onchange="ud(${idx},'guests',this.value)"></td>
                    <td><input type="number" class="form-control iy" style="width:60px;padding:4px 6px;" value="${d.del}" onchange="ud(${idx},'del',this.value)"></td>
                    <td><input type="number" class="form-control iy" style="width:60px;padding:4px 6px;" value="${d.cApp}" onchange="ud(${idx},'cApp',this.value)"></td>
                    <td class="ib" style="color:var(--blue);font-weight:600;">${fmt(d.dineIn)}</td>
                    <td class="ib" style="color:${d.var>=0?'var(--green)':'var(--red)'};font-weight:600;">${fmt(d.var)}</td>
                    <td class="ib">${fmtPct(d.ach*100)}</td>
                    <td class="ib">${fmt(d.avg)}</td>
                    <td><input type="text" class="form-control" style="width:70px;font-size:10px;padding:4px 6px;" value="${n}" onchange="S.notes[${d.day}]=this.value;saveERPStore()"></td>
                    <td class="ig2" style="font-weight:600;">${fmt(d.lmS)}</td><td class="ig2">${d.lmG}</td>
                    <td class="ig2" style="color:var(--purple);font-weight:600;">${fmt(d.lmAvg||0)}</td>
                    <td class="io" style="font-weight:600;">${fmt(d.lyS)}</td><td class="io">${d.lyG}</td>
                    <td class="io" style="color:var(--purple);font-weight:600;">${fmt(d.lyAvg||0)}</td>
                </tr>`;
            });
            const ta = tb2 > 0 ? ts / tb2 : 0,
                tav = tg > 0 ? ts / tg : 0;
            const tlmAvg = tlmG > 0 ? tlmS / tlmG : 0;
            const tlyAvg = tlyG > 0 ? tlyS / tlyG : 0;
            h += `<tr class="total"><td colspan="2"><strong>TOTAL (filtered)</strong></td><td class="num"><strong>${fmt(tb2)}</strong></td>
                <td class="num"><strong>${fmt(ts)}</strong></td><td class="num"><strong>${tg}</strong></td>
                <td class="num"><strong>${fmt(td)}</strong></td><td class="num"><strong>${fmt(tc)}</strong></td>
                <td class="num"><strong>${fmt(tdi)}</strong></td>
                <td class="num" style="color:${tv>=0?'var(--green)':'var(--red)'};"><strong>${fmt(tv)}</strong></td>
                <td class="num"><strong>${fmtPct(ta*100)}</strong></td>
                <td class="num"><strong>${fmt(tav)}</strong></td>
                <td></td>
                <td><strong>${fmt(tlmS)}</strong></td><td><strong>${tlmG}</strong></td>
                <td><strong>${fmt(tlmAvg)}</strong></td>
                <td><strong>${fmt(tlyS)}</strong></td><td><strong>${tlyG}</strong></td>
                <td><strong>${fmt(tlyAvg)}</strong></td>
            </tr>`;
            tb.innerHTML = h;
        }

        // ─── DAILY SALES (ENHANCED with LM/LY Avg Check) ───
        function renderDaily() {
            // Initialize filtered indices to all days
            const dm = dim(S.cfg.month, S.cfg.year);
            dailyFilteredIndices = [];
            for (let i = 0; i < dm; i++) dailyFilteredIndices.push(i);
            document.getElementById('dailyFilterCount').innerHTML = 'Showing <strong>' + dm + '</strong> days';
            // Reset filter inputs
            document.getElementById('dailyFilterFrom').value = '';
            document.getElementById('dailyFilterTo').value = '';
            document.getElementById('dailyFilterNotes').value = '';
            document.getElementById('dailyFilterStatus').value = '';
            renderDailyFiltered();

            const label = new Date(S.cfg.year, S.cfg.month - 1, 1).toLocaleString('en', { month: 'long', year: 'numeric' });
            document.getElementById('dailyPeriodLabel').textContent = label;

            const th = document.getElementById('th-dprod');
            const tb2el = document.getElementById('tb-dprod');
            if (th && tb2el) {
                let hh = '<tr><th>Day</th>';
                S.prod.forEach(p => hh += `<th>${p.n}</th>`);
                hh += '</tr>';
                th.innerHTML = hh;
                let bb = '';
                for (let i = 0; i < dm; i++) {
                    bb += `<tr><td>${i+1}</td>`;
                    S.prod.forEach(p => {
                        const v = (S.pq[i] && S.pq[i][p.c]) || 0;
                        bb +=
                            `<td><input type="number" class="form-control" style="width:42px;text-align:center;font-size:11px;padding:2px 4px;" value="${v}" onchange="upq(${i},'${p.c}',this.value)"></td>`;
                    });
                    bb += '</tr>';
                }
                tb2el.innerHTML = bb;
            }
        }

        function ud(i, field, value) { S.daily[i][field] = parseFloat(value) || 0;
            saveERPStore();
            applyDailyFilters(); }

        function upq(i, code, value) { if (!S.pq[i]) S.pq[i] = { day: i + 1 };
            S.pq[i][code] = parseFloat(value) || 0;
            saveERPStore();
            applyDailyFilters(); }

        // ─── PRODUCTS ───
        function renderProducts() {
            const tb = document.getElementById('tb-prod');
            if (!tb) return;
            const se = (document.getElementById('kp-search')?.value || '').toLowerCase();
            const fc = document.getElementById('kp-fcat')?.value || '';
            const cats = S.categories || ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
            const sel = document.getElementById('kp-fcat');
            if (sel && sel.options.length <= 1) {
                sel.innerHTML = '<option value="">All Categories</option>' + cats.map(c =>
                    `<option value="${c}">${c}</option>`).join('');
                sel.value = fc;
            }
            let h = '',
                rc = 0,
                tmar = 0;
            S.prod.forEach((p, i) => {
                if (se && !p.n.toLowerCase().includes(se) && !p.c.toLowerCase().includes(se)) return;
                if (fc && p.cat !== fc) return;
                const st = p.close <= p.reo ? '🔴 LOW' : '✅ OK';
                if (st === '🔴 LOW') rc++;
                tmar += p.mar;
                const statusClass = st === '✅ OK' ? 'green' : 'red';
                h += `<tr>
                    <td>${p.c}</td><td><strong>${p.n}</strong></td>
                    <td><span class="status blue">${p.cat}</span></td>
                    <td>${fmt(p.cost)}</td><td>${fmt(p.price)}</td>
                    <td>${fmtPct(p.mar*100)}</td>
                    <td>${p.open}</td><td>${p.recv}</td>
                    <td style="font-weight:700;">${p.sold}</td><td>${p.close}</td>
                    <td>${p.reo}</td>
                    <td><span class="status ${statusClass}">${st}</span></td>
                    <td>${fmt(p.rev)}</td><td>${fmt(p.cogs)}</td>
                    <td style="color:var(--green);font-weight:600;">${fmt(p.prof)}</td>
                    <td><button class="btn btn-sm btn-outline" onclick="editProduct(${i})">✏️</button>
                        <button class="btn btn-sm btn-red" onclick="deleteProduct(${i})">🗑️</button></td>
                </tr>`;
            });
            tb.innerHTML = h;
            document.getElementById('kp-count').textContent = S.prod.length;
            document.getElementById('kp-cats').textContent = cats.length;
            document.getElementById('kp-avgmar').textContent = S.prod.length > 0 ? fmtPct((tmar / S.prod.length) * 100) :
                '0%';
            document.getElementById('kp-reord').textContent = rc;
        }

        function openCategoryModal() {
            const cats = S.categories || ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
            const newCat = prompt('Enter new category name:');
            if (newCat && newCat.trim()) {
                const catName = newCat.trim();
                if (S.categories.includes(catName)) { toast('Category exists', 'warning'); return; }
                S.categories.push(catName);
                saveERPStore();
                renderProducts();
                toast('Category added: ' + catName, 'success');
            }
        }

        function deleteCategory(idx) {
            if (!confirm('Delete category?')) return;
            S.categories.splice(idx, 1);
            saveERPStore();
            renderProducts();
            toast('Category deleted', 'warning');
        }

        function openProdModal() {
            const cats = S.categories || ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
            const catOpts = cats.map(c => `<option value="${c}">${c}</option>`).join('');
            document.getElementById('modalProdTitle').textContent = '➕ Add Product';
            document.getElementById('pe-idx').value = '';
            document.getElementById('p-code').value = '';
            document.getElementById('p-name').value = '';
            document.getElementById('p-cat').innerHTML = catOpts;
            document.getElementById('p-cost').value = '0';
            document.getElementById('p-price').value = '0';
            document.getElementById('p-open').value = '0';
            document.getElementById('p-recv').value = '0';
            document.getElementById('p-reo').value = '10';
            openModal('modalProd');
        }

        function editProduct(i) {
            const p = S.prod[i];
            const cats = S.categories || ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
            const catOpts = cats.map(c => `<option value="${c}" ${c === p.cat ? 'selected' : ''}>${c}</option>`).join('');
            document.getElementById('modalProdTitle').textContent = '✏️ Edit Product';
            document.getElementById('pe-idx').value = i;
            document.getElementById('p-code').value = p.c;
            document.getElementById('p-name').value = p.n;
            document.getElementById('p-cat').innerHTML = catOpts;
            document.getElementById('p-cost').value = p.cost;
            document.getElementById('p-price').value = p.price;
            document.getElementById('p-open').value = p.open;
            document.getElementById('p-recv').value = p.recv;
            document.getElementById('p-reo').value = p.reo;
            openModal('modalProd');
        }

        function saveProduct() {
            const idx = document.getElementById('pe-idx').value;
            const p = {
                c: document.getElementById('p-code').value || ('ITM' + String(S.prod.length + 1).padStart(3, '0')),
                n: document.getElementById('p-name').value || 'New Product',
                cat: document.getElementById('p-cat').value || 'Food',
                cost: parseFloat(document.getElementById('p-cost').value) || 0,
                price: parseFloat(document.getElementById('p-price').value) || 0,
                open: parseFloat(document.getElementById('p-open').value) || 0,
                recv: parseFloat(document.getElementById('p-recv').value) || 0,
                reo: parseFloat(document.getElementById('p-reo').value) || 10
            };
            if (idx !== '') {
                const oldCode = S.prod[parseInt(idx)].c;
                S.prod[parseInt(idx)] = { ...S.prod[parseInt(idx)], ...p };
                if (oldCode !== p.c) {
                    S.pq.forEach(r => { r[p.c] = r[oldCode] || 0;
                        delete r[oldCode]; });
                }
                toast('Product updated', 'success');
            } else {
                S.prod.push(p);
                S.pq.forEach(r => r[p.c] = 0);
                toast('Product added', 'success');
            }
            closeModal('modalProd');
            saveERPStore();
            renderAllERP();
        }

        function deleteProduct(i) {
            if (!confirm('Delete ' + S.prod[i].n + '?')) return;
            const code = S.prod[i].c;
            S.prod.splice(i, 1);
            S.pq.forEach(r => delete r[code]);
            saveERPStore();
            renderAllERP();
            toast('Product deleted', 'warning');
        }

        // ─── STAFF (with filters) ───
        function renderStaff() {
            const tb = document.getElementById('tb-staff');
            if (!tb) return;
            const { mtdS, tPay, tOT, tHrs } = calcEngine();

            const nameFilter = (document.getElementById('staffFilterName')?.value || '').toLowerCase();
            const roleFilter = document.getElementById('staffFilterRole')?.value || '';
            const statusFilter = document.getElementById('staffFilterStatus')?.value || '';

            let filtered = S.staff.filter(s => {
                if (nameFilter && !s.n.toLowerCase().includes(nameFilter)) return false;
                if (roleFilter && s.role !== roleFilter) return false;
                if (statusFilter && s.stat !== statusFilter) return false;
                return true;
            });

            document.getElementById('staffFilterCount').innerHTML = 'Showing <strong>' + filtered.length +
                '</strong> employees';

            let h = '';
            filtered.forEach((s, i) => {
                const origIdx = S.staff.indexOf(s);
                const statusClass = s.stat === 'Active' ? 'green' : s.stat === 'Leave' ? 'orange' : 'red';
                h += `<tr>
                    <td>${s.id}</td><td><strong>${s.n}</strong></td><td>${s.role}</td>
                    <td>${fmt(s.rate)}</td><td>${s.joined}</td>
                    <td><span class="status ${statusClass}">${s.stat}</span></td>
                    <td><input type="number" class="form-control iy" style="width:55px;padding:4px 6px;" value="${s.hrs}" onchange="us(${origIdx},'hrs',this.value)"></td>
                    <td class="ib" style="color:var(--blue);font-weight:600;">${fmt(s.base)}</td>
                    <td><input type="number" class="form-control iy" style="width:45px;padding:4px 6px;" value="${s.ot}" onchange="us(${origIdx},'ot',this.value)"></td>
                    <td class="ib" style="color:var(--blue);">${fmt(s.otPay)}</td>
                    <td class="ib" style="font-weight:700;">${fmt(s.tot)}</td>
                    <td class="ib">${fmtPct(s.lab*100)}</td>
                    <td>${s.rat}</td>
                    <td><button class="btn btn-sm btn-outline" onclick="editStaff(${origIdx})">✏️</button>
                        <button class="btn btn-sm btn-red" onclick="deleteStaff(${origIdx})">🗑️</button></td>
                </tr>`;
            });
            tb.innerHTML = h;
            const lp = mtdS > 0 ? tPay / mtdS : 0;
            document.getElementById('ks-count').textContent = S.staff.length;
            document.getElementById('ks-labp').textContent = fmtPct(lp * 100);
            document.getElementById('ks-pay').textContent = fmt(tPay);
            document.getElementById('ks-ltgt').textContent = S.cfg.labTgt + '%';
            document.getElementById('ls-total').textContent = fmt(tPay);
            document.getElementById('ls-pct').textContent = fmtPct(lp * 100);
            document.getElementById('ls-avgh').textContent = S.staff.length > 0 ? (tHrs / S.staff.length).toFixed(0) : 0;
            document.getElementById('ls-avgr').textContent = fmt(tHrs > 0 ? tPay / tHrs : 0);
            document.getElementById('ls-ot').textContent = fmt(tOT);
            document.getElementById('ls-tgt').textContent = S.cfg.labTgt + '%';
        }

        function us(i, f, v) { S.staff[i][f] = parseFloat(v) || 0;
            saveERPStore();
            renderAllERP(); }

        function openStaffModal() {
            document.getElementById('modalStaffTitle').textContent = '➕ Add Employee';
            document.getElementById('se-idx').value = '';
            document.getElementById('s-id').value = '';
            document.getElementById('s-name2').value = '';
            document.getElementById('s-role').value = 'Barista';
            document.getElementById('s-rate').value = '15';
            document.getElementById('s-joined').value = '2026-01-01';
            document.getElementById('s-stat').value = 'Active';
            document.getElementById('s-hrs').value = '192';
            document.getElementById('s-ot').value = '0';
            document.getElementById('s-rat').value = '⭐⭐⭐⭐';
            openModal('modalStaff');
        }

        function editStaff(i) {
            const s = S.staff[i];
            document.getElementById('modalStaffTitle').textContent = '✏️ Edit Employee';
            document.getElementById('se-idx').value = i;
            document.getElementById('s-id').value = s.id;
            document.getElementById('s-name2').value = s.n;
            document.getElementById('s-role').value = s.role;
            document.getElementById('s-rate').value = s.rate;
            document.getElementById('s-joined').value = s.joined;
            document.getElementById('s-stat').value = s.stat;
            document.getElementById('s-hrs').value = s.hrs;
            document.getElementById('s-ot').value = s.ot;
            document.getElementById('s-rat').value = s.rat;
            openModal('modalStaff');
        }

        function saveStaffMember() {
            const idx = document.getElementById('se-idx').value;
            const s = {
                id: document.getElementById('s-id').value || ('EMP' + String(S.staff.length + 1).padStart(3, '0')),
                n: document.getElementById('s-name2').value || 'New Employee',
                role: document.getElementById('s-role').value,
                rate: parseFloat(document.getElementById('s-rate').value) || 0,
                joined: document.getElementById('s-joined').value,
                stat: document.getElementById('s-stat').value,
                hrs: parseFloat(document.getElementById('s-hrs').value) || 0,
                ot: parseFloat(document.getElementById('s-ot').value) || 0,
                rat: document.getElementById('s-rat').value
            };
            if (idx !== '') {
                S.staff[parseInt(idx)] = { ...S.staff[parseInt(idx)], ...s };
                toast('Employee updated', 'success');
            } else {
                S.staff.push(s);
                toast('Employee added', 'success');
            }
            closeModal('modalStaff');
            saveERPStore();
            renderAllERP();
        }

        function deleteStaff(i) {
            if (!confirm('Delete ' + S.staff[i].n + '?')) return;
            S.staff.splice(i, 1);
            saveERPStore();
            renderAllERP();
            toast('Employee deleted', 'warning');
        }

        // ─── INVENTORY (with filters) ───
        function renderInventory() {
            const tb = document.getElementById('tb-inv');
            if (!tb) return;
            const { dm } = calcEngine();

            const nameFilter = (document.getElementById('invFilterName')?.value || '').toLowerCase();
            const catFilter = document.getElementById('invFilterCat')?.value || '';
            const statusFilter = document.getElementById('invFilterStatus')?.value || '';

            // Populate category filter
            const catSel = document.getElementById('invFilterCat');
            if (catSel && catSel.options.length <= 1) {
                const cats = S.categories || ['Food', 'Dessert', 'Promo', 'Beverage', 'CUPS', 'Retail'];
                catSel.innerHTML = '<option value="">All Categories</option>' + cats.map(c =>
                    `<option value="${c}">${c}</option>`).join('');
            }

            let filtered = S.prod.filter(p => {
                if (nameFilter && !p.n.toLowerCase().includes(nameFilter) && !p.c.toLowerCase().includes(
                    nameFilter)) return false;
                if (catFilter && p.cat !== catFilter) return false;
                if (statusFilter === 'low' && p.close > p.reo) return false;
                if (statusFilter === 'ok' && p.close <= p.reo) return false;
                return true;
            });

            document.getElementById('invFilterCount').innerHTML = 'Showing <strong>' + filtered.length +
                '</strong> items';

            let h = '',
                tVal = 0,
                rCnt = 0,
                oCnt = 0,
                tDays = 0,
                rVal = 0;
            filtered.forEach(p => {
                const st = p.close <= p.reo ? '🔴 LOW' : '🟢 OK';
                const rQty = Math.max(0, p.reo * 2 - p.close);
                const daysLeft = p.sold > 0 ? Math.round(p.close / (p.sold / dm)) : 99;
                const val = p.close * p.cost;
                tVal += val;
                if (st === '🔴 LOW') { rCnt++;
                    rVal += rQty * p.cost; } else oCnt++;
                tDays += daysLeft;
                const statusClass = st === '🟢 OK' ? 'green' : 'red';
                h += `<tr>
                    <td>${p.c}</td><td><strong>${p.n}</strong></td><td>${p.cat}</td>
                    <td>${fmt(p.cost)}</td><td>${fmt(p.price)}</td>
                    <td>${fmtPct(p.mar*100)}</td>
                    <td>${p.open}</td><td>${p.recv}</td>
                    <td style="font-weight:700;">${p.sold}</td>
                    <td>${p.close}</td><td>${p.reo}</td>
                    <td><span class="status ${statusClass}">${st}</span></td>
                    <td>${fmt(val)}</td><td>${rQty}</td><td>${daysLeft}</td>
                </tr>`;
            });
            tb.innerHTML = h;
            document.getElementById('ki-val').textContent = fmt(tVal);
            document.getElementById('ki-reo').textContent = rCnt;
            document.getElementById('ki-ok').textContent = oCnt;
            document.getElementById('ki-days').textContent = S.prod.length > 0 ? Math.round(tDays / S.prod.length) : 0;
            document.getElementById('kis-val').textContent = fmt(tVal);
            document.getElementById('kis-reo').textContent = rCnt;
            document.getElementById('kis-ok').textContent = oCnt;
            document.getElementById('kis-days').textContent = S.prod.length > 0 ? Math.round(tDays / S.prod.length) : 0;
            document.getElementById('kis-rval').textContent = fmt(rVal);
        }

        // ─── FINANCIALS ───
        function setFin(field, val) {
            S.cfg[field] = parseFloat(val) || 0;
            saveERPStore();
            renderAllERP();
        }

        function renderFinancials() {
            const { mtdS, tPay } = calcEngine();
            const svc = mtdS * (S.cfg.svc / 100);
            const rev = mtdS + svc;

            let fCogs = 0,
                dCogs = 0,
                pCogs = 0,
                cCogs = 0;
            S.prod.forEach(p => {
                if (p.cat === 'Food') fCogs += p.cogs;
                else if (p.cat === 'Dessert') dCogs += p.cogs;
                else if (p.cat === 'Promo') pCogs += p.cogs;
                else if (p.cat === 'CUPS') cCogs += p.cogs;
            });
            const tCogs = fCogs + dCogs + pCogs + cCogs;
            const gp = rev - tCogs;

            const rent = S.cfg.rent || 4000;
            const mkt = S.cfg.mkt || 0;
            const sup = S.cfg.sup || 2000;
            const tOpex = tPay + rent + mkt + sup;
            const ebit = gp - tOpex;
            const tax = ebit > 0 ? ebit * 0.05 : 0;
            const net = ebit - tax;

            document.getElementById('f-gross').textContent = fmt(mtdS);
            document.getElementById('f-svc').textContent = fmt(svc);
            document.getElementById('f-rev').textContent = fmt(rev);
            document.getElementById('f-fcogs').textContent = fmt(fCogs);
            document.getElementById('f-dcogs').textContent = fmt(dCogs);
            document.getElementById('f-pcogs').textContent = fmt(pCogs);
            document.getElementById('f-ccogs').textContent = fmt(cCogs);
            document.getElementById('f-tcogs').textContent = fmt(tCogs);
            document.getElementById('f-gp').textContent = fmt(gp);
            document.getElementById('f-lab').textContent = fmt(tPay);
            document.getElementById('f-rent').value = rent;
            document.getElementById('f-mkt').value = mkt;
            document.getElementById('f-sup').value = sup;
            document.getElementById('f-tx').textContent = fmt(tOpex);
            document.getElementById('f-ebit').textContent = fmt(ebit);
            document.getElementById('f-tax').textContent = fmt(tax);
            document.getElementById('f-net').textContent = fmt(net);

            document.getElementById('f-gpm').textContent = rev > 0 ? fmtPct((gp / rev) * 100) : '0%';
            document.getElementById('f-opm').textContent = rev > 0 ? fmtPct((ebit / rev) * 100) : '0%';
            document.getElementById('f-npm').textContent = rev > 0 ? fmtPct((net / rev) * 100) : '0%';
            document.getElementById('f-cp').textContent = rev > 0 ? fmtPct((tCogs / rev) * 100) : '0%';
            document.getElementById('f-lp').textContent = rev > 0 ? fmtPct((tPay / rev) * 100) : '0%';
            document.getElementById('f-op').textContent = rev > 0 ? fmtPct((tOpex / rev) * 100) : '0%';
            document.getElementById('f-be').textContent = fmt(tOpex);
        }

        // ─── COMPARE ───
        function renderCompare() {
            const tb = document.getElementById('tb-comp');
            if (!tb) return;
            const { dm, db } = calcEngine();
            let h = '';
            for (let i = 0; i < dm; i++) {
                const d = S.daily[i];
                const salesDelta = d.sales - d.lmS;
                const salesPct = d.lmS > 0 ? salesDelta / d.lmS : 0;
                const guestDelta = d.guests - d.lmG;
                const guestPct = d.lmG > 0 ? guestDelta / d.lmG : 0;
                const avgCk = d.guests > 0 ? d.sales / d.guests : 0;
                const lmAvgCk = d.lmG > 0 ? d.lmS / d.lmG : 0;
                const avgCkDelta = avgCk - lmAvgCk;
                const lyAvgCk = d.lyG > 0 ? d.lyS / d.lyG : 0;
                const lyDelta = d.sales - d.lyS;
                const lyPct = d.lyS > 0 ? lyDelta / d.lyS : 0;
                let trend = '→ FLAT';
                if (salesPct > 0.05) trend = '▲ UP';
                else if (salesPct < -0.05) trend = '▼ DOWN';
                let status = 'LOW';
                if (d.ach >= 1) status = 'EXCEED';
                else if (d.ach >= 0.9) status = 'CLOSE';
                else if (d.ach >= 0.75) status = 'BEHIND';
                const statusClass = status === 'EXCEED' ? 'green' : status === 'CLOSE' ? 'orange' : 'red';
                const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                h += `<tr>
                    <td>${d.day}</td><td>${dateStr}</td>
                    <td style="font-weight:600;">${fmt(d.sales)}</td><td>${fmt(d.lmS)}</td>
                    <td style="color:${salesDelta>=0?'var(--green)':'var(--red)'};">${fmt(salesDelta)}</td>
                    <td style="color:${salesPct>=0?'var(--green)':'var(--red)'};">${fmtPct(salesPct*100)}</td>
                    <td>${d.guests}</td><td>${d.lmG}</td>
                    <td style="color:${guestDelta>=0?'var(--green)':'var(--red)'};">${guestDelta}</td>
                    <td style="color:${guestPct>=0?'var(--green)':'var(--red)'};">${fmtPct(guestPct*100)}</td>
                    <td>${fmt(avgCk)}</td><td>${fmt(lmAvgCk)}</td>
                    <td style="color:${avgCkDelta>=0?'var(--green)':'var(--red)'};">${fmt(avgCkDelta)}</td>
                    <td>${fmt(d.lyS)}</td><td>${d.lyG}</td><td>${fmt(lyAvgCk)}</td>
                    <td style="color:${lyDelta>=0?'var(--green)':'var(--red)'};">${fmt(lyDelta)}</td>
                    <td style="color:${lyPct>=0?'var(--green)':'var(--red)'};">${fmtPct(lyPct*100)}</td>
                    <td>${trend}</td>
                    <td style="color:${d.var>=0?'var(--green)':'var(--red)'};">${fmt(d.var)}</td>
                    <td>${fmtPct(d.ach*100)}</td>
                    <td><span class="status ${statusClass}">${status}</span></td>
                </tr>`;
            }
            tb.innerHTML = h;
        }

        // ─── MTD (ENHANCED) ───
        function renderMTD() {
            const { dm, db, mtdS, mtdG, mtdD, mtdC, mtdDi, tPay } = calcEngine();
            const mtdBud = S.cfg.target;
            const varia = mtdS - mtdBud;
            const ach = mtdBud > 0 ? mtdS / mtdBud : 0;
            const avgCk = mtdG > 0 ? mtdS / mtdG : 0;
            const rem = Math.max(0, mtdBud - mtdS);
            const daysWith = S.daily.filter((d, i) => i < dm && d.sales > 0).length;
            const daysRem = dm - daysWith;
            const reqDay = daysRem > 0 ? rem / daysRem : 0;

            document.getElementById('km-sales').textContent = fmt(mtdS);
            document.getElementById('km-bud').textContent = fmt(mtdBud);
            document.getElementById('km-var').textContent = fmt(varia);
            document.getElementById('kmv-ch').textContent = fmtPct(ach * 100);
            document.getElementById('kmv-ch').className = 'change ' + (varia >= 0 ? 'up' : 'down');
            document.getElementById('km-ach').textContent = fmtPct(ach * 100);
            document.getElementById('km-achb').style.width = Math.min(ach * 100, 100) + '%';
            document.getElementById('km-achb').className = 'fill ' + (ach >= 1 ? 'green' : ach >= 0.8 ? 'orange' : 'red');
            document.getElementById('km-gst').textContent = mtdG;
            document.getElementById('km-avg').textContent = fmt(avgCk);
            document.getElementById('km-rem').textContent = fmt(rem);
            document.getElementById('km-req').textContent = fmt(reqDay);

            // Enhanced metrics
            const lmMtd = S.daily.reduce((s, d) => s + d.lmS, 0);
            const lyMtd = S.daily.reduce((s, d) => s + d.lyS, 0);
            const vsLm = lmMtd > 0 ? ((mtdS - lmMtd) / lmMtd) * 100 : 0;
            const vsLy = lyMtd > 0 ? ((mtdS - lyMtd) / lyMtd) * 100 : 0;
            document.getElementById('km-vslm').textContent = (vsLm >= 0 ? '+' : '') + fmtPct(vsLm);
            document.getElementById('km-vslm-ch').textContent = vsLm >= 0 ? '▲ Growth' : '▼ Decline';
            document.getElementById('km-vslm-ch').className = 'mtd-change ' + (vsLm >= 0 ? 'up' : 'down');
            document.getElementById('km-vsly').textContent = (vsLy >= 0 ? '+' : '') + fmtPct(vsLy);
            document.getElementById('km-vsly-ch').textContent = vsLy >= 0 ? '▲ Growth' : '▼ Decline';
            document.getElementById('km-vsly-ch').className = 'mtd-change ' + (vsLy >= 0 ? 'up' : 'down');

            const avgDayGuests = dm > 0 ? Math.round(mtdG / dm) : 0;
            document.getElementById('km-avgday').textContent = avgDayGuests;
            const avgDailySales = dm > 0 ? mtdS / dm : 0;
            document.getElementById('km-avgdaily').textContent = fmt(avgDailySales);

            const delPct = mtdS > 0 ? (mtdD / mtdS) * 100 : 0;
            const cAppPct = mtdS > 0 ? (mtdC / mtdS) * 100 : 0;
            const diPct = mtdS > 0 ? (mtdDi / mtdS) * 100 : 0;
            document.getElementById('km-chmix').textContent = `D:${fmtPct(delPct)} A:${fmtPct(cAppPct)} I:${fmtPct(diPct)}`;

            const projEOM = (dm > 0 && daysWith > 0) ? (mtdS / daysWith) * dm : 0;
            document.getElementById('km-proj').textContent = fmt(projEOM);

            document.getElementById('km-chdiv').innerHTML =
                `<div style="display:flex;flex-direction:column;gap:8px;margin-bottom:14px;font-size:13px;">
                    <div><strong>🍽️ Dine-In:</strong> ${fmt(mtdDi)} (${fmtPct(diPct)})</div>
                    <div><strong>🛵 Delivery:</strong> ${fmt(mtdD)} (${fmtPct(delPct)})</div>
                    <div><strong>📱 Core App:</strong> ${fmt(mtdC)} (${fmtPct(cAppPct)})</div>
                </div>`;

            const lmVar = mtdS - lmMtd;
            const lmPct = lmMtd > 0 ? lmVar / lmMtd : 0;
            const lyVar = mtdS - lyMtd;
            const lyPct = lyMtd > 0 ? lyVar / lyMtd : 0;
            document.getElementById('km-compdiv').innerHTML =
                `<div style="font-size:13px;line-height:2;">
                    <div><strong>Last Month MTD:</strong> ${fmt(lmMtd)}</div>
                    <div><strong>Last Year MTD:</strong> ${fmt(lyMtd)}</div>
                    <div><strong>vs LM:</strong> <span style="color:${lmVar>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmt(lmVar)} (${fmtPct(lmPct*100)})</span></div>
                    <div><strong>vs LY:</strong> <span style="color:${lyVar>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmt(lyVar)} (${fmtPct(lyPct*100)})</span></div>
                    <div><strong>Forecast EOM:</strong> ${fmt(projEOM)}</div>
                    <div><strong>Status:</strong> <span class="status ${ach>=1?'green':ach>=0.8?'orange':'red'}">${ach>=1?'ON TARGET':ach>=0.8?'BEHIND':'CRITICAL'}</span></div>
                </div>`;

            const wtb = document.getElementById('tb-week');
            if (wtb) {
                let wh = '';
                for (let w = 0; w < 5; w++) {
                    const start = w * 7;
                    const end = Math.min(start + 7, dm);
                    if (start >= dm) break;
                    let curr = 0,
                        lm = 0,
                        ly = 0;
                    for (let i = start; i < end; i++) { curr += S.daily[i].sales;
                        lm += S.daily[i].lmS;
                        ly += S.daily[i].lyS; }
                    const lmp = lm > 0 ? (curr - lm) / lm : 0;
                    const lyp = ly > 0 ? (curr - ly) / ly : 0;
                    const status = curr >= lm ? 'STRONG' : curr >= lm * 0.9 ? 'OK' : 'WEAK';
                    const statusClass = status === 'STRONG' ? 'green' : status === 'OK' ? 'orange' : 'red';
                    wh += `<tr><td>Week ${w+1}</td><td style="font-weight:600;">${fmt(curr)}</td><td>${fmt(lm)}</td>
                        <td style="color:${lmp>=0?'var(--green)':'var(--red)'};">${fmtPct(lmp*100)}</td>
                        <td>${fmt(ly)}</td>
                        <td style="color:${lyp>=0?'var(--green)':'var(--red)'};">${fmtPct(lyp*100)}</td>
                        <td><span class="status ${statusClass}">${status}</span></td></tr>`;
                }
                wtb.innerHTML = wh;
            }

            // MTD Summary
            const summaryEl = document.getElementById('mtd-summary');
            if (summaryEl) {
                summaryEl.innerHTML =
                    `<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px;">
                        <div><strong>📊 Total Days:</strong> ${dm}</div>
                        <div><strong>📈 Days with Sales:</strong> ${daysWith}</div>
                        <div><strong>📉 Days Remaining:</strong> ${daysRem}</div>
                        <div><strong>🎯 Target Achievement:</strong> ${fmtPct(ach*100)}</div>
                        <div><strong>💰 Avg Check:</strong> ${fmt(avgCk)}</div>
                        <div><strong>👥 Total Guests:</strong> ${mtdG}</div>
                        <div><strong>📦 Channel Dine-In:</strong> ${fmtPct(diPct)}</div>
                        <div><strong>📦 Channel Delivery:</strong> ${fmtPct(delPct)}</div>
                        <div><strong>📦 Channel App:</strong> ${fmtPct(cAppPct)}</div>
                        <div><strong>📊 vs LM:</strong> ${fmtPct(vsLm)}</div>
                        <div><strong>📊 vs LY:</strong> ${fmtPct(vsLy)}</div>
                        <div><strong>🏁 Status:</strong> <span class="status ${ach>=1?'green':ach>=0.8?'orange':'red'}">${ach>=1?'✅ ON TARGET':ach>=0.8?'⚠️ BEHIND':'🔴 CRITICAL'}</span></div>
                    </div>`;
            }

            const ctx = document.getElementById('ch-chart');
            if (ctx) {
                if (window.chChannel) window.chChannel.destroy();
                window.chChannel = new Chart(ctx, {
                    type: 'doughnut',
                    data: { labels: ['Dine-In', 'Delivery', 'Core App'], datasets: [{ data: [mtdDi, mtdD, mtdC],
                            backgroundColor: ['#2E7D32', '#1565C0', '#F57F17'], borderWidth: 0 }] },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom',
                                labels: { color: '#a0b4cc', boxWidth: 12, font: { size: 10 } } } } }
                });
            }
        }

        // ─── MONTHLY (ENHANCED Calendar + Full Table with Totals) ───
        function renderMonthly() {
            const grid = document.getElementById('cal-grid');
            const tb = document.getElementById('tb-mon');
            const { dm, db } = calcEngine();

            // Calendar
            if (grid) {
                const firstDay = new Date(S.cfg.year, S.cfg.month - 1, 1).getDay();
                let h = '';
                for (let i = 0; i < firstDay; i++) h += '<div class="cal-day empty"></div>';
                const todayNum = new Date().getDate();
                const todayMonth = new Date().getMonth() + 1;
                const isCurrentMonth = (S.cfg.month === todayMonth && S.cfg.year === new Date().getFullYear());

                let totalSales = 0,
                    totalGuests = 0,
                    bestDay = 0,
                    worstDay = 9999999,
                    bestDayIdx = -1,
                    worstDayIdx = -1;

                for (let i = 1; i <= dm; i++) {
                    const d = S.daily[i - 1];
                    const ach = db > 0 ? d.sales / db : 0;
                    const isWeekend = (firstDay + i - 1) % 7 === 0 || (firstDay + i - 1) % 7 === 6;
                    const isToday = isCurrentMonth && i === todayNum;
                    let cls = 'cal-day' + (isWeekend ? ' weekend' : '') + (isToday ? ' today' : '');
                    if (d.sales > 0) {
                        if (ach >= 1) cls += ' good';
                        else if (ach >= 0.8) cls += ' avg';
                        else cls += ' bad';
                    }
                    const achLabel = ach >= 1 ? 'good' : ach >= 0.8 ? 'avg' : 'bad';
                    const statusLabel = ach >= 1 ? '✅' : ach >= 0.8 ? '⚠️' : '🔴';
                    h += `<div class="${cls}">
                        <div class="day-num">${i}</div>
                        <div class="day-sales">${d.sales>0?fmt(d.sales):'-'}</div>
                        <div class="day-ach ${achLabel}">${d.sales>0?fmtPct(ach*100):''}</div>
                        <div class="day-status ${achLabel}">${d.sales>0?statusLabel:''}</div>
                    </div>`;
                    totalSales += d.sales;
                    totalGuests += d.guests;
                    if (d.sales > bestDay) { bestDay = d.sales;
                        bestDayIdx = i; }
                    if (d.sales > 0 && d.sales < worstDay) { worstDay = d.sales;
                        worstDayIdx = i; }
                }
                grid.innerHTML = h;

                // Calendar stats
                document.getElementById('calTotalSales').textContent = fmt(totalSales);
                document.getElementById('calTotalGuests').textContent = totalGuests;
                document.getElementById('calAvgDaily').textContent = fmt(dm > 0 ? totalSales / dm : 0);
                const calAch = S.cfg.target > 0 ? (totalSales / S.cfg.target) * 100 : 0;
                document.getElementById('calAchieve').textContent = fmtPct(calAch);
                document.getElementById('calBestDay').textContent = bestDayIdx > 0 ? `Day ${bestDayIdx} (${fmt(bestDay)})` :
                    '-';
                document.getElementById('calWorstDay').textContent = worstDayIdx > 0 ? `Day ${worstDayIdx} (${fmt(worstDay)})` :
                    '-';
                document.getElementById('calMonthLabel').textContent = new Date(S.cfg.year, S.cfg.month - 1, 1)
                    .toLocaleString('en', { month: 'long', year: 'numeric' });
            }

            // Monthly Table with totals
            if (tb) {
                let h = '';
                let tSales = 0,
                    tBudget = 0,
                    tGuests = 0,
                    tDine = 0,
                    tDel = 0,
                    tApp = 0,
                    tLm = 0,
                    tLy = 0;
                for (let i = 0; i < dm; i++) {
                    const d = S.daily[i];
                    const totCh = d.del + d.cApp + d.dineIn;
                    const chMix = totCh > 0 ?
                        `D:${Math.round(d.del/totCh*100)}% A:${Math.round(d.cApp/totCh*100)}% I:${Math.round(d.dineIn/totCh*100)}%` :
                        '-';
                    const lmDelta = d.sales - d.lmS;
                    const lmPct = d.lmS > 0 ? lmDelta / d.lmS : 0;
                    const lyDelta = d.sales - d.lyS;
                    const lyPct = d.lyS > 0 ? lyDelta / d.lyS : 0;
                    const dateStr = formatDate(S.cfg.year, S.cfg.month, d.day);
                    const trendIcon = d.ach >= 1 ? '▲' : d.ach >= 0.8 ? '→' : '▼';
                    const trendColor = d.ach >= 1 ? 'var(--green)' : d.ach >= 0.8 ? 'var(--orange)' : 'var(--red)';
                    h += `<tr>
                        <td>${d.day}</td><td>${dateStr}</td><td class="num">${fmt(db)}</td>
                        <td style="font-weight:600;">${fmt(d.sales)}</td>
                        <td style="color:${d.var>=0?'var(--green)':'var(--red)'};">${fmt(d.var)}</td>
                        <td>${fmtPct(d.ach*100)}</td><td>${d.guests}</td><td>${fmt(d.avg)}</td>
                        <td style="color:${trendColor};">${trendIcon}</td>
                        <td style="font-size:10px;">${chMix}</td>
                        <td>${fmt(d.lmS)}</td><td style="color:${lmDelta>=0?'var(--green)':'var(--red)'};">${fmt(lmDelta)}</td>
                        <td>${fmtPct(lmPct*100)}</td>
                        <td>${fmt(d.lyS)}</td><td style="color:${lyDelta>=0?'var(--green)':'var(--red)'};">${fmt(lyDelta)}</td>
                        <td>${fmtPct(lyPct*100)}</td>
                    </tr>`;
                    tSales += d.sales;
                    tBudget += db;
                    tGuests += d.guests;
                    tDine += d.dineIn;
                    tDel += d.del;
                    tApp += d.cApp;
                    tLm += d.lmS;
                    tLy += d.lyS;
                }
                const tVar = tSales - tBudget;
                const tAch = tBudget > 0 ? (tSales / tBudget) * 100 : 0;
                const tAvg = tGuests > 0 ? tSales / tGuests : 0;
                const tLmDelta = tSales - tLm;
                const tLmPct = tLm > 0 ? (tLmDelta / tLm) * 100 : 0;
                const tLyDelta = tSales - tLy;
                const tLyPct = tLy > 0 ? (tLyDelta / tLy) * 100 : 0;
                const tChMix = tSales > 0 ?
                    `D:${Math.round(tDel/tSales*100)}% A:${Math.round(tApp/tSales*100)}% I:${Math.round(tDine/tSales*100)}%` :
                    '-';

                h += `<tr class="grand-total">
                    <td colspan="2"><span class="grand">📊 GRAND TOTAL</span></td>
                    <td class="num"><span class="grand">${fmt(tBudget)}</span></td>
                    <td class="num"><span class="grand">${fmt(tSales)}</span></td>
                    <td class="num" style="color:${tVar>=0?'var(--green)':'var(--red)'};"><span class="grand">${fmt(tVar)}</span></td>
                    <td class="num"><span class="grand">${fmtPct(tAch)}</span></td>
                    <td class="num"><span class="grand">${tGuests}</span></td>
                    <td class="num"><span class="grand">${fmt(tAvg)}</span></td>
                    <td></td>
                    <td style="font-size:10px;"><span class="grand">${tChMix}</span></td>
                    <td class="num"><span class="grand">${fmt(tLm)}</span></td>
                    <td class="num" style="color:${tLmDelta>=0?'var(--green)':'var(--red)'};"><span class="grand">${fmt(tLmDelta)}</span></td>
                    <td class="num"><span class="grand">${fmtPct(tLmPct)}</span></td>
                    <td class="num"><span class="grand">${fmt(tLy)}</span></td>
                    <td class="num" style="color:${tLyDelta>=0?'var(--green)':'var(--red)'};"><span class="grand">${fmt(tLyDelta)}</span></td>
                    <td class="num"><span class="grand">${fmtPct(tLyPct)}</span></td>
                </tr>`;
                tb.innerHTML = h;
            }
        }

        // ─── PRODUCT SALES ───
        function renderProdSales() {
            const tb = document.getElementById('tb-prank');
            const ctb = document.getElementById('tb-cat');
            if (!tb) return;
            const { dm } = calcEngine();
            const stats = S.prod.map(p => ({ ...p, avgDay: dm > 0 ? p.sold / dm : 0 })).sort((a, b) => b.rev - a.rev);
            const totalRev = stats.reduce((s, p) => s + p.rev, 0);
            let h = '';
            stats.forEach((p, i) => {
                const share = totalRev > 0 ? p.rev / totalRev : 0;
                const badge = i === 0 ? '🥇' : i === 1 ? '🥈' : i === 2 ? '🥉' : '';
                const statusClass = p.close <= p.reo ? 'red' : 'green';
                h += `<tr>
                    <td>${badge} ${i+1}</td><td>${p.c}</td><td><strong>${p.n}</strong></td><td>${p.cat}</td>
                    <td style="font-weight:700;">${p.sold}</td><td>${fmt(p.rev)}</td><td>${fmt(p.cogs)}</td>
                    <td style="color:var(--green);font-weight:600;">${fmt(p.prof)}</td>
                    <td>${fmtPct(p.mar*100)}</td>
                    <td>${fmtPct(share*100)}</td><td>${p.avgDay.toFixed(1)}</td>
                    <td><span class="status ${statusClass}">${p.close<=p.reo?'🔴 LOW':'✅ OK'}</span></td>
                </tr>`;
            });
            tb.innerHTML = h;

            const cats = {};
            stats.forEach(p => {
                if (!cats[p.cat]) cats[p.cat] = { items: 0, sold: 0, rev: 0, cogs: 0, prof: 0, mars: [] };
                cats[p.cat].items++;
                cats[p.cat].sold += p.sold;
                cats[p.cat].rev += p.rev;
                cats[p.cat].cogs += p.cogs;
                cats[p.cat].prof += p.prof;
                cats[p.cat].mars.push(p.mar);
            });
            if (ctb) {
                let ch = '';
                Object.entries(cats).forEach(([cat, data]) => {
                    const avgMar = data.mars.reduce((a, b) => a + b, 0) / data.mars.length;
                    const share = totalRev > 0 ? data.rev / totalRev : 0;
                    ch += `<tr>
                        <td><strong>${cat}</strong></td><td>${data.items}</td><td>${data.sold}</td>
                        <td>${fmt(data.rev)}</td><td>${fmt(data.cogs)}</td>
                        <td style="color:var(--green);font-weight:600;">${fmt(data.prof)}</td>
                        <td>${fmtPct(avgMar*100)}</td><td>${fmtPct(share*100)}</td>
                    </tr>`;
                });
                ctb.innerHTML = ch;
            }

            const ctx = document.getElementById('chart-top5');
            if (ctx) {
                if (window.chTop5) window.chTop5.destroy();
                const top5 = stats.slice(0, 5);
                window.chTop5 = new Chart(ctx, {
                    type: 'bar',
                    data: { labels: top5.map(p => p.n), datasets: [{ label: 'Revenue', data: top5.map(p => p
                                .rev), backgroundColor: '#d4a843', borderRadius: 6 }] },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } },
                        scales: { y: { beginAtZero: true, ticks: { color: '#6a8099' } }, x: { ticks: { color: '#6a8099' } } } }
                });
            }
        }

        // ─── DASHBOARD ───
        function renderDashboard() {
            const { dm, db, mtdS, mtdG, mtdD, mtdC, mtdDi, tPay } = calcEngine();
            const mtdBud = S.cfg.target;
            const ach = mtdBud > 0 ? mtdS / mtdBud : 0;
            const rem = Math.max(0, mtdBud - mtdS);
            const daysWith = S.daily.filter((d, i) => i < dm && d.sales > 0).length;
            const daysRem = dm - daysWith;
            const needDay = daysRem > 0 ? rem / daysRem : 0;

            document.getElementById('kd-sales').textContent = fmt(mtdS);
            document.getElementById('kd-ach').textContent = fmtPct(ach * 100);
            document.getElementById('kd-achb').style.width = Math.min(ach * 100, 100) + '%';
            document.getElementById('kd-achb').className = 'fill ' + (ach >= 1 ? 'green' : ach >= 0.8 ? 'orange' : 'red');
            document.getElementById('kd-gst').textContent = mtdG;
            document.getElementById('kd-rem').textContent = fmt(rem);
            document.getElementById('kd-need').textContent = fmt(needDay);

            let alerts = 0;
            S.prod.forEach(p => { if (p.close <= p.reo) alerts++; });
            document.getElementById('kd-alr').textContent = alerts;

            // AI Health
            const health = Math.min(100, Math.round(70 + (ach / 100) * 30));
            const growth = S.daily.reduce((s, d) => s + d.lmS, 0) > 0 ? ((mtdS - S.daily.reduce((s, d) => s + d.lmS, 0)) /
                S.daily.reduce((s, d) => s + d.lmS, 0)) * 100 : 0;
            const perf = Math.min(100, Math.round(60 + (growth / 2) + 10));
            document.getElementById('aiHealth').textContent = health + '/100';
            document.getElementById('aiHealthDesc').textContent = health > 80 ?
                'Store performance is strong. Inventory turnover is optimal.' : health > 60 ?
                'Store performance is moderate. Focus on improving sales velocity.' :
                'Store performance needs attention. Review operations and inventory.';
            document.getElementById('aiPerf').textContent = perf + '/100';
            document.getElementById('aiPerfDesc').textContent = growth > 5 ?
                `Sales velocity is ${fmtPct(growth)} above forecast.` : growth > -5 ?
                'Sales are stable. Consider promotional activities.' :
                'Sales are declining. Review pricing and marketing.';
            const recs = [];
            const lowStock = S.prod.filter(p => p.close <= p.reo);
            if (lowStock.length) recs.push(`• Reorder: ${lowStock.slice(0,3).map(p=>p.n).join(', ')}`);
            if (ach < 90) recs.push('• Sales below target — review staffing on weekends');
            if (ach > 105) recs.push('• Exceeding target — consider increasing inventory');
            recs.push('• Monitor CUPS stock levels daily');
            document.getElementById('aiRecs').innerHTML = recs.join('<br>') || '• All systems normal';

            // Top 5
            const stats = S.prod.map(p => ({ n: p.n, sold: p.sold, rev: p.rev, mar: p.mar })).sort((a, b) => b.rev - a.rev)
                .slice(0, 5);
            const d5 = document.getElementById('tb-dtop5');
            if (d5) d5.innerHTML = stats.map((p, i) =>
                `<tr><td>${i+1}</td><td><strong>${p.n}</strong></td><td>${p.sold}</td><td>${fmt(p.rev)}</td><td>${fmtPct(p.mar*100)}</td></tr>`
            ).join('');

            // VS LM
            const lmMtd = S.daily.reduce((s, d) => s + d.lmS, 0);
            const lmVar = mtdS - lmMtd;
            const lmPct = lmMtd > 0 ? lmVar / lmMtd : 0;
            document.getElementById('kd-vlm').innerHTML =
                `<div style="font-size:13px;line-height:2;">
                    <div><strong>MTD Sales:</strong> ${fmt(mtdS)}</div>
                    <div><strong>LM MTD Sales:</strong> ${fmt(lmMtd)}</div>
                    <div><strong>Variance:</strong> <span style="color:${lmVar>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmt(lmVar)}</span></div>
                    <div><strong>Growth %:</strong> <span style="color:${lmPct>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmtPct(lmPct*100)}</span></div>
                    <div><strong>Status:</strong> <span class="status ${lmPct>=0.05?'green':lmPct>=-0.05?'orange':'red'}">${lmPct>=0.05?'STRONG':lmPct>=-0.05?'OK':'DECLINE'}</span></div>
                </div>`;

            // VS LY
            const lyMtd = S.daily.reduce((s, d) => s + d.lyS, 0);
            const lyVar = mtdS - lyMtd;
            const lyPct = lyMtd > 0 ? lyVar / lyMtd : 0;
            document.getElementById('kd-vly').innerHTML =
                `<div style="font-size:13px;line-height:2;">
                    <div><strong>MTD Sales:</strong> ${fmt(mtdS)}</div>
                    <div><strong>LY MTD Sales:</strong> ${fmt(lyMtd)}</div>
                    <div><strong>Variance:</strong> <span style="color:${lyVar>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmt(lyVar)}</span></div>
                    <div><strong>Growth %:</strong> <span style="color:${lyPct>=0?'var(--green)':'var(--red)'};font-weight:700;">${fmtPct(lyPct*100)}</span></div>
                    <div><strong>Status:</strong> <span class="status ${lyPct>=0.05?'green':lyPct>=-0.05?'orange':'red'}">${lyPct>=0.05?'STRONG':lyPct>=-0.05?'OK':'DECLINE'}</span></div>
                </div>`;

            // Weekly
            const dwk = document.getElementById('tb-dwk');
            if (dwk) {
                let wh = '';
                for (let w = 0; w < 5; w++) {
                    const start = w * 7;
                    const end = Math.min(start + 7, dm);
                    if (start >= dm) break;
                    let curr = 0,
                        lm = 0,
                        ly = 0;
                    for (let i = start; i < end; i++) { curr += S.daily[i].sales;
                        lm += S.daily[i].lmS;
                        ly += S.daily[i].lyS; }
                    const lmp = lm > 0 ? (curr - lm) / lm : 0;
                    const status = curr >= lm ? 'STRONG' : curr >= lm * 0.9 ? 'OK' : 'WEAK';
                    const statusClass = status === 'STRONG' ? 'green' : status === 'OK' ? 'orange' : 'red';
                    wh += `<tr><td>Week ${w+1}</td><td style="font-weight:600;">${fmt(curr)}</td>
                        <td style="color:${lmp>=0?'var(--green)':'var(--red)'};">${fmtPct(lmp*100)}</td>
                        <td>${fmt(ly)}</td><td><span class="status ${statusClass}">${status}</span></td></tr>`;
                }
                dwk.innerHTML = wh;
            }

            // Forecast
            const projGap = mtdBud - mtdS;
            document.getElementById('kd-fc').innerHTML =
                `<div style="font-size:13px;line-height:2;">
                    <div><strong>Forecast EOM Sales:</strong> ${fmt(mtdS)}</div>
                    <div><strong>Projected vs Target:</strong> ${fmtPct(ach*100)}</div>
                    <div><strong>Projected Gap:</strong> <span style="color:${projGap<=0?'var(--green)':'var(--red)'};font-weight:700;">${fmt(projGap)}</span></div>
                    <div><strong>Required Daily to Hit:</strong> ${fmt(needDay)}</div>
                    <div><strong>Status:</strong> <span class="status ${ach>=1?'green':ach>=0.8?'orange':'red'}">${ach>=1?'ON TARGET':ach>=0.8?'NEED ACTION':'CRITICAL'}</span></div>
                </div>`;

            renderCharts();
        }

        // ─── CHARTS ───
        let chartInstances = {};

        function renderCharts() {
            const dm = dim(S.cfg.month, S.cfg.year);
            const labels = Array.from({ length: dm }, (_, i) => i + 1);
            const salesData = S.daily.map(d => d.sales);
            const budgetData = Array(dm).fill(S.cfg.target / dm);
            const lmData = S.daily.map(d => d.lmS);
            const lyData = S.daily.map(d => d.lyS);

            const ctx1 = document.getElementById('chart-trend');
            if (ctx1) {
                if (chartInstances.trend) chartInstances.trend.destroy();
                chartInstances.trend = new Chart(ctx1, {
                    type: 'line',
                    data: {
                        labels: labels,
                        datasets: [
                            { label: 'Current Sales', data: salesData, borderColor: '#d4a843',
                                backgroundColor: 'rgba(212,168,67,0.1)', fill: true, tension: 0.4 },
                            { label: 'Budget', data: budgetData, borderColor: '#e74c3c', borderDash: [5, 5],
                                fill: false, pointRadius: 0 },
                            { label: 'Last Month', data: lmData, borderColor: '#2ecc71', borderDash: [3, 3],
                                fill: false, pointRadius: 0 }
                        ]
                    },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: '#a0b4cc',
                                boxWidth: 12, font: { size: 10 } } } }, scales: { y: { beginAtZero: true,
                                ticks: { color: '#6a8099' } }, x: { ticks: { color: '#6a8099' } } } }
                });
            }

            const ctx2 = document.getElementById('chart-bar');
            if (ctx2) {
                if (chartInstances.bar) chartInstances.bar.destroy();
                chartInstances.bar = new Chart(ctx2, {
                    type: 'bar',
                    data: {
                        labels: labels,
                        datasets: [
                            { label: 'Current', data: salesData, backgroundColor: 'rgba(212,168,67,0.7)',
                                borderRadius: 4 },
                            { label: 'Last Month', data: lmData, backgroundColor: 'rgba(46,204,113,0.7)',
                                borderRadius: 4 }
                        ]
                    },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: '#a0b4cc',
                                boxWidth: 12, font: { size: 10 } } } }, scales: { y: { beginAtZero: true,
                                ticks: { color: '#6a8099' } }, x: { ticks: { color: '#6a8099' } } } }
                });
            }

            const ctx3 = document.getElementById('chart-lybar');
            if (ctx3) {
                if (chartInstances.lybar) chartInstances.lybar.destroy();
                chartInstances.lybar = new Chart(ctx3, {
                    type: 'bar',
                    data: {
                        labels: labels,
                        datasets: [
                            { label: 'Current', data: salesData, backgroundColor: 'rgba(212,168,67,0.7)',
                                borderRadius: 4 },
                            { label: 'Last Year', data: lyData, backgroundColor: 'rgba(155,89,182,0.7)',
                                borderRadius: 4 }
                        ]
                    },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: '#a0b4cc',
                                boxWidth: 12, font: { size: 10 } } } }, scales: { y: { beginAtZero: true,
                                ticks: { color: '#6a8099' } }, x: { ticks: { color: '#6a8099' } } } }
                });
            }

            const ctx4 = document.getElementById('chart-lytrend');
            if (ctx4) {
                if (chartInstances.lytrend) chartInstances.lytrend.destroy();
                chartInstances.lytrend = new Chart(ctx4, {
                    type: 'line',
                    data: {
                        labels: labels,
                        datasets: [
                            { label: 'Current Sales', data: salesData, borderColor: '#d4a843',
                                backgroundColor: 'rgba(212,168,67,0.1)', fill: true, tension: 0.4 },
                            { label: 'Last Year', data: lyData, borderColor: '#9b59b6', borderDash: [5, 5],
                                fill: false, pointRadius: 0 }
                        ]
                    },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: '#a0b4cc',
                                boxWidth: 12, font: { size: 10 } } } }, scales: { y: { beginAtZero: true,
                                ticks: { color: '#6a8099' } }, x: { ticks: { color: '#6a8099' } } } }
                });
            }

            let delT = 0,
                cAppT = 0,
                diT = 0;
            S.daily.forEach(d => { delT += d.del;
                cAppT += d.cApp;
                diT += d.dineIn; });
            const ctx5 = document.getElementById('chart-pie');
            if (ctx5) {
                if (chartInstances.pie) chartInstances.pie.destroy();
                chartInstances.pie = new Chart(ctx5, {
                    type: 'pie',
                    data: { labels: ['Dine-In', 'Delivery', 'Core App'], datasets: [{ data: [diT, delT, cAppT],
                            backgroundColor: ['#2E7D32', '#1565C0', '#F57F17'], borderWidth: 2,
                            borderColor: '#1a2432' }] },
                    options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom',
                                labels: { color: '#a0b4cc', boxWidth: 12, font: { size: 10 } } } } }
                });
            }
        }

        // ─── REPORTS ───
        function renderReports() {
            const { dm, db, mtdS, mtdG, mtdD, mtdC, mtdDi, tPay } = calcEngine();
            const rev = mtdS + (mtdS * (S.cfg.svc / 100));
            let tc = 0;
            S.prod.forEach(p => tc += p.cogs);
            const gp = rev - tc;
            const opex = tPay + (S.cfg.rent || 4000) + (S.cfg.mkt || 0) + (S.cfg.sup || 2000);
            const ebit = gp - opex;
            const tax = ebit > 0 ? ebit * 0.05 : 0;
            const net = ebit - tax;
            const ach = S.cfg.target > 0 ? mtdS / S.cfg.target : 0;
            const varia = mtdS - S.cfg.target;

            document.getElementById('rp-period').textContent = new Date(S.cfg.year, S.cfg.month - 1, 1).toLocaleString(
                'en', { month: 'long', year: 'numeric' });
            document.getElementById('rp-sales').textContent = fmt(mtdS);
            document.getElementById('rp-guests').textContent = mtdG;
            document.getElementById('rp-var').textContent = fmt(varia);
            const rpvCh = document.getElementById('rpv-ch');
            if (rpvCh) {
                rpvCh.textContent = fmtPct(ach * 100);
                rpvCh.className = 'change ' + (varia >= 0 ? 'up' : 'down');
            }
            document.getElementById('rp-net').textContent = fmt(net);
            document.getElementById('rp-lab').textContent = mtdS > 0 ? fmtPct((tPay / mtdS) * 100) : '0%';

            const rwtb = document.getElementById('tb-rweek');
            if (rwtb) {
                let wh = '';
                for (let w = 0; w < 5; w++) {
                    const start = w * 7;
                    const end = Math.min(start + 7, dm);
                    if (start >= dm) break;
                    let ws = 0,
                        wg = 0;
                    for (let i = start; i < end; i++) { ws += S.daily[i].sales;
                        wg += S.daily[i].guests; }
                    const wb = db * (end - start);
                    const wv = ws - wb;
                    const wach = wb > 0 ? (ws / wb) * 100 : 0;
                    const status = wach >= 1 ? 'EXCEED' : wach >= 0.9 ? 'CLOSE' : 'BEHIND';
                    const statusClass = status === 'EXCEED' ? 'green' : status === 'CLOSE' ? 'orange' : 'red';
                    wh += `<tr><td>Week ${w+1}</td><td class="num">${fmt(ws)}</td><td class="num">${fmt(wb)}</td>
                        <td class="num ${wv>=0?'up':'dn'}">${fmt(wv)}</td>
                        <td class="num">${fmtPct(wach)}</td>
                        <td class="num">${fmtInt(wg)}</td>
                        <td class="num">${fmt(wg>0?ws/wg:0)}</td>
                        <td><span class="status ${statusClass}">${status}</span></td></tr>`;
                }
                rwtb.innerHTML = wh;
            }

            const chtb = document.getElementById('tb-rchan');
            if (chtb) {
                const lmD = S.daily.reduce((s, d) => s + d.lmS, 0);
                const lyD = S.daily.reduce((s, d) => s + d.lyS, 0);
                const diPct = mtdS > 0 ? (mtdDi / mtdS) * 100 : 0;
                const dePct = mtdS > 0 ? (mtdD / mtdS) * 100 : 0;
                const caPct = mtdS > 0 ? (mtdC / mtdS) * 100 : 0;
                chtb.innerHTML =
                    `<tr><td><strong>Dine-In</strong></td><td>${fmt(mtdDi)}</td><td>${fmtPct(diPct)}</td><td>${fmt(mtdDi-lmD*0.6)}</td><td>${fmt(mtdDi-lyD*0.6)}</td></tr>
                    <tr><td><strong>Delivery</strong></td><td>${fmt(mtdD)}</td><td>${fmtPct(dePct)}</td><td>${fmt(mtdD-lmD*0.2)}</td><td>${fmt(mtdD-lyD*0.2)}</td></tr>
                    <tr><td><strong>Core App</strong></td><td>${fmt(mtdC)}</td><td>${fmtPct(caPct)}</td><td>${fmt(mtdC-lmD*0.2)}</td><td>${fmt(mtdC-lyD*0.2)}</td></tr>`;
            }

            const summary = document.getElementById('rp-summary');
            if (summary) {
                const lmMtd = S.daily.reduce((s, d) => s + d.lmS, 0);
                const lyMtd = S.daily.reduce((s, d) => s + d.lyS, 0);
                const lmVar = mtdS - lmMtd;
                const lyVar = mtdS - lyMtd;
                let items = [];
                if (ach >= 1) items.push('✅ <strong>ON TARGET:</strong> Monthly sales target achieved! Great performance.');
                else if (ach >= 0.8) items.push(
                    '⚠️ <strong>NEED ACTION:</strong> Sales at ' + fmtPct(ach * 100) +
                    ' of target. Focus on peak hours marketing.');
                else items.push('🔴 <strong>CRITICAL:</strong> Sales significantly below target at ' + fmtPct(ach *
                    100) + '%. Immediate action required.');
                if (lmVar >= 0) items.push('📈 <strong>vs Last Month:</strong> Up ' + fmt(lmVar) + ' (' + (lmMtd >
                    0 ? fmtPct((lmVar / lmMtd) * 100) : '0%') + '). Positive momentum.');
                else items.push('📉 <strong>vs Last Month:</strong> Down ' + fmt(Math.abs(lmVar)) + ' (' + (lmMtd >
                    0 ? fmtPct((Math.abs(lmVar) / lmMtd) * 100) : '0%') + '). Review pricing/promotions.');
                if (net > 0) items.push('💰 <strong>Profitability:</strong> Net profit of ' + fmt(net) +
                    '. Healthy margins.');
                else items.push('💸 <strong>Profitability:</strong> Net loss of ' + fmt(Math.abs(net)) +
                    '. Review cost controls.');
                const lowStock = S.prod.filter(p => p.close <= p.reo).length;
                if (lowStock > 0) items.push('📦 <strong>Inventory Alert:</strong> ' + lowStock +
                    ' item(s) need reordering. Check Inventory tab.');
                const highLabor = mtdS > 0 && tPay / mtdS > (S.cfg.labTgt / 100);
                if (highLabor) items.push('👥 <strong>Labor Alert:</strong> Labor cost above ' + S.cfg.labTgt +
                    '% target. Review scheduling.');
                summary.innerHTML = items.map(x => '<div style="margin-bottom:6px;">' + x + '</div>').join('');
            }

            const rptb = document.getElementById('tb-rprod');
            if (rptb) {
                const stats = S.prod.map(p => ({ ...p })).sort((a, b) => b.rev - a.rev).slice(0, 5);
                rptb.innerHTML = stats.map((p, i) =>
                    `<tr><td>${i+1}</td><td><strong>${p.n}</strong></td><td>${p.sold}</td><td>${fmt(p.rev)}</td>
                    <td>${fmtPct(p.mar*100)}</td><td><span class="status ${p.close<=p.reo?'red':'green'}">${p.close<=p.reo?'🔴 LOW':'✅ OK'}</span></td></tr>`
                ).join('');
            }

            const rpsf = document.getElementById('rp-staff');
            if (rpsf) {
                const lp = mtdS > 0 ? tPay / mtdS : 0;
                rpsf.innerHTML =
                    `<div><strong>Total Staff:</strong> ${S.staff.length}</div>
                    <div><strong>Total Payroll:</strong> ${fmt(tPay)}</div>
                    <div><strong>Labor % of Sales:</strong> ${fmtPct(lp*100)} (Target: ${S.cfg.labTgt}%)</div>
                    <div><strong>Average Hours/Employee:</strong> ${S.staff.length>0?(S.staff.reduce((s,x)=>s+x.hrs,0)/S.staff.length).toFixed(0):0} hrs</div>
                    <div><strong>Active Employees:</strong> ${S.staff.filter(s=>s.stat==='Active').length}</div>`;
            }

            const reportsTab = document.getElementById('page-reports');
            const preview = document.getElementById('reportPreview');
            if (reportsTab && reportsTab.classList.contains('active') && preview && (!preview.innerHTML || preview
                    .innerHTML.trim() === '')) {
                setTimeout(() => {
                    const html = generateReportHTML('sales', 'current');
                    preview.innerHTML = html;
                    setTimeout(() => initReportCharts(), 300);
                }, 200);
            }
        }

        // ─── AI EXECUTIVE ───
        function generateAI() {
            const now2 = new Date();
            const year = now2.getFullYear();
            const month = now2.getMonth() + 1;
            const todayStr = today();
            const mtdSales = getMTDSales(year, month);
            const mtdGuests = getMTDGuests(year, month);
            const todaySales = getTotalSalesForDate(todayStr);
            const todayGuests = getTotalGuestsForDate(todayStr);
            const budget = S.cfg.target || 85000;
            const ach = budget > 0 ? (mtdSales / budget) * 100 : 0;
            const critical = getCriticalCount();
            const invVal = getInventoryValue();
            const { tPay } = calcEngine();
            const laborPct = mtdSales > 0 ? (tPay / mtdSales) * 100 : 0;

            const dailyParts = [];
            if (todaySales > 0) {
                dailyParts.push('Today\'s sales: ' + fmt(todaySales) + ' (MTD: ' + fmtPct(ach) + ' of target)');
                dailyParts.push('Guests: ' + fmtInt(todayGuests) + ', avg check: ' + fmt(todayGuests > 0 ? todaySales /
                    todayGuests : 0));
            } else {
                dailyParts.push('No sales recorded today. Enter today\'s data.');
            }
            if (critical > 0) dailyParts.push('⚠️ ' + critical + ' items need reorder.');
            if (laborPct > 35) dailyParts.push('⚠️ Labor cost at ' + fmtPct(laborPct) + ' — review staffing.');
            if (ach < 70) dailyParts.push('⚠️ Achievement below 70% — consider promotional actions.');
            document.getElementById('aiDailySummary').textContent = dailyParts.join(' | ') || 'No data available.';

            const weekSales = S.daily.slice(-7).reduce((s, d) => s + d.sales, 0);
            const weekGuests = S.daily.slice(-7).reduce((s, d) => s + d.guests, 0);
            const weekAvg = weekGuests > 0 ? weekSales / weekGuests : 0;
            document.getElementById('aiWeeklySummary').textContent =
                '📊 Weekly sales: ' + fmt(weekSales) + ' | Guests: ' + fmtInt(weekGuests) + ' | Avg check: ' + fmt(
                    weekAvg) + ' | Projected EOM: ' + fmtPct(Math.min(100, ach * 1.05));

            const lmSales = getMTDSales(year - (month === 1 ? 1 : 0), month === 1 ? 12 : month - 1);
            const vsLm = lmSales > 0 ? ((mtdSales - lmSales) / lmSales) * 100 : 0;
            document.getElementById('aiMonthlySummary').textContent =
                '📅 MTD: ' + fmt(mtdSales) + ' | Budget: ' + fmt(budget) + ' | Achievement: ' + fmtPct(ach) +
                ' | vs Last Month: ' + (vsLm >= 0 ? '+' : '') + fmtPct(vsLm) + ' | Inventory: ' + fmt(invVal);

            const avgDaily = mtdSales / (now2.getDate() || 1);
            const forecastEOM = avgDaily * daysInMonth(year, month);
            document.getElementById('aiSalesForecast').innerHTML =
                '📈 EOM Forecast: <strong>' + fmt(forecastEOM) + '</strong><br/>' +
                'Daily avg: ' + fmt(avgDaily) + ' | Required to hit target: ' + fmt(Math.max(0, (budget - mtdSales) /
                    (daysInMonth(year, month) - now2.getDate() || 1)));

            const avgConsumption = S.prod.reduce((sum, p) => sum + (p.sold || 0), 0) / (now2.getDate() || 1);
            document.getElementById('aiInventoryPrediction').innerHTML =
                '📦 Avg daily consumption: ' + fmtInt(avgConsumption) + ' units<br/>' +
                'Current stock value: ' + fmt(invVal) + ' | ' + critical + ' items critical';

            const risks = [];
            if (critical > 0) risks.push(critical + ' items critical stock');
            if (ach < 70) risks.push('Achievement below 70%');
            if (laborPct > 35) risks.push('Labor cost above 35%');
            if (todaySales < avgDaily * 0.7 && todaySales > 0) risks.push('Today\'s sales below average');
            document.getElementById('aiRiskAlerts').innerHTML = risks.length > 0 ?
                risks.map(r => '⚠️ ' + r).join('<br/>') :
                '✅ No risks detected. All systems normal.';
        }

        // ─── RENDER ALL ERP ───
        function renderAllERP() {
            if (!S) return;
            calcEngine();
            renderDaily();
            renderProducts();
            renderStaff();
            renderCompare();
            renderMTD();
            renderMonthly();
            renderProdSales();
            renderInventory();
            renderFinancials();
            renderDashboard();
            renderReports();
            generateAI();
            renderWorldClock();
            applyWidgetVisibility();
            updateStorageInfo();
        }

        // ─── INIT ERP ───
        function initERP() {
            S = loadERPStore();

            const accent = S.customization?.accentColor || '#d4a843';
            document.documentElement.style.setProperty('--gold', accent);
            document.documentElement.style.setProperty('--gold2', accent + '80');
            document.documentElement.style.setProperty('--gold3', accent);

            if (S.cfg.currSym) {
                const sel = document.getElementById('currencySelect');
                if (sel) sel.value = S.cfg.currSym;
            }

            setupSidebar();

            // Theme toggle
            document.getElementById('themeToggle').addEventListener('click', toggleTheme);

            // Style switcher
            document.querySelectorAll('.style-btn').forEach(btn => {
                btn.addEventListener('click', () => {
                    setStyle(btn.dataset.style);
                });
            });
            const savedStyle = localStorage.getItem('core_style') || 'standard';
            setStyle(savedStyle);

            setInterval(() => { saveERPStore(); }, 30000);
            setInterval(renderWorldClock, 1000);

            navigateERP('dashboard');

            console.log('☕ CORE Coffee ERP Pro v' + APP_VERSION + ' — Enterprise Edition (Integrated Login)');
            console.log('Developer: SAIDUR RAHAMAN');
            console.log('Currency: ' + (S.cfg.currSym || 'SAR'));
            console.log('🔄 Refresh button added — click to reload data from storage.');
        }

        // ─── CLOSE MODALS ON OVERLAY CLICK ───
        document.querySelectorAll('.modal-overlay').forEach(overlay => {
            overlay.addEventListener('click', (e) => {
                if (e.target === e.currentTarget) {
                    overlay.classList.remove('active');
                    overlay.style.display = 'none';
                }
            });
        });

        // ─── KEYBOARD SHORTCUTS ───
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') {
                document.querySelectorAll('.modal-overlay.active, .modal-overlay[style*="flex"]').forEach(m => {
                    m.classList.remove('active');
                    m.style.display = 'none';
                });
            }
            // Ctrl+R to refresh
            if (e.ctrlKey && e.key === 'r') {
                e.preventDefault();
                refreshApp();
            }
        });

        // ─── EXPOSE GLOBALLY ───
        window.navigateERP = navigateERP;
        window.saveSetup = saveSetup;
        window.saveSystemSettings = saveSystemSettings;
        window.exportFullData = exportFullData;
        window.importData = importData;
        window.backupData = backupData;
        window.restoreData = restoreData;
        window.resetAll = resetAll;
        window.resetAllData = resetAllData;
        window.openImportModal = openImportModal;
        window.loadPreLM = loadPreLM;
        window.loadPreLY = loadPreLY;
        window.doImportLM = doImportLM;
        window.openExportModal = openExportModal;
        window.doExport = doExport;
        window.exportTabData = exportTabData;
        window.toggleExportMenu = toggleExportMenu;
        window.exportReport = exportReport;
        window.loadDemo = loadDemo;
        window.openSalesModal = openSalesModal;
        window.saveSaleEntry = saveSaleEntry;
        window.clearDaily = clearDaily;
        window.openProdModal = openProdModal;
        window.openCategoryModal = openCategoryModal;
        window.deleteCategory = deleteCategory;
        window.editProduct = editProduct;
        window.saveProduct = saveProduct;
        window.deleteProduct = deleteProduct;
        window.openStaffModal = openStaffModal;
        window.editStaff = editStaff;
        window.saveStaffMember = saveStaffMember;
        window.deleteStaff = deleteStaff;
        window.setFin = setFin;
        window.ud = ud;
        window.upq = upq;
        window.us = us;
        window.toast = toast;
        window.closeModal = closeModal;
        window.openModal = openModal;
        window.toggleTheme = toggleTheme;
        window.renderAllERP = renderAllERP;
        window.changeCurrency = changeCurrency;
        window.setStyle = setStyle;
        window.openCustomizationModal = openCustomizationModal;
        window.setAccentColor = setAccentColor;
        window.setDateFormat = setDateFormat;
        window.toggleTimezone = toggleTimezone;
        window.toggleWidget = toggleWidget;
        window.openReportGenerator = openReportGenerator;
        window.selectReportType = selectReportType;
        window.generateReportNow = generateReportNow;
        window.generateReportHTML = generateReportHTML;
        window.initReportCharts = initReportCharts;
        window.handleLogout = handleLogout;
        window.handleLogin = handleLogin;
        window.toggleLoginPassword = toggleLoginPassword;
        window.openUserManagementModal = openUserManagementModal;
        window.umAddUser = umAddUser;
        window.umRemoveUser = umRemoveUser;
        window.globalSearch = globalSearch;
        window.applyDailyFilters = applyDailyFilters;
        window.refreshApp = refreshApp;

        console.log('☕ CORE Coffee ERP Pro — Integrated Login + ERP System loaded.');
        console.log('Default admin credentials: admin / 123456');
        console.log('Default developer credentials: developer / core2026');
        console.log('🔍 Global search: type in the search bar in the top right.');
        console.log('📊 Filters added to Daily Sales, Staff, and Inventory pages.');
        console.log('🔄 Refresh button added — click to reload data from localStorage.');
        console.log('⌨️ Keyboard shortcut: Ctrl+R to refresh data.');
    </script>

</body>
</html>
