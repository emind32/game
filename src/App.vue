<template>
  <div class="game-container">
    <!-- 黑板背景 -->
    <div class="blackboard"></div>
    
    <!-- 游戏标题 -->
    <div class="game-title">🎓 双人英语单词比拼（ABCD选择题版）</div>
    
    <!-- 玩家1区域 -->
    <div class="player player1">
      <div class="player-card">
        <div class="player-name">玩家1</div>
        <div class="player-score">{{ score1 }}</div>
        <div>积分</div>
      </div>
    </div>
    
    <!-- 答题区域（左右分栏） -->
    <div class="answer-area">
      <!-- 题目展示区 -->
      <div class="question-header">
        <div class="question-title">请选择对应的英文单词（A/B/C/D）</div>
        <div class="word-meaning">{{ currentQuestion.meaning }}</div>
      </div>
      
      <!-- 双玩家答题面板（左右布局） -->
      <div class="dual-answer-panel">
        <!-- 玩家1答题面板 -->
        <div class="answer-panel">
          <div class="panel-title">玩家1答题区</div>
          <div class="options">
            <div 
              class="option" 
              v-for="(option, index) in currentQuestion.options" 
              :key="index"
              :class="{ selected: selectedOption1 === index, disabled: isAnswered }"
              @click="!isAnswered && (selectedOption1 = index)"
            >
              <!-- 醒目展示ABCD选项字母 -->
              <span class="option-letter">{{ ['A', 'B', 'C', 'D'][index] }}</span>
              <span class="option-text">{{ option }}</span>
            </div>
          </div>
          <button 
            class="btn btn-primary submit-btn" 
            @click="checkAnswer(1)" 
            :disabled="isAnswered || selectedOption1 === -1"
          >
            提交答案
          </button>
        </div>
        
        <!-- 玩家2答题面板 -->
        <div class="answer-panel">
          <div class="panel-title">玩家2答题区</div>
          <div class="options">
            <div 
              class="option" 
              v-for="(option, index) in currentQuestion.options" 
              :key="index"
              :class="{ selected: selectedOption2 === index, disabled: isAnswered }"
              @click="!isAnswered && (selectedOption2 = index)"
            >
              <!-- 醒目展示ABCD选项字母 -->
              <span class="option-letter">{{ ['A', 'B', 'C', 'D'][index] }}</span>
              <span class="option-text">{{ option }}</span>
            </div>
          </div>
          <button 
            class="btn btn-primary submit-btn" 
            @click="checkAnswer(2)" 
            :disabled="isAnswered || selectedOption2 === -1"
          >
            提交答案
          </button>
        </div>
      </div>
      
      <!-- 操作按钮和反馈 -->
      <div class="control-area">
        <button class="btn btn-secondary" @click="nextQuestion">切换题目</button>
        <button class="btn btn-secondary" @click="restartGame">重新开始</button>
        <div class="feedback" :class="feedbackType">{{ feedbackText }}</div>
      </div>
    </div>
    
    <!-- 玩家2区域 -->
    <div class="player player2">
      <div class="player-card">
        <div class="player-name">玩家2</div>
        <div class="player-score">{{ score2 }}</div>
        <div>积分</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// 1. 定义响应式数据
