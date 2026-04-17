<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'

// 狀態管理
const isDarkMode = ref(false)
const showZhuyin = ref(false)
const displayMode = ref('clock') // 'clock' 或 'countdown'

// 時間相關
const currentTime = ref(new Date())
const timerInput = ref(60) 
const countdownSeconds = ref(0)
const isTimerRunning = ref(false)
let clockInterval = null
let countdownInterval = null

// 監考資料
const examInfo = ref({
  time: '',
  subject: '',
  teacher: ''
})

// 更新現在時間
const updateClock = () => {
  currentTime.value = new Date()
}

// 格式化時間顯示
const formattedTime = computed(() => {
  if (displayMode.value === 'clock') {
    return currentTime.value.toLocaleTimeString('zh-TW', { hour12: false })
  } else {
    const mins = Math.floor(countdownSeconds.value / 60)
    const secs = countdownSeconds.value % 60
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
  }
})

// 切換模式
const toggleDisplayMode = () => {
  displayMode.value = displayMode.value === 'clock' ? 'countdown' : 'clock'
}

// 開始/重設倒數
const startCountdown = () => {
  clearInterval(countdownInterval)
  countdownSeconds.value = Math.max(0, timerInput.value * 60)
  isTimerRunning.value = true
  countdownInterval = setInterval(() => {
    if (countdownSeconds.value > 0) {
      countdownSeconds.value--
    } else {
      clearInterval(countdownInterval)
      isTimerRunning.value = false
      alert('時間到！')
    }
  }, 1000)
}

onMounted(() => {
  clockInterval = setInterval(updateClock, 1000)
})

onUnmounted(() => {
  clearInterval(clockInterval)
  clearInterval(countdownInterval)
})
</script>

<template>
  <div :class="['container', { 'dark-mode': isDarkMode }]">
    <!-- 頂部標題欄 -->
    <header class="header">
      <a href="https://www.et.tku.edu.tw/" target="_blank" class="nav-btn">淡江教科系</a>
      <h1 class="title">
        <ruby v-if="showZhuyin">互動<rt>ㄏㄨˋ ㄉㄨㄥˋ</rt></ruby><span v-else>互動</span>
        <ruby v-if="showZhuyin">程式<rt>ㄔㄥˊ ㄕˋ</rt></ruby><span v-else>程式</span>
        <ruby v-if="showZhuyin">設計<rt>ㄕㄜˋ ㄐㄧˋ</rt></ruby><span v-else>設計</span>
        _12345
      </h1>
      <div class="header-right-space"></div>
    </header>

    <!-- 控制按鈕區 -->
    <nav class="toolbar">
      <button @click="toggleDisplayMode">
        {{ displayMode === 'clock' ? '切換倒數計時' : '切換現在時間' }}
      </button>
      <button @click="showZhuyin = !showZhuyin">
        {{ showZhuyin ? '隱藏注音' : '顯示注音' }}
      </button>
      <button @click="isDarkMode = !isDarkMode">
        {{ isDarkMode ? '白底黑字' : '黑底白字' }}
      </button>
    </nav>

    <!-- 時間顯示區 -->
    <main class="display-area">
      <div class="time-display">{{ formattedTime }}</div>
      <div v-if="displayMode === 'countdown'" class="timer-controls">
        <input type="number" v-model.number="timerInput" min="1" />
        <button @click="startCountdown">開始倒數</button>
      </div>
    </main>

    <!-- 資料輸入與顯示區 -->
    <section class="info-section">
      <div class="input-group">
        <div class="field">
          <label>監考時間：</label>
          <input v-model="examInfo.time" type="text" placeholder="例如：10:00 - 12:00" />
        </div>
        <div class="field">
          <label>考試科目：</label>
          <input v-model="examInfo.subject" type="text" placeholder="輸入科目" />
        </div>
        <div class="field">
          <label>監考老師：</label>
          <input v-model="examInfo.teacher" type="text" placeholder="老師姓名" />
        </div>
      </div>

      <div class="preview-card">
        <h3>監考資訊卡</h3>
        <p><strong>時間：</strong>{{ examInfo.time || '等待輸入...' }}</p>
        <p><strong>科目：</strong>{{ examInfo.subject || '等待輸入...' }}</p>
        <p><strong>老師：</strong>{{ examInfo.teacher || '等待輸入...' }}</p>
      </div>
    </section>
  </div>
