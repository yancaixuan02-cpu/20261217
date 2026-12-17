---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://yancaixuan02-cpu.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://yancaixuan02-cpu.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/yancaixuan02-cpu/20261217
📝 **HackMD 筆記**：https://hackmd.io/@HXHC/B1qD-fW-ml
:::

## 詢問AI_1

> 求助（三句話問題描述）｜結果：部分成功｜2026/12/17 15:00:00

:::success
```tex!
【接續修改】延續上一次的程式，這次只修改下面的內容，其他已完成的功能保持不變。
【問題描述】驗收「當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分」沒有通過：實際看到
【目前的程式】（sketch.js）
'''
// 角色闖關測驗（原本的版本）＋出口：給 three.js 小鎮使用
// 三位關主都答完後，世界最右邊出現「出口」，主角走到出口就通知外層網頁回到 3D 小鎮：
//   window.parent.postMessage({ type: 'game-cleared', score: 分數 }, '*')
// 單獨開啟這個網頁時（沒有外層網頁），走到出口會出現原本的結算畫面。
// ===== 素材與常數 =====
const FRAME_W = 160, FRAME_H = 200;      // 精靈圖每一格的大小
let imgStop, imgWalk, imgGuard;          // 主角站立、走路、關主精靈圖
let bgImgs = [];                         // 三張背景
let table;                               // 題庫 CSV
let sndCorrect, sndWrong;                // 答對、答錯音效

// ===== 遊戲狀態 =====
let heroX = 0;                           // 主角在「世界」中的 x（以畫面像素計）
let facing = 1;                          // 1 面向右，-1 面向左
let walking = false;                     // 這一格是否在走路
let cameraX = 0;                         // 鏡頭在世界中的位置
let guards = [];                         // 三位關主
let activeGuard = null;                  // 目前擋路出題的關主
let score = 0;                           // 得分
let effects = [];                        // 煙火、閃電特效
let gameOver = false;                    // 是否出現結算畫面
let optionRects = [];                    // 四個選項按鈕的位置（點擊判斷用）
let againRect = null;                    // 「再玩一次」按鈕位置
let exitOpen = false;                    // 三題都答完，出口打開
let leaving = false;                     // 已經走進出口（只通知一次）

function preload() {
  imgStop = loadImage('assets/images/hero_stop.png');
  imgWalk = loadImage('assets/images/hero_walk.png');
  imgGuard = loadImage('assets/images/guard.png');
  for (let i = 1; i <= 3; i++) bgImgs.push(loadImage(`assets/images/bg_${i}.png`));
  table = loadTable('data/questions.csv', 'csv', 'header');
}

function setup() {
  createCanvas(windowWidth, windowHeight);
  sndCorrect = new Audio('assets/sounds/correct.wav');
  sndWrong = new Audio('assets/sounds/wrong.wav');
  resetGame();
}

// ===== 尺寸換算（全部跟畫布大小走） =====
function bgW() { return 1280 * height / 720; }          // 一張背景縮放後的寬
function worldW() { return bgW() * 3; }                  // 整個世界寬
function groundY() { return height * 0.86; }             // 地面高度
function heroH() { return min(height / 4, width * 0.3); } // 主角高度（手機直立時不超過寬度 30%）
function U() { return min(width, height); }              // 字的大小基準
function heroW() { return heroH() * FRAME_W / FRAME_H; } // 主角寬度

// 抽題、擺關主、主角回起點
function resetGame() {
  let rows = table.getRows().map(r => ({
    q: r.getString(0), opts: [r.getString(1), r.getString(2), r.getString(3), r.getString(4)],
    ans: 'ABCD'.indexOf(r.getString(5).trim().toUpperCase())
  }));
  shuffle(rows, true);
  guards = [0.25, 0.55, 0.85].map((p, i) => ({ ratio: p, q: rows[i], done: false, result: null }));
  heroX = width / 4; cameraX = 0; score = 0; effects = []; activeGuard = null; gameOver = false;
  exitOpen = false; leaving = false;
}

function draw() {
  let dir = inputDir();                     // 鍵盤或觸控按鈕的方向
  walking = dir !== 0 && !gameOver;
  if (walking) { facing = dir; moveHero(dir); }
  checkGuard();
  updateCamera();

  drawBackground();
  drawGuards();
  drawHero();
  drawEffects();
  drawExit();
  drawHUD();
  checkExit();
  if (activeGuard && !g
'''

【回覆方式】
請先用白話說明可能的原因，再修正；提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明問題出在哪裡、你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
```javascript=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮與電玩店</title>
  <style>
    /* 讓畫面滿版且不出現捲軸 */
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #1a2230;
      font-family: "Microsoft JhengHei", system-ui, sans-serif;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    /* 3D 畫布容器 */
    #scene-container {
      width: 100%;
      height: 100%;
      display: block;
    }

    /* 頂部狀態與闖關完成橫幅 */
    #hud {
      position: fixed;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 23, 42, 0.82);
      color: #f8fafc;
      padding: 10px 18px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.18);
      font-size: 14px;
      text-align: center;
      z-index: 20;
      pointer-events: none;
      white-space: nowrap;
    }

    /* 闖關完成通知卡片 */
    #clear-banner {
      position: fixed;
      top: 64px;
      left: 50%;
      transform: translateX(-50%);
      background: linear-gradient(135deg, #059669, #10b981);
      color: #ffffff;
      padding: 12px 22px;
      border-radius: 14px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.35);
      font-size: 16px;
      font-weight: bold;
      z-index: 25;
      display: none;
      text-align: center;
    }

    /* 靠近電玩店門口的提示文字 */
    #door-prompt {
      position: fixed;
      bottom: 130px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(234, 179, 8, 0.95);
      color: #1e293b;
      padding: 8px 16px;
      border-radius: 999px;
      font-weight: bold;
      font-size: 15px;
      z-index: 20;
      display: none;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
    }

    /* p5.js 電動玩具遊戲覆蓋層（使用 iframe 載入 game/index.html） */
    #game-overlay {
      position: fixed;
      inset: 0;
      background: #000;
      z-index: 50;
      display: none;
    }
    #game-frame {
      width: 100%;
      height: 100%;
      border: none;
      display: block;
    }
    /* 備用返回按鈕：如果 p5 遊戲還沒接好 postMessage 也能手動回小鎮 */
    #back-to-town-btn {
      position: fixed;
      top: 12px;
      right: 12px;
      z-index: 60;
      background: rgba(15, 23, 42, 0.85);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      border-radius: 10px;
      padding: 8px 14px;
      font-size: 14px;
      cursor: pointer;
    }

    /* 手機版虛擬方向鍵與開門按鈕 */
    #mobile-controls {
      position: fixed;
      bottom: 18px;
      left: 18px;
      right: 18px;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      z-index: 30;
      pointer-events: none;
    }
    .dpad {
      display: grid;
      grid-template-columns: repeat(3, 52px);
      grid-template-rows: repeat(3, 52px);
      gap: 6px;
      pointer-events: auto;
    }
    .ctrl-btn {
      background: rgba(15, 23, 42, 0.72);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.28);
      border-radius: 14px;
      font-size: 20px;
      font-weight: bold;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      touch-action: none;
    }
    .ctrl-btn:active, .ctrl-btn.active {
      background: rgba(56, 189, 248, 0.85);
      color: #0f172a;
    }
    .empty { pointer-events: none; visibility: hidden; }

    #action-btn {
      pointer-events: auto;
      width: 96px;
      height: 96px;
      border-radius: 50%;
      background: rgba(245, 158, 11, 0.88);
      color: #1e293b;
      border: 3px solid rgba(255, 255, 255, 0.5);
      font-size: 17px;
      font-weight: bold;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.35);
      cursor: pointer;
    }
    #action-btn:active {
      transform: scale(0.95);
    }
  </style>
