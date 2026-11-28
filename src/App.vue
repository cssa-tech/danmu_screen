<!-- <script setup>
import { onMounted, ref, onUnmounted } from 'vue';
const danmuList = ref([]); // 存储弹幕数据
let watcher = null; // 将 watcher 定义在函数外部以便管理

// 随机分配动画类型和颜色
function getRandomAnimationClass() {
  const animations = ['slide-left', 'fade-center'];
  return animations[Math.floor(Math.random() * animations.length)];
}

function getRandomColor() {
  const colors = [
    '#000B58', '#003161', '#006A67', '#FFF4B7',
    '#FCF596', '#FBD288', '#FF9C73', '#FF4545'
  ];
  return colors[Math.floor(Math.random() * colors.length)];
}

// 动态加载 CloudBase SDK
function loadCloudBaseSDK() {
  return new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = "https://imgcache.qq.com/qcloud/cloudbase-js-sdk/1.5.0/cloudbase.full.js";
    script.onload = () => resolve(window.cloudbase);
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

// 在组件销毁时关闭数据库监听
onUnmounted(() => {
  if (watcher) {
    watcher.close();
  }
});

// 初始化数据库监听
async function initDatabaseListener() {
  const cloudbase = await loadCloudBaseSDK(); // 等待 CloudBase SDK 加载完成

  if (!cloudbase) {
    console.error("Cloud SDK 未正确加载");
    return;
  }

  // 初始化 cloudbase 实例
  const app = cloudbase.init({
    env: 'danmu-6g41i88te98a9ba0' // 替换为你的云开发环境 ID
  });

  // 执行匿名登录
  await app.auth().anonymousAuthProvider().signIn();

  // 获取数据库引用
  const db = app.database();
  const danmuCollection = db.collection('danmu_2'); // 替换为你的弹幕集合名称

  // 实时监听集合变化
    watcher = danmuCollection.watch({
    onChange: (snapshot) => {
      const newDanmus = snapshot.docChanges
        .filter(change => change.dataType === 'add') // 筛选新增的弹幕数据
        .map(change => ({
          ...change.doc,
          animationClass: getRandomAnimationClass(), // 随机动画类
          topPosition: `${Math.random() * 40}vh`, // 随机顶部位置，避免遮挡
          textColor: getRandomColor() // 随机颜色
        }));

      // 将新弹幕追加到列表中
      danmuList.value = [...danmuList.value, ...newDanmus];
    },
    onError: (error) => {
      console.error("数据库监听错误:", error);
    }
  });
}

onMounted(() => {
  initDatabaseListener(); // 组件挂载时调用数据库监听
});
</script> -->

<script setup>
import { onMounted, ref, onUnmounted } from 'vue';

const danmuList = ref([]); // 存储弹幕数据
const maxDanmuCount = 40; // 限制弹幕显示数量
const shownDanmuIds = new Set(); // ✅ 新增：记录已显示的弹幕
let nextDanmuKey = 0; // 每条弹幕的固定渲染 key，不能用下标，否则删掉旧弹幕后动画会重播

let socket;

// 随机分配动画类型和颜色
function getRandomAnimationClass() {
  const animations = ['slide-left', 'fade-center'];
  return animations[Math.floor(Math.random() * animations.length)];
}

// 匿名弹幕不在大屏幕上显示名字。
// 判定：后端带 anonymous / isAnonymous 标记，或昵称为空，或昵称是下面几个匿名名字之一。
// 手机端不填昵称时默认发「匿名同学」（danmu_mobile 的 DEFAULT_NICKNAME），要和它保持一致
const ANONYMOUS_NAMES = ['匿名同学', '匿名', '匿名用户', 'anonymous'];
function isAnonymous(data) {
  if (data.anonymous === true || data.isAnonymous === true) return true;
  const name = (data.nickName || '').trim().toLowerCase();
  return !name || ANONYMOUS_NAMES.includes(name);
}

// 处理接收到的新弹幕
function handleNewDanmu(data) {
    // 为弹幕生成唯一 ID（假设 data 里有 clientId 和 timestamp）
  const danmuId = `${data.clientId}|${data.timestamp}`;

  // 如果已经展示过这条弹幕，跳过
  if (shownDanmuIds.has(danmuId)) return;
  shownDanmuIds.add(danmuId);

  const newDanmu = {
    ...data,
    showName: !isAnonymous(data),
    renderKey: nextDanmuKey++,
    animationClass: getRandomAnimationClass(),
    topPosition: `${Math.random() * 80}vh`
  };

  danmuList.value.push(newDanmu);

  if (danmuList.value.length > maxDanmuCount) {
    danmuList.value.shift();
  }

  // 限制 Set 的大小，防止内存无限增长
  if (shownDanmuIds.size > 1000) {
    shownDanmuIds.clear();
  }
}

// 初始化 WebSocket 连接
function initializeWebSocket() {
  // 后端地址：构建时可用 VITE_WS_URL 指定；默认连当前网站的 /ws，
  // 由 nginx（线上）或 vite 开发服务器（本地）转发到后端的 8080 端口
  const wsUrl = import.meta.env.VITE_WS_URL
    || `${location.protocol === 'https:' ? 'wss' : 'ws'}://${location.host}/ws`;
  socket = new WebSocket(wsUrl);

  socket.onopen = () => console.log('WebSocket 连接成功');
  socket.onmessage = (event) => {
    try {
      handleNewDanmu(JSON.parse(event.data));
    } catch (e) {
      console.error('弹幕数据格式错误:', e);
    }
  };
  socket.onerror = (error) => console.error('WebSocket 错误:', error);
  socket.onclose = () => {
    // 活动中大屏幕不能断：断开后自动重连
    console.log('WebSocket 连接关闭，2 秒后重连');
    if (!unmounted) setTimeout(initializeWebSocket, 2000);
  };
}

// 在组件挂载和卸载时管理 WebSocket 连接
let unmounted = false;
onMounted(() => {
  initializeWebSocket();
});

onUnmounted(() => {
  unmounted = true;
  if (socket) {
    socket.close();
  }
});
</script>

<template>
    <div>
      <div id="danmu-container">
        <div
          v-for="danmu in danmuList"
          :key="danmu.renderKey"
          class="danmu-item"
          :class="danmu.animationClass"
          :style="{ top: danmu.topPosition }"
        >
          <span v-if="danmu.showName" class="nickname">{{ danmu.nickName }}:</span>
          <span class="message">{{ danmu.text }}</span>
        </div>

        <!-- 观众扫码进入手机发送页。网址写在图片里，换服务器地址或域名后要重新生成图片 -->
        <div class="qr-card">
          <img class="qr-image" src="@/assets/danmu-qr.png" alt="扫码发弹幕的二维码" />
          <div class="qr-caption">扫码发弹幕</div>
        </div>
      </div>
    </div>
</template>
  

<style scoped>
#danmu-container {
  height: 100vh;
  width: 100vw;

  position: relative;
  overflow: hidden;
  background-image: url(@/assets/background_web.png);
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
}

