<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Trang cá nhân của tôi</title>
  <style>
    :root {
      --bg-blur: 6px;
      --glass: rgba(255,255,255,0.12);
      --glass-strong: rgba(255,255,255,0.2);
      --text: #f7f7f7;
      --muted: #cbd5e1;
      --accent: #8b5cf6; /* violet */
      --ok: #22c55e;
      --shadow: 0 20px 40px rgba(0,0,0,.35);
      --radius: 24px;
      --maxw: 1100px;
    }
    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body {
      margin: 0;
      color: var(--text);
      background: #0b1220;
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
      line-height: 1.6;
    }
    .backdrop {
      position: fixed; inset: 0; pointer-events: none;
      background: radial-gradient(1200px 600px at 10% 0%, rgba(139,92,246,.18), transparent 60%),
                  radial-gradient(1200px 600px at 90% 100%, rgba(59,130,246,.16), transparent 60%),
                  rgba(2,6,23,.35);
      backdrop-filter: blur(var(--bg-blur));
      -webkit-backdrop-filter: blur(var(--bg-blur));
    }
    header {
      max-width: var(--maxw);
      margin: 32px auto 0;
      padding: 0 20px;
      display: flex; align-items: center; justify-content: space-between;
    }
    .brand { font-weight: 800; letter-spacing: .2px; }
    .brand small { opacity: .7; font-weight: 600; }
    .controls { display: flex; gap: 8px; }
    .btn {
      appearance: none; border: 1px solid rgba(255,255,255,.15);
      background: linear-gradient(180deg, rgba(255,255,255,.08), rgba(255,255,255,.02));
      color: var(--text); padding: 10px 14px; border-radius: 14px; cursor: pointer;
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      box-shadow: var(--shadow);
      transition: transform .15s ease, border-color .2s ease, background .2s ease;
      font-weight: 600;
    }
    .btn:hover { transform: translateY(-1px); border-color: rgba(255,255,255,.3); }
    .btn.primary { border-color: transparent; background: linear-gradient(135deg, #8b5cf6, #06b6d4); color: white; }

    main { max-width: var(--maxw); margin: 24px auto 80px; padding: 0 20px; }

    .card {
      display: grid; grid-template-columns: 280px 1fr; gap: 24px; align-items: stretch;
      background: var(--glass);
      border: 1px solid rgba(255,255,255,.16);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 24px;
    }
    @media (max-width: 860px) { .card { grid-template-columns: 1fr; } }

    .avatar-wrap { position: relative; }
    .avatar {
      width: 100%; aspect-ratio: 1/1; object-fit: cover; border-radius: 22px;
      border: 1px solid rgba(255,255,255,.2);
    }
    .avatar-edit {
      position: absolute; right: 12px; bottom: 12px; background: var(--glass-strong);
      border: 1px dashed rgba(255,255,255,.4); padding: 8px 10px; border-radius: 12px; cursor: pointer; font-size: 12px;
      backdrop-filter: blur(6px);
    }

    .info h1 { margin: 0; font-size: 36px; letter-spacing: .2px; }
    .tagline { margin-top: 4px; color: var(--muted); }

    .meta {
      display: grid; grid-template-columns: repeat(3, minmax(0,1fr)); gap: 12px; margin-top: 18px;
    }
    @media (max-width: 860px) { .meta { grid-template-columns: 1fr; } }
    .pill { background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.16); border-radius: 14px; padding: 12px 14px; }
    .pill strong { display: block; font-size: 12px; opacity: .8; text-transform: uppercase; letter-spacing: .6px; }

    .socials { display: flex; flex-wrap: wrap; gap: 12px; margin-top: 16px; }
    .socials a {
      display: inline-flex; align-items: center; gap: 10px; padding: 10px 14px; border-radius: 14px;
      border: 1px solid rgba(255,255,255,.16);
      background: rgba(255,255,255,.06);
      text-decoration: none; color: var(--text); font-weight: 600;
    }
    .socials a:hover { border-color: rgba(255,255,255,.35); }
    .socials svg { width: 18px; height: 18px; }

    .section { margin-top: 22px; }
    .section h2 { margin: 0 0 12px 0; font-size: 20px; opacity: .95; }

    .skills { display: grid; grid-template-columns: repeat(2, minmax(0,1fr)); gap: 12px; }
    @media (max-width: 860px) { .skills { grid-template-columns: 1fr; } }
    .skill { background: rgba(255,255,255,.06); border: 1px solid rgba(255,255,255,.16); border-radius: 14px; padding: 12px; }
    .skill-head { display: flex; justify-content: space-between; font-weight: 700; font-size: 14px; }
    .bar { margin-top: 10px; height: 10px; background: rgba(255,255,255,.12); border-radius: 999px; overflow: hidden; }
    .bar > i { display: block; height: 100%; width: 0%; background: linear-gradient(90deg, #06b6d4, #8b5cf6); }

    .audio {
      display: flex; align-items: center; gap: 12px; background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.16); border-radius: 14px; padding: 12px;
    }
    .audio input[type=file] { width: 260px; }

    /* Editor Panel */
    .panel {
      position: fixed; top: 0; right: 0; width: min(420px, 92vw); height: 100vh;
      background: #0b1220; color: var(--text); border-left: 1px solid rgba(255,255,255,.16);
      transform: translateX(100%); transition: transform .3s ease; box-shadow: var(--shadow);
      display: grid; grid-template-rows: auto 1fr auto;
    }
    .panel.open { transform: translateX(0); }
    .panel header { padding: 16px; margin: 0; }
    .panel .body { padding: 0 16px 16px; overflow: auto; }
    .panel h3 { margin: 16px 0 8px; font-size: 14px; opacity: .9; text-transform: uppercase; letter-spacing: .6px; }
    .panel label { display: grid; gap: 6px; margin: 10px 0; font-size: 14px; }
    .panel input[type=text], .panel textarea, .panel input[type=url] {
      padding: 10px 12px; border-radius: 10px; border: 1px solid rgba(255,255,255,.18);
      background: rgba(255,255,255,.06); color: var(--text);
    }
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .panel footer { display: flex; gap: 8px; padding: 12px 16px; border-top: 1px solid rgba(255,255,255,.16); }
    .hint { color: var(--muted); font-size: 12px; }
    .danger { border-color: rgba(244,63,94,.5) !important; color: #fecaca; }

    .footer-note { text-align: center; opacity: .7; font-size: 12px; margin-top: 24px; }
  </style>
</head>
<body>
  <div class="backdrop" aria-hidden="true"></div>

  <header>
    <div class="brand">Trang cá nhân <small>• template</small></div>
    <div class="controls">
      <button class="btn" id="changeBgBtn" title="Đổi hình nền">Đổi nền</button>
      <label class="btn" for="bgInput" title="Tải ảnh nền">Tải nền</label>
      <input id="bgInput" type="file" accept="image/*" hidden>
      <button class="btn primary" id="editBtn" title="Bật chế độ chỉnh sửa">Chỉnh sửa</button>
    </div>
  </header>

  <main>
    <section class="card" aria-label="Hero">
      <div class="avatar-wrap">
        <img id="avatar" class="avatar" src="https://api.dicebear.com/9.x/identicon/svg?seed=Me" alt="Ảnh đại diện" />
        <label class="avatar-edit" for="avatarInput">Đổi ảnh</label>
        <input id="avatarInput" type="file" accept="image/*" hidden>
      </div>
      <div class="info">
        <h1 id="name">Tên của bạn</h1>
        <div class="tagline" id="tagline">Tagline ngắn gọn về bạn</div>

        <div class="meta">
          <div class="pill"><strong>Trường</strong><span id="school">—</span></div>
          <div class="pill"><strong>Chuyên ngành</strong><span id="major">—</span></div>
          <div class="pill"><strong>Ngoại ngữ</strong><span id="languages">—</span></div>
        </div>

        <div class="section">
          <h2>Liên kết</h2>
          <nav class="socials" id="socials">
            <!-- Mặc định là mẫu. Bạn có thể sửa link trong Panel chỉnh sửa -->
            <a href="#" target="_blank" rel="noopener" data-key="facebook" aria-label="Facebook">
              <svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M22 12a10 10 0 1 0-11.6 9.9v-7h-2.4V12h2.4V9.8c0-2.4 1.4-3.7 3.6-3.7 1 0 2 .2 2 .2v2.2h-1.1c-1.1 0-1.5.7-1.5 1.4V12h2.6l-.4 2.9h-2.2v7A10 10 0 0 0 22 12"/></svg>
              Facebook
            </a>
            <a href="#" target="_blank" rel="noopener" data-key="instagram" aria-label="Instagram">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M7 2h10a5 5 0 0 1 5 5v10a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5m0 2a3 3 0 0 0-3 3v10a3 3 0 0 0 3 3h10a3 3 0 0 0 3-3V7a3 3 0 0 0-3-3zM12 7a5 5 0 1 1 0 10 5 5 0 0 1 0-10m6.5-.8a1.2 1.2 0 1 1 0 2.4 1.2 1.2 0 0 1 0-2.4"/></svg>
              Instagram
            </a>
            <a href="#" target="_blank" rel="noopener" data-key="tiktok" aria-label="TikTok">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M16.5 2a6.5 6.5 0 0 0 5 2.3v3.3A9.2 9.2 0 0 1 17 6.2v6.9a5.9 5.9 0 1 1-5.9-5.9c.3 0 .6 0 .9.1v3.6a2.4 2.4 0 1 0 1.5 2.3V2z"/></svg>
              TikTok
            </a>
            <a href="#" target="_blank" rel="noopener" data-key="youtube" aria-label="YouTube">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M10 15.5v-7l6 3.5z"/><path d="M23.5 6.2a3 3 0 0 0-2.1-2.1C19.5 3.5 12 3.5 12 3.5s-7.5 0-9.4.6A3 3 0 0 0 .5 6.2 31 31 0 0 0 0 12a31 31 0 0 0 .5 5.8 3 3 0 0 0 2.1 2.1c1.9.6 9.4.6 9.4.6s7.5 0 9.4-.6a3 3 0 0 0 2.1-2.1A31 31 0 0 0 24 12a31 31 0 0 0-.5-5.8"/></svg>
              YouTube
            </a>
            <a href="#" target="_blank" rel="noopener" data-key="linkedin" aria-label="LinkedIn">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M4.98 3.5a2.5 2.5 0 1 1 0 5 2.5 2.5 0 0 1 0-5M3 8.98h4v12H3zM9 8.98h3.8v1.7h.1c.5-.9 1.8-1.9 3.7-1.9 4 0 4.7 2.6 4.7 6v6.3h-4v-5.6c0-1.3 0-3-1.8-3s-2 1.4-2 2.9v5.7H9z"/></svg>
              LinkedIn
            </a>
            <a href="#" target="_blank" rel="noopener" data-key="twitter" aria-label="X/Twitter">
              <svg viewBox="0 0 24 24" fill="currentColor"><path d="M18.2 2H21l-6.5 7.4L22 22h-6.8l-5.3-6.9L3.9 22H2l7-8L2 2h6.9l4.8 6.3zM17 20h1.9L7.1 4H5.1z"/></svg>
              X
            </a>
          </nav>
        </div>

        <div class="section">
          <h2>Nghe nhạc của tôi</h2>
          <div class="audio">
            <audio id="player" controls preload="none" aria-label="Trình phát nhạc"></audio>
            <label class="btn" for="audioInput">Tải file nhạc</label>
            <input id="audioInput" type="file" accept="audio/*" hidden />
            <span id="trackName" class="hint">Chưa chọn bài</span>
          </div>
          <div class="hint" style="margin-top:8px">Tip: kéo & thả file nhạc (MP3/WAV/OGG) vào trang để phát nhanh.</div>
        </div>

        <div class="section">
          <h2>Kỹ năng phần mềm</h2>
          <div class="skills" id="skills">
            <!-- mẫu sẽ được render bằng JS từ cấu hình -->
          </div>
        </div>
      </div>
    </section>

    <p class="footer-note">Mọi chỉnh sửa (text, ảnh, nền, link, kỹ năng, nhạc) đều lưu cục bộ trong trình duyệt của bạn (localStorage). Xuất file: Ctrl+S → lưu HTML này.</p>
  </main>

  <!-- Panel chỉnh sửa -->
  <aside class="panel" id="panel" aria-label="Bảng chỉnh sửa" aria-hidden="true">
    <header>
      <div class="brand">Chỉnh sửa nội dung</div>
    </header>
    <div class="body">
      <h3>Thông tin cơ bản</h3>
      <label>Họ & tên <input type="text" id="f_name" placeholder="VD: Nguyễn Văn A"></label>
      <label>Tagline <input type="text" id="f_tagline" placeholder="VD: Designer • Editor • Student"></label>
      <div class="grid-2">
        <label>Trường học <input type="text" id="f_school" placeholder="VD: ĐH Duy Tân"></label>
        <label>Chuyên ngành <input type="text" id="f_major" placeholder="VD: Truyền thông đa phương tiện"></label>
      </div>
      <label>Ngoại ngữ (phân tách bằng dấu phẩy) <input type="text" id="f_langs" placeholder="VD: Tiếng Anh (IELTS 6.5), Tiếng Nhật (N4)"></label>

      <h3>Liên kết mạng xã hội</h3>
      <div class="grid-2">
        <label>Facebook URL <input type="url" id="s_facebook" placeholder="https://facebook.com/..."></label>
        <label>Instagram URL <input type="url" id="s_instagram" placeholder="https://instagram.com/..."></label>
        <label>TikTok URL <input type="url" id="s_tiktok" placeholder="https://tiktok.com/@..."></label>
        <label>YouTube URL <input type="url" id="s_youtube" placeholder="https://youtube.com/@..."></label>
        <label>LinkedIn URL <input type="url" id="s_linkedin" placeholder="https://linkedin.com/in/..."></label>
        <label>X/Twitter URL <input type="url" id="s_twitter" placeholder="https://x.com/..."></label>
      </div>

      <h3>Hình ảnh</h3>
      <label>Ảnh đại diện <input type="file" id="f_avatar" accept="image/*"></label>
      <label>Ảnh nền <input type="file" id="f_bg" accept="image/*"></label>

      <h3>Nhạc</h3>
      <label>File nhạc <input type="file" id="f_audio" accept="audio/*"></label>

      <h3>Kỹ năng phần mềm</h3>
      <div id="skillControls"></div>
      <p class="hint">Kéo thanh để chỉnh phần trăm. Bạn có thể thêm/bớt kỹ năng.</p>
      <div class="grid-2" style="margin-top:8px">
        <input type="text" id="newSkillName" placeholder="Tên kỹ năng (VD: Photoshop)">
        <button class="btn" id="addSkillBtn" type="button">Thêm kỹ năng</button>
      </div>
    </div>
    <footer>
      <button class="btn danger" id="resetBtn" type="button">Xóa toàn bộ dữ liệu</button>
      <div style="flex:1"></div>
      <button class="btn" id="closeBtn" type="button">Đóng</button>
      <button class="btn primary" id="saveBtn" type="button">Lưu</button>
    </footer>
  </aside>

  <input id="hiddenBgInput" type="file" accept="image/*" hidden>

  <script>
    // ---- State ----
    const DEFAULT_STATE = {
      name: 'Tên của bạn',
      tagline: 'Tagline ngắn gọn về bạn',
      school: '—',
      major: '—',
      languages: '—',
      socials: {
        facebook: '', instagram: '', tiktok: '', youtube: '', linkedin: '', twitter: ''
      },
      avatarDataUrl: '',
      bgDataUrl: '',
      audioDataUrl: '',
      audioName: '',
      skills: [
        { name: 'Photoshop', level: 80 },
        { name: 'Illustrator', level: 70 },
        { name: 'After Effects', level: 65 },
        { name: 'Premiere Pro', level: 75 },
        { name: 'Figma', level: 60 }
      ]
    };

    const $ = sel => document.querySelector(sel);
    const $$ = sel => Array.from(document.querySelectorAll(sel));

    function loadState() {
      try {
        const raw = localStorage.getItem('profileSiteState');
        if (!raw) return { ...DEFAULT_STATE };
        const parsed = JSON.parse(raw);
        return { ...DEFAULT_STATE, ...parsed, socials: { ...DEFAULT_STATE.socials, ...(parsed.socials||{}) } };
      } catch(e) { return { ...DEFAULT_STATE }; }
    }
    function saveState() { localStorage.setItem('profileSiteState', JSON.stringify(state)); }

    let state = loadState();

    // ---- Renderers ----
    function applyBackground() {
      if (state.bgDataUrl) {
        document.body.style.backgroundImage = `url(${state.bgDataUrl})`;
      } else {
        document.body.style.backgroundImage = 'radial-gradient(1200px 600px at 10% 0%, rgba(139,92,246,.18), transparent 60%), radial-gradient(1200px 600px at 90% 100%, rgba(59,130,246,.16), transparent 60%)';
      }
    }

    function renderBasics() {
      $('#name').textContent = state.name;
      $('#tagline').textContent = state.tagline;
      $('#school').textContent = state.school;
      $('#major').textContent = state.major;
      $('#languages').textContent = state.languages;
      if (state.avatarDataUrl) $('#avatar').src = state.avatarDataUrl;
    }

    function renderSocials() {
      const map = state.socials || {};
      $$('#socials a').forEach(a => {
        const key = a.dataset.key;
        const url = map[key] || '#';
        a.href = url || '#';
        a.style.opacity = url ? '1' : '.45';
        a.title = url ? `Mở ${key}` : `Chưa thiết lập ${key}`;
      });
    }

    function renderSkills() {
      const wrap = $('#skills');
      wrap.innerHTML = '';
      state.skills.forEach((sk, idx) => {
        const item = document.createElement('div');
        item.className = 'skill';
        item.innerHTML = `
          <div class="skill-head"><span>${sk.name}</span><span>${sk.level}%</span></div>
          <div class="bar" aria-hidden="true"><i style="width:${sk.level}%"></i></div>
        `;
        wrap.appendChild(item);
      });

      // controls in panel
      const sc = $('#skillControls');
      sc.innerHTML = '';
      state.skills.forEach((sk, i) => {
        const row = document.createElement('div');
        row.style.cssText = 'display:grid; grid-template-columns:1fr auto auto; gap:10px; align-items:center; margin:8px 0;';
        row.innerHTML = `
          <input type="text" data-i="${i}" value="${sk.name}" aria-label="Tên kỹ năng">
          <input type="range" data-i="${i}" min="0" max="100" value="${sk.level}">
          <button type="button" class="btn danger" data-del="${i}">Xóa</button>
        `;
        sc.appendChild(row);
      });
    }

    function renderAudio() {
      const player = $('#player');
      const name = $('#trackName');
      if (state.audioDataUrl) {
        player.src = state.audioDataUrl;
        name.textContent = state.audioName || 'Bài nhạc của bạn';
      } else {
        player.removeAttribute('src');
        name.textContent = 'Chưa chọn bài';
      }
    }

    function fillPanel() {
      $('#f_name').value = state.name || '';
      $('#f_tagline').value = state.tagline || '';
      $('#f_school').value = state.school || '';
      $('#f_major').value = state.major || '';
      $('#f_langs').value = state.languages || '';
      for (const k in state.socials) {
        const el = document.getElementById('s_' + k);
        if (el) el.value = state.socials[k] || '';
      }
      renderSkills();
    }

    // ---- Utils ----
    function fileToDataURL(file) {
      return new Promise((res, rej) => {
        const r = new FileReader();
        r.onload = () => res(r.result);
        r.onerror = rej;
        r.readAsDataURL(file);
      });
    }

    // ---- Events ----
    function bindEvents() {
      // Panel toggle
      $('#editBtn').addEventListener('click', () => { $('#panel').classList.add('open'); $('#panel').setAttribute('aria-hidden','false'); fillPanel(); });
      $('#closeBtn').addEventListener('click', () => { $('#panel').classList.remove('open'); $('#panel').setAttribute('aria-hidden','true'); });

      // Save
      $('#saveBtn').addEventListener('click', () => {
        state.name = $('#f_name').value.trim() || DEFAULT_STATE.name;
        state.tagline = $('#f_tagline').value.trim() || DEFAULT_STATE.tagline;
        state.school = $('#f_school').value.trim() || '—';
        state.major = $('#f_major').value.trim() || '—';
        state.languages = $('#f_langs').value.trim() || '—';
        for (const k in state.socials) {
          const el = document.getElementById('s_' + k);
          state.socials[k] = (el && el.value.trim()) || '';
        }

        // Skills from controls
        const nameInputs = Array.from($('#skillControls').querySelectorAll('input[type=text]'));
        const rangeInputs = Array.from($('#skillControls').querySelectorAll('input[type=range]'));
        const skills = nameInputs.map((ni, idx) => ({ name: ni.value.trim() || `Kỹ năng ${idx+1}`, level: parseInt(rangeInputs[idx].value, 10) || 0 }));
        state.skills = skills;

        saveState();
        renderBasics();
        renderSocials();
        renderSkills();
        $('#panel').classList.remove('open');
        $('#panel').setAttribute('aria-hidden','true');
      });

      // Reset all
      $('#resetBtn').addEventListener('click', () => {
        if (!confirm('Xóa toàn bộ dữ liệu đã lưu trên trình duyệt này?')) return;
        localStorage.removeItem('profileSiteState');
        state = { ...DEFAULT_STATE };
        applyBackground();
        renderBasics(); renderSocials(); renderSkills(); renderAudio();
      });

      // Add skill
      $('#addSkillBtn').addEventListener('click', () => {
        const n = $('#newSkillName').value.trim();
        if (!n) return;
        state.skills.push({ name: n, level: 50 });
        $('#newSkillName').value = '';
        renderSkills();
      });

      // Delete skill
      $('#skillControls').addEventListener('click', (e) => {
        const i = e.target.getAttribute('data-del');
        if (i !== null) {
          state.skills.splice(parseInt(i,10), 1);
          renderSkills();
        }
      });

      // Avatar change
      $('#avatarInput').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = await fileToDataURL(f);
        state.avatarDataUrl = url; saveState(); renderBasics();
      });
      $('#f_avatar').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = await fileToDataURL(f);
        state.avatarDataUrl = url; saveState(); renderBasics();
      });

      // Background change
      $('#bgInput').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = await fileToDataURL(f); state.bgDataUrl = url; saveState(); applyBackground();
      });
      $('#f_bg').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = await fileToDataURL(f); state.bgDataUrl = url; saveState(); applyBackground();
      });
      $('#changeBgBtn').addEventListener('click', () => $('#hiddenBgInput').click());
      $('#hiddenBgInput').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = await fileToDataURL(f); state.bgDataUrl = url; saveState(); applyBackground();
      });

      // Audio
      $('#audioInput').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const url = URL.createObjectURL(f);
        $('#player').src = url; $('#trackName').textContent = f.name;
        // Lưu để lần sau mở lại vẫn còn
        const dataUrl = await fileToDataURL(f);
        state.audioDataUrl = dataUrl; state.audioName = f.name; saveState();
      });
      $('#f_audio').addEventListener('change', async (e) => {
        const f = e.target.files[0]; if (!f) return;
        const dataUrl = await fileToDataURL(f);
        state.audioDataUrl = dataUrl; state.audioName = f.name; saveState(); renderAudio();
      });

      // Drag & drop audio
      window.addEventListener('dragover', (e) => { e.preventDefault(); });
      window.addEventListener('drop', async (e) => {
        e.preventDefault();
        const f = e.dataTransfer.files && e.dataTransfer.files[0];
        if (f && f.type.startsWith('audio/')) {
          const url = URL.createObjectURL(f);
          $('#player').src = url; $('#trackName').textContent = f.name;
          const dataUrl = await fileToDataURL(f);
          state.audioDataUrl = dataUrl; state.audioName = f.name; saveState();
        }
      });

      // Socials live update in panel
      ['facebook','instagram','tiktok','youtube','linkedin','twitter'].forEach(k => {
        const el = document.getElementById('s_'+k);
        el && el.addEventListener('input', () => {
          state.socials[k] = el.value.trim();
          renderSocials();
        });
      });

      // Skill sliders live
      $('#skillControls').addEventListener('input', (e) => {
        const idx = e.target.getAttribute('data-i');
        if (idx !== null) {
          if (e.target.type === 'range') state.skills[idx].level = parseInt(e.target.value,10)||0;
          if (e.target.type === 'text') state.skills[idx].name = e.target.value;
          renderSkills();
        }
      });
    }

    // ---- Init ----
    (function init(){
      applyBackground();
      renderBasics();
      renderSocials();
      renderSkills();
      renderAudio();
      bindEvents();
    })();
  </script>
</body>
</html>