</head>
<body>
  <!-- 3D 小鎮畫面 -->
  <div id="scene-container"></div>

  <!-- 頂部操作說明 -->
  <div id="hud">WASD / 方向鍵走動｜靠近電玩店按 E 或點「開門」</div>

  <!-- 闖關完成與得分顯示 -->
  <div id="clear-banner"></div>

  <!-- 門口互動提示 -->
  <div id="door-prompt">靠近電玩店門口了！按 E 或點「開門」進入</div>

  <!-- 手機虛擬按鈕區 -->
  <div id="mobile-controls">
    <div class="dpad">
      <div class="empty"></div>
      <button class="ctrl-btn" data-key="up">▲</button>
      <div class="empty"></div>
      <button class="ctrl-btn" data-key="left">◀</button>
      <div class="empty"></div>
      <button class="ctrl-btn" data-key="right">▶</button>
      <div class="empty"></div>
      <button class="ctrl-btn" data-key="down">▼</button>
      <div class="empty"></div>
    </div>
    <button id="action-btn">開門</button>
  </div>

  <!-- p5.js 電動玩具遊戲層 -->
  <div id="game-overlay">
    <iframe id="game-frame" src="about:blank" title="電玩店 p5.js 遊戲"></iframe>
    <button id="back-to-town-btn">返回小鎮</button>
  </div>

  <script type="module">
    // 從專案內的 lib 資料夾載入 three.js，適合放上 GitHub Pages
    import * as THREE from './lib/three.module.js';

    // ==================== 1. 基本場景、相機與渲染器 ====================
    const container = document.getElementById('scene-container');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x87ceeb); // 天藍色背景
    scene.fog = new THREE.Fog(0x87ceeb, 35, 95); // 遠景霧氣增加層次

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    container.appendChild(renderer.domElement);

    // 燈光：環境光 + 模擬太陽的平行光
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x4b5563, 0.85);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight(0xfff7ed, 0.9);
    dirLight.position.set(18, 28, 16);
    dirLight.castShadow = true;
    dirLight.shadow.mapSize.set(1024, 1024);
    scene.add(dirLight);

    // ==================== 2. 小鎮地面、道路與邊界 ====================
    const TOWN_LIMIT = 18; // 主角可活動的範圍（-18 ~ +18）

    // 草地地面
    const groundGeo = new THREE.PlaneGeometry(44, 44);
    const groundMat = new THREE.MeshStandardMaterial({ color: 0x6bbf59 });
    const ground = new THREE.Mesh(groundGeo, groundMat);
    ground.rotation.x = -Math.PI / 2;
    ground.receiveShadow = true;
    scene.add(ground);

    // 中央橫向馬路
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x374151 });
    const roadH = new THREE.Mesh(new THREE.PlaneGeometry(44, 6.5), roadMat);
    roadH.rotation.x = -Math.PI / 2;
    roadH.position.set(0, 0.02, 2);
    roadH.receiveShadow = true;
    scene.add(roadH);

    // 馬路白色虛線標線
    const lineMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
    for (let x = -18; x <= 18; x += 4) {
      const dash = new THREE.Mesh(new THREE.PlaneGeometry(2, 0.22), lineMat);
      dash.rotation.x = -Math.PI / 2;
      dash.position.set(x, 0.03, 2);
      scene.add(dash);
    }

    // 碰撞箱陣列：用來記錄房子和樹木，防止主角穿牆
    const colliders = [];

    function addBoxCollider(x, z, w, d) {
      colliders.push({
        minX: x - w / 2,
        maxX: x + w / 2,
        minZ: z - d / 2,
        maxZ: z + d / 2,
      });
    }

    // ==================== 3. 建立房子、電玩店與招牌 ====================
    function createHouse(x, z, w, h, d, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.78, 2.6, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + 1.3;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.1, 2.0, 0.15),
        new THREE.MeshStandardMaterial({ color: 0x7c2d12 })
      );
      door.position.set(0, 1.0, d / 2 + 0.05);
      group.add(door);

      scene.add(group);
      addBoxCollider(x, z, w + 0.4, d + 0.4);
    }

    // 三棟一般房子
    createHouse(-11, -6.5, 5.5, 4.2, 5, 0xfef3c7, 0xd97706);
    createHouse(11, -6.5, 5.5, 4.8, 5, 0xe0f2fe, 0x0284c7);
    createHouse(-9, 10.5, 5.5, 4.0, 5, 0xfce7f3, 0xdb2777);

    // 電玩店招牌貼圖
    function createArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 160;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#1e1b4b';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = '#facc15';
      ctx.lineWidth = 10;
      ctx.strokeRect(8, 8, canvas.width - 16, canvas.height - 16);

      ctx.fillStyle = '#38bdf8';
      ctx.font = 'bold 72px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('🎮 電玩店', canvas.width / 2, 68);

      ctx.fillStyle = '#f472b6';
      ctx.font = 'bold 28px monospace';
      ctx.fillText('ARCADE GAME CENTER', canvas.width / 2, 126);

      return new THREE.CanvasTexture(canvas);
    }

    const ARCADE_X = 0;
    const ARCADE_Z = -7;
    const ARCADE_W = 8;
    const ARCADE_H = 5.4;
    const ARCADE_D = 6;

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshStandardMaterial({ color: 0x312e81 })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    const arcadeTop = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W + 0.5, 0.45, ARCADE_D + 0.5),
      new THREE.MeshStandardMaterial({ color: 0xf43f5e, emissive: 0x4c0519 })
    );
    arcadeTop.position.y = ARCADE_H + 0.2;
    arcadeGroup.add(arcadeTop);

    const signMesh = new THREE.Mesh(
      new THREE.PlaneGeometry(5.6, 1.8),
      new THREE.MeshBasicMaterial({ map: createArcadeSignTexture() })
    );
    signMesh.position.set(0, 4.1, ARCADE_D / 2 + 0.08);
    arcadeGroup.add(signMesh);

    const doorwayVoid = new THREE.Mesh(
      new THREE.PlaneGeometry(1.9, 2.7),
      new THREE.MeshBasicMaterial({ color: 0x09090b })
    );
    doorwayVoid.position.set(0, 1.35, ARCADE_D / 2 + 0.02);
    arcadeGroup.add(doorwayVoid);

    // 可旋轉的電玩店門
    const doorPivot = new THREE.Group();
    doorPivot.position.set(-0.95, 0, ARCADE_D / 2 + 0.06);

    const doorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(1.9, 2.7, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xf59e0b })
    );
    doorPanel.position.set(0.95, 1.35, 0);
    doorPivot.add(doorPanel);

    const knob = new THREE.Mesh(
      new THREE.SphereGeometry(0.09, 10, 10),
      new THREE.MeshStandardMaterial({ color: 0xf8fafc })
    );
    knob.position.set(1.65, 1.25, 0.12);
    doorPivot.add(knob);

    arcadeGroup.add(doorPivot);
    scene.add(arcadeGroup);
    addBoxCollider(ARCADE_X, ARCADE_Z, ARCADE_W + 0.2, ARCADE_D + 0.2);

    // ==================== 4. 種一些樹 ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.28, 0.35, 1.8, 8),
        new THREE.MeshStandardMaterial({ color: 0x78350f })
      );
      trunk.position.y = 0.9;
      trunk.castShadow = true;
      tree.add(trunk);

      const leaves = new THREE.Mesh(
        new THREE.ConeGeometry(1.4, 3.0, 8),
        new THREE.MeshStandardMaterial({ color: 0x15803d })
      );
      leaves.position.y = 2.8;
      leaves.castShadow = true;
      tree.add(leaves);

      scene.add(tree);
      addBoxCollider(x, z, 0.9, 0.9);
    }

    const treePositions = [
      [-15, -2], [-15, 7], [15, -2], [15, 7],
      [6, 10], [11, 10], [-2, 12], [-14, -12], [14, -12]
    ];
    treePositions.forEach(([x, z]) => createTree(x, z));

    // ==================== 5. 主角、朋友與小雞角色 ====================
    // 建立人形角色共用函式（可用於主角與朋友）
    function createHumanoid({ shirtHex, pantsHex, skinHex = 0xfed7aa, scale = 1 }) {
      const group = new THREE.Group();
      group.scale.setScalar(scale);

      const skinMat = new THREE.MeshStandardMaterial({ color: skinHex });
      const shirtMat = new THREE.MeshStandardMaterial({ color: shirtHex });
      const pantsMat = new THREE.MeshStandardMaterial({ color: pantsHex });

      const torso = new THREE.Mesh(new THREE.BoxGeometry(0.7, 0.9, 0.4), shirtMat);
      torso.position.y = 1.25;
      torso.castShadow = true;
      group.add(torso);

      const head = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.55, 0.55), skinMat);
      head.position.y = 2.02;
      head.castShadow = true;
      group.add(head);

      const leftArm = new THREE.Group();
      leftArm.position.set(-0.48, 1.6, 0);
      const leftArmMesh = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.72, 0.22), skinMat);
      leftArmMesh.position.y = -0.32;
      leftArm.add(leftArmMesh);
      group.add(leftArm);

      const rightArm = new THREE.Group();
      rightArm.position.set(0.48, 1.6, 0);
      const rightArmMesh = new THREE.Mesh(new THREE.BoxGeometry(0.22, 0.72, 0.22), skinMat);
      rightArmMesh.position.y = -0.32;
      rightArm.add(rightArmMesh);
      group.add(rightArm);

      const leftLeg = new THREE.Group();
      leftLeg.position.set(-0.2, 0.8, 0);
      const leftLegMesh = new THREE.Mesh(new THREE.BoxGeometry(0.26, 0.8, 0.26), pantsMat);
      leftLegMesh.position.y = -0.4;
      leftLeg.add(leftLegMesh);
      group.add(leftLeg);

      const rightLeg = new THREE.Group();
      rightLeg.position.set(0.2, 0.8, 0);
      const rightLegMesh = new THREE.Mesh(new THREE.BoxGeometry(0.26, 0.8, 0.26), pantsMat);
      rightLegMesh.position.y = -0.4;
      rightLeg.add(rightLegMesh);
      group.add(rightLeg);

      return { group, leftArm, rightArm, leftLeg, rightLeg };
    }

    // 主角（藍色上衣）
    const playerRig = createHumanoid({ shirtHex: 0x3b82f6, pantsHex: 0x1e293b, scale: 1 });
    const player = playerRig.group;
    player.position.set(0, 0, 6);
    scene.add(player);

    // 朋友（橘紅色上衣、稍矮一點）
    const friendRig = createHumanoid({ shirtHex: 0xf97316, pantsHex: 0x334155, scale: 0.92 });
    const friend = friendRig.group;
    friend.position.set(-1.3, 0, 7.1);
    scene.add(friend);

    // 小雞（黃色身體、橘色小嘴、左右小翅膀）
    const chickGroup = new THREE.Group();
    chickGroup.position.set(1.2, 0, 7.0);

    const chickYellowMat = new THREE.MeshStandardMaterial({ color: 0xfacc15 });
    const beakOrangeMat = new THREE.MeshStandardMaterial({ color: 0xf97316 });
    const eyeDarkMat = new THREE.MeshStandardMaterial({ color: 0x111827 });

    const chickBody = new THREE.Mesh(new THREE.SphereGeometry(0.36, 14, 14), chickYellowMat);
    chickBody.position.y = 0.38;
    chickBody.castShadow = true;
    chickGroup.add(chickBody);

    const chickHead = new THREE.Mesh(new THREE.SphereGeometry(0.26, 14, 14), chickYellowMat);
    chickHead.position.set(0, 0.78, 0.1);
    chickHead.castShadow = true;
    chickGroup.add(chickHead);

    const beak = new THREE.Mesh(new THREE.ConeGeometry(0.08, 0.18, 8), beakOrangeMat);
    beak.rotation.x = Math.PI / 2;
    beak.position.set(0, 0.76, 0.38);
    chickGroup.add(beak);

    const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.035, 8, 8), eyeDarkMat);
    leftEye.position.set(-0.1, 0.83, 0.31);
    chickGroup.add(leftEye);

    const rightEye = new THREE.Mesh(new THREE.SphereGeometry(0.035, 8, 8), eyeDarkMat);
    rightEye.position.set(0.1, 0.83, 0.31);
    chickGroup.add(rightEye);

    const leftWing = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.22, 0.24), chickYellowMat);
    leftWing.position.set(-0.37, 0.44, 0);
    chickGroup.add(leftWing);

    const rightWing = new THREE.Mesh(new THREE.BoxGeometry(0.08, 0.22, 0.24), chickYellowMat);
    rightWing.position.set(0.37, 0.44, 0);
    chickGroup.add(rightWing);

    scene.add(chickGroup);

    // ==================== 6. 控制狀態與遊戲流程變數 ====================
    const keys = { up: false, down: false, left: false, right: false };
    let doorOpen = false;
    let doorAngle = 0;
    let enteringGame = false;
    let inGame = false;
    let runningOut = false;
    let walkTime = 0;
    let companionTime = 0;

    const doorPromptEl = document.getElementById('door-prompt');
    const clearBannerEl = document.getElementById('clear-banner');
    const gameOverlayEl = document.getElementById('game-overlay');
    const gameFrameEl = document.getElementById('game-frame');
    const actionBtn = document.getElementById('action-btn');
    const backBtn = document.getElementById('back-to-town-btn');

    const DOOR_TRIGGER_Z = ARCADE_Z + ARCADE_D / 2 + 1.5;

    window.addEventListener('keydown', (e) => {
      if (inGame) return;
      const k = e.key.toLowerCase();
      if (k === 'w' || k === 'arrowup') keys.up = true;
      if (k === 's' || k === 'arrowdown') keys.down = true;
      if (k === 'a' || k === 'arrowleft') keys.left = true;
      if (k === 'd' || k === 'arrowright') keys.right = true;
      if (k === 'e' || k === 'enter' || k === ' ') tryOpenDoor();
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'w' || k === 'arrowup') keys.up = false;
      if (k === 's' || k === 'arrowdown') keys.down = false;
      if (k === 'a' || k === 'arrowleft') keys.left = false;
      if (k === 'd' || k === 'arrowright') keys.right = false;
    });

    document.querySelectorAll('.ctrl-btn').forEach((btn) => {
      const dir = btn.dataset.key;
      const press = (e) => {
        e.preventDefault();
        keys[dir] = true;
        btn.classList.add('active');
      };
      const release = (e) => {
        e.preventDefault();
        keys[dir] = false;
        btn.classList.remove('active');
      };
      btn.addEventListener('pointerdown', press);
      btn.addEventListener('pointerup', release);
      btn.addEventListener('pointerleave', release);
      btn.addEventListener('pointercancel', release);
    });

    actionBtn.addEventListener('click', tryOpenDoor);
    backBtn.addEventListener('click', () => exitGameAndReturn(null));

    function isNearDoor() {
      const dist = Math.hypot(player.position.x - ARCADE_X, player.position.z - DOOR_TRIGGER_Z);
      return dist < 2.8;
    }

    function tryOpenDoor() {
      if (inGame || enteringGame || runningOut) return;
      if (isNearDoor() && !doorOpen) {
        doorOpen = true;
        enteringGame = true;
      }
    }

    function enterArcadeGame() {
      inGame = true;
      enteringGame = false;
      doorPromptEl.style.display = 'none';
      gameFrameEl.src = './game/index.html';
      gameOverlayEl.style.display = 'block';
    }

    function exitGameAndReturn(score) {
      inGame = false;
      gameOverlayEl.style.display = 'none';
      gameFrameEl.src = 'about:blank';

      // 主角、朋友與小雞一起回到電玩店門口準備跑出來
      const startZ = ARCADE_Z + ARCADE_D / 2 + 0.3;
      player.position.set(ARCADE_X, 0, startZ);
      player.rotation.y = 0;
      friend.position.set(ARCADE_X - 1.1, 0, startZ - 0.6);
      chickGroup.position.set(ARCADE_X + 1.0, 0, startZ - 0.5);

      doorOpen = true;
      runningOut = true;

      if (score !== null && score !== undefined) {
        clearBannerEl.textContent = `闖關完成！得分：${score} 分`;
      } else {
        clearBannerEl.textContent = '歡迎回到 3D 小鎮！';
      }
      clearBannerEl.style.display = 'block';
    }

    window.addEventListener('message', (event) => {
      if (!event.data || typeof event.data !== 'object') return;
      if (event.data.type === 'GAME_COMPLETE') {
        exitGameAndReturn(event.data.score);
      }
    });

    function canMoveTo(nx, nz) {
      const r = 0.45;
      if (Math.abs(nx) > TOWN_LIMIT || Math.abs(nz) > TOWN_LIMIT) return false;
      for (const box of colliders) {
        if (
          nx + r > box.minX &&
          nx - r < box.maxX &&
          nz + r > box.minZ &&
          nz - r < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    // 更新人形手腳擺動
    function animateHumanoidLimbs(rig, isMoving, dt, timeRef, speed = 10) {
      if (isMoving) {
        const swing = Math.sin(timeRef) * 0.65;
        rig.leftArm.rotation.x = swing;
        rig.rightArm.rotation.x = -swing;
        rig.leftLeg.rotation.x = -swing;
        rig.rightLeg.rotation.x = swing;
      } else {
        rig.leftArm.rotation.x *= 0.82;
        rig.rightArm.rotation.x *= 0.82;
        rig.leftLeg.rotation.x *= 0.82;
        rig.rightLeg.rotation.x *= 0.82;
      }
    }

    // 讓「朋友」與「小雞」平滑跟隨在主角旁邊，並播放走路／小跳動畫
    function updateCompanions(dt, leaderMoving) {
      // 根據主角面向計算側後方偏移，讓同伴自然跟在旁邊
      const sinY = Math.sin(player.rotation.y);
      const cosY = Math.cos(player.rotation.y);
      const toWorldOffset = (lx, lz) => ({
        x: player.position.x + lx * cosY + lz * sinY,
        z: player.position.z - lx * sinY + lz * cosY,
      });

      // 朋友目標：主角左後方
      const friendTarget = toWorldOffset(-1.35, -1.1);
      const fDx = friendTarget.x - friend.position.x;
      const fDz = friendTarget.z - friend.position.z;
      const fDist = Math.hypot(fDx, fDz);
      const friendMoving = fDist > 0.12 || leaderMoving;

      friend.position.x += fDx * Math.min(dt * 5.5, 1);
      friend.position.z += fDz * Math.min(dt * 5.5, 1);
      if (fDist > 0.05) {
        friend.rotation.y = Math.atan2(fDx, fDz);
      } else {
        friend.rotation.y = player.rotation.y;
      }

      // 小雞目標：主角右後方
      const chickTarget = toWorldOffset(1.15, -0.95);
      const cDx = chickTarget.x - chickGroup.position.x;
      const cDz = chickTarget.z - chickGroup.position.z;
      const cDist = Math.hypot(cDx, cDz);
      const chickMoving = cDist > 0.1 || leaderMoving;

      chickGroup.position.x += cDx * Math.min(dt * 7.2, 1);
      chickGroup.position.z += cDz * Math.min(dt * 7.2, 1);
      if (cDist > 0.05) {
        chickGroup.rotation.y = Math.atan2(cDx, cDz);
      } else {
        chickGroup.rotation.y = player.rotation.y;
      }

      companionTime += dt * 14;
      animateHumanoidLimbs(friendRig, friendMoving, dt, companionTime, 10);

      // 小雞走路時上下小跳與拍動小翅膀
      if (chickMoving) {
        chickGroup.position.y = Math.abs(Math.sin(companionTime * 1.15)) * 0.18;
        const flap = Math.sin(companionTime * 1.4) * 0.55;
        leftWing.rotation.z = flap;
        rightWing.rotation.z = -flap;
      } else {
        chickGroup.position.y *= 0.8;
        leftWing.rotation.z *= 0.82;
        rightWing.rotation.z *= 0.82;
      }
    }

    // ==================== 7. 主動畫迴圈 ====================
    let lastTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min((now - lastTime) / 1000, 0.05);
      lastTime = now;

      const targetAngle = doorOpen ? -Math.PI * 0.58 : 0;
      doorAngle += (targetAngle - doorAngle) * Math.min(dt * 6, 1);
      doorPivot.rotation.y = doorAngle;

      if (!inGame) {
        let moving = false;

        if (enteringGame) {
          if (Math.abs(doorAngle) > 0.7) {
            const targetZ = ARCADE_Z + ARCADE_D / 2 - 0.1;
            player.position.x += (ARCADE_X - player.position.x) * 0.12;
            player.position.z -= 3.8 * dt;
            player.rotation.y = Math.PI;
            moving = true;
            walkTime += dt * 12;
            animateHumanoidLimbs(playerRig, true, dt, walkTime, 12);
            if (player.position.z <= targetZ) {
              enterArcadeGame();
            }
          }
        } else if (runningOut) {
          player.position.z += 5.5 * dt;
          player.rotation.y = 0;
          moving = true;
          walkTime += dt * 15;
          animateHumanoidLimbs(playerRig, true, dt, walkTime, 15);
          if (player.position.z >= 1.8) {
            runningOut = false;
            doorOpen = false;
          }
        } else {
          let dx = 0;
          let dz = 0;
          if (keys.up) dz -= 1;
          if (keys.down) dz += 1;
          if (keys.left) dx -= 1;
          if (keys.right) dx += 1;

          moving = dx !== 0 || dz !== 0;
          if (moving) {
            const len = Math.hypot(dx, dz);
            dx /= len;
            dz /= len;
            const speed = 6.2;
            const nextX = player.position.x + dx * speed * dt;
            const nextZ = player.position.z + dz * speed * dt;

            if (canMoveTo(nextX, player.position.z)) player.position.x = nextX;
            if (canMoveTo(player.position.x, nextZ)) player.position.z = nextZ;

            player.rotation.y = Math.atan2(dx, dz);
            walkTime += dt * 10;
          }

          animateHumanoidLimbs(playerRig, moving, dt, walkTime, 10);
          doorPromptEl.style.display = isNearDoor() && !doorOpen ? 'block' : 'none';
        }

        // 同步更新朋友與小雞的跟隨位置和動畫
        updateCompanions(dt, moving);

        const desiredCamPos = new THREE.Vector3(
          player.position.x,
          player.position.y + 6.5,
          player.position.z + 10.5
        );
        camera.position.lerp(desiredCamPos, Math.min(dt * 6, 1));
        camera.lookAt(player.position.x, player.position.y + 1.4, player.position.z);
      }

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    requestAnimationFrame(animate);
  </script>
</body>
</html>
```
:::
::::

![貼圖_1]()

---

## 詢問AI_2

> 需求卡｜結果：成功｜2026/12/17 15:20:46

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來，電玩店旁邊的建築物是書店，主角可以進去裡面闖關，題目與注音符號有關，像是第15個注音符號是甚麼，之類的題目，隨機出三題，答題完主角與朋友與小雞要出書店並顯示得幾分
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角，主角旁邊帶著一隻雞與一位朋友
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_2
::::spoiler 按下顯示_程式碼_2
:::info
**game/sketch.js**
```javascript=
// 角色闖關測驗（原本的版本）＋出口：給 three.js 小鎮使用
// 三位關主都答完後，世界最右邊出現「出口」，主角走到出口就通知外層網頁回到 3D 小鎮：
//   window.parent.postMessage({ type: 'game-cleared', score: 分數 }, '*')
// 單獨開啟這個網頁時（沒有外層網頁），走到出口會出現原本的結算畫面。
// ===== 素材與常數 =====
const FRAME_W = 160, FRAME_H = 200;      // 精靈圖每一格的大小
let imgStop, imgWalk, imgGuard;          // 主角站立、走路、關主精靈圖
let bgImgs = [];                         // 三張背景
let table;                               // 題庫 CSV
let sndCorrect, sndWrong;                // 答對、答錯音效

// ===== 遊戲狀態 =====
let heroX = 0;                           // 主角在「世界」中的 x（以畫面像素計）
let facing = 1;                          // 1 面向右，-1 面向左
let walking = false;                     // 這一格是否在走路
let cameraX = 0;                         // 鏡頭在世界中的位置
let guards = [];                         // 三位關主
let activeGuard = null;                  // 目前擋路出題的關主
let score = 0;                           // 得分
let effects = [];                        // 煙火、閃電特效
let gameOver = false;                    // 是否出現結算畫面
let optionRects = [];                    // 四個選項按鈕的位置（點擊判斷用）
let againRect = null;                    // 「再玩一次」按鈕位置
let exitOpen = false;                    // 三題都答完，出口打開
let leaving = false;                     // 已經走進出口（只通知一次）

function preload() {
  imgStop = loadImage('assets/images/hero_stop.png');
  imgWalk = loadImage('assets/images/hero_walk.png');
  imgGuard = loadImage('assets/images/guard.png');
  for (let i = 1; i <= 3; i++) bgImgs.push(loadImage(`assets/images/bg_${i}.png`));
  table = loadTable('data/questions.csv', 'csv', 'header');
}

function setup() {
  createCanvas(windowWidth, windowHeight);
  sndCorrect = new Audio('assets/sounds/correct.wav');
  sndWrong = new Audio('assets/sounds/wrong.wav');
  resetGame();
}

// ===== 尺寸換算（全部跟畫布大小走） =====
function bgW() { return 1280 * height / 720; }          // 一張背景縮放後的寬
function worldW() { return bgW() * 3; }                  // 整個世界寬
function groundY() { return height * 0.86; }             // 地面高度
function heroH() { return min(height / 4, width * 0.3); } // 主角高度（手機直立時不超過寬度 30%）
function U() { return min(width, height); }              // 字的大小基準
function heroW() { return heroH() * FRAME_W / FRAME_H; } // 主角寬度

// 抽題、擺關主、主角回起點
function resetGame() {
  let rows = table.getRows().map(r => ({
    q: r.getString(0), opts: [r.getString(1), r.getString(2), r.getString(3), r.getString(4)],
    ans: 'ABCD'.indexOf(r.getString(5).trim().toUpperCase())
  }));
  shuffle(rows, true);
  guards = [0.25, 0.55, 0.85].map((p, i) => ({ ratio: p, q: rows[i], done: false, result: null }));
  heroX = width / 4; cameraX = 0; score = 0; effects = []; activeGuard = null; gameOver = false;
  exitOpen = false; leaving = false;
}

function draw() {
  let dir = inputDir();                     // 鍵盤或觸控按鈕的方向
  walking = dir !== 0 && !gameOver;
  if (walking) { facing = dir; moveHero(dir); }
  checkGuard();
  updateCamera();

  drawBackground();
  drawGuards();
  drawHero();
  drawEffects();
  drawExit();
  drawHUD();
  checkExit();
  if (activeGuard && !gameOver) drawQuestion();
  drawTouchButtons();
  if (gameOver) drawEnd();
}

// ===== 移動與鏡頭 =====
function inputDir() {
  let d = 0;
  if (keyIsDown(LEFT_ARROW)) d -= 1;
  if (keyIsDown(RIGHT_ARROW)) d += 1;
  let t = touchDir();
  return d !== 0 ? d : t;
}

// ===== 出口：世界最右邊的發光門 =====
function exitX() { return worldW() - heroW() * 1.2; }        // 出口在世界中的位置

function drawExit() {
  if (!exitOpen) return;
  let x = exitX() - cameraX, w = heroW() * 1.1, h = heroH() * 1.25, y = groundY() - h;
  let glow = 150 + sin(millis() / 200) * 100;                // 一閃一閃
  noStroke(); fill(80, 255, 160, glow * 0.5); rect(x - w / 2 - 10, y - 10, w + 20, h + 10, 20);
  fill(20, 40, 60); stroke(120, 255, 190); strokeWeight(U() * 0.008);
  rect(x - w / 2, y, w, h, 14, 14, 0, 0);                    // 門洞（綠色發光邊框）
  noStroke();
  for (let i = 0; i < 6; i++) {                              // 門裡往上飄的光點
    let t = (millis() / 900 + i / 6) % 1;
    fill(120, 255, 190, 255 * (1 - t)); circle(x + sin(i * 2.3) * w * 0.3, y + h * (1 - t), U() * 0.015);
  }
  fill(120, 255, 190); textAlign(CENTER, CENTER); textSize(U() * 0.04);
  text('出口', x, y - U() * 0.04);
  // 畫面上方提示
  fill(0, 150); rect(width / 2 - U() * 0.38, U() * 0.02, U() * 0.76, U() * 0.07, 10);
  fill(255); textSize(U() * 0.035);
  text(`答完了！得分 ${score} / 3，往右走到出口回到小鎮 ▶`, width / 2, U() * 0.055);
}

function checkExit() {
  if (!exitOpen || leaving || gameOver) return;
  if (heroX >= exitX() - heroW() * 0.3) {                    // 主角走到出口
    leaving = true;
    if (window.parent !== window) window.parent.postMessage({ type: 'game-cleared', score }, '*');
    else gameOver = true;                                    // 單獨開啟：顯示原本的結算畫面
  }
}

function moveHero(dir) {
  let next = heroX + dir * width * 0.005;    // 速度用畫布寬度的比例
  next = constrain(next, heroW() / 2, worldW() - heroW() / 2);
  // 前方有還沒過的關主：不能穿過去
  for (let g of guards) {
    if (g.done) continue;
    let gx = g.ratio * worldW();
    if (dir > 0 && heroX < gx && next > gx - heroW()) next = min(next, gx - heroW());
  }
  heroX = next;
}

function updateCamera() {
  cameraX = constrain(heroX - width / 2, 0, max(0, worldW() - width)); // 主角在中間時由背景捲動
}

function checkGuard() {
  activeGuard = null;
  for (let g of guards) {
    if (!g.done && abs(g.ratio * worldW() - heroX) <= heroW() + 1) activeGuard = g;
  }
}

// ===== 繪圖 =====
function drawBackground() {
  for (let i = 0; i < 3; i++) image(bgImgs[i], i * bgW() - cameraX, 0, bgW() + 1, height);
}

function frameOf(n) { return floor(millis() / 100) % n; } // 每 0.1 秒換一格

function drawSprite(img, n, x, flip) {
  let f = frameOf(n);
  push();
  translate(x, groundY() - heroH());
  if (flip) { translate(heroW(), 0); scale(-1, 1); }
  image(img, 0, 0, heroW(), heroH(), f * FRAME_W, 0, FRAME_W, FRAME_H);
  pop();
}

function drawHero() {
  let sx = heroX - cameraX - heroW() / 2;
  if (walking) drawSprite(imgWalk, 6, sx, facing < 0);
  else drawSprite(imgStop, 4, sx, facing < 0);
}

function drawGuards() {
  for (let g of guards) {
    if (g.done) continue;
    drawSprite(imgGuard, 4, g.ratio * worldW() - cameraX - heroW() / 2, false);
  }
}

function drawHUD() {
  noStroke(); fill(0, 120); rect(10, 10, U() * 0.3, U() * 0.07, 10);
  fill(255); textSize(U() * 0.04); textAlign(LEFT, CENTER);
  text(`得分 ${score} / 3`, 22, 10 + U() * 0.035);
}

function drawQuestion() {
  let q = activeGuard.q, w = width * (width < height ? 0.92 : 0.7), h = height * 0.42, x = (width - w) / 2, y = height * 0.05;
  noStroke(); fill(255, 230, 80, 220); rect(x, y, w, h, 18);
  fill(40); textAlign(CENTER, TOP); textSize(U() * 0.045);
  text(q.q, x + 20, y + 16, w - 40);
  optionRects = [];
  let bw = (w - 60) / 2, bh = h * 0.22;
  for (let i = 0; i < 4; i++) {
    let bx = x + 20 + (i % 2) * (bw + 20), by = y + h * 0.36 + floor(i / 2) * (bh + 12);
    let over = mouseX > bx && mouseX < bx + bw && mouseY > by && mouseY < by + bh;
    fill(over ? 255 : 250, over ? 250 : 245, over ? 200 : 235); stroke(120, 90, 0); strokeWeight(2);
    rect(bx, by, bw, bh, 10);
    noStroke(); fill(40); textAlign(CENTER, CENTER); textSize(U() * 0.038);
    text(`${i + 1}. ${q.opts[i]}`, bx + bw / 2, by + bh / 2);
    optionRects.push([bx, by, bw, bh]);
  }
}

// ===== 作答與特效 =====
function answer(i) {
  if (!activeGuard || gameOver) return;
  let g = activeGuard, gx = g.ratio * worldW();
  g.done = true;
  if (i === g.q.ans) {
    score++; play(sndCorrect);
    let ps = [];
    for (let k = 0; k < 80; k++) {
      let a = random(TWO_PI), s = random(1, 6) * height / 600;
      ps.push({ x: 0, y: 0, vx: cos(a) * s, vy: sin(a) * s, c: color(random(150, 255), random(80, 255), random(80, 255)) });
    }
    effects.push({ type: 'fire', wx: gx, wy: groundY() - heroH() * 1.3, start: millis(), ps });
  } else {
    play(sndWrong);
    let pts = [], yy = 0;
    while (yy < groundY()) { pts.push([random(-25, 25), yy]); yy += random(30, 60); }
    pts.push([0, groundY()]);
    effects.push({ type: 'bolt', wx: gx, start: millis(), pts });
  }
  activeGuard = null;
  if (guards.every(g => g.done)) setTimeout(() => exitOpen = true, 1200); // 答完：1.2 秒後出口打開
}

function play(a) { a.currentTime = 0; a.play().catch(() => {}); }

function drawEffects() {
  effects = effects.filter(e => millis() - e.start < (e.type === 'fire' ? 1500 : 1000));
  for (let e of effects) {
    let t = millis() - e.start;
    if (e.type === 'fire') {
      let alpha = map(t, 0, 1500, 255, 0);
      noStroke();
      for (let p of e.ps) {
        p.x += p.vx; p.y += p.vy; p.vy += 0.03;
        fill(red(p.c), green(p.c), blue(p.c), alpha);
        circle(e.wx - cameraX + p.x, e.wy + p.y, height * 0.012);
      }
    } else {
      if (t < 150) { noStroke(); fill(255, 220); rect(0, 0, width, height); } // 閃白光
      stroke(255, 240, 60); strokeWeight(height * 0.008); noFill();
      beginShape(); for (let p of e.pts) vertex(e.wx - cameraX + p[0], p[1]); endShape();
    }
  }
}

function drawEnd() {
  noStroke(); fill(0, 170); rect(0, 0, width, height);
  fill(255); textAlign(CENTER, CENTER); textSize(U() * 0.08);
  text(`得分 ${score} / 3`, width / 2, height * 0.35);
  textSize(U() * 0.045);
  text(score === 3 ? '全部答對，太厲害了！' : score >= 2 ? '很棒，再挑戰一次拿滿分！' : '別灰心，再試一次！', width / 2, height * 0.47);
  let bw = U() * 0.45, bh = U() * 0.1;
  againRect = [width / 2 - bw / 2, height * 0.58, bw, bh];
  fill(255, 200, 60); rect(...againRect, 12);
  fill(40); text('再玩一次', width / 2, height * 0.58 + bh / 2);
}

// ===== 觸控按鈕 =====
function btnPos() { let r = height * 0.12; return { r, l: [r * 0.8, height - r * 0.8], rgt: [r * 2.1, height - r * 0.8] }; }

function drawTouchButtons() {
  let b = btnPos();
  noStroke(); fill(255, 110);
  circle(...b.l, b.r); circle(...b.rgt, b.r);
  fill(40); textAlign(CENTER, CENTER); textSize(b.r * 0.45);
  text('◀', ...b.l); text('▶', ...b.rgt);
}

function touchDir() {
  let b = btnPos(), pts = touches.length ? touches : (mouseIsPressed ? [{ x: mouseX, y: mouseY }] : []);
  for (let p of pts) {
    if (dist(p.x, p.y, ...b.l) < b.r / 2) return -1;
    if (dist(p.x, p.y, ...b.rgt) < b.r / 2) return 1;
  }
  return 0;
}

// ===== 滑鼠、觸控、鍵盤 =====
function pressAt(x, y) {
  if (gameOver && againRect) {
    let [ax, ay, aw, ah] = againRect;
    if (x > ax && x < ax + aw && y > ay && y < ay + ah) resetGame();
    return;
  }
  if (!activeGuard) return;
  optionRects.forEach(([bx, by, bw, bh], i) => { if (x > bx && x < bx + bw && y > by && y < by + bh) answer(i); });
}

function mousePressed() { pressAt(mouseX, mouseY); }
function touchStarted() { if (touches.length) pressAt(touches[0].x, touches[0].y); return false; }
function keyPressed() {
  if (key >= '1' && key <= '4') answer(int(key) - 1);
  if (keyCode === LEFT_ARROW || keyCode === RIGHT_ARROW) return false; // 不讓網頁捲動
}

function windowResized() {
  let r = heroX / worldW();          // 記住主角在世界的比例
  resizeCanvas(windowWidth, windowHeight);
  heroX = r * worldW();
}
```
:::
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>3D 小鎮：電玩店與書店闖關</title>
  <!-- 使用 importmap 指定本地 lib/three.module.js，不依賴外部 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
  <style>
    /* 全螢幕設定，避免捲軸與誤觸縮放 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #0b1020;
      font-family: "Microsoft JhengHei", "PingFang TC", system-ui, sans-serif;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }

    /* 3D 畫布容器 */
    #scene-wrap {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
    }

    /* 畫面變黑過場遮罩 */
    #fade-screen {
      position: fixed;
      inset: 0;
      background: #000000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
      z-index: 40;
    }
    #fade-screen.active {
      opacity: 1;
      pointer-events: auto;
    }

    /* 過關／完成橫幅（畫面上方中央） */
    #top-banner {
      position: fixed;
      top: 16px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 23, 42, 0.9);
      color: #fef08a;
      border: 2px solid #f472b6;
      border-radius: 999px;
      padding: 10px 22px;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: 0.5px;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
      z-index: 35;
      display: none;
      white-space: nowrap;
    }

    /* 互動提示文字（電腦在下方中央；手機模式在畫面上方） */
    #prompt-box {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(24, 24, 27, 0.9);
      color: #ffffff;
      border: 2px solid #facc15;
      border-radius: 14px;
      padding: 10px 20px;
      font-size: 15px;
      font-weight: 700;
      z-index: 30;
      display: none;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.4);
      white-space: nowrap;
    }

    /* p5.js 電玩店全螢幕 iframe 覆蓋層 */
    #game-overlay {
      position: fixed;
      inset: 0;
      background: #000000;
      z-index: 50;
      display: none;
    }
    #game-iframe {
      width: 100%;
      height: 100%;
      border: none;
      display: block;
    }

    /* 書店注音闖關測驗 Modal */
    #bookstore-modal {
      position: fixed;
      inset: 0;
      background: rgba(10, 15, 30, 0.82);
      z-index: 55;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }
    #bookstore-card {
      width: 100%;
      max-width: 540px;
      background: #1e293b;
      color: #f8fafc;
      border: 2px solid #38bdf8;
      border-radius: 18px;
      padding: 22px;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.55);
    }
    #bookstore-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      font-size: 14px;
      color: #7dd3fc;
      font-weight: 700;
    }
    #bookstore-question {
      font-size: 20px;
      font-weight: 700;
      line-height: 1.5;
      margin-bottom: 18px;
      color: #ffffff;
    }
    .option-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
    }
    .option-btn {
      background: #334155;
      color: #f8fafc;
      border: 2px solid #64748b;
      border-radius: 12px;
      padding: 14px 12px;
      font-size: 17px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.08s ease, background 0.15s ease, border-color 0.15s ease;
    }
    .option-btn:hover {
      background: #475569;
      border-color: #38bdf8;
    }
    .option-btn:active {
      transform: scale(0.97);
    }
    #bookstore-feedback {
      margin-top: 14px;
      min-height: 24px;
      font-size: 15px;
      font-weight: 700;
      text-align: center;
      color: #fde047;
    }

    /* 手機／觸控控制按鈕（預設隱藏，手機或窄螢幕／觸控裝置顯示） */
    #mobile-pad {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 32;
      display: none;
    }
    #dpad-area {
      position: fixed;
      left: 18px;
      bottom: 18px;
      width: 156px;
      height: 156px;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      grid-template-rows: repeat(3, 1fr);
      gap: 6px;
      pointer-events: auto;
    }
    .dpad-btn {
      background: rgba(15, 23, 42, 0.78);
      color: #ffffff;
      border: 2px solid rgba(255, 255, 255, 0.35);
      border-radius: 12px;
      font-size: 20px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      touch-action: none;
    }
    .dpad-btn.pressed {
      background: rgba(56, 189, 248, 0.9);
      color: #0f172a;
    }
    .dpad-spacer {
      pointer-events: none;
    }

    #btn-e-circle {
      position: fixed;
      right: 22px;
      bottom: 26px;
      width: 84px;
      height: 84px;
      border-radius: 50%;
      background: rgba(244, 114, 182, 0.92);
      color: #ffffff;
      border: 3px solid #fef08a;
      font-size: 26px;
      font-weight: 900;
      box-shadow: 0 8px 22px rgba(0, 0, 0, 0.45);
      pointer-events: auto;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #btn-e-circle:active {
      transform: scale(0.94);
    }

    /* 響應式：手機或 F12 行動裝置模式時，提示文字移到畫面上方並顯示虛擬按鈕 */
    @media (max-width: 900px), (hover: none) and (pointer: coarse) {
      #mobile-pad {
        display: block;
      }
      #prompt-box {
        bottom: auto;
        top: 66px;
        font-size: 14px;
        padding: 8px 16px;
      }
      #top-banner {
        top: 12px;
        font-size: 14px;
        padding: 8px 16px;
      }
    }
  </style>
</head>
<body>
  <!-- 3D 小鎮畫布 -->
  <div id="scene-wrap"></div>

  <!-- 過場黑幕 -->
  <div id="fade-screen"></div>

  <!-- 畫面上方中央：闖關完成與得分橫幅 -->
  <div id="top-banner"></div>

  <!-- 互動提示：靠近電玩店或書店門口 2 公尺內顯示 -->
  <div id="prompt-box">按 E 開門</div>

  <!-- 手機版左下方向鍵與右下圓形 E 按鈕 -->
  <div id="mobile-pad">
    <div id="dpad-area">
      <div class="dpad-spacer"></div>
      <button class="dpad-btn" data-dir="up" aria-label="向上">↑</button>
      <div class="dpad-spacer"></div>
      <button class="dpad-btn" data-dir="left" aria-label="向左">←</button>
      <div class="dpad-spacer"></div>
      <button class="dpad-btn" data-dir="right" aria-label="向右">→</button>
      <div class="dpad-spacer"></div>
      <button class="dpad-btn" data-dir="down" aria-label="向下">↓</button>
      <div class="dpad-spacer"></div>
    </div>
    <button id="btn-e-circle" type="button" aria-label="開門">E</button>
  </div>

  <!-- 電玩店 p5.js 遊戲全螢幕 iframe -->
  <div id="game-overlay">
    <iframe id="game-iframe" src="about:blank" title="電玩店 p5.js 遊戲"></iframe>
  </div>

  <!-- 書店注音符號闖關測驗視窗 -->
  <div id="bookstore-modal" role="dialog" aria-modal="true" aria-labelledby="bookstore-question">
    <div id="bookstore-card">
      <div id="bookstore-header">
        <span>📚 書店注音大挑戰</span>
        <span id="bookstore-progress">第 1 / 3 題｜得分：0</span>
      </div>
      <div id="bookstore-question">題目載入中...</div>
      <div class="option-grid" id="bookstore-options"></div>
      <div id="bookstore-feedback"></div>
    </div>
  </div>

  <script type="module">
    import * as THREE from 'three';

    // ==================== 1. 場景、相機與渲染器初始化 ====================
    const sceneWrap = document.getElementById('scene-wrap');
    const scene = new THREE.Scene();
    scene.background = new THREE.Color(0x7dd3fc);
    scene.fog = new THREE.Fog(0x7dd3fc, 38, 95);

    const camera = new THREE.PerspectiveCamera(
      60,
      window.innerWidth / window.innerHeight,
      0.1,
      200
    );

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    sceneWrap.appendChild(renderer.domElement);

    // 環境光與方向光
    const hemiLight = new THREE.HemisphereLight(0xffffff, 0x475569, 0.9);
    scene.add(hemiLight);

    const sunLight = new THREE.DirectionalLight(0xfffbeb, 0.95);
    sunLight.position.set(18, 30, 20);
    sunLight.castShadow = true;
    sunLight.shadow.mapSize.set(1024, 1024);
    scene.add(sunLight);

    // ==================== 2. 40×40 草地、十字道路與碰撞箱 ====================
    const HALF_TOWN = 19.2; // 小鎮活動邊界限制，避免走出 40×40 草地
    const colliders = [];

    function addCollider(minX, maxX, minZ, maxZ) {
      colliders.push({ minX, maxX, minZ, maxZ });
    }

    // 40×40 草地
    const grass = new THREE.Mesh(
      new THREE.PlaneGeometry(40, 40),
      new THREE.MeshStandardMaterial({ color: 0x4ade80, roughness: 0.9 })
    );
    grass.rotation.x = -Math.PI / 2;
    grass.receiveShadow = true;
    scene.add(grass);

    // 十字道路（東西向 + 南北向）
    const roadMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.85 });
    const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 5.6), roadMat);
    roadEW.rotation.x = -Math.PI / 2;
    roadEW.position.set(0, 0.02, 4);
    roadEW.receiveShadow = true;
    scene.add(roadEW);

    const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(5.6, 40), roadMat);
    roadNS.rotation.x = -Math.PI / 2;
    roadNS.position.set(0, 0.02, 0);
    roadNS.receiveShadow = true;
    scene.add(roadNS);

    // 十字道路中央白色虛線標記
    const dashMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
    for (let x = -16; x <= 16; x += 4) {
      if (Math.abs(x) < 3) continue;
      const d = new THREE.Mesh(new THREE.PlaneGeometry(1.8, 0.2), dashMat);
      d.rotation.x = -Math.PI / 2;
      d.position.set(x, 0.03, 4);
      scene.add(d);
    }
    for (let z = -16; z <= 16; z += 4) {
      if (Math.abs(z - 4) < 3) continue;
      const d = new THREE.Mesh(new THREE.PlaneGeometry(0.2, 1.8), dashMat);
      d.rotation.x = -Math.PI / 2;
      d.position.set(0, 0.03, z);
      scene.add(d);
    }

    // ==================== 3. 四棟顏色不同的房子（方塊＋四角錐屋頂） ====================
    function createColoredHouse(x, z, w, h, d, wallColor, roofColor) {
      const group = new THREE.Group();
      group.position.set(x, 0, z);

      // 屋身方塊
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(w, h, d),
        new THREE.MeshStandardMaterial({ color: wallColor })
      );
      body.position.y = h / 2;
      body.castShadow = true;
      body.receiveShadow = true;
      group.add(body);

      // 四角錐屋頂（4 邊圓錐）
      const roofHeight = 2.4;
      const roof = new THREE.Mesh(
        new THREE.ConeGeometry(Math.max(w, d) * 0.76, roofHeight, 4),
        new THREE.MeshStandardMaterial({ color: roofColor })
      );
      roof.position.y = h + roofHeight / 2;
      roof.rotation.y = Math.PI / 4;
      roof.castShadow = true;
      group.add(roof);

      // 裝飾門
      const door = new THREE.Mesh(
        new THREE.BoxGeometry(1.0, 1.9, 0.14),
        new THREE.MeshStandardMaterial({ color: 0x78350f })
      );
      door.position.set(0, 0.95, d / 2 + 0.05);
      group.add(door);

      scene.add(group);
      addCollider(x - w / 2 - 0.25, x + w / 2 + 0.25, z - d / 2 - 0.25, z + d / 2 + 0.25);
    }

    // 4 棟顏色不同的房子
    createColoredHouse(-12, -7, 4.8, 3.6, 4.6, 0xfef08a, 0xea580c);
    createColoredHouse(12, -7, 4.8, 4.2, 4.6, 0xbae6fd, 0x2563eb);
    createColoredHouse(-12, 11.5, 4.8, 3.4, 4.6, 0xfbcfe8, 0xdb2777);
    createColoredHouse(12, 11.5, 5.0, 3.8, 4.6, 0xd8b4fe, 0x7c3aed);

    // ==================== 4. 深紫色電玩店（霓虹粉紅字招牌 + 可旋轉門） ====================
    const ARCADE_X = -3.8;
    const ARCADE_Z = -6.5;
    const ARCADE_W = 6.6;
    const ARCADE_H = 4.6;
    const ARCADE_D = 5.4;

    // 製作「GAME 電玩店」霓虹粉紅字 CanvasTexture
    function makeArcadeSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 140;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#190b33';
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = '#ff4fd8';
      ctx.lineWidth = 8;
      ctx.strokeRect(6, 6, canvas.width - 12, canvas.height - 12);

      ctx.fillStyle = '#ff4fd8';
      ctx.shadowColor = '#ff4fd8';
      ctx.shadowBlur = 18;
      ctx.font = 'bold 58px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('GAME 電玩店', canvas.width / 2, canvas.height / 2 + 2);

      const tex = new THREE.CanvasTexture(canvas);
      tex.needsUpdate = true;
      return tex;
    }

    const arcadeGroup = new THREE.Group();
    arcadeGroup.position.set(ARCADE_X, 0, ARCADE_Z);

    // 深紫色主體建築
    const arcadeBody = new THREE.Mesh(
      new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
      new THREE.MeshStandardMaterial({ color: 0x3b0764 })
    );
    arcadeBody.position.y = ARCADE_H / 2;
    arcadeBody.castShadow = true;
    arcadeBody.receiveShadow = true;
    arcadeGroup.add(arcadeBody);

    // 屋頂招牌底座與霓虹粉紅字招牌
    const signFrame = new THREE.Mesh(
      new THREE.BoxGeometry(4.8, 1.35, 0.35),
      new THREE.MeshStandardMaterial({ color: 0x1e1b4b })
    );
    signFrame.position.set(0, ARCADE_H + 0.85, ARCADE_D / 2 - 0.6);
    signFrame.castShadow = true;
    arcadeGroup.add(signFrame);

    const signPlane = new THREE.Mesh(
      new THREE.PlaneGeometry(4.6, 1.2),
      new THREE.MeshBasicMaterial({ map: makeArcadeSignTexture() })
    );
    signPlane.position.set(0, ARCADE_H + 0.85, ARCADE_D / 2 - 0.41);
    arcadeGroup.add(signPlane);

    // 門框內側深色空間
    const arcadeDoorInner = new THREE.Mesh(
      new THREE.PlaneGeometry(1.6, 2.4),
      new THREE.MeshBasicMaterial({ color: 0x090514 })
    );
    arcadeDoorInner.position.set(0, 1.2, ARCADE_D / 2 + 0.02);
    arcadeGroup.add(arcadeDoorInner);

    // 電玩店門樞紐（放在門左側邊緣，繞 Y 軸轉開）
    const arcadeDoorPivot = new THREE.Group();
    arcadeDoorPivot.position.set(-0.8, 0, ARCADE_D / 2 + 0.06);

    const arcadeDoorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(1.6, 2.4, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xec4899 })
    );
    arcadeDoorPanel.position.set(0.8, 1.2, 0);
    arcadeDoorPanel.castShadow = true;
    arcadeDoorPivot.add(arcadeDoorPanel);

    arcadeGroup.add(arcadeDoorPivot);
    scene.add(arcadeGroup);

    // 電玩店碰撞箱（拆成左右兩側與後方，門前保留通道方便走進門裡）
    const halfW = ARCADE_W / 2;
    const halfD = ARCADE_D / 2;
    addCollider(ARCADE_X - halfW - 0.2, ARCADE_X - 0.85, ARCADE_Z - halfD - 0.2, ARCADE_Z + halfD + 0.2);
    addCollider(ARCADE_X + 0.85, ARCADE_X + halfW + 0.2, ARCADE_Z - halfD - 0.2, ARCADE_Z + halfD + 0.2);
    addCollider(ARCADE_X - 0.85, ARCADE_X + 0.85, ARCADE_Z - halfD - 0.2, ARCADE_Z + 0.6);

    // ==================== 5. 電玩店旁邊的「書店」（注音闖關 + 可旋轉門） ====================
    const BOOKSTORE_X = 3.8;
    const BOOKSTORE_Z = -6.5;
    const BOOKSTORE_W = 6.2;
    const BOOKSTORE_H = 4.2;
    const BOOKSTORE_D = 5.2;

    function makeBookstoreSignTexture() {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 140;
      const ctx = canvas.getContext('2d');

      ctx.fillStyle = '#0f2942';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.strokeStyle = '#fde047';
      ctx.lineWidth = 8;
      ctx.strokeRect(6, 6, canvas.width - 12, canvas.height - 12);

      ctx.fillStyle = '#fef08a';
      ctx.font = 'bold 54px "Microsoft JhengHei", sans-serif';
      ctx.textAlign = 'center';
      ctx.textBaseline = 'middle';
      ctx.fillText('BOOK 書店', canvas.width / 2, canvas.height / 2 + 2);

      const tex = new THREE.CanvasTexture(canvas);
      tex.needsUpdate = true;
      return tex;
    }

    const bookstoreGroup = new THREE.Group();
    bookstoreGroup.position.set(BOOKSTORE_X, 0, BOOKSTORE_Z);

    const bookstoreBody = new THREE.Mesh(
      new THREE.BoxGeometry(BOOKSTORE_W, BOOKSTORE_H, BOOKSTORE_D),
      new THREE.MeshStandardMaterial({ color: 0x0369a1 })
    );
    bookstoreBody.position.y = BOOKSTORE_H / 2;
    bookstoreBody.castShadow = true;
    bookstoreBody.receiveShadow = true;
    bookstoreGroup.add(bookstoreBody);

    const bookstoreRoof = new THREE.Mesh(
      new THREE.ConeGeometry(Math.max(BOOKSTORE_W, BOOKSTORE_D) * 0.72, 2.0, 4),
      new THREE.MeshStandardMaterial({ color: 0xd97706 })
    );
    bookstoreRoof.position.y = BOOKSTORE_H + 1.0;
    bookstoreRoof.rotation.y = Math.PI / 4;
    bookstoreRoof.castShadow = true;
    bookstoreGroup.add(bookstoreRoof);

    const bookstoreSign = new THREE.Mesh(
      new THREE.PlaneGeometry(4.2, 1.1),
      new THREE.MeshBasicMaterial({ map: makeBookstoreSignTexture() })
    );
    bookstoreSign.position.set(0, BOOKSTORE_H - 0.65, BOOKSTORE_D / 2 + 0.08);
    bookstoreGroup.add(bookstoreSign);

    const bookstoreDoorInner = new THREE.Mesh(
      new THREE.PlaneGeometry(1.5, 2.3),
      new THREE.MeshBasicMaterial({ color: 0x082f49 })
    );
    bookstoreDoorInner.position.set(0, 1.15, BOOKSTORE_D / 2 + 0.02);
    bookstoreGroup.add(bookstoreDoorInner);

    const bookstoreDoorPivot = new THREE.Group();
    bookstoreDoorPivot.position.set(-0.75, 0, BOOKSTORE_D / 2 + 0.06);

    const bookstoreDoorPanel = new THREE.Mesh(
      new THREE.BoxGeometry(1.5, 2.3, 0.14),
      new THREE.MeshStandardMaterial({ color: 0xf59e0b })
    );
    bookstoreDoorPanel.position.set(0.75, 1.15, 0);
    bookstoreDoorPanel.castShadow = true;
    bookstoreDoorPivot.add(bookstoreDoorPanel);

    bookstoreGroup.add(bookstoreDoorPivot);
    scene.add(bookstoreGroup);

    const bHalfW = BOOKSTORE_W / 2;
    const bHalfD = BOOKSTORE_D / 2;
    addCollider(BOOKSTORE_X - bHalfW - 0.2, BOOKSTORE_X - 0.8, BOOKSTORE_Z - bHalfD - 0.2, BOOKSTORE_Z + bHalfD + 0.2);
    addCollider(BOOKSTORE_X + 0.8, BOOKSTORE_X + bHalfW + 0.2, BOOKSTORE_Z - bHalfD - 0.2, BOOKSTORE_Z + bHalfD + 0.2);
    addCollider(BOOKSTORE_X - 0.8, BOOKSTORE_X + 0.8, BOOKSTORE_Z - bHalfD - 0.2, BOOKSTORE_Z + 0.6);

    // ==================== 6. 8 棵樹（內建幾何組合） ====================
    function createTree(x, z) {
      const tree = new THREE.Group();
      tree.position.set(x, 0, z);

      // 樹幹圓柱
      const trunk = new THREE.Mesh(
        new THREE.CylinderGeometry(0.25, 0.35, 1.7, 10),
        new THREE.MeshStandardMaterial({ color: 0x78350f })
      );
      trunk.position.y = 0.85;
      trunk.castShadow = true;
      tree.add(trunk);

      // 樹冠圓錐
      const crown = new THREE.Mesh(
        new THREE.ConeGeometry(1.35, 2.9, 10),
        new THREE.MeshStandardMaterial({ color: 0x15803d })
      );
      crown.position.y = 2.75;
      crown.castShadow = true;
      tree.add(crown);

      scene.add(tree);
      addCollider(x - 0.45, x + 0.45, z - 0.45, z + 0.45);
    }

    const treeCoords = [
      [-16, -1], [-16, 8.5], [16, -1], [16, 8.5],
      [-6.5, 11], [6.5, 11], [-6.5, -14], [6.5, -14]
    ];
    treeCoords.forEach(([x, z]) => createTree(x, z));

    // ==================== 7. 主角（方塊身體、球形頭、圓柱手腳、紅帽子）＋朋友＋小雞 ====================
    function createCharacterRig({ bodyColor, headColor, limbColor, hatColor, scale = 1 }) {
      const root = new THREE.Group();
      root.scale.setScalar(scale);

      const avatar = new THREE.Group(); // 放跳躍與舉手動畫用
      root.add(avatar);

      // 方塊身體
      const body = new THREE.Mesh(
        new THREE.BoxGeometry(0.68, 0.88, 0.38),
        new THREE.MeshStandardMaterial({ color: bodyColor })
      );
      body.position.y = 1.24;
      body.castShadow = true;
      avatar.add(body);

      // 球形頭
      const head = new THREE.Mesh(
        new THREE.SphereGeometry(0.34, 16, 16),
        new THREE.MeshStandardMaterial({ color: headColor })
      );
      head.position.y = 2.02;
      head.castShadow = true;
      avatar.add(head);

      // 紅色帽子（主角戴紅帽；同伴可傳入不同顏色或 null）
      if (hatColor) {
        const hatCrown = new THREE.Mesh(
          new THREE.CylinderGeometry(0.28, 0.34, 0.24, 16),
          new THREE.MeshStandardMaterial({ color: hatColor })
        );
        hatCrown.position.y = 2.34;
        hatCrown.castShadow = true;
        avatar.add(hatCrown);

        const hatBrim = new THREE.Mesh(
          new THREE.CylinderGeometry(0.44, 0.44, 0.06, 16),
          new THREE.MeshStandardMaterial({ color: hatColor })
        );
        hatBrim.position.set(0, 2.24, 0.06);
        avatar.add(hatBrim);
      }

      // 圓柱左、右手（樞紐設在肩膀，方便擺動與舉手）
      const leftArmPivot = new THREE.Group();
      leftArmPivot.position.set(-0.46, 1.62, 0);
      const leftArmMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.11, 0.11, 0.68, 12),
        new THREE.MeshStandardMaterial({ color: limbColor })
      );
      leftArmMesh.position.y = -0.3;
      leftArmMesh.castShadow = true;
      leftArmPivot.add(leftArmMesh);
      avatar.add(leftArmPivot);

      const rightArmPivot = new THREE.Group();
      rightArmPivot.position.set(0.46, 1.62, 0);
      const rightArmMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.11, 0.11, 0.68, 12),
        new THREE.MeshStandardMaterial({ color: limbColor })
      );
      rightArmMesh.position.y = -0.3;
      rightArmMesh.castShadow = true;
      rightArmPivot.add(rightArmMesh);
      avatar.add(rightArmPivot);

      // 圓柱左、右腳（樞紐設在髖部）
      const leftLegPivot = new THREE.Group();
      leftLegPivot.position.set(-0.19, 0.8, 0);
      const leftLegMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.13, 0.13, 0.78, 12),
        new THREE.MeshStandardMaterial({ color: 0x1e293b })
      );
      leftLegMesh.position.y = -0.39;
      leftLegMesh.castShadow = true;
      leftLegPivot.add(leftLegMesh);
      avatar.add(leftLegPivot);

      const rightLegPivot = new THREE.Group();
      rightLegPivot.position.set(0.19, 0.8, 0);
      const rightLegMesh = new THREE.Mesh(
        new THREE.CylinderGeometry(0.13, 0.13, 0.78, 12),
        new THREE.MeshStandardMaterial({ color: 0x1e293b })
      );
      rightLegMesh.position.y = -0.39;
      rightLegMesh.castShadow = true;
      rightLegPivot.add(rightLegMesh);
      avatar.add(rightLegPivot);

      return { root, avatar, leftArmPivot, rightArmPivot, leftLegPivot, rightLegPivot };
    }

    // 主角：方塊身體、球形頭、圓柱手腳、紅色帽子
    const heroRig = createCharacterRig({
      bodyColor: 0x3b82f6,
      headColor: 0xfed7aa,
      limbColor: 0xfed7aa,
      hatColor: 0xef4444,
      scale: 1,
    });
    const hero = heroRig.root;
    hero.position.set(0, 0, 7.2);
    scene.add(hero);

    // 朋友：跟在主角旁邊
    const friendRig = createCharacterRig({
      bodyColor: 0xf97316,
      headColor: 0xffedd5,
      limbColor: 0xffedd5,
      hatColor: null,
      scale: 0.9,
    });
    const friend = friendRig.root;
    friend.position.set(-1.25, 0, 8.1);
    scene.add(friend);

    // 小雞：內建球體與圓錐組合，跟在主角旁邊
    const chick = new THREE.Group();
    chick.position.set(1.2, 0, 8.0);

    const chickMat = new THREE.MeshStandardMaterial({ color: 0xfacc15 });
    const chickBody = new THREE.Mesh(new THREE.SphereGeometry(0.32, 14, 14), chickMat);
    chickBody.position.y = 0.34;
    chickBody.castShadow = true;
    chick.add(chickBody);

    const chickHead = new THREE.Mesh(new THREE.SphereGeometry(0.23, 14, 14), chickMat);
    chickHead.position.set(0, 0.7, 0.1);
    chickHead.castShadow = true;
    chick.add(chickHead);

    const chickBeak = new THREE.Mesh(
      new THREE.ConeGeometry(0.07, 0.16, 8),
      new THREE.MeshStandardMaterial({ color: 0xf97316 })
    );
    chickBeak.rotation.x = Math.PI / 2;
    chickBeak.position.set(0, 0.68, 0.34);
    chick.add(chickBeak);

    const chickWingL = new THREE.Mesh(new THREE.BoxGeometry(0.07, 0.18, 0.2), chickMat);
    chickWingL.position.set(-0.33, 0.38, 0);
    chick.add(chickWingL);

    const chickWingR = new THREE.Mesh(new THREE.BoxGeometry(0.07, 0.18, 0.2), chickMat);
    chickWingR.position.set(0.33, 0.38, 0);
    chick.add(chickWingR);

    scene.add(chick);

    // ==================== 8. 控制狀態、門動畫與闖關流程 ====================
    const inputState = { up: false, down: false, left: false, right: false };

    // 門與流程狀態
    let arcadeDoorOpen = false;
    let arcadeDoorAngle = 0;
    let bookstoreDoorOpen = false;
    let bookstoreDoorAngle = 0;

    let mode = 'TOWN'; // 'TOWN' | 'ENTERING_ARCADE' | 'IN_ARCADE' | 'EXITING_ARCADE' | 'ENTERING_BOOKSTORE' | 'IN_BOOKSTORE' | 'EXITING_BOOKSTORE'
    let celebrateTimer = 0; // 破關後跳一下並舉起雙手的計時（秒）
    let walkPhase = 0;
    let companionPhase = 0;

    const fadeScreen = document.getElementById('fade-screen');
    const topBanner = document.getElementById('top-banner');
    const promptBox = document.getElementById('prompt-box');
    const gameOverlay = document.getElementById('game-overlay');
    const gameIframe = document.getElementById('game-iframe');
    const btnECircle = document.getElementById('btn-e-circle');

    function showBanner(text) {
      topBanner.textContent = text;
      topBanner.style.display = 'block';
    }

    // 取得目前靠近哪一個門（2 公尺內）
    function getNearbyDoor() {
      const arcadeDoorX = ARCADE_X;
      const arcadeDoorZ = ARCADE_Z + halfD;
      const distArcade = Math.hypot(hero.position.x - arcadeDoorX, hero.position.z - arcadeDoorZ);
      if (distArcade <= 2.0) return 'ARCADE';

      const bookDoorX = BOOKSTORE_X;
      const bookDoorZ = BOOKSTORE_Z + bHalfD;
      const distBook = Math.hypot(hero.position.x - bookDoorX, hero.position.z - bookDoorZ);
      if (distBook <= 2.0) return 'BOOKSTORE';

      return null;
    }

    // 按下 E 觸發開門與進店
    function handlePressE() {
      if (mode !== 'TOWN') return;
      const near = getNearbyDoor();
      if (near === 'ARCADE' && !arcadeDoorOpen) {
        arcadeDoorOpen = true;
        mode = 'ENTERING_ARCADE';
        promptBox.style.display = 'none';
      } else if (near === 'BOOKSTORE' && !bookstoreDoorOpen) {
        bookstoreDoorOpen = true;
        mode = 'ENTERING_BOOKSTORE';
        promptBox.style.display = 'none';
      }
    }

    // 進入電玩店：顯示 game/index.html 並讓 iframe 取得鍵盤焦點
    function openArcadeGame() {
      mode = 'IN_ARCADE';
      fadeScreen.classList.add('active');
      gameOverlay.style.display = 'block';
      gameIframe.src = './game/index.html';

      setTimeout(() => {
        fadeScreen.classList.remove('active');
        try {
          gameIframe.contentWindow.focus();
        } catch (e) {}
        gameIframe.focus();
      }, 220);
    }

    gameIframe.addEventListener('load', () => {
      if (mode === 'IN_ARCADE') {
        try {
          gameIframe.contentWindow.focus();
        } catch (e) {}
        gameIframe.focus();
      }
    });

    // 收到 p5.js 遊戲破關訊息 { type: "game-cleared", score }
    window.addEventListener('message', (event) => {
      if (!event.data || typeof event.data !== 'object') return;
      if (event.data.type === 'game-cleared' && mode === 'IN_ARCADE') {
        const clearedScore = event.data.score ?? 0;
        gameOverlay.style.display = 'none';
        gameIframe.src = 'about:blank';

        // 主角放在電玩店門口內側，準備往外跑、跳一下舉起雙手
        hero.position.set(ARCADE_X, 0, ARCADE_Z + halfD - 0.1);
        hero.rotation.y = 0;
        friend.position.set(ARCADE_X - 1.1, 0, ARCADE_Z + halfD - 0.7);
        chick.position.set(ARCADE_X + 1.0, 0, ARCADE_Z + halfD - 0.6);

        arcadeDoorOpen = true;
        celebrateTimer = 1.1;
        mode = 'EXITING_ARCADE';
        showBanner(`闖關完成！得分 ${clearedScore} / 3`);
      }
    });

    // ==================== 9. 書店注音符號題庫（隨機出 3 題） ====================
    const ZHUYIN_BANK = [
      { q: '第 15 個注音符號是什麼？', opts: ['ㄈ', 'ㄉ', 'ㄊ', 'ㄋ'], ans: 1 },
      { q: '注音符號共有幾個？', opts: ['35 個', '36 個', '37 個', '38 個'], ans: 2 },
      { q: '第 1 個注音符號是什麼？', opts: ['ㄆ', 'ㄅ', 'ㄇ', 'ㄈ'], ans: 1 },
      { q: '最後一個（第 37 個）注音符號是什麼？', opts: ['ㄩ', 'ㄦ', 'ㄡ', 'ㄙ'], ans: 1 },
      { q: '「ㄍ、ㄎ、ㄏ」後面緊接著哪三個注音符號？', opts: ['ㄐ、ㄑ、ㄒ', 'ㄓ、ㄔ、ㄕ', 'ㄗ、ㄘ、ㄙ', 'ㄅ、ㄆ、ㄇ'], ans: 0 },
      { q: '「ㄧ、ㄨ、ㄩ」在注音符號中通常稱作什麼？', opts: ['聲母', '結合韻母', '捲舌音', '輕聲'], ans: 1 },
      { q: '「ㄓ、ㄔ、ㄕ、ㄖ」是哪一類注音符號？', opts: ['捲舌聲母', '鼻音韻母', '介音', '國音符號'], ans: 0 },
    ];

    const bookstoreModal = document.getElementById('bookstore-modal');
    const bookstoreProgress = document.getElementById('bookstore-progress');
    const bookstoreQuestion = document.getElementById('bookstore-question');
    const bookstoreOptions = document.getElementById('bookstore-options');
    const bookstoreFeedback = document.getElementById('bookstore-feedback');

    let bookQuizList = [];
    let bookQuizIdx = 0;
    let bookScore = 0;
    let bookAnsweringLock = false;

    function startBookstoreQuiz() {
      mode = 'IN_BOOKSTORE';
      const pool = [...ZHUYIN_BANK];
      for (let i = pool.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [pool[i], pool[j]] = [pool[j], pool[i]];
      }
      bookQuizList = pool.slice(0, 3);
      bookQuizIdx = 0;
      bookScore = 0;
      bookAnsweringLock = false;
      bookstoreFeedback.textContent = '';

      fadeScreen.classList.add('active');
      setTimeout(() => {
        fadeScreen.classList.remove('active');
        bookstoreModal.style.display = 'flex';
        renderBookQuestion();
      }, 200);
    }

    function renderBookQuestion() {
      const item = bookQuizList[bookQuizIdx];
      bookstoreProgress.textContent = `第 ${bookQuizIdx + 1} / 3 題｜得分：${bookScore}`;
      bookstoreQuestion.textContent = item.q;
      bookstoreOptions.innerHTML = '';

      item.opts.forEach((optText, idx) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'option-btn';
        btn.textContent = optText;
        btn.addEventListener('click', () => submitBookAnswer(idx));
        bookstoreOptions.appendChild(btn);
      });
    }

    function submitBookAnswer(choiceIdx) {
      if (bookAnsweringLock) return;
      bookAnsweringLock = true;

      const item = bookQuizList[bookQuizIdx];
      if (choiceIdx === item.ans) {
        bookScore += 1;
        bookstoreFeedback.textContent = '答對了！';
      } else {
        bookstoreFeedback.textContent = `答錯了，正確答案是「${item.opts[item.ans]}」`;
      }
      bookstoreProgress.textContent = `第 ${bookQuizIdx + 1} / 3 題｜得分：${bookScore}`;

      setTimeout(() => {
        bookstoreFeedback.textContent = '';
        bookQuizIdx += 1;
        if (bookQuizIdx < 3) {
          bookAnsweringLock = false;
          renderBookQuestion();
        } else {
          // 3 題作答完畢：主角、朋友與小雞一起出書店並顯示得分
          bookstoreModal.style.display = 'none';
          hero.position.set(BOOKSTORE_X, 0, BOOKSTORE_Z + bHalfD - 0.1);
          hero.rotation.y = 0;
          friend.position.set(BOOKSTORE_X - 1.1, 0, BOOKSTORE_Z + bHalfD - 0.7);
          chick.position.set(BOOKSTORE_X + 1.0, 0, BOOKSTORE_Z + bHalfD - 0.6);

          bookstoreDoorOpen = true;
          celebrateTimer = 1.0;
          mode = 'EXITING_BOOKSTORE';
          showBanner(`書店注音闖關完成！得分 ${bookScore} / 3`);
        }
      }, 750);
    }

    // ==================== 10. 鍵盤與手機觸控輸入 ====================
    window.addEventListener('keydown', (e) => {
      if (mode === 'IN_ARCADE' || mode === 'IN_BOOKSTORE') return;
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') inputState.up = true;
      if (k === 'arrowdown' || k === 's') inputState.down = true;
      if (k === 'arrowleft' || k === 'a') inputState.left = true;
      if (k === 'arrowright' || k === 'd') inputState.right = true;
      if (k === 'e') {
        e.preventDefault();
        handlePressE();
      }
    });

    window.addEventListener('keyup', (e) => {
      const k = e.key.toLowerCase();
      if (k === 'arrowup' || k === 'w') inputState.up = false;
      if (k === 'arrowdown' || k === 's') inputState.down = false;
      if (k === 'arrowleft' || k === 'a') inputState.left = false;
      if (k === 'arrowright' || k === 'd') inputState.right = false;
    });

    document.querySelectorAll('.dpad-btn').forEach((btn) => {
      const dir = btn.dataset.dir;
      const onDown = (e) => {
        e.preventDefault();
        inputState[dir] = true;
        btn.classList.add('pressed');
      };
      const onUp = (e) => {
        e.preventDefault();
        inputState[dir] = false;
        btn.classList.remove('pressed');
      };
      btn.addEventListener('pointerdown', onDown);
      btn.addEventListener('pointerup', onUp);
      btn.addEventListener('pointerleave', onUp);
      btn.addEventListener('pointercancel', onUp);
    });

    btnECircle.addEventListener('click', (e) => {
      e.preventDefault();
      handlePressE();
    });

    // ==================== 11. 碰撞檢查與角色動畫 ====================
    function canHeroStandAt(nx, nz) {
      const radius = 0.45;
      if (Math.abs(nx) > HALF_TOWN || Math.abs(nz) > HALF_TOWN) return false;
      for (const box of colliders) {
        if (
          nx + radius > box.minX &&
          nx - radius < box.maxX &&
          nz + radius > box.minZ &&
          nz - radius < box.maxZ
        ) {
          return false;
        }
      }
      return true;
    }

    function updateHumanoidPose(rig, isMoving, dt, phase, celebrating) {
      if (celebrating) {
        // 破關慶祝：舉起雙手並跳一下
        rig.leftArmPivot.rotation.x = -2.75;
        rig.rightArmPivot.rotation.x = -2.75;
        rig.leftLegPivot.rotation.x = 0;
        rig.rightLegPivot.rotation.x = 0;
        rig.avatar.position.y = Math.abs(Math.sin(celebrateTimer * Math.PI * 2.2)) * 0.75;
      } else {
        rig.avatar.position.y *= 0.75;
        if (isMoving) {
          const swing = Math.sin(phase) * 0.65;
          rig.leftArmPivot.rotation.x = swing;
          rig.rightArmPivot.rotation.x = -swing;
          rig.leftLegPivot.rotation.x = -swing;
          rig.rightLegPivot.rotation.x = swing;
        } else {
          rig.leftArmPivot.rotation.x *= 0.8;
          rig.rightArmPivot.rotation.x *= 0.8;
          rig.leftLegPivot.rotation.x *= 0.8;
          rig.rightLegPivot.rotation.x *= 0.8;
        }
      }
    }

    function updateCompanionsFollow(dt, leaderMoving, celebrating) {
      const sinY = Math.sin(hero.rotation.y);
      const cosY = Math.cos(hero.rotation.y);
      const offsetToWorld = (lx, lz) => ({
        x: hero.position.x + lx * cosY + lz * sinY,
        z: hero.position.z - lx * sinY + lz * cosY,
      });

      // 朋友跟隨在主角左後方
      const fTarget = offsetToWorld(-1.25, -1.0);
      const fDx = fTarget.x - friend.position.x;
      const fDz = fTarget.z - friend.position.z;
      const fDist = Math.hypot(fDx, fDz);
      friend.position.x += fDx * Math.min(dt * 6, 1);
      friend.position.z += fDz * Math.min(dt * 6, 1);
      if (fDist > 0.05) {
        friend.rotation.y = Math.atan2(fDx, fDz);
      } else {
        friend.rotation.y = hero.rotation.y;
      }

      // 小雞跟隨在主角右後方
      const cTarget = offsetToWorld(1.15, -0.9);
      const cDx = cTarget.x - chick.position.x;
      const cDz = cTarget.z - chick.position.z;
      const cDist = Math.hypot(cDx, cDz);
      chick.position.x += cDx * Math.min(dt * 7.5, 1);
      chick.position.z += cDz * Math.min(dt * 7.5, 1);
      if (cDist > 0.05) {
        chick.rotation.y = Math.atan2(cDx, cDz);
      } else {
        chick.rotation.y = hero.rotation.y;
      }

      companionPhase += dt * 13;
      const fMoving = fDist > 0.12 || leaderMoving;
      updateHumanoidPose(friendRig, fMoving, dt, companionPhase, celebrating);

      const cMoving = cDist > 0.1 || leaderMoving;
      if (celebrating) {
        chick.position.y = Math.abs(Math.sin(celebrateTimer * Math.PI * 2.5)) * 0.55;
        chickWingL.rotation.z = 0.85;
        chickWingR.rotation.z = -0.85;
      } else if (cMoving) {
        chick.position.y = Math.abs(Math.sin(companionPhase * 1.2)) * 0.16;
        chickWingL.rotation.z = Math.sin(companionPhase * 1.5) * 0.5;
        chickWingR.rotation.z = -Math.sin(companionPhase * 1.5) * 0.5;
      } else {
        chick.position.y *= 0.8;
        chickWingL.rotation.z *= 0.8;
        chickWingR.rotation.z *= 0.8;
      }
    }

    // ==================== 12. 主渲染迴圈 ====================
    let prevTime = performance.now();

    function animate(now) {
      requestAnimationFrame(animate);
      const dt = Math.min((now - prevTime) / 1000, 0.05);
      prevTime = now;

      // 平滑旋轉電玩店與書店的門
      const targetArcadeAngle = arcadeDoorOpen ? -Math.PI * 0.58 : 0;
      arcadeDoorAngle += (targetArcadeAngle - arcadeDoorAngle) * Math.min(dt * 7, 1);
      arcadeDoorPivot.rotation.y = arcadeDoorAngle;

      const targetBookAngle = bookstoreDoorOpen ? -Math.PI * 0.58 : 0;
      bookstoreDoorAngle += (targetBookAngle - bookstoreDoorAngle) * Math.min(dt * 7, 1);
      bookstoreDoorPivot.rotation.y = bookstoreDoorAngle;

      if (celebrateTimer > 0) {
        celebrateTimer = Math.max(0, celebrateTimer - dt);
      }

      if (mode !== 'IN_ARCADE' && mode !== 'IN_BOOKSTORE') {
        let isMoving = false;
        const celebrating = celebrateTimer > 0;

        if (mode === 'ENTERING_ARCADE') {
          // 門開到一定角度後，主角自動走進電玩店門裡
          if (Math.abs(arcadeDoorAngle) > 0.65) {
            hero.position.x += (ARCADE_X - hero.position.x) * Math.min(dt * 10, 1);
            hero.position.z -= 4.2 * dt;
            hero.rotation.y = Math.PI;
            isMoving = true;
            walkPhase += dt * 12;
            if (hero.position.z <= ARCADE_Z + halfD - 0.1) {
              openArcadeGame();
            }
          }
        } else if (mode === 'EXITING_ARCADE') {
          // 從電玩店門往外跑，跑出門檻後關門並恢復自由走動
          hero.position.z += 5.2 * dt;
          hero.rotation.y = 0;
          isMoving = true;
          walkPhase += dt * 14;
          if (hero.position.z >= ARCADE_Z + halfD + 2.1) {
            arcadeDoorOpen = false;
            mode = 'TOWN';
          }
        } else if (mode === 'ENTERING_BOOKSTORE') {
          if (Math.abs(bookstoreDoorAngle) > 0.65) {
            hero.position.x += (BOOKSTORE_X - hero.position.x) * Math.min(dt * 10, 1);
            hero.position.z -= 4.2 * dt;
            hero.rotation.y = Math.PI;
            isMoving = true;
            walkPhase += dt * 12;
            if (hero.position.z <= BOOKSTORE_Z + bHalfD - 0.1) {
              startBookstoreQuiz();
            }
          }
        } else if (mode === 'EXITING_BOOKSTORE') {
          // 闖關完畢主角與同伴一起出書店，跑出門後關門並恢復走動
          hero.position.z += 5.2 * dt;
          hero.rotation.y = 0;
          isMoving = true;
          walkPhase += dt * 14;
          if (hero.position.z >= BOOKSTORE_Z + bHalfD + 2.1) {
            bookstoreDoorOpen = false;
            mode = 'TOWN';
          }
        } else if (mode === 'TOWN') {
          let vx = 0;
          let vz = 0;
          if (inputState.up) vz -= 1;
          if (inputState.down) vz += 1;
          if (inputState.left) vx -= 1;
          if (inputState.right) vx += 1;

          isMoving = vx !== 0 || vz !== 0;
          if (isMoving) {
            const len = Math.hypot(vx, vz);
            vx /= len;
            vz /= len;
            const speed = 6.5;
            const nextX = hero.position.x + vx * speed * dt;
            const nextZ = hero.position.z + vz * speed * dt;

            // 碰到房子或邊界會停住
            if (canHeroStandAt(nextX, hero.position.z)) hero.position.x = nextX;
            if (canHeroStandAt(hero.position.x, nextZ)) hero.position.z = nextZ;

            hero.rotation.y = Math.atan2(vx, vz);
            walkPhase += dt * 11;
          }

          // 門口 2 公尺內提示「按 E 開門」
          const nearDoor = getNearbyDoor();
          if (nearDoor === 'ARCADE' && !arcadeDoorOpen) {
            promptBox.textContent = '按 E 開門（GAME 電玩店）';
            promptBox.style.display = 'block';
          } else if (nearDoor === 'BOOKSTORE' && !bookstoreDoorOpen) {
            promptBox.textContent = '按 E 開門（BOOK 書店）';
            promptBox.style.display = 'block';
          } else {
            promptBox.style.display = 'none';
          }
        }

        updateHumanoidPose(heroRig, isMoving, dt, walkPhase, celebrating);
        updateCompanionsFollow(dt, isMoving, celebrating);

        // 相機在主角後上方平滑跟隨
        const camTarget = new THREE.Vector3(
          hero.position.x,
          hero.position.y + 6.8,
          hero.position.z + 10.5
        );
        camera.position.lerp(camTarget, Math.min(dt * 6.5, 1));
        camera.lookAt(hero.position.x, hero.position.y + 1.5, hero.position.z);
      }

      renderer.render(scene, camera);
    }

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    requestAnimationFrame(animate);
  </script>
</body>
</html>
```
:::
::::

![貼圖_2]()

---


## 作業檢核清單

> 完成 2 / 8 項（打包時間：2026/12/17 15:38:10）

- [x] 有詢問 AI 的筆記紀錄（2 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [ ] 反思三題都寫了（0 / 3）
- [ ] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [ ] 程式每一段都有中文註解　*自行勾選*
- [ ] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [ ] 繳交資料夾已上傳到學校作業區　*自行勾選*