/* 右下角二维码：层级高于弹幕，弹幕飘过时不会挡住它。
   大小随屏幕短边缩放，后排观众扫不到的话把 24vmin 调大 */
.qr-card {
  position: absolute;
  right: 3vmin;
  bottom: 3vmin;
  z-index: 2;
  width: 24vmin;
  padding: 1vmin;
  background: #fff;
  border-radius: 1.5vmin;
  text-align: center;
}

.qr-image {
  display: block;
  width: 100%;
}

.qr-caption {
  color: #000;
  font-family: 'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', sans-serif;
  font-size: 2.8vmin;
  font-weight: 700;
  line-height: 1.4;
}

.danmu-item {
  position: absolute;
  padding: 8px;
  background-color: transparent;
  border-radius: 5px;
  white-space: nowrap;
  z-index: 1;
  /* 统一用黑字；中文优先用各系统自带的黑体（苹方 / 微软雅黑 / 思源黑体） */
  color: #000;
  font-family: 'PingFang SC', 'Microsoft YaHei', 'Noto Sans SC', 'Hiragino Sans GB', 'Source Han Sans SC', sans-serif;
  font-size: 2rem;
  letter-spacing: 0.02em;
  /* 清晰的白色描边（不模糊），让黑字和背景分开。
     用 8 个方向、不带模糊的阴影拼成描边：不会像 -webkit-text-stroke 那样把黑字吃细，
     所有浏览器效果一致。想加粗描边就把 2px 都改成 3px */
  text-shadow:
    -2px -2px 0 #fff,  0 -2px 0 #fff,  2px -2px 0 #fff,
    -2px  0   0 #fff,                  2px  0   0 #fff,
    -2px  2px 0 #fff,  0  2px 0 #fff,  2px  2px 0 #fff;
}

.nickname {
    font-weight: 700;
    margin-right: 5px;
}

.message {
    font-weight: 500;
}

/* 从右向左平移 */
.slide-left {
    animation: slideLeft 8s linear forwards;
}

@keyframes slideLeft {
  from {
    right: -100%;
  }
  to {
    right: 100vw;
  }
}

/* 中心淡入淡出 */
.fade-center {
  left: 50%;
  transform: translateX(-50%);
  animation: fadeInOut 4s ease forwards;
}

@keyframes fadeInOut {
  0% {
    opacity: 0;
  }
  10%,
  90% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}
</style>