// 积分
const score1 = ref(0);
const score2 = ref(0);
// 双玩家选择的选项索引（-1表示未选择）
const selectedOption1 = ref(-1);
const selectedOption2 = ref(-1);
// 是否已有玩家提交答案
const isAnswered = ref(false);
// 答题反馈
const feedbackText = ref('');
const feedbackType = ref('');
// 英语单词选择题题库（严格4个选项，对应A/B/C/D）
const wordBank = ref([
  { meaning: '苹果', options: ['apple', 'banana', 'pear', 'orange'], correct: 0 }, // A正确
  { meaning: '香蕉', options: ['grape', 'banana', 'watermelon', 'strawberry'], correct: 1 }, // B正确
  { meaning: '电脑', options: ['phone', 'tv', 'computer', 'tablet'], correct: 2 }, // C正确
  { meaning: '老师', options: ['student', 'teacher', 'doctor', 'nurse'], correct: 1 }, // B正确
  { meaning: '学生', options: ['student', 'worker', 'farmer', 'driver'], correct: 0 }, // A正确
  { meaning: '书', options: ['pen', 'book', 'bag', 'pencil'], correct: 1 }, // B正确
  { meaning: '钢笔', options: ['eraser', 'ruler', 'pen', 'notebook'], correct: 2 }, // C正确
  { meaning: '学校', options: ['park', 'school', 'hospital', 'library'], correct: 1 }, // B正确
  { meaning: '教室', options: ['classroom', 'playground', 'office', 'gym'], correct: 0 }, // A正确
  { meaning: '朋友', options: ['family', 'friend', 'parent', 'child'], correct: 1 } // B正确
]);
// 当前题目
const currentQuestion = ref({});

// 2. 核心方法
// 随机获取一道题目
const getRandomQuestion = () => {
  const randomIndex = Math.floor(Math.random() * wordBank.value.length);
  currentQuestion.value = wordBank.value[randomIndex];
  // 重置答题状态
  selectedOption1.value = -1;
  selectedOption2.value = -1;
  feedbackText.value = '';
  feedbackType.value = '';
  isAnswered.value = false;
};

// 检查答案（接收玩家编号参数）
const checkAnswer = (player) => {
  // 获取当前答题玩家选择的选项索引
  const selectedIndex = player === 1 ? selectedOption1.value : selectedOption2.value;
  // 获取正确答案索引和选项文本
  const correctIndex = currentQuestion.value.correct;
  const correctOption = currentQuestion.value.options[correctIndex];
  const selectedOption = currentQuestion.value.options[selectedIndex];
  // 转换为ABCD字母
  const selectedLetter = ['A', 'B', 'C', 'D'][selectedIndex];
  const correctLetter = ['A', 'B', 'C', 'D'][correctIndex];
  
  // 标记本轮已答题，禁用所有答题操作
  isAnswered.value = true;
  
  // 判断对错
  const isCorrect = selectedIndex === correctIndex;
  
  if (isCorrect) {
    feedbackText.value = `🎉 玩家${player}回答正确！选择【${selectedLetter}.${selectedOption}】，+10分`;
    feedbackType.value = 'correct';
    // 对应玩家加分
    if (player === 1) {
      score1.value += 10;
    } else {
      score2.value += 10;
    }
  } else {
    feedbackText.value = `❌ 玩家${player}回答错误！你选择【${selectedLetter}.${selectedOption}】，正确答案是【${correctLetter}.${correctOption}】`;
    feedbackType.value = 'wrong';
  }
  
  // 延迟切换到下一题（给用户看反馈的时间）
  setTimeout(() => {
    getRandomQuestion();
  }, 2500);
};

// 切换题目（手动）
const nextQuestion = () => {
  getRandomQuestion();
};

// 重新开始游戏
const restartGame = () => {
  score1.value = 0;
  score2.value = 0;
  getRandomQuestion();
};

// 3. 页面加载时初始化
onMounted(() => {
  getRandomQuestion();
});
</script>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Microsoft YaHei", sans-serif;
}

body {
  background-color: #f5f5f5;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background-image: linear-gradient(to bottom, #e8f4f8, #f0f8fb);
}

.game-container {
  width: 95%;
  max-width: 1400px;
  height: 85vh;
  background-color: #fff;
  border-radius: 10px;
  box-shadow: 0 0 20px rgba(0,0,0,0.1);
  display: flex;
  position: relative;
  overflow: hidden;
  margin: 0 auto;
}

/* 黑板背景 */
.blackboard {
  position: absolute;
  top: 50px;
  left: 50%;
  transform: translateX(-50%);
  width: 90%;
  height: 80%;
  background-color: #2c474d;
  border-radius: 8px;
  box-shadow: inset 0 0 20px rgba(0,0,0,0.3);
  z-index: 1;
}

