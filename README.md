<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="X改写助手" />
  <meta name="theme-color" content="#000000" />
  <title>X (Twitter) 文案改写助手</title>
  <style>
    :root {
      --bg: #000000;
      --surface: #16181c;
      --surface-2: #202327;
      --border: #2f3336;
      --text: #e7e9ea;
      --text-muted: #71767b;
      --accent: #1d9bf0;
      --accent-hover: #1a8cd8;
      --danger: #f4212e;
      --warn: #ffd400;
      --success: #00ba7c;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      background: var(--bg);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, "SF Pro Text", "PingFang SC", "Hiragino Sans GB", sans-serif;
      font-size: 15px;
      line-height: 1.5;
      min-height: 100dvh;
    }

    .app {
      max-width: 540px;
      margin: 0 auto;
      padding: calc(12px + var(--safe-top)) 16px calc(24px + var(--safe-bottom));
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 4px 0;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 700;
      font-size: 18px;
      letter-spacing: -0.3px;
    }

    .brand-badge {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      background: var(--text);
      color: var(--bg);
      display: grid;
      place-items: center;
      font-weight: 900;
      font-size: 16px;
    }

    .icon-btn {
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 999px;
      padding: 7px 12px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
    }

    .icon-btn:active {
      opacity: 0.75;
      transform: scale(0.98);
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .mini-actions {
      display: flex;
      gap: 8px;
    }

    .mini-btn {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 999px;
      padding: 4px 10px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .mini-btn:active {
      opacity: 0.7;
    }

    textarea, input, select {
      width: 100%;
      background: transparent;
      border: none;
      color: var(--text);
      font-family: inherit;
      font-size: 15px;
      line-height: 1.5;
      outline: none;
      resize: none;
    }

    textarea {
      min-height: 112px;
    }

    textarea::placeholder, input::placeholder {
      color: var(--text-muted);
    }

    .styles-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .style-chip {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 12px;
      padding: 9px 6px;
      font-size: 13px;
      font-weight: 600;
      text-align: center;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .style-chip.active {
      background: rgba(29, 155, 240, 0.16);
      border-color: var(--accent);
      color: var(--accent);
    }

    .style-chip:active {
      transform: scale(0.97);
    }

    .extra-row {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .extra-input {
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 14px;
    }

    .primary-btn {
      width: 100%;
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 13px 18px;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .primary-btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .primary-btn:active:not(:disabled) {
      background: var(--accent-hover);
      transform: scale(0.99);
    }

    .result-box {
      white-space: pre-wrap;
      word-break: break-word;
      font-size: 15px;
      line-height: 1.55;
      min-height: 90px;
    }

    .result-box.placeholder {
      color: var(--text-muted);
    }

    .char-counter {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-muted);
    }

    .char-counter.warn {
      color: var(--warn);
    }

    .char-counter.over {
      color: var(--danger);
    }

    .result-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-top: 4px;
    }

    .action-btn {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text);
      border-radius: 999px;
      padding: 10px 12px;
      font-size: 14px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
      text-decoration: none;
    }

    .action-btn.primary-outline {
      border-color: var(--accent);
      color: var(--accent);
    }

    /* Settings Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(91, 112, 131, 0.4);
      display: none;
      align-items: flex-end;
      justify-content: center;
      z-index: 50;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal {
      width: 100%;
      max-width: 540px;
      background: var(--surface);
      border-top: 1px solid var(--border);
      border-radius: 20px 20px 0 0;
      padding: 18px 16px calc(24px + var(--safe-bottom));
      display: flex;
      flex-direction: column;
      gap: 14px;
      max-height: 88dvh;
      overflow-y: auto;
    }

    .modal-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 17px;
      font-weight: 700;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field label {
      font-size: 12px;
      color: var(--text-muted);
      font-weight: 600;
    }

    .field input, .field select {
      background: var(--surface-2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 14px;
    }

    .preset-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .toast {
      position: fixed;
      top: calc(14px + var(--safe-top));
      left: 50%;
      transform: translateX(-50%) translateY(-20px);
      background: var(--text);
      color: var(--bg);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      opacity: 0;
      pointer-events: none;
      transition: all 0.2s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    .hint {
      font-size: 12px;
      color: var(--text-muted);
      line-height: 1.45;
    }

    .profile-preview {
      font-size: 12px;
      color: var(--text-muted);
      background: var(--surface-2);
      border: 1px dashed var(--border);
      border-radius: 10px;
      padding: 8px 10px;
      line-height: 1.45;
      word-break: break-all;
    }

    .profile-preview.ready {
      color: var(--text);
      border-style: solid;
    }

    .toggle-list {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .toggle-chip {
      background: var(--surface-2);
      border: 1px solid var(--border);
      color: var(--text-muted);
      border-radius: 999px;
      padding: 6px 11px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .toggle-chip.active {
      background: rgba(0, 186, 124, 0.15);
      border-color: var(--success);
      color: var(--success);
    }

    .toggle-chip:active {
      transform: scale(0.97);
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <div class="brand">
        <div class="brand-badge">𝕏</div>
        <span>推文改写助手</span>
      </div>
      <button class="icon-btn" id="openSettingsBtn">⚙️ API 设置</button>
    </header>

    <!-- 原文输入 -->
    <section class="card">
      <div class="card-header">
        <span>原推文 / 灵感草稿</span>
        <div class="mini-actions">
          <button class="mini-btn" id="pasteBtn">📋 粘贴</button>
          <button class="mini-btn" id="clearBtn">清空</button>
        </div>
      </div>
      <textarea id="sourceInput" placeholder="粘贴你想改写的推文，或者随便写几句口语想法..."></textarea>
    </section>

    <!-- 风格选择 -->
    <section class="card">
      <div class="card-header">
        <span>改写风格</span>
        <span id="styleDesc" style="font-weight: 400;">强钩子开头，适合涨粉</span>
      </div>
      <div class="styles-grid" id="stylesGrid"></div>
      <div class="extra-row">
        <input class="extra-input" id="extraPrompt" type="text" placeholder="可选补充要求，如：语气更幽默 / 保留标签 / 控制在140字内" />
      </div>
    </section>

    <!-- 引流与联系方式替换 -->
    <section class="card">
      <div class="card-header">
        <span>🔗 替换原文联系方式 / 网址</span>
        <button class="mini-btn" id="openProfileBtn">✏️ 设置我的信息</button>
      </div>
      <div class="profile-preview" id="profilePreview">尚未设置我的信息，点击右上角填写你的网址/微信/TG/@账号</div>
      <div class="toggle-list">
        <button class="toggle-chip active" id="optReplaceBtn" type="button">🔄 替换原文联系/网址为我的</button>
        <button class="toggle-chip active" id="optStripBtn" type="button">🧹 清除第三方@和外链</button>
        <button class="toggle-chip" id="optAppendBtn" type="button">📎 末尾附上我的引流尾巴</button>
      </div>
    </section>

    <button class="primary-btn" id="rewriteBtn">✨ 一键改写</button>

    <!-- 结果输出 -->
    <section class="card">
      <div class="card-header">
        <span>改写结果</span>
        <div class="mini-actions" style="align-items: center;">
          <button class="mini-btn" id="cleanResultBtn" title="本地一键清理残留的网址和@账号">🧹 清残留外链/@</button>
          <span class="char-counter" id="charCounter">0 / 280 字符</span>
        </div>
      </div>
      <div class="result-box placeholder" id="resultBox">改写后的推文会显示在这里...</div>
      <div class="result-actions">
        <button class="action-btn" id="copyResultBtn">📄 复制文案</button>
        <a class="action-btn primary-outline" id="tweetBtn" href="#" target="_blank" rel="noopener">🚀 去 X 发推</a>
      </div>
    </section>
  </div>

  <!-- 设置弹窗 -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal">
      <div class="modal-title">
        <span>API 设置（仅存本地手机）</span>
        <button class="mini-btn" id="closeSettingsBtn">关闭</button>
      </div>

      <div class="field">
        <label>快速填充服务商</label>
        <div class="preset-row">
          <button class="mini-btn" data-preset="qwen">通义千问 (推荐)</button>
          <button class="mini-btn" data-preset="deepseek">DeepSeek</button>
          <button class="mini-btn" data-preset="openai">OpenAI</button>
          <button class="mini-btn" data-preset="siliconflow">硅基流动</button>
        </div>
      </div>

      <div class="field">
        <label>API Base URL (OpenAI 兼容格式)</label>
        <input id="apiBaseInput" type="url" placeholder="https://dashscope.aliyuncs.com/compatible-mode/v1" />
      </div>

      <div class="field">
        <label>API Key</label>
        <input id="apiKeyInput" type="password" placeholder="sk-..." />
      </div>

      <div class="field">
        <label>模型名称 (Model，千问常用 qwen-plus / qwen-max)</label>
        <input id="modelInput" type="text" placeholder="qwen-plus" />
      </div>

      <div class="field">
        <label>输出语言</label>
        <select id="langSelect">
          <option value="zh">简体中文（中文区默认）</option>
          <option value="auto">跟随原文语言</option>
          <option value="en">地道英文 (English)</option>
          <option value="bi">中英双语对照</option>
        </select>
      </div>

      <button class="primary-btn" id="saveSettingsBtn">保存设置</button>
      <p class="hint">
        💡 提示：所有配置只保存在你 iPhone 的浏览器本地存储（localStorage）中，不会上传到任何第三方服务器。<br />
        📱 在 Safari 中点击底部「分享」→「添加到主屏幕」，即可像原生 App 一样使用。
      </p>
    </div>
  </div>

  <!-- 我的引流信息设置弹窗 -->
  <div class="modal-backdrop" id="profileModal">
    <div class="modal">
      <div class="modal-title">
        <span>我的引流与联系方式（仅存本地）</span>
        <button class="mini-btn" id="closeProfileBtn">关闭</button>
      </div>

      <div class="field">
        <label>我的网站 / 主页链接（留空则仅删除原文网址）</label>
        <input id="mySiteInput" type="text" placeholder="例如：https://xxx.com 或 主页置顶" />
      </div>

      <div class="field">
        <label>我的推特号 @handle（留空则仅删除原文 @）</label>
        <input id="myHandleInput" type="text" placeholder="例如：@your_name" />
      </div>

      <div class="field">
        <label>我的联系方式（微信 / TG / 邮箱等，留空则删除原文联系方式）</label>
        <input id="myContactInput" type="text" placeholder="例如：VX: xxx / TG: @xxx" />
      </div>

      <div class="field">
        <label>固定引流尾巴 / 引导话术（开启“末尾附上”时使用）</label>
        <input id="myCtaInput" type="text" placeholder="例如：👉 完整工具见主页 / 需要交流加 VX: xxx" />
      </div>

      <button class="primary-btn" id="saveProfileBtn">保存我的信息</button>
      <p class="hint">
        💡 开启替换后，AI 会自动识别原文里的微信号、QQ、TG、邮箱、网址、@博主名和导流话术，并精准替换成你的信息；你没填的项目会自动帮你清理干净。
      </p>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <script>
    const STYLES = [
      {
        id: 'viral',
        label: '🔥 爆款钩子',
        desc: '信息差/反常识开头，适合涨粉',
        prompt: '改写成中文 X(Twitter) 爆款推文：第一句用反常识、痛点或强信息差钩子抓住注意力；多用短句和空行留白，手机阅读不累；结尾留一句金句或自然引导评论区讨论。'
      },
      {
        id: 'human',
        label: '💬 真人碎碎念',
        desc: '去AI腔，像随手发的日常',
        prompt: '改写成极其自然、像真人在 iPhone 上随手发的简中口语推文：严禁“首先/其次/总之/不得不说/值得注意”等 AI 腔和公文感，保留真实情绪、生活感与个人视角。'
      },
      {
        id: 'sharp',
        label: '⚡ 犀利锐评',
        desc: '热点点评，一针见血',
        prompt: '提炼成简中推特常见的犀利观点/热点锐评：删掉铺垫和废话，直击本质，控制在 1~3 句内，有态度、有记忆点，不爹味说教。'
      },
      {
        id: 'summary',
        label: '📌 干货清单',
        desc: '高信息密度，易点赞收藏',
        prompt: '整理成简中区高收藏率的干货推文：开头点明核心收益，中间用简洁的 1. 2. 3. 或 • 分点呈现，语言凝练，方便读者一键收藏转发。'
      },
      {
        id: 'thread',
        label: '🧵 连载Thread',
        desc: '拆成多条长推文，适合复盘',
        prompt: '拆解成 3~5 条适合简中 X 连发的 Thread，每条用 [1/n] 标注序号，每条控制在 140 汉字以内；第一条负责拉高点击欲，最后一条做总结与互动。'
      },
      {
        id: 'humor',
        label: '🎭 幽默段子',
        desc: '带点网感和自嘲，轻松互动',
        prompt: '改写成带点简中互联网网感、轻微自嘲或反差感的幽默推文，读起来轻松好笑，不刻意尬聊，适合引发转发和共鸣。'
      }
    ];

    const PRESETS = {
      qwen: { base: 'https://dashscope.aliyuncs.com/compatible-mode/v1', model: 'qwen-plus' },
      deepseek: { base: 'https://api.deepseek.com/v1', model: 'deepseek-chat' },
      openai: { base: 'https://api.openai.com/v1', model: 'gpt-4o-mini' },
      siliconflow: { base: 'https://api.siliconflow.cn/v1', model: 'Qwen/Qwen2.5-7B-Instruct' }
    };

    const STORAGE_KEY = 'x_rewriter_config_v1';
    const PROFILE_KEY = 'x_rewriter_profile_v1';
    let selectedStyle = STYLES[0];
    let currentResult = '';

    const $ = (id) => document.getElementById(id);

    function showToast(msg) {
      const toast = $('toast');
      toast.textContent = msg;
      toast.classList.add('show');
      clearTimeout(showToast._t);
      showToast._t = setTimeout(() => toast.classList.remove('show'), 2000);
    }

    function loadConfig() {
      try {
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
      } catch {
        return {};
      }
    }

    function saveConfig(cfg) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(cfg));
    }

    function loadProfile() {
      try {
        return {
          site: '',
          handle: '',
          contact: '',
          cta: '',
          optReplace: true,
          optStrip: true,
          optAppend: false,
          ...JSON.parse(localStorage.getItem(PROFILE_KEY) || '{}')
        };
      } catch {
        return { site: '', handle: '', contact: '', cta: '', optReplace: true, optStrip: true, optAppend: false };
      }
    }

    function saveProfile(p) {
      localStorage.setItem(PROFILE_KEY, JSON.stringify(p));
    }

    function renderProfileUI() {
      const p = loadProfile();
      const parts = [];
      if (p.site) parts.push(`🌐 ${p.site}`);
      if (p.handle) parts.push(`👤 ${p.handle}`);
      if (p.contact) parts.push(`💬 ${p.contact}`);
      if (p.cta) parts.push(`📎 ${p.cta}`);

      const preview = $('profilePreview');
      if (parts.length) {
        preview.textContent = parts.join('  |  ');
        preview.classList.add('ready');
      } else {
        preview.textContent = '尚未设置我的信息（当前将直接清除原文里的第三方网址/联系方式/@）';
        preview.classList.remove('ready');
      }

      $('optReplaceBtn').classList.toggle('active', !!p.optReplace);
      $('optStripBtn').classList.toggle('active', !!p.optStrip);
      $('optAppendBtn').classList.toggle('active', !!p.optAppend);
    }

    // X 字符计数规则近似：非 ASCII 字符按 2 计算，ASCII 按 1 计算
    function countTweetChars(text) {
      if (!text) return 0;
      let count = 0;
      for (const ch of text) {
        count += ch.charCodeAt(0) > 127 ? 2 : 1;
      }
      return count;
    }

    function updateCounter(text) {
      const len = countTweetChars(text);
      const el = $('charCounter');
      el.textContent = `${len} / 280 权重字符`;
      el.classList.remove('warn', 'over');
      if (len > 280) el.classList.add('over');
      else if (len > 240) el.classList.add('warn');
    }

    function updateTweetLink(text) {
      const btn = $('tweetBtn');
      const encoded = encodeURIComponent(text || '');
      btn.href = `https://twitter.com/intent/tweet?text=${encoded}`;
    }

    function renderStyles() {
      const grid = $('stylesGrid');
      grid.innerHTML = '';
      STYLES.forEach((s) => {
        const btn = document.createElement('button');
        btn.className = 'style-chip' + (s.id === selectedStyle.id ? ' active' : '');
        btn.textContent = s.label;
        btn.onclick = () => {
          selectedStyle = s;
          $('styleDesc').textContent = s.desc;
          renderStyles();
        };
        grid.appendChild(btn);
      });
    }

    // 事件绑定
    $('pasteBtn').onclick = async () => {
      try {
        const text = await navigator.clipboard.readText();
        if (text) {
          $('sourceInput').value = text;
          showToast('已粘贴剪贴板内容');
        } else {
          showToast('剪贴板为空');
        }
      } catch {
        showToast('请长按输入框手动粘贴');
      }
    };

    $('clearBtn').onclick = () => {
      $('sourceInput').value = '';
      $('sourceInput').focus();
    };

    $('copyResultBtn').onclick = async () => {
      if (!currentResult) return showToast('还没有改写结果');
      try {
        await navigator.clipboard.writeText(currentResult);
        showToast('已复制到剪贴板');
      } catch {
        showToast('复制失败，请长按文本复制');
      }
    };

    $('openSettingsBtn').onclick = () => {
      const cfg = loadConfig();
      $('apiBaseInput').value = cfg.apiBase || PRESETS.qwen.base;
      $('apiKeyInput').value = cfg.apiKey || '';
      $('modelInput').value = cfg.model || PRESETS.qwen.model;
      $('langSelect').value = cfg.lang || 'zh';
      $('settingsModal').classList.add('open');
    };

    $('closeSettingsBtn').onclick = () => $('settingsModal').classList.remove('open');
    $('settingsModal').onclick = (e) => {
      if (e.target === $('settingsModal')) $('settingsModal').classList.remove('open');
    };

    document.querySelectorAll('[data-preset]').forEach((btn) => {
      btn.onclick = () => {
        const p = PRESETS[btn.dataset.preset];
        $('apiBaseInput').value = p.base;
        $('modelInput').value = p.model;
      };
    });

    $('saveSettingsBtn').onclick = () => {
      const cfg = {
        apiBase: $('apiBaseInput').value.trim().replace(/\/+$/, ''),
        apiKey: $('apiKeyInput').value.trim(),
        model: $('modelInput').value.trim(),
        lang: $('langSelect').value
      };
      if (!cfg.apiBase || !cfg.apiKey || !cfg.model) {
        return showToast('请填写完整的 API 信息');
      }
      saveConfig(cfg);
      $('settingsModal').classList.remove('open');
      showToast('设置已保存');
    };

    // 引流信息弹窗与开关
    $('openProfileBtn').onclick = () => {
      const p = loadProfile();
      $('mySiteInput').value = p.site || '';
      $('myHandleInput').value = p.handle || '';
      $('myContactInput').value = p.contact || '';
      $('myCtaInput').value = p.cta || '';
      $('profileModal').classList.add('open');
    };

    $('closeProfileBtn').onclick = () => $('profileModal').classList.remove('open');
    $('profileModal').onclick = (e) => {
      if (e.target === $('profileModal')) $('profileModal').classList.remove('open');
    };

    $('saveProfileBtn').onclick = () => {
      const p = loadProfile();
      p.site = $('mySiteInput').value.trim();
      p.handle = $('myHandleInput').value.trim();
      p.contact = $('myContactInput').value.trim();
      p.cta = $('myCtaInput').value.trim();
      saveProfile(p);
      renderProfileUI();
      $('profileModal').classList.remove('open');
      showToast('我的引流信息已保存');
    };

    function bindToggle(btnId, key) {
      $(btnId).onclick = () => {
        const p = loadProfile();
        p[key] = !p[key];
        saveProfile(p);
        renderProfileUI();
      };
    }
    bindToggle('optReplaceBtn', 'optReplace');
    bindToggle('optStripBtn', 'optStrip');
    bindToggle('optAppendBtn', 'optAppend');

    $('cleanResultBtn').onclick = () => {
      if (!currentResult) return showToast('还没有改写结果');
      const p = loadProfile();
      let cleaned = currentResult
        .replace(/https?:\/\/\S+/gi, (url) => (p.site && url.includes(p.site) ? url : ''))
        .replace(/(^|\s)@[A-Za-z0-9_]{1,30}/g, (m, pre) => {
          const handle = m.trim();
          return p.handle && handle.toLowerCase() === p.handle.toLowerCase() ? m : pre;
        })
        .replace(/[ \t]{2,}/g, ' ')
        .replace(/\n{3,}/g, '\n\n')
        .trim();
      currentResult = cleaned;
      $('resultBox').textContent = cleaned;
      updateCounter(cleaned);
      updateTweetLink(cleaned);
      showToast('已清理第三方链接与 @');
    };

    $('rewriteBtn').onclick = async () => {
      const source = $('sourceInput').value.trim();
      if (!source) return showToast('请先输入或粘贴原文');

      const cfg = loadConfig();
      if (!cfg.apiKey) {
        $('openSettingsBtn').click();
        return showToast('请先配置 API Key');
      }

      const extra = $('extraPrompt').value.trim();
      const profile = loadProfile();
      const langMap = {
        auto: '输出语言与原文保持一致。',
        zh: '必须使用简体中文输出。',
        en: '必须使用地道英文输出。',
        bi: '请输出中英双语对照版本。'
      };

      const replaceRules = [];
      if (profile.optReplace) {
        replaceRules.push('【联系方式与网址替换规则（非常重要）】');
        replaceRules.push('请仔细检查原文中出现的所有第三方网址/短链（http/https/t.co/域名）、联系方式（微信/VX/V/WX、QQ、手机号、邮箱、Telegram/TG、Discord、群号、公众号、其他社媒号）、原博主 @账号 以及原博主的引流引导语：');
        replaceRules.push(profile.site ? `- 原文中的网站/产品链接，自然替换为我的链接：${profile.site}` : '- 原文中的网站/外链，直接删除不要保留。');
        replaceRules.push(profile.handle ? `- 原文中的博主 @账号，替换为我的账号：${profile.handle}` : '- 原文中的第三方 @账号，直接删除不要保留。');
        replaceRules.push(profile.contact ? `- 原文中的微信/TG/邮箱等联系方式，自然替换为我的联系方式：${profile.contact}` : '- 原文中的第三方联系方式（微信号/QQ/TG/邮箱/群号等），直接删除不要保留。');
      }
      if (profile.optStrip) {
        replaceRules.push('【强制清理】确保最终输出里绝对不能残留任何原博主的微信号、群号、外链或 @他人账号。');
      }
      if (profile.optAppend) {
        const tailParts = [profile.cta, profile.site, profile.contact].filter(Boolean);
        if (tailParts.length) {
          replaceRules.push(`【末尾引流尾巴】无论原文是否有引流信息，请在改写后的推文末尾另起一行自然附上我的信息（注意不要重复）：${tailParts.join(' ')}`);
        }
      }

      const systemPrompt = [
        '你是一位深耕中文 X (Twitter) 社区的资深内容主理人，极其熟悉简中推特的阅读习惯与传播规律。',
        '请直接输出改写后的推文正文，不要输出任何开场白、解释或“好的，这是改写结果：”等多余内容。',
        '控制单条推文在 140 个汉字（280 权重字符）以内（Thread 模式除外），多用短句和换行提升手机端阅读体验，避免滥用感叹号和油腻的营销号词汇。',
        langMap[cfg.lang || 'zh']
      ].join('\n');

      const userPrompt = [
        `【改写风格要求】${selectedStyle.prompt}`,
        replaceRules.length ? replaceRules.join('\n') : '',
        extra ? `【额外要求】${extra}` : '',
        `【原文内容】\n${source}`
      ].filter(Boolean).join('\n\n');

      const btn = $('rewriteBtn');
      const resultBox = $('resultBox');
      btn.disabled = true;
      btn.textContent = '⏳ 正在改写...';
      resultBox.classList.remove('placeholder');
      resultBox.textContent = '思考中...';

      try {
        const res = await fetch(`${cfg.apiBase}/chat/completions`, {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${cfg.apiKey}`
          },
          body: JSON.stringify({
            model: cfg.model,
            messages: [
              { role: 'system', content: systemPrompt },
              { role: 'user', content: userPrompt }
            ],
            temperature: 0.75
          })
        });

        if (!res.ok) {
          const errText = await res.text();
          throw new Error(`HTTP ${res.status}: ${errText.slice(0, 120)}`);
        }

        const data = await res.json();
        const output = data.choices?.[0]?.message?.content?.trim();
        if (!output) throw new Error('模型未返回内容');

        currentResult = output;
        resultBox.textContent = output;
        updateCounter(output);
        updateTweetLink(output);
      } catch (err) {
        resultBox.textContent = `改写失败：${err.message}`;
        showToast('请求失败，请检查 API 设置');
      } finally {
        btn.disabled = false;
        btn.textContent = '✨ 一键改写';
      }
    };

    renderStyles();
    renderProfileUI();
    updateCounter('');
    updateTweetLink('');
  </script>
</body>
</html>
