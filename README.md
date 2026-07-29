here<!DOCTYPE html>
<html lang="fa" dir="rtl" data-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no, user-scalable=no, viewport-fit=cover">
    <title>AQY Voice AI</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800;900&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600&display=swap');

        :root {
            --bg: #f8f6fb;
            --card: rgba(255, 255, 255, 0.7);
            --sidebar-bg: rgba(255, 255, 255, 0.85);
            --border: rgba(255, 255, 255, 0.3);
            --text: #1a1a2e;
            --sub: #6c6c8a;
            --accent: #e67e22;
            --primary-color: #e67e22;
            --gradient: linear-gradient(135deg, #e67e22, #f39c12, #f1c40f);
            --user-bg: linear-gradient(135deg, #fff3e0, #ffe0b2);
            --shadow: 0 12px 48px rgba(0, 0, 0, 0.08);
            --glow: 0 0 40px rgba(230, 126, 34, 0.2);
            --radius: 28px;
            --glass: rgba(255, 255, 255, 0.12);
            --blur: blur(30px);
            --orb1: #e67e22;
            --orb2: #f39c12;
            --orb3: #f1c40f;
            --particle-color: #e67e22;
            --code-bg: #1e1e2e;
            --code-text: #cdd6f4;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23e67e22' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="dark"] {
            --bg: #0a0a12;
            --card: rgba(18, 18, 40, 0.75);
            --sidebar-bg: rgba(18, 18, 40, 0.9);
            --border: rgba(255, 255, 255, 0.06);
            --text: #f0ecf7;
            --sub: #8888aa;
            --user-bg: linear-gradient(135deg, #1a1a0a, #2a1a0a);
            --shadow: 0 12px 48px rgba(0, 0, 0, 0.5);
            --glow: 0 0 40px rgba(230, 126, 34, 0.12);
            --glass: rgba(255, 255, 255, 0.04);
            --orb1: #e67e22;
            --orb2: #f39c12;
            --orb3: #f1c40f;
            --particle-color: #e67e22;
            --code-bg: #11111b;
            --code-text: #cdd6f4;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23e67e22' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="blue"] {
            --bg: #f0f4ff;
            --accent: #4a6cf7;
            --primary-color: #4a6cf7;
            --gradient: linear-gradient(135deg, #4a6cf7, #6a8cff, #7b9cff);
            --user-bg: linear-gradient(135deg, #e8eeff, #d0ddff);
            --glow: 0 0 40px rgba(74, 108, 247, 0.25);
            --orb1: #4a6cf7;
            --orb2: #6a8cff;
            --orb3: #7b9cff;
            --particle-color: #4a6cf7;
            --code-bg: #1e1e3a;
            --code-text: #cdd6f4;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%234a6cf7' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="blue-dark"] {
            --bg: #080c1a;
            --card: rgba(10, 16, 40, 0.8);
            --sidebar-bg: rgba(10, 16, 40, 0.9);
            --border: rgba(74, 108, 247, 0.12);
            --text: #e8eeff;
            --sub: #8899cc;
            --user-bg: linear-gradient(135deg, #0a0f2a, #141a3a);
            --accent: #4a6cf7;
            --primary-color: #4a6cf7;
            --gradient: linear-gradient(135deg, #4a6cf7, #6a8cff);
            --glow: 0 0 40px rgba(74, 108, 247, 0.15);
            --orb1: #4a6cf7;
            --orb2: #6a8cff;
            --orb3: #7b9cff;
            --particle-color: #4a6cf7;
            --code-bg: #0a0f20;
            --code-text: #cdd6f4;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%234a6cf7' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="pink"] {
            --bg: #fdf0f5;
            --accent: #e84393;
            --primary-color: #e84393;
            --gradient: linear-gradient(135deg, #e84393, #fd79a8, #ffb3c6);
            --user-bg: linear-gradient(135deg, #ffe8f0, #ffd0e0);
            --glow: 0 0 40px rgba(232, 67, 147, 0.25);
            --orb1: #e84393;
            --orb2: #fd79a8;
            --orb3: #ffb3c6;
            --particle-color: #e84393;
            --code-bg: #2a1022;
            --code-text: #f0d0e0;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23e84393' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="pink-dark"] {
            --bg: #120a10;
            --card: rgba(26, 12, 22, 0.8);
            --sidebar-bg: rgba(26, 12, 22, 0.9);
            --border: rgba(232, 67, 147, 0.12);
            --text: #f8e8f0;
            --sub: #b888a0;
            --user-bg: linear-gradient(135deg, #1a0a14, #2a1020);
            --accent: #e84393;
            --primary-color: #e84393;
            --gradient: linear-gradient(135deg, #e84393, #fd79a8);
            --glow: 0 0 40px rgba(232, 67, 147, 0.15);
            --orb1: #e84393;
            --orb2: #fd79a8;
            --orb3: #ffb3c6;
            --particle-color: #e84393;
            --code-bg: #1a0a14;
            --code-text: #f0d0e0;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23e84393' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="red"] {
            --bg: #fcf0ee;
            --accent: #c0392b;
            --primary-color: #c0392b;
            --gradient: linear-gradient(135deg, #c0392b, #e74c3c, #f1948a);
            --user-bg: linear-gradient(135deg, #fde8e5, #fcd0cc);
            --glow: 0 0 40px rgba(192, 57, 43, 0.25);
            --orb1: #c0392b;
            --orb2: #e74c3c;
            --orb3: #f1948a;
            --particle-color: #c0392b;
            --code-bg: #2a1410;
            --code-text: #f0d0cc;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c0392b' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="red-dark"] {
            --bg: #120a08;
            --card: rgba(26, 12, 10, 0.8);
            --sidebar-bg: rgba(26, 12, 10, 0.9);
            --border: rgba(192, 57, 43, 0.12);
            --text: #f8ecea;
            --sub: #b8948a;
            --user-bg: linear-gradient(135deg, #1a0a08, #2a1210);
            --accent: #c0392b;
            --primary-color: #c0392b;
            --gradient: linear-gradient(135deg, #c0392b, #e74c3c);
            --glow: 0 0 40px rgba(192, 57, 43, 0.15);
            --orb1: #c0392b;
            --orb2: #e74c3c;
            --orb3: #f1948a;
            --particle-color: #c0392b;
            --code-bg: #1a0a08;
            --code-text: #f0d0cc;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23c0392b' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="green"] {
            --bg: #f0faf8;
            --accent: #00b894;
            --primary-color: #00b894;
            --gradient: linear-gradient(135deg, #00b894, #00cec9, #81ecec);
            --user-bg: linear-gradient(135deg, #e8f8f5, #d0f0ec);
            --glow: 0 0 40px rgba(0, 184, 148, 0.25);
            --orb1: #00b894;
            --orb2: #00cec9;
            --orb3: #81ecec;
            --particle-color: #00b894;
            --code-bg: #102a22;
            --code-text: #d0f0ec;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%2300b894' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="green-dark"] {
            --bg: #080e0c;
            --card: rgba(8, 26, 20, 0.8);
            --sidebar-bg: rgba(8, 26, 20, 0.9);
            --border: rgba(0, 184, 148, 0.12);
            --text: #e8f4f0;
            --sub: #88b8aa;
            --user-bg: linear-gradient(135deg, #0a1a14, #102a22);
            --accent: #00b894;
            --primary-color: #00b894;
            --gradient: linear-gradient(135deg, #00b894, #00cec9);
            --glow: 0 0 40px rgba(0, 184, 148, 0.15);
            --orb1: #00b894;
            --orb2: #00cec9;
            --orb3: #81ecec;
            --particle-color: #00b894;
            --code-bg: #081a14;
            --code-text: #d0f0ec;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%2300b894' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="purple"] {
            --bg: #f5f0fc;
            --accent: #6c3cb0;
            --primary-color: #6c3cb0;
            --gradient: linear-gradient(135deg, #6c3cb0, #8e5fd4, #b388eb);
            --user-bg: linear-gradient(135deg, #f0e8ff, #e0d0ff);
            --glow: 0 0 40px rgba(108, 60, 176, 0.25);
            --orb1: #6c3cb0;
            --orb2: #8e5fd4;
            --orb3: #b388eb;
            --particle-color: #6c3cb0;
            --code-bg: #1a1030;
            --code-text: #e0d0ff;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%236c3cb0' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="purple-dark"] {
            --bg: #0a0812;
            --card: rgba(18, 10, 30, 0.8);
            --sidebar-bg: rgba(18, 10, 30, 0.9);
            --border: rgba(108, 60, 176, 0.12);
            --text: #f0e8fc;
            --sub: #a888cc;
            --user-bg: linear-gradient(135deg, #120a20, #1a1030);
            --accent: #6c3cb0;
            --primary-color: #6c3cb0;
            --gradient: linear-gradient(135deg, #6c3cb0, #8e5fd4);
            --glow: 0 0 40px rgba(108, 60, 176, 0.15);
            --orb1: #6c3cb0;
            --orb2: #8e5fd4;
            --orb3: #b388eb;
            --particle-color: #6c3cb0;
            --code-bg: #120a20;
            --code-text: #e0d0ff;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%236c3cb0' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        [data-theme="gold"] {
            --bg: #fdf8f0;
            --accent: #d4a017;
            --primary-color: #d4a017;
            --gradient: linear-gradient(135deg, #d4a017, #f5c842, #ffd700);
            --user-bg: linear-gradient(135deg, #fdf6e8, #fcecd0);
            --glow: 0 0 40px rgba(212, 160, 23, 0.25);
            --orb1: #d4a017;
            --orb2: #f5c842;
            --orb3: #ffd700;
            --particle-color: #d4a017;
            --code-bg: #2a1a08;
            --code-text: #f0e8d0;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23d4a017' fill-opacity='0.03'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }
        [data-theme="gold-dark"] {
            --bg: #0f0a04;
            --card: rgba(26, 18, 8, 0.8);
            --sidebar-bg: rgba(26, 18, 8, 0.9);
            --border: rgba(212, 160, 23, 0.12);
            --text: #f8f0e0;
            --sub: #b8a080;
            --user-bg: linear-gradient(135deg, #1a1008, #2a1808);
            --accent: #d4a017;
            --primary-color: #d4a017;
            --gradient: linear-gradient(135deg, #d4a017, #f5c842);
            --glow: 0 0 40px rgba(212, 160, 23, 0.15);
            --orb1: #d4a017;
            --orb2: #f5c842;
            --orb3: #ffd700;
            --particle-color: #d4a017;
            --code-bg: #1a1008;
            --code-text: #f0e8d0;
            --bg-pattern: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23d4a017' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        html, body {
            width: 100%; height: 100%; overflow: hidden;
            font-family: 'Inter', 'Segoe UI', sans-serif;
            background: var(--bg); color: var(--text);
            transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            -webkit-tap-highlight-color: transparent;
            -webkit-user-select: none; user-select: none;
        }

        body { display: flex; flex-direction: column; background: var(--bg); touch-action: manipulation; }

        .app {
            width: 100%; max-width: 100%; height: 100dvh; margin: 0 auto;
            display: flex; flex-direction: column; background: transparent;
            transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative; overflow: hidden;
        }

        .bg-canvas {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            z-index: 0; pointer-events: none; overflow: hidden;
        }
        .bg-pattern-layer {
            position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background-image: var(--bg-pattern); opacity: 0.5;
            animation: patternShift 60s linear infinite;
        }
        @keyframes patternShift { 0% { transform: translate(0, 0); } 100% { transform: translate(60px, 60px); } }

        .bg-orbs {
            position: absolute; border-radius: 50%; filter: blur(80px); opacity: 0.15;
            animation: orbFloat 20s ease-in-out infinite alternate; transition: all 1.5s ease;
        }
        .bg-orbs:nth-child(1) { width: 500px; height: 500px; top: -150px; right: -150px; background: var(--orb1); }
        .bg-orbs:nth-child(2) { width: 400px; height: 400px; bottom: -100px; left: -100px; background: var(--orb2); opacity: 0.1; animation-delay: -7s; }
        .bg-orbs:nth-child(3) { width: 300px; height: 300px; top: 30%; left: 50%; transform: translateX(-50%); background: var(--orb3); opacity: 0.08; animation-delay: -14s; }
        .bg-orbs:nth-child(4) { width: 200px; height: 200px; top: 60%; right: 10%; background: var(--orb1); opacity: 0.06; animation-delay: -3s; }
        .bg-orbs:nth-child(5) { width: 250px; height: 250px; bottom: 30%; right: 40%; background: var(--orb2); opacity: 0.07; animation-delay: -10s; }

        @keyframes orbFloat {
            0% { transform: translate(0, 0) scale(1); }
            25% { transform: translate(50px, -40px) scale(1.15); }
            50% { transform: translate(-30px, 50px) scale(0.85); }
            75% { transform: translate(40px, 30px) scale(1.1); }
            100% { transform: translate(-50px, -40px) scale(0.9); }
        }

        .bg-grid {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%; z-index: 0; pointer-events: none;
            background-image: radial-gradient(circle at 20% 50%, rgba(255,255,255,0.04) 0%, transparent 60%),
                              radial-gradient(circle at 80% 80%, rgba(255,255,255,0.03) 0%, transparent 50%);
        }
        .bg-grid::before {
            content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
            background-image: linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
                              linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
            background-size: 60px 60px;
        }

        .particles { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; }
        .particle {
            position: absolute; width: 3px; height: 3px; background: var(--particle-color);
            border-radius: 50%; opacity: 0; animation: particleFloat 8s ease-in-out infinite;
        }
        @keyframes particleFloat {
            0% { opacity: 0; transform: translateY(100vh) scale(0); }
            10% { opacity: 0.8; } 90% { opacity: 0.2; }
            100% { opacity: 0; transform: translateY(-100px) scale(1.5); }
        }

        .header {
            padding: 16px 20px; background: var(--card); backdrop-filter: var(--blur);
            -webkit-backdrop-filter: var(--blur); border-bottom: 1px solid var(--border);
            display: flex; align-items: center; justify-content: center; position: relative;
            box-shadow: var(--shadow); transition: all 0.6s cubic-bezier(0.4, 0, 0.2, 1);
            border-radius: 0 0 var(--radius) var(--radius); z-index: 2; min-height: 68px; flex-shrink: 0;
        }
        .header h1 {
            font-size: 1.15rem; font-weight: 900; letter-spacing: -0.5px;
            background: var(--gradient); -webkit-background-clip: text;
            -webkit-text-fill-color: transparent; background-clip: text; text-align: center;
        }
        .header h1 span { -webkit-text-fill-color: var(--text); background: none; }

        .badge {
            font-size: 0.5rem; padding: 4px 14px; border-radius: 30px; background: var(--gradient);
            color: #fff; font-weight: 800; letter-spacing: 0.8px; text-transform: uppercase;
            box-shadow: var(--glow); margin-right: 10px; position: relative; overflow: hidden; flex-shrink: 0; white-space: nowrap;
        }
        .badge::after {
            content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%;
            background: linear-gradient(45deg, transparent, rgba(255,255,255,0.15), transparent);
            transform: rotate(45deg); animation: badgeShine 4s ease-in-out infinite;
        }
        @keyframes badgeShine { 0% { transform: translateX(-100%) rotate(45deg); } 100% { transform: translateX(100%) rotate(45deg); } }

        .header-actions-left { position: absolute; left: 14px; top: 50%; transform: translateY(-50%); display: flex; align-items: center; gap: 6px; z-index: 5; }
        .header-actions-right { position: absolute; right: 14px; top: 50%; transform: translateY(-50%); display: flex; align-items: center; gap: 6px; z-index: 5; }

        .header button {
            background: var(--glass); backdrop-filter: var(--blur); -webkit-backdrop-filter: var(--blur);
            border: 1.5px solid var(--border); border-radius: 50%; width: 34px; height: 34px;
            cursor: pointer; font-size: 0.85rem; display: flex; align-items: center; justify-content: center;
            transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1); color: var(--text);
            box-shadow: var(--shadow); position: relative; overflow: hidden; flex-shrink: 0;
        }
        .header button:hover { transform: scale(1.12) rotate(8deg); border-color: var(--accent); box-shadow: var(--glow), var(--shadow); }
        .header button:active { transform: scale(0.9); }

        .theme-palette {
            background: var(--gradient) !important; border: none !important; color: #fff !important;
            font-size: 1.1rem !important; width: 36px !important; height: 36px !important;
            box-shadow: var(--glow) !important; animation: pulseGlow 3s ease-in-out infinite;
        }
        @keyframes pulseGlow { 0%, 100% { box-shadow: var(--glow); } 50% { box-shadow: 0 0 50px var(--accent); } }
        .theme-palette:hover { transform: scale(1.15) rotate(25deg) !important; }

        .mode-btn {
            font-size: 0.55rem !important; font-weight: 700 !important; border-radius: 30px !important;
            padding: 0 10px !important; width: auto !important; min-width: 52px; height: 30px !important;
            background: var(--glass) !important; border: 1.5px solid var(--border) !important; gap: 3px; color: var(--text) !important;
        }
        .mode-btn:hover { border-color: var(--accent) !important; box-shadow: var(--glow) !important; transform: scale(1.06) !important; }

        .sidebar-toggle {
            font-size: 0.9rem !important; width: 36px !important; height: 36px !important;
            background: var(--glass) !important; border: 1.5px solid var(--border) !important; border-radius: 50% !important;
        }

        .main { flex: 1; display: flex; overflow: hidden; position: relative; z-index: 1; min-height: 0; }

        .sidebar {
            position: absolute; top: 0; right: -320px; width: 300px; height: 100%;
            background: var(--sidebar-bg); backdrop-filter: var(--blur); -webkit-backdrop-filter: var(--blur);
            border-left: 1px solid var(--border); z-index: 10; transition: right 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            display: flex; flex-direction: column; box-shadow: -8px 0 32px rgba(0,0,0,0.2);
            border-radius: var(--radius) 0 0 var(--radius);
        }
        .sidebar.open { right: 0; }
        .sidebar-header {
            padding: 16px; border-bottom: 1px solid var(--border); display: flex;
            align-items: center; justify-content: space-between; flex-shrink: 0;
        }
        .sidebar-header h3 { font-size: 0.9rem; font-weight: 800; background: var(--gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
        .sidebar-close {
            background: var(--glass); border: 1.5px solid var(--border); border-radius: 50%;
            width: 30px; height: 30px; cursor: pointer; font-size: 0.8rem; display: flex;
            align-items: center; justify-content: center; color: var(--text); transition: all 0.3s ease;
        }
        .sidebar-close:hover { border-color: var(--accent); box-shadow: var(--glow); }
        .sidebar-list { flex: 1; overflow-y: auto; padding: 8px; }
        .sidebar-list::-webkit-scrollbar { width: 3px; }
        .sidebar-list::-webkit-scrollbar-thumb { background: var(--gradient); border-radius: 10px; }
        .sidebar-item {
            padding: 12px 14px; margin: 4px 0; border-radius: 16px; cursor: pointer;
            background: var(--glass); border: 1px solid var(--border); transition: all 0.3s ease;
            font-size: 0.75rem; font-weight: 500; color: var(--text); position: relative;
            display: flex; align-items: center; gap: 8px; word-break: break-word;
        }
        .sidebar-item:hover { border-color: var(--accent); box-shadow: var(--glow); transform: translateX(-4px); }
        .sidebar-item.active { border-color: var(--accent); background: var(--user-bg); }
        .sidebar-item .delete-chat {
            position: absolute; left: 8px; top: 50%; transform: translateY(-50%);
            background: none; border: none; color: var(--sub); cursor: pointer; font-size: 0.7rem;
            padding: 4px; border-radius: 50%; transition: all 0.3s ease; opacity: 0;
        }
        .sidebar-item:hover .delete-chat { opacity: 1; }
        .sidebar-item .delete-chat:hover { color: #e74c3c; }
        .sidebar-new-chat {
            margin: 8px; padding: 10px; border-radius: 16px; text-align: center;
            background: var(--gradient); color: #fff; cursor: pointer; font-weight: 700;
            font-size: 0.75rem; transition: all 0.3s ease; box-shadow: var(--glow); flex-shrink: 0;
        }
        .sidebar-new-chat:hover { transform: scale(1.03); box-shadow: 0 0 30px var(--accent); }

        .sidebar-overlay {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.4); z-index: 9; display: none; transition: opacity 0.3s ease;
        }
        .sidebar-overlay.show { display: block; }

        .chat-area { flex: 1; display: flex; flex-direction: column; overflow: hidden; min-height: 0; }

        .chat {
            flex: 1; overflow-y: auto; padding: 18px 16px 10px 16px;
            display: flex; flex-direction: column; gap: 12px;
            scroll-behavior: smooth; -webkit-overflow-scrolling: touch;
        }
        .chat::-webkit-scrollbar { width: 4px; }
        .chat::-webkit-scrollbar-track { background: transparent; }
        .chat::-webkit-scrollbar-thumb { background: var(--gradient); border-radius: 10px; }

        .msg {
            display: flex; gap: 10px; max-width: 88%;
            animation: msgFade 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        @keyframes msgFade { from { opacity: 0; transform: translateY(20px) scale(0.95); } to { opacity: 1; transform: translateY(0) scale(1); } }
        .msg.user { align-self: flex-end; flex-direction: row-reverse; }
        .msg.ai { align-self: flex-start; }

        .av {
            width: 36px; height: 36px; border-radius: 50%; display: flex; align-items: center;
            justify-content: center; font-size: 1rem; flex-shrink: 0; box-shadow: var(--shadow);
            transition: all 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
        }
        .msg.user .av { background: var(--gradient); color: #fff; box-shadow: var(--glow); }
        .msg.ai .av { background: var(--card); backdrop-filter: var(--blur); border: 1.5px solid var(--border); }

        .bub {
            padding: 12px 18px; border-radius: 18px; font-size: 0.9rem; line-height: 1.8;
            background: var(--card); backdrop-filter: var(--blur); -webkit-backdrop-filter: var(--blur);
            border: 1px solid var(--border); box-shadow: var(--shadow); transition: all 0.4s ease;
            word-break: break-word; font-weight: 400; -webkit-user-select: text; user-select: text; position: relative;
        }
        .msg.user .bub { background: var(--user-bg); border-color: var(--accent); border-width: 2px; box-shadow: var(--glow), var(--shadow); }
        .msg.ai .bub { display: none; }

        .ai-msg-wrapper { display: flex; flex-direction: column; gap: 8px; align-items: flex-start; width: 100%; }

        /* استایل‌های کد */
        .code-block-wrapper {
            position: relative; margin: 8px 0; border-radius: 12px; overflow: hidden;
            background: var(--code-bg); border: 1px solid var(--border); width: 100%;
        }
        .code-block-header {
            display: flex; align-items: center; justify-content: space-between;
            padding: 8px 14px; background: rgba(0,0,0,0.2); font-size: 0.7rem;
            color: var(--sub); font-weight: 600; letter-spacing: 0.3px;
        }
        .copy-code-btn {
            display: flex; align-items: center; gap: 4px; padding: 4px 10px;
            border-radius: 8px; background: var(--glass); border: 1px solid var(--border);
            color: var(--text); cursor: pointer; font-size: 0.65rem; font-weight: 600;
            transition: all 0.3s ease; font-family: 'Inter', sans-serif;
        }
        .copy-code-btn:hover { background: var(--accent); color: #fff; border-color: var(--accent); }
        .copy-code-btn.copied { background: #2ecc71; color: #fff; border-color: #2ecc71; }
        .code-block {
            padding: 14px 18px; overflow-x: auto; font-family: 'JetBrains Mono', 'Fira Code', monospace;
            font-size: 0.8rem; line-height: 1.6; color: var(--code-text); direction: ltr;
            text-align: left; white-space: pre; -webkit-user-select: text; user-select: text;
        }
        .code-block::-webkit-scrollbar { height: 4px; }
        .code-block::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 10px; }

        .replay-btn {
            display: inline-flex; align-items: center; gap: 4px; padding: 6px 14px;
            border-radius: 20px; background: var(--glass); backdrop-filter: var(--blur);
            border: 1.5px solid var(--accent); color: var(--accent); font-size: 0.7rem;
            font-weight: 700; cursor: pointer; transition: all 0.3s ease; margin-top: 4px;
            animation: fadeInUp 0.4s ease;
        }
        .replay-btn:hover { background: var(--accent); color: #fff; box-shadow: var(--glow); transform: scale(1.05); }
        .replay-btn:active { transform: scale(0.95); }
        @keyframes fadeInUp { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .generated-image {
            max-width: 100%; border-radius: 16px; margin-top: 8px;
            box-shadow: var(--shadow); border: 2px solid var(--accent);
        }

        .upload-indicator {
            display: inline-flex; align-items: center; gap: 4px; padding: 4px 10px;
            border-radius: 12px; background: var(--user-bg); font-size: 0.7rem;
            color: var(--accent); margin-bottom: 4px; font-weight: 600;
        }

        .memory-indicator {
            display: inline-flex; align-items: center; gap: 4px; padding: 3px 8px;
            border-radius: 10px; background: rgba(46, 204, 113, 0.15); font-size: 0.6rem;
            color: #2ecc71; margin-top: 4px; font-weight: 600;
        }

        .welcome-card {
            display: block; text-align: center; padding: 24px 20px; background: var(--card);
            backdrop-filter: var(--blur); border: 2px solid var(--accent); border-radius: 26px;
            box-shadow: var(--glow), var(--shadow); position: relative; overflow: hidden;
        }
        .welcome-card::before { content: ''; position: absolute; inset: 0; background: var(--gradient); opacity: 0.05; border-radius: 26px; }
        .welcome-card .icon { font-size: 2.6rem; margin-bottom: 8px; animation: floatIcon 3s ease-in-out infinite; display: block; }
        @keyframes floatIcon { 0%, 100% { transform: translateY(0px) scale(1); } 50% { transform: translateY(-8px) scale(1.05); } }
        .welcome-card .title { font-weight: 900; font-size: 1.15rem; background: var(--gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
        .welcome-card .sub { font-size: 0.75rem; color: var(--sub); margin-top: 6px; font-weight: 400; }
        .welcome-card .lang-badge { display: inline-block; margin-top: 8px; padding: 4px 12px; border-radius: 20px; background: var(--glass); backdrop-filter: var(--blur); border: 1px solid var(--border); font-size: 0.6rem; color: var(--sub); font-weight: 600; }

        .status {
            text-align: center; font-size: 0.65rem; color: var(--accent); padding: 8px;
            min-height: 32px; font-weight: 700; letter-spacing: 0.6px; transition: all 0.4s ease;
            background: var(--card); backdrop-filter: var(--blur); border-top: 1px solid var(--border);
            text-transform: uppercase; flex-shrink: 0;
        }

        .input-area {
            padding: 8px 16px 14px 16px; background: var(--card); backdrop-filter: var(--blur);
            border-top: 1px solid var(--border); border-radius: var(--radius) var(--radius) 0 0;
            position: relative; z-index: 2; flex-shrink: 0;
        }
        .input-row {
            display: flex; gap: 8px; align-items: center; background: var(--bg);
            border: 2px solid var(--border); border-radius: 50px; padding: 4px 6px 4px 14px;
            box-shadow: var(--shadow); position: relative;
        }
        .input-row:focus-within { border-color: var(--accent); box-shadow: var(--glow), var(--shadow); transform: scale(1.01); }

        .input-row input {
            flex: 1; border: none; background: transparent; color: var(--text);
            font: inherit; font-size: 0.9rem; outline: none; padding: 8px 4px;
            font-weight: 400; min-height: 40px; width: 100%;
            -webkit-user-select: text; user-select: text;
        }
        .input-row input::placeholder { color: var(--sub); font-weight: 300; }

        .action-btn {
            width: 38px; height: 38px; border-radius: 50%; border: 1.5px solid var(--border);
            cursor: pointer; font-size: 0.9rem; display: flex; align-items: center; justify-content: center;
            background: var(--glass); backdrop-filter: var(--blur); color: var(--text);
            transition: all 0.3s ease; flex-shrink: 0;
        }
        .action-btn:hover { border-color: var(--accent); box-shadow: var(--glow); transform: scale(1.08); }
        .action-btn:active { transform: scale(0.9); }

        .send-btn {
            width: 44px; height: 44px; border-radius: 50%; border: none; cursor: pointer;
            font-size: 1.2rem; display: flex; align-items: center; justify-content: center;
            background: var(--gradient); color: #fff; flex-shrink: 0;
            box-shadow: var(--glow); position: relative; overflow: hidden;
        }
        .send-btn:hover { transform: scale(1.1) rotate(-5deg); box-shadow: 0 0 60px var(--accent); }
        .send-btn:active { transform: scale(0.88); }
        .send-btn:disabled { opacity: 0.4; transform: scale(0.95); pointer-events: none; }

        .footer {
            text-align: center; padding: 8px 16px; font-size: 0.55rem; color: var(--sub);
            background: var(--card); backdrop-filter: var(--blur); border-top: 1px solid var(--border);
            border-radius: 0 0 var(--radius) var(--radius); letter-spacing: 0.4px;
            font-weight: 500; z-index: 2; flex-shrink: 0;
        }
        .footer span { background: var(--gradient); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; font-weight: 700; }

        #fileInput { display: none; }

        @media (max-width: 480px) {
            .msg { max-width: 94%; }
            .chat { padding: 12px 8px 6px 8px; }
            .header { padding: 12px 8px; min-height: 58px; }
            .header h1 { font-size: 0.85rem; }
            .badge { font-size: 0.35rem; padding: 2px 8px; margin-right: 3px; }
            .bub { font-size: 0.8rem; padding: 10px 12px; }
            .input-area { padding: 6px 8px 12px 8px; }
            .send-btn { width: 40px; height: 40px; font-size: 1rem; }
            .action-btn { width: 34px; height: 34px; font-size: 0.8rem; }
            .sidebar { width: 280px; right: -280px; }
            .code-block { font-size: 0.7rem; padding: 10px 14px; }
            .bg-orbs:nth-child(1) { width: 200px; height: 200px; }
            .bg-orbs:nth-child(2) { width: 160px; height: 160px; }
            .replay-btn { font-size: 0.65rem; padding: 5px 10px; }
        }
    </style>
</head>
<body>

    <div class="bg-canvas">
        <div class="bg-pattern-layer"></div>
        <div class="bg-orbs"></div><div class="bg-orbs"></div><div class="bg-orbs"></div>
        <div class="bg-orbs"></div><div class="bg-orbs"></div>
        <div class="bg-grid"></div>
        <div class="particles" id="particles"></div>
    </div>

    <div class="sidebar-overlay" id="sidebarOverlay" onclick="toggleSidebar()"></div>

    <div class="app">
        <div class="sidebar" id="sidebar">
            <div class="sidebar-header">
                <h3>📋 تاریخچه چت‌ها</h3>
                <button class="sidebar-close" onclick="toggleSidebar()">✕</button>
            </div>
            <button class="sidebar-new-chat" onclick="newChat()">➕ چت جدید</button>
            <div class="sidebar-list" id="sidebarList"></div>
        </div>

        <div class="header">
            <div class="header-actions-left">
                <button onclick="cycleTheme()" class="theme-palette" title="تم رنگی">🎨</button>
            </div>
            <h1>AQY <span>Voice AI</span></h1>
            <span class="badge" id="modeBadge">🎙️ صوتی</span>
            <div class="header-actions-right">
                <button class="mode-btn" id="modeBtn" onclick="toggleMode()" title="تغییر حالت">
                    <span id="modeIcon">🎙️</span>
                    <span id="modeLabel">صوتی</span>
                </button>
                <button class="sidebar-toggle" onclick="toggleSidebar()" title="تاریخچه">📋</button>
            </div>
        </div>

        <div class="main">
            <div class="chat-area">
                <div class="chat" id="chat">
                    <div class="msg ai">
                        <div class="av">🤖</div>
                        <div class="bub welcome-card" style="display:block;">
                            <span class="icon">🎙️</span>
                            <div class="title">AQY Voice AI</div>
                            <div class="sub">✨ بپرس تا جواب بدم...</div>
                            <div class="lang-badge">🌍 فارسی · English · العربية · 中文 · Español · Français · Deutsch · 日本語 · Русский · हिंदी</div>
                        </div>
                    </div>
                </div>
                <div class="status" id="status">✨ آماده</div>
                <div class="input-area">
                    <div class="input-row">
                        <button class="action-btn" onclick="document.getElementById('fileInput').click()" title="آپلود فایل">📎</button>
                        <input id="inp" type="text" placeholder="پیام یا /image توضیح تصویر..." inputmode="text" enterkeyhint="send" autocomplete="off" onkeydown="if(event.key==='Enter'&&!event.shiftKey){event.preventDefault();send()}">
                        <input type="file" id="fileInput" accept="image/*,.pdf,.txt,.doc,.docx" onchange="handleFileUpload(event)" multiple>
                        <button class="send-btn" id="sendBtn" onclick="send()">➤</button>
                    </div>
                </div>
            </div>
        </div>
        <div class="footer">🌸 ساخته شده توسط <span>امیرحسین ذوالفقاری</span> · AQY Company</div>
    </div>

    <script>
        const K = 'sk-srY6AKde3aVjgVosULAbwFtNqOk6gVV03Mol2HsUbTH2YPTs';
        const B = 'https://api.gapgpt.app/v1';
        let audio = null, busy = false, questionCount = 0;
        let mode = 'voice';
        let lastAudioBlob = null, lastReply = '';
        
        // سیستم حافظه کاربر
        let userMemory = JSON.parse(localStorage.getItem('aqy_memory') || '{}');
        
        function saveMemory() {
            localStorage.setItem('aqy_memory', JSON.stringify(userMemory));
        }
        
        function updateMemory(userMsg, aiResponse) {
            const lowerMsg = userMsg.toLowerCase();
            
            const namePatterns = [
                /اسم من (\S+) هست/,
                /اسمم (\S+) هست/,
                /من (\S+) هستم/,
                /اسم من (\S+) است/,
                /اسمم (\S+) است/,
                /my name is (\S+)/i,
                /i am (\S+)/i,
                /i'm (\S+)/i,
                /call me (\S+)/i
            ];
            
            for (const pattern of namePatterns) {
                const match = userMsg.match(pattern);
                if (match) {
                    userMemory.name = match[1];
                    saveMemory();
                    return;
                }
            }
            
            const ageMatch = userMsg.match(/(\d+)\s*سال/i);
            if (ageMatch) { userMemory.age = ageMatch[1]; saveMemory(); }
            
            const cityMatch = userMsg.match(/اهل (\S+)/i);
            if (cityMatch) { userMemory.city = cityMatch[1]; saveMemory(); }
            
            const jobMatch = userMsg.match(/شغل من (\S+)/i);
            if (jobMatch) { userMemory.job = jobMatch[1]; saveMemory(); }
        }
        
        function getMemoryContext() {
            let context = '';
            if (userMemory.name) context += `اسم کاربر: ${userMemory.name}. `;
            if (userMemory.age) context += `سن کاربر: ${userMemory.age} سال. `;
            if (userMemory.city) context += `شهر کاربر: ${userMemory.city}. `;
            if (userMemory.job) context += `شغل کاربر: ${userMemory.job}. `;
            if (context) context += 'از این اطلاعات در پاسخ‌هایت استفاده کن و کاربر را با اسمش صدا بزن.';
            return context;
        }
        
        // سیستم تاریخچه چت
        let chats = JSON.parse(localStorage.getItem('aqy_chats') || '[]');
        let currentChatId = localStorage.getItem('aqy_current_chat') || null;
        
        function getCurrentChat() {
            if (!currentChatId || !chats.find(c => c.id === currentChatId)) {
                const newChat = { id: Date.now().toString(), title: 'چت جدید', messages: [], createdAt: new Date().toISOString() };
                chats.unshift(newChat);
                currentChatId = newChat.id;
                saveChats();
            }
            return chats.find(c => c.id === currentChatId);
        }
        
        function saveChats() {
            localStorage.setItem('aqy_chats', JSON.stringify(chats));
            localStorage.setItem('aqy_current_chat', currentChatId);
            renderSidebar();
        }
        
        function getSystemPrompt() {
            const memory = getMemoryContext();
            let prompt = 'پاسخ کامل، دقیق و سریع بده. ';
            if (memory) prompt += memory + ' ';
            prompt += 'اگر سوال انگلیسی بود به انگلیسی جواب بده. اگر کد دادی، آن را بین ``` قرار بده تا قابل کپی باشد.';
            return prompt;
        }
        
        let hist = [{ role: 'system', content: getSystemPrompt() }];
        
        const chat = document.getElementById('chat'), inp = document.getElementById('inp'), sb = document.getElementById('sendBtn'), status = document.getElementById('status');
        const modeBadge = document.getElementById('modeBadge'), modeLabel = document.getElementById('modeLabel'), modeIcon = document.getElementById('modeIcon');

        const themes = ['light', 'dark', 'blue', 'blue-dark', 'pink', 'pink-dark', 'red', 'red-dark', 'green', 'green-dark', 'purple', 'purple-dark', 'gold', 'gold-dark'];
        let currentThemeIndex = themes.indexOf(localStorage.getItem('v') || 'light');

        function createParticles() {
            const container = document.getElementById('particles');
            if (!container) return;
            container.innerHTML = '';
            for (let i = 0; i < 15; i++) {
                const p = document.createElement('div');
                p.className = 'particle';
                p.style.left = Math.random() * 100 + '%';
                p.style.animationDelay = Math.random() * 8 + 's';
                p.style.animationDuration = (6 + Math.random() * 10) + 's';
                p.style.width = (2 + Math.random() * 3) + 'px';
                p.style.height = p.style.width;
                container.appendChild(p);
            }
        }
        createParticles();

        function cycleTheme() {
            currentThemeIndex = (currentThemeIndex + 1) % themes.length;
            document.body.setAttribute('data-theme', themes[currentThemeIndex]);
            localStorage.setItem('v', themes[currentThemeIndex]);
            createParticles();
        }

        const savedTheme = localStorage.getItem('v') || 'light';
        if (themes.includes(savedTheme)) {
            document.body.setAttribute('data-theme', savedTheme);
            currentThemeIndex = themes.indexOf(savedTheme);
        }

        function toggleSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('sidebarOverlay');
            sidebar.classList.toggle('open');
            overlay.classList.toggle('show');
            if (sidebar.classList.contains('open')) renderSidebar();
        }

        function renderSidebar() {
            const list = document.getElementById('sidebarList');
            if (!list) return;
            list.innerHTML = chats.map(c => `
                <div class="sidebar-item ${c.id === currentChatId ? 'active' : ''}" onclick="switchChat('${c.id}')">
                    <span>💬</span>
                    <span style="flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${c.title}</span>
                    <button class="delete-chat" onclick="event.stopPropagation();deleteChat('${c.id}')">🗑️</button>
                </div>
            `).join('');
        }

        function switchChat(id) {
            if (busy) return;
            currentChatId = id;
            const chatData = chats.find(c => c.id === id);
            
            document.getElementById('chat').innerHTML = '';
            
            if (chatData && chatData.messages.length > 0) {
                chatData.messages.forEach(m => {
                    if (m.content.startsWith('[IMAGE]')) {
                        addImageMsg('ai', m.content.replace('[IMAGE]', '').trim());
                    } else if (m.content.startsWith('[FILE]')) {
                        addMsg('user', '📎 ' + m.content.replace('[FILE]', '').trim(), true);
                    } else {
                        const msgDiv = addMsg(m.role, m.content, true);
                        if (m.role === 'assistant' && m.content.includes('```')) {
                            processCodeBlocks(msgDiv.querySelector('.bub'));
                        }
                    }
                });
                hist = [{ role: 'system', content: getSystemPrompt() }, ...chatData.messages];
            } else {
                document.getElementById('chat').innerHTML = `
                    <div class="msg ai">
                        <div class="av">🤖</div>
                        <div class="bub welcome-card" style="display:block;">
                            <span class="icon">💬</span>
                            <div class="title">چت جدید</div>
                            <div class="sub">✨ بپرس تا جواب بدم...</div>
                        </div>
                    </div>`;
                hist = [{ role: 'system', content: getSystemPrompt() }];
            }
            
            saveChats();
            toggleSidebar();
        }

        function deleteChat(id) {
            if (chats.length <= 1) return;
            chats = chats.filter(c => c.id !== id);
            if (currentChatId === id) {
                currentChatId = chats[0]?.id || null;
                switchChat(currentChatId);
            }
            saveChats();
        }

        function newChat() {
            if (busy) return;
            const newC = { id: Date.now().toString(), title: 'چت جدید', messages: [], createdAt: new Date().toISOString() };
            chats.unshift(newC);
            currentChatId = newC.id;
            
            document.getElementById('chat').innerHTML = `
                <div class="msg ai">
                    <div class="av">🤖</div>
                    <div class="bub welcome-card" style="display:block;">
                        <span class="icon">💬</span>
                        <div class="title">چت جدید</div>
                        <div class="sub">✨ بپرس تا جواب بدم...</div>
                    </div>
                </div>`;
            hist = [{ role: 'system', content: getSystemPrompt() }];
            saveChats();
            toggleSidebar();
        }

        function playDropSound() {
            try {
                const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain); gain.connect(audioCtx.destination);
                osc.frequency.value = 800; osc.type = 'sine';
                gain.gain.setValueAtTime(0.25, audioCtx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.12);
                osc.start(audioCtx.currentTime); osc.stop(audioCtx.currentTime + 0.12);
            } catch(e) {}
        }

        function toggleMode() {
            if (mode === 'voice') { mode = 'text'; modeBadge.textContent = '🖊️ متنی'; modeLabel.textContent = 'متنی'; modeIcon.textContent = '🖊️'; status.textContent = '🖊️ حالت متنی'; }
            else if (mode === 'text') { mode = 'hybrid'; modeBadge.textContent = '🔀 ترکیبی'; modeLabel.textContent = 'ترکیبی'; modeIcon.textContent = '🔀'; status.textContent = '🔀 حالت ترکیبی'; }
            else { mode = 'voice'; modeBadge.textContent = '🎙️ صوتی'; modeLabel.textContent = 'صوتی'; modeIcon.textContent = '🎙️'; status.textContent = '🎙️ حالت صوتی'; }
            setTimeout(() => status.textContent = '✨ آماده', 1500);
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        function processCodeBlocks(element) {
            const html = element.innerHTML;
            const codeRegex = /```(\w+)?\n?([\s\S]*?)```/g;
            
            if (!codeRegex.test(html)) return;
            codeRegex.lastIndex = 0;
            
            let processedHtml = html.replace(codeRegex, (match, lang, code) => {
                const language = lang || 'code';
                const escapedCode = escapeHtml(code.trim());
                return `
                    <div class="code-block-wrapper">
                        <div class="code-block-header">
                            <span>${language}</span>
                            <button class="copy-code-btn" onclick="copyCode(this, '${escapedCode.replace(/'/g, "\\'")}')">
                                📋 کپی
                            </button>
                        </div>
                        <pre class="code-block">${escapedCode}</pre>
                    </div>
                `;
            });
            
            element.innerHTML = processedHtml;
        }

        function copyCode(btn, code) {
            const decodedCode = code.replace(/\\'/g, "'");
            navigator.clipboard.writeText(decodedCode).then(() => {
                btn.textContent = '✅ کپی شد!';
                btn.classList.add('copied');
                setTimeout(() => {
                    btn.textContent = '📋 کپی';
                    btn.classList.remove('copied');
                }, 2000);
            }).catch(() => {
                // Fallback
                const textarea = document.createElement('textarea');
                textarea.value = decodedCode;
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                btn.textContent = '✅ کپی شد!';
                btn.classList.add('copied');
                setTimeout(() => {
                    btn.textContent = '📋 کپی';
                    btn.classList.remove('copied');
                }, 2000);
            });
        }

        function addMsg(role, text, show) {
            const d = document.createElement('div');
            d.className = 'msg ' + role;
            const a = document.createElement('div'); a.className = 'av';
            a.textContent = role === 'user' ? '👤' : '🤖';
            const b = document.createElement('div'); b.className = 'bub';
            
            if (role === 'assistant' && text.includes('```')) {
                b.innerHTML = text.replace(/```(\w+)?\n?([\s\S]*?)```/g, (match, lang, code) => {
                    const language = lang || 'code';
                    const escapedCode = escapeHtml(code.trim());
                    const safeCode = escapedCode.replace(/'/g, "\\'");
                    return `
                        <div class="code-block-wrapper">
                            <div class="code-block-header">
                                <span>${language}</span>
                                <button class="copy-code-btn" onclick="copyCode(this, '${safeCode}')">
                                    📋 کپی
                                </button>
                            </div>
                            <pre class="code-block">${escapedCode}</pre>
                        </div>
                    `;
                });
                b.style.display = 'block';
            } else {
                b.textContent = text;
            }
            
            if (show) b.style.display = 'block';
            d.appendChild(a); d.appendChild(b);
            chat.appendChild(d);
            chat.scrollTop = chat.scrollHeight;
            return d;
        }

        function addImageMsg(role, url) {
            const d = document.createElement('div');
            d.className = 'msg ' + role;
            const a = document.createElement('div'); a.className = 'av';
            a.textContent = role === 'user' ? '👤' : '🤖';
            const wrapper = document.createElement('div');
            wrapper.className = 'ai-msg-wrapper';
            const b = document.createElement('div'); b.className = 'bub';
            b.style.display = 'block'; b.style.padding = '4px'; b.style.background = 'transparent'; b.style.border = 'none';
            const img = document.createElement('img');
            img.src = url; img.className = 'generated-image'; img.alt = 'Generated Image';
            img.onload = () => { chat.scrollTop = chat.scrollHeight; };
            b.appendChild(img);
            wrapper.appendChild(b);
            d.appendChild(a); d.appendChild(wrapper);
            chat.appendChild(d);
            chat.scrollTop = chat.scrollHeight;
            return wrapper;
        }

        function addReplayButton(parentMsg, textToReplay) {
            const existing = parentMsg.querySelector('.replay-btn');
            if (existing) existing.remove();
            const btn = document.createElement('button');
            btn.className = 'replay-btn';
            btn.innerHTML = '🔊 پخش مجدد';
            btn.onclick = async (e) => {
                e.stopPropagation();
                btn.textContent = '⏳ ...'; btn.disabled = true;
                await speak(textToReplay);
                btn.textContent = '🔊 پخش مجدد'; btn.disabled = false;
            };
            parentMsg.appendChild(btn);
        }

        async function speak(text) {
            try { if (audio) { audio.pause(); audio = null; } } catch(e) {}
            if (mode === 'text') return;
            status.textContent = '🔊 صحبت...';
            try {
                const r = await fetch(B + '/audio/speech', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + K },
                    body: JSON.stringify({ model: 'gpt-4o-mini-tts', input: text.substring(0, 1000), voice: 'onyx', speed: 1.1 })
                });
                const blob = await r.blob();
                lastAudioBlob = blob;
                audio = new Audio(URL.createObjectURL(blob));
                audio.onended = () => { status.textContent = '✨ آماده'; };
                await audio.play();
            } catch(e) { status.textContent = '✨'; }
        }

        function isEnglish(text) {
            const englishChars = text.replace(/[^a-zA-Z]/g, '').length;
            const persianChars = text.replace(/[^\u0600-\u06FF]/g, '').length;
            return englishChars > persianChars;
        }

        async function translateToPersian(text) {
            try {
                const r = await fetch(B + '/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + K },
                    body: JSON.stringify({
                        model: 'gpt-4.1-nano',
                        messages: [{ role: 'user', content: `Translate the following text to Persian. Only return the translation, nothing else:\n\n${text}` }],
                        temperature: 0.3, max_tokens: 500
                    })
                });
                const d = await r.json();
                return d.choices[0].message.content;
            } catch(e) { return text; }
        }

        async function generateImage(prompt) {
            status.textContent = '🎨 ساخت تصویر...';
            try {
                const r = await fetch(B + '/images/generations', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + K },
                    body: JSON.stringify({ model: 'dall-e-3', prompt: prompt, n: 1, size: '1024x1024' })
                });
                const d = await r.json();
                if (d.data && d.data[0]) return d.data[0].url;
                return null;
            } catch(e) { return null; }
        }

        function handleFileUpload(event) {
            const files = event.target.files;
            if (!files.length) return;
            
            Array.from(files).forEach(file => {
                const reader = new FileReader();
                reader.onload = function(e) {
                    const content = e.target.result;
                    const isImage = file.type.startsWith('image/');
                    if (isImage) {
                        const d = addMsg('user', '', true);
                        const bub = d.querySelector('.bub');
                        bub.innerHTML = '<div class="upload-indicator">📎 ' + file.name + '</div><img src="' + content + '" class="generated-image" style="max-width:200px;">';
                        hist.push({ role: 'user', content: '[IMAGE] ' + content });
                        const chatData = getCurrentChat();
                        chatData.messages.push({ role: 'user', content: '[IMAGE] ' + content });
                        if (chatData.title === 'چت جدید') chatData.title = file.name;
                        saveChats();
                    } else {
                        addMsg('user', '📎 ' + file.name + ' (فایل آپلود شد)', true);
                        hist.push({ role: 'user', content: '[FILE] ' + file.name + '\nContent: ' + content.substring(0, 1000) });
                        const chatData = getCurrentChat();
                        chatData.messages.push({ role: 'user', content: '[FILE] ' + file.name });
                        if (chatData.title === 'چت جدید') chatData.title = file.name;
                        saveChats();
                    }
                };
                if (file.type.startsWith('image/')) reader.readAsDataURL(file);
                else reader.readAsText(file);
            });
            event.target.value = '';
        }

        async function send() {
            if (busy) return;
            const t = inp.value.trim();
            if (!t) return;

            playDropSound();

            hist[0] = { role: 'system', content: getSystemPrompt() };

            if (questionCount >= 20) {
                hist = [hist[0]];
                questionCount = 0;
            }

            const imageMatch = t.match(/^\/image\s+(.+)/i);
            if (imageMatch) {
                const prompt = imageMatch[1];
                addMsg('user', '🎨 ' + prompt, true);
                hist.push({ role: 'user', content: 'Generate image: ' + prompt });
                inp.value = '';
                status.textContent = '🎨 ساخت تصویر...';
                sb.disabled = true; busy = true;
                
                const imageUrl = await generateImage(prompt);
                if (imageUrl) {
                    addImageMsg('ai', imageUrl);
                    const chatData = getCurrentChat();
                    chatData.messages.push({ role: 'user', content: '🎨 ' + prompt });
                    chatData.messages.push({ role: 'assistant', content: '[IMAGE] ' + imageUrl });
                    if (chatData.title === 'چت جدید') chatData.title = '🎨 ' + prompt.substring(0, 30);
                    saveChats();
                    status.textContent = '✨ آماده';
                } else {
                    status.textContent = '❌ خطا در ساخت تصویر';
                }
                sb.disabled = false; busy = false;
                return;
            }

            addMsg('user', t, true);
            hist.push({ role: 'user', content: t });
            
            const chatData = getCurrentChat();
            chatData.messages.push({ role: 'user', content: t });
            if (chatData.title === 'چت جدید') chatData.title = t.substring(0, 30);
            
            inp.value = '';
            status.textContent = '⏳';
            sb.disabled = true; busy = true;
            questionCount++;

            const controller = new AbortController();
            const timeout = setTimeout(() => controller.abort(), 15000);

            try {
                const isEng = isEnglish(t);
                const recent = [...hist.slice(-6)];
                
                if (recent[0].role !== 'system') {
                    recent.unshift({ role: 'system', content: getSystemPrompt() });
                }
                
                if (isEng) {
                    recent[0] = { role: 'system', content: 'Answer in English. Be concise and helpful. Include code in ``` blocks for easy copying. ' + getMemoryContext().replace('اسم کاربر', 'User name').replace('سال', 'years old').replace('شهر کاربر', 'User city').replace('شغل کاربر', 'User job') };
                }
                
                const r = await fetch(B + '/chat/completions', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json', 'Authorization': 'Bearer ' + K },
                    body: JSON.stringify({
                        model: 'gpt-4.1-nano',
                        messages: recent,
                        temperature: 0.5,
                        max_tokens: 500
                    }),
                    signal: controller.signal
                });
                clearTimeout(timeout);
                const d = await r.json();
                let reply = d.choices[0].message.content;
                lastReply = reply;

                updateMemory(t, reply);
                hist[0] = { role: 'system', content: getSystemPrompt() };

                hist.push({ role: 'assistant', content: reply });
                if (hist.length > 12) hist = [hist[0], ...hist.slice(-10)];
                
                chatData.messages.push({ role: 'assistant', content: reply });
                
                let displayReply = reply;
                if (isEng) {
                    const translated = await translateToPersian(reply);
                    displayReply = reply + '\n\n🇮🇷 ترجمه فارسی:\n' + translated;
                }
                
                if (mode === 'text') {
                    addMsg('ai', displayReply, true);
                    status.textContent = '✨ آماده';
                } else if (mode === 'voice') {
                    const msgDiv = document.createElement('div');
                    msgDiv.className = 'msg ai';
                    const a2 = document.createElement('div'); a2.className = 'av'; a2.textContent = '🤖';
                    const wrapper = document.createElement('div'); wrapper.className = 'ai-msg-wrapper';
                    const b2 = document.createElement('div'); b2.className = 'bub';
                    b2.textContent = '🎙️ پاسخ صوتی پخش شد'; b2.style.display = 'block';
                    b2.style.background = 'var(--card)'; b2.style.border = '2px solid var(--accent)';
                    b2.style.opacity = '0.7'; b2.style.fontSize = '0.8rem';
                    wrapper.appendChild(b2);
                    msgDiv.appendChild(a2); msgDiv.appendChild(wrapper);
                    chat.appendChild(msgDiv); chat.scrollTop = chat.scrollHeight;
                    await speak(reply);
                    addReplayButton(wrapper, reply);
                } else if (mode === 'hybrid') {
                    addMsg('ai', displayReply, true);
                    await speak(reply);
                    const lastMsg = chat.lastElementChild;
                    if (lastMsg && lastMsg.classList.contains('ai')) {
                        const wrapper = lastMsg.querySelector('.ai-msg-wrapper') || lastMsg;
                        addReplayButton(wrapper, reply);
                    }
                }
                
                saveChats();
            } catch(e) {
                clearTimeout(timeout);
                status.textContent = '❌ خطا در ارتباط';
                console.error(e);
            }
            sb.disabled = false; busy = false;
        }

        inp.addEventListener('click', function(e) {
            e.stopPropagation();
            if (!busy) inp.focus();
        });

        document.querySelector('.input-row').addEventListener('click', function(e) {
            if (e.target !== sb && !busy && e.target.tagName !== 'BUTTON') {
                inp.focus();
            }
        });

        getCurrentChat();
        renderSidebar();
        
        const currentChat = getCurrentChat();
        if (currentChat && currentChat.messages.length > 0) {
            document.getElementById('chat').innerHTML = '';
            currentChat.messages.forEach(m => {
                if (m.content.startsWith('[IMAGE]')) {
                    addImageMsg('ai', m.content.replace('[IMAGE]', '').trim());
                } else if (m.content.startsWith('[FILE]')) {
                    addMsg('user', '📎 ' + m.content.replace('[FILE]', '').trim(), true);
                } else {
                    const msgDiv = addMsg(m.role, m.content, true);
                    if (m.role === 'assistant' && m.content.includes('```')) {
                        processCodeBlocks(msgDiv.querySelector('.bub'));
                    }
                }
            });
            hist = [{ role: 'system', content: getSystemPrompt() }, ...currentChat.messages];
        }
    </script>
</body>
</html>