/* 玩家区域 */
.player {
  width: 15%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 2;
  padding: 20px;
}

.player1 {
  align-items: flex-end;
}

.player2 {
  align-items: flex-start;
}

.player-card {
  background-color: #fff;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.2);
  text-align: center;
  width: 150px;
}

.player-name {
  font-size: 20px;
  font-weight: bold;
  margin-bottom: 10px;
  color: #333;
}

.player-score {
  font-size: 36px;
  font-weight: bold;
  color: #42b983;
  margin: 10px 0;
}

/* 答题区域 */
.answer-area {
  width: 70%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 2;
  padding: 20px;
}

/* 题目头部 */
.question-header {
  text-align: center;
  margin-bottom: 20px;
  width: 100%;
}

.question-title {
  font-size: 20px;
  color: #666;
  margin-bottom: 10px;
}

.word-meaning {
  font-size: 32px;
  font-weight: bold;
  color: #fff;
  background-color: rgba(0,0,0,0.1);
  padding: 15px 30px;
  border-radius: 8px;
  margin: 20px 0;
}

/* 双玩家答题面板（左右布局） */
.dual-answer-panel {
  display: flex;
  
  justify-content: space-between;
  width: 100%;
  gap: 30px;
  margin-bottom: 20px;
}

.answer-panel {
  flex: 1;
  background-color: rgba(255,255,255,0.95);
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.panel-title {
  font-size: 18px;
  font-weight: bold;
  color: #333;
  margin-bottom: 15px;
  text-align: center;
  padding-bottom: 10px;
  border-bottom: 1px solid #eee;
}

/* 选项样式（重点优化ABCD展示） */
.options {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 20px;
}

.option {
  padding: 12px 15px;
  border: 2px solid #ddd;
  border-radius: 5px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 16px;
  display: flex;
  align-items: center;
}

/* ABCD字母样式（醒目展示） */
.option-letter {
  display: inline-block;
  width: 30px;
  height: 30px;
  line-height: 30px;
  text-align: center;
  background-color: #42b983;
  color: #fff;
  border-radius: 50%;
  margin-right: 15px;
  font-weight: bold;
  font-size: 16px;
}

.option-text {
  flex: 1;
  font-size: 16px;
}

.option:hover:not(.disabled) {
  border-color: #42b983;
  background-color: #f8f9fa;
}

.option.selected {
  background-color: #42b983;
  color: #fff;
  border-color: #42b983;
}

.option.selected .option-letter {
  background-color: #fff;
  color: #42b983;
}

.option.disabled {
  cursor: not-allowed;
  background-color: #f5f5f5;
  border-color: #ccc;
  color: #999;
}

.option.disabled .option-letter {
  background-color: #999;
}

/* 按钮样式 */
.submit-btn {
  width: 100%;
  padding: 12px;
  font-size: 16px;
}

.control-area {
  width: 100%;
  text-align: center;
  margin-top: 10px;
}

.btn {
  padding: 10px 25px;
  font-size: 16px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin: 0 10px;
  transition: all 0.3s;
}

.btn:disabled {
  background-color: #999;
  cursor: not-allowed;
}

.btn-primary {
  background-color: #42b983;
  color: #fff;
}

.btn-primary:hover:not(:disabled) {
  background-color: #359469;
}

.btn-secondary {
  background-color: #666;
  color: #fff;
}

.btn-secondary:hover {
  background-color: #444;
}

/* 反馈样式 */
.feedback {
  margin-top: 15px;
  font-size: 18px;
  font-weight: bold;
  height: 24px;
}

.correct {
  color: #42b983;
}

.wrong {
  color: #e74c3c;
}

/* 顶部标题 */
.game-title {
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 24px;
  font-weight: bold;
  color: #333;
  z-index: 2;
}

/* 响应式适配 */
@media (max-width: 992px) {
  .dual-answer-panel {
    flex-direction: column;
    gap: 20px;
  }
  .game-container {
    height: auto;
    min-height: 100vh;
    padding: 20px 0;
  }
}
</style>