</template>

<style scoped>
/* 全域變數與漸層定義 */
.container {
  min-height: 100vh;
  font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
  transition: all 0.5s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  color: #000000;
}

.dark-mode {
  background: linear-gradient(135deg, #1a2a6c 0%, #b21f1f 50%, #fdbb2d 100%);
  color: #ffffff;
}

/* 頂部標題 */
.header {
  width: 100%;
  max-width: 800px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  padding: 15px;
  background: rgba(255, 255, 255, 0.2);
  backdrop-filter: blur(10px);
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
}

.nav-btn {
  padding: 10px 20px;
  background: linear-gradient(to right, #6a11cb 0%, #2575fc 100%);
  color: white;
  text-decoration: none;
  border-radius: 30px;
  font-weight: bold;
  transition: transform 0.2s;
}

.nav-btn:hover { transform: scale(1.05); }

.title {
  font-size: 1.8rem;
  margin: 0;
  text-align: center;
  text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
}

.header-right-space { width: 100px; }

/* 按鈕區改進 */
.toolbar {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
  flex-wrap: wrap;
  justify-content: center;
}

button {
  padding: 12px 24px;
  cursor: pointer;
  border: none;
  border-radius: 50px;
  background: white;
  font-weight: 600;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: all 0.3s;
}

button:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 12px rgba(0,0,0,0.15);
}

/* 為三個按鈕上色 */
.toolbar button:nth-child(1) { background-color: #e0cffc; color: #6f42c1; }
.toolbar button:nth-child(2) { background-color: #d1f7ff; color: #008ba3; }
.toolbar button:nth-child(3) { background-color: #222; color: #fff; }

.dark-mode .toolbar button { background: rgba(0,0,0,0.6); color: white; border: 1px solid rgba(255,255,255,0.2); }
.dark-mode .toolbar button:nth-child(3) { background-color: #fff; color: #222; border: none; }

/* 時間顯示區 */
.display-area {
  text-align: center;
  margin-bottom: 40px;
  background: rgba(255, 255, 255, 0.15);
  padding: 30px;
  border-radius: 20px;
  box-shadow: inset 0 0 20px rgba(255,255,255,0.2);
  width: 100%;
  max-width: 600px;
}

.time-display {
  font-size: 6rem;
  font-weight: bold;
  margin: 20px 0;
  font-family: 'Monaco', 'Courier New', monospace;
  letter-spacing: 5px;
}

.timer-controls input {
  width: 100px;
  padding: 12px;
  font-size: 1.2rem;
  margin-right: 10px;
  border-radius: 10px;
  border: 2px solid #4a90e2;
  text-align: center;
}

/* 輸入區 */
.info-section {
  width: 100%;
  max-width: 500px;
  background: rgba(255, 255, 255, 0.8);
  padding: 25px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
}

.dark-mode .info-section {
  background: rgba(0, 0, 0, 0.5);
}

.field {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
}

.field label { margin-bottom: 8px; font-weight: bold; font-size: 0.9rem; }

.field input {
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
}

.preview-card {
  margin-top: 20px;
  padding: 20px;
  border-radius: 12px;
  background: rgba(0, 0, 0, 0.05);
  border: 1px solid rgba(0, 0, 0, 0.1);
}

.dark-mode .preview-card {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
}

@media (max-width: 600px) {
  .time-display { font-size: 3rem; }
  .header { flex-direction: column; gap: 15px; }
  .header-right-space { display: none; }
  .title { font-size: 1.2rem; }
}
</style>
