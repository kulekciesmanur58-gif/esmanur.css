# esmanur.css
:root {
    --primary: #2c3e50;
    --accent: #3498db;
    --bg: #f4f7f6;
    --white: #ffffff;
}

body { margin: 0; font-family: 'Inter', sans-serif; background: var(--bg); color: #333; }

.dashboard { display: flex; height: 100vh; overflow: hidden; }

/* Sidebar */
.sidebar { width: 280px; background: var(--primary); color: var(--white); padding: 25px; display: flex; flex-direction: column; }
.bot-section { text-align: center; margin-bottom: 30px; }
.avatar { font-size: 50px; }
.bubble { background: rgba(255,255,255,0.1); padding: 12px; border-radius: 10px; font-size: 13px; margin-top: 10px; border-left: 4px solid var(--accent); }

.nav-btn { background: none; border: none; color: #bdc3c7; text-align: left; padding: 15px; width: 100%; cursor: pointer; font-size: 15px; transition: 0.3s; }
.nav-btn.active, .nav-btn:hover { color: white; background: rgba(255,255,255,0.05); border-radius: 8px; }

/* Content Area */
.content { flex: 1; padding: 40px; overflow-y: auto; }
.page { display: none; animation: fadeIn 0.4s; }
.page.active { display: block; }

@keyframes fadeIn { from {opacity: 0; transform: translateY(10px);} to {opacity: 1; transform: translateY(0);} }

/* Components */
.input-group { display: flex; gap: 10px; margin-bottom: 20px; }
input { padding: 10px; border: 1px solid #ddd; border-radius: 6px; flex: 1; }
button { padding: 10px 20px; background: var(--accent); color: white; border: none; border-radius: 6px; cursor: pointer; }

.list { list-style: none; padding: 0; }
.list li { background: white; padding: 12px; margin-bottom: 8px; border-radius: 8px; display: flex; align-items: center; justify-content: space-between; box-shadow: 0 2px 5px rgba(0,0,0,0.05); }

.report-box { background: #ebf5fb; padding: 20px; border-radius: 10px; margin-top: 20px; border-left: 5px solid var(--accent); }

.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 4px 10px rgba(0,0,0,0.05); }

.motivasyon-card { margin-top: auto; padding: 15px; background: #f1c40f; color: #000; border-radius: 10px; font-weight: bold; font-size: 13px; }
