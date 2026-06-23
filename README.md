# -Kaam-Karo-
A simple TO-DO list

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kaam Karo — To-Do</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;700&family=Syne:wght@800&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0f0f0f;
    --surface: #1a1a1a;
    --border: #2a2a2a;
    --accent: #c8f135;
    --accent-dim: #a8d020;
    --text: #f0f0f0;
    --muted: #666;
    --done: #3a3a3a;
    --done-text: #555;
  }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Space Grotesk', sans-serif;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 2rem 1rem 4rem;
  }

  header {
    width: 100%;
    max-width: 520px;
    margin-bottom: 2.5rem;
  }

  .logo {
    font-family: 'Syne', sans-serif;
    font-size: 2.8rem;
    color: var(--accent);
    line-height: 1;
    letter-spacing: -1px;
  }

  .tagline {
    color: var(--muted);
    font-size: 0.85rem;
    margin-top: 0.3rem;
    letter-spacing: 0.05em;
    text-transform: uppercase;
  }

  .input-row {
    width: 100%;
    max-width: 520px;
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }

  .input-row input {
    flex: 1;
    background: var(--surface);
    border: 1.5px solid var(--border);
    color: var(--text);
    font-family: 'Space Grotesk', sans-serif;
    font-size: 1rem;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    outline: none;
    transition: border-color 0.2s;
  }

  .input-row input:focus {
    border-color: var(--accent);
  }

  .input-row input::placeholder { color: var(--muted); }

  .add-btn {
    background: var(--accent);
    color: #0f0f0f;
    border: none;
    font-family: 'Space Grotesk', sans-serif;
    font-weight: 700;
    font-size: 1.2rem;
    padding: 0.75rem 1.2rem;
    border-radius: 8px;
    cursor: pointer;
    transition: background 0.15s, transform 0.1s;
  }

  .add-btn:hover { background: var(--accent-dim); }
  .add-btn:active { transform: scale(0.96); }

  .filters {
    width: 100%;
    max-width: 520px;
    display: flex;
    gap: 0.4rem;
    margin-bottom: 1.2rem;
  }

  .filter-btn {
    background: none;
    border: 1.5px solid var(--border);
    color: var(--muted);
    font-family: 'Space Grotesk', sans-serif;
    font-size: 0.8rem;
    padding: 0.35rem 0.85rem;
    border-radius: 20px;
    cursor: pointer;
    transition: all 0.15s;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .filter-btn.active {
    border-color: var(--accent);
    color: var(--accent);
  }

  .list {
    width: 100%;
    max-width: 520px;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  .task {
    background: var(--surface);
    border: 1.5px solid var(--border);
    border-radius: 10px;
    display: flex;
    align-items: center;
    gap: 0.8rem;
    padding: 0.85rem 1rem;
    transition: border-color 0.2s, opacity 0.2s;
    animation: slideIn 0.2s ease;
  }

  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-8px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .task.done {
    background: var(--done);
    border-color: var(--done);
    opacity: 0.6;
  }

  .checkbox {
    width: 20px;
    height: 20px;
    border-radius: 50%;
    border: 2px solid var(--muted);
    flex-shrink: 0;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.15s;
  }

  .task.done .checkbox {
    background: var(--accent);
    border-color: var(--accent);
  }

  .checkbox::after {
    content: '✓';
    font-size: 0.7rem;
    color: #0f0f0f;
    display: none;
    font-weight: 700;
  }

  .task.done .checkbox::after { display: block; }

  .task-text {
    flex: 1;
    font-size: 0.95rem;
    line-height: 1.4;
    transition: color 0.2s;
  }

  .task.done .task-text {
    color: var(--done-text);
    text-decoration: line-through;
  }

  .delete-btn {
    background: none;
    border: none;
    color: var(--muted);
    font-size: 1.1rem;
    cursor: pointer;
    padding: 0.2rem 0.4rem;
    border-radius: 4px;
    transition: color 0.15s;
    line-height: 1;
  }

  .delete-btn:hover { color: #ff5555; }

  .empty {
    text-align: center;
    color: var(--muted);
    font-size: 0.9rem;
    margin-top: 2rem;
  }

  .empty span { font-size: 2rem; display: block; margin-bottom: 0.5rem; }

  .stats {
    width: 100%;
    max-width: 520px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 1rem;
    font-size: 0.8rem;
    color: var(--muted);
  }

  .clear-btn {
    background: none;
    border: none;
    color: var(--muted);
    font-family: 'Space Grotesk', sans-serif;
    font-size: 0.8rem;
    cursor: pointer;
    text-decoration: underline;
    padding: 0;
  }

  .clear-btn:hover { color: #ff5555; }
</style>
</head>
<body>

<header>
  <div class="logo">KAAM KARO</div>
  <div class="tagline">Tera personal task manager — offline, fast, simple</div>
</header>

<div class="input-row">
  <input type="text" id="taskInput" placeholder="Kya karna hai aaj?" maxlength="120" />
  <button class="add-btn" onclick="addTask()">+</button>
</div>

<div class="filters">
  <button class="filter-btn active" onclick="setFilter('all', this)">Sab</button>
  <button class="filter-btn" onclick="setFilter('active', this)">Baaki</button>
  <button class="filter-btn" onclick="setFilter('done', this)">Ho Gaya</button>
</div>

<div class="stats">
  <span id="statsText">0 tasks</span>
  <button class="clear-btn" onclick="clearDone()">Ho gaye delete karo</button>
</div>

<div class="list" id="taskList"></div>

<script>
  let tasks = JSON.parse(localStorage.getItem('kaamkaro') || '[]');
  let filter = 'all';

  function save() {
    localStorage.setItem('kaamkaro', JSON.stringify(tasks));
  }

  function render() {
    const list = document.getElementById('taskList');
    const filtered = tasks.filter(t =>
      filter === 'all' ? true :
      filter === 'active' ? !t.done :
      t.done
    );

    const total = tasks.length;
    const done = tasks.filter(t => t.done).length;
    document.getElementById('statsText').textContent =
      `${done}/${total} complete`;

    if (filtered.length === 0) {
      list.innerHTML = `<div class="empty"><span>${filter === 'done' ? '🎉' : '📋'}</span>${
        filter === 'done' ? 'Kuch complete nahi hua abhi' :
        filter === 'active' ? 'Sab ho gaya! Mast!' :
        'Koi task nahi — add karo!'
      }</div>`;
      return;
    }

    list.innerHTML = filtered.map(t => `
      <div class="task ${t.done ? 'done' : ''}" id="task-${t.id}">
        <div class="checkbox" onclick="toggle(${t.id})"></div>
        <div class="task-text">${escHtml(t.text)}</div>
        <button class="delete-btn" onclick="remove(${t.id})">✕</button>
      </div>
    `).join('');
  }

  function escHtml(str) {
    return str.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  function addTask() {
    const input = document.getElementById('taskInput');
    const text = input.value.trim();
    if (!text) return;
    tasks.unshift({ id: Date.now(), text, done: false });
    input.value = '';
    save();
    render();
  }

  function toggle(id) {
    tasks = tasks.map(t => t.id === id ? {...t, done: !t.done} : t);
    save();
    render();
  }

  function remove(id) {
    tasks = tasks.filter(t => t.id !== id);
    save();
    render();
  }

  function clearDone() {
    tasks = tasks.filter(t => !t.done);
    save();
    render();
  }

  function setFilter(f, btn) {
    filter = f;
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    render();
  }

  document.getElementById('taskInput').addEventListener('keydown', e => {
    if (e.key === 'Enter') addTask();
  });

  render();
</script>
</body>
</html>
