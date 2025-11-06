<script setup>
import { ref, computed } from 'vue'

// 状态管理
const positions = ref([])
const showAddForm = ref(false)
const searchKeyword = ref('')
const editIndex = ref(-1)

// 表单数据
const formData = ref({
  companyName: '',
  positionName: '',
  salary: '',
  requirements: '',
  location: '',
  postDate: '',
  status: '待申请'
})

// 筛选后的岗位列表
const filteredPositions = computed(() => {
  if (!searchKeyword.value) return positions.value
  
  const keyword = searchKeyword.value.toLowerCase()
  return positions.value.filter(pos => 
    pos.companyName.toLowerCase().includes(keyword) ||
    pos.positionName.toLowerCase().includes(keyword) ||
    pos.salary.toLowerCase().includes(keyword) ||
    pos.requirements.toLowerCase().includes(keyword) ||
    pos.location.toLowerCase().includes(keyword)
  )
})

// 添加岗位
const addPosition = () => {
  if (!formData.value.companyName || !formData.value.positionName) {
    alert('请填写企业名称和岗位名称')
    return
  }
  
  if (editIndex.value >= 0) {
    // 编辑模式
    positions.value[editIndex.value] = { ...formData.value }
    editIndex.value = -1
  } else {
    // 添加模式
    positions.value.unshift({ ...formData.value })
  }
  
  // 重置表单
  resetForm()
  showAddForm.value = false
  
  // 保存到localStorage
  saveToLocalStorage()
}

// 编辑岗位
const editPosition = (index) => {
  formData.value = { ...positions.value[index] }
  editIndex.value = index
  showAddForm.value = true
  window.scrollTo(0, 0)
}

// 删除岗位
const deletePosition = (index) => {
  if (confirm('确定要删除这个岗位吗？')) {
    positions.value.splice(index, 1)
    saveToLocalStorage()
  }
}

// 重置表单
const resetForm = () => {
  formData.value = {
    companyName: '',
    positionName: '',
    salary: '',
    requirements: '',
    location: '',
    postDate: new Date().toISOString().split('T')[0],
    status: '待申请'
  }
  editIndex.value = -1
}

// 保存到localStorage
const saveToLocalStorage = () => {
  localStorage.setItem('jobPositions', JSON.stringify(positions.value))
}

// 从localStorage加载数据
const loadFromLocalStorage = () => {
  const saved = localStorage.getItem('jobPositions')
  if (saved) {
    positions.value = JSON.parse(saved)
  }
}

// 初始化
resetForm()
loadFromLocalStorage()
</script>

<template>
  <div class="container">
    <!-- 头部信息 -->
    <header class="header">
      <h1>IT岗位求职记录系统</h1>
      <p>焦骊 20234005</p>
    </header>

    <!-- 功能区域 -->
    <div class="main-content">
      <!-- 搜索栏 -->
      <div class="search-section">
        <input 
          type="text" 
          v-model="searchKeyword" 
          placeholder="搜索企业名称、岗位名称、薪资等..."
          class="search-input"
        />
        <button @click="showAddForm = !showAddForm" class="add-btn">
          {{ editIndex >= 0 ? '取消编辑' : showAddForm ? '关闭表单' : '添加岗位' }}
        </button>
      </div>

      <!-- 添加/编辑表单 -->
      <div v-if="showAddForm" class="form-section">
        <h2>{{ editIndex >= 0 ? '编辑岗位' : '添加岗位' }}</h2>
        <form @submit.prevent="addPosition" class="position-form">
          <div class="form-group">
            <label>企业名称 *</label>
            <input type="text" v-model="formData.companyName" required placeholder="请输入企业名称">
          </div>
          
          <div class="form-group">
            <label>岗位名称 *</label>
            <input type="text" v-model="formData.positionName" required placeholder="请输入岗位名称">
          </div>
          
          <div class="form-group">
            <label>薪资</label>
            <input type="text" v-model="formData.salary" placeholder="如：15K-25K">
          </div>
          
          <div class="form-group">
            <label>工作地点</label>
            <input type="text" v-model="formData.location" placeholder="如：北京、上海、远程">
          </div>
          
          <div class="form-group">
            <label>发布日期</label>
            <input type="date" v-model="formData.postDate">
          </div>
          
          <div class="form-group">
            <label>应聘状态</label>
            <select v-model="formData.status">
              <option value="待申请">待申请</option>
              <option value="已申请">已申请</option>
              <option value="待面试">待面试</option>
              <option value="面试中">面试中</option>
              <option value="已录用">已录用</option>
              <option value="已拒绝">已拒绝</option>
            </select>
          </div>
          
          <div class="form-group">
            <label>具体要求</label>
            <textarea v-model="formData.requirements" rows="4" placeholder="请输入岗位的具体要求、职责等..."></textarea>
          </div>
          
          <div class="form-actions">
            <button type="button" @click="resetForm" class="cancel-btn">重置</button>
            <button type="submit" class="submit-btn">{{ editIndex >= 0 ? '保存修改' : '添加' }}</button>
          </div>
        </form>
      </div>

      <!-- 岗位列表 -->
      <div class="list-section">
        <h2>岗位列表 ({{ filteredPositions.length }})</h2>
        <div v-if="filteredPositions.length === 0" class="empty-state">
          <p>暂无符合条件的岗位记录</p>
        </div>
        <div v-else class="positions-grid">
          <div v-for="(position, index) in filteredPositions" :key="index" class="position-card">
            <div class="card-header">
              <h3>{{ position.positionName }}</h3>
              <span class="company-name">{{ position.companyName }}</span>
            </div>
            
            <div class="card-body">
              <div class="info-item">
                <strong>薪资：</strong>{{ position.salary || '未填写' }}
              </div>
              <div class="info-item">
                <strong>地点：</strong>{{ position.location || '未填写' }}
              </div>
              <div class="info-item">
                <strong>发布日期：</strong>{{ position.postDate }}
              </div>
              <div class="info-item">
                <strong>状态：</strong><span class="status" :class="position.status">{{ position.status }}</span>
              </div>
              <div class="requirements">
                <strong>具体要求：</strong>
                <p>{{ position.requirements || '未填写' }}</p>
              </div>
            </div>
            
            <div class="card-actions">
              <button @click="editPosition(index)" class="edit-btn">编辑</button>
              <button @click="deletePosition(index)" class="delete-btn">删除</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 页脚 -->
    <footer class="footer">
      <p>© 2024 IT岗位求职记录系统 - 焦骊 20234005</p>
    </footer>
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  background-color: #f5f5f5;
  min-height: 100vh;
}

.header {
  text-align: center;
  margin-bottom: 30px;
  padding: 20px 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.header h1 {
  margin: 0 0 10px 0;
  font-size: 2.5em;
}

.header p {
  margin: 0;
  font-size: 1.1em;
  opacity: 0.9;
}

.main-content {
  background: white;
  border-radius: 10px;
  padding: 30px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}

.search-section {
  display: flex;
  gap: 15px;
  margin-bottom: 30px;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 300px;
  padding: 12px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #667eea;
}

.add-btn, .submit-btn, .edit-btn {
  background: #667eea;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.add-btn:hover, .submit-btn:hover, .edit-btn:hover {
  background: #5a67d8;
}

.form-section {
  margin-bottom: 30px;
  padding: 20px;
  background: #fafafa;
  border-radius: 10px;
  border: 1px solid #eee;
}

.form-section h2 {
  margin-top: 0;
  color: #333;
}

.position-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: 500;
  color: #555;
}

.form-group input,
.form-group select,
.form-group textarea {
  padding: 10px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 16px;
  transition: border-color 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #667eea;
}

.form-group textarea {
  resize: vertical;
  min-height: 80px;
}

.form-actions {
  grid-column: 1 / -1;
  display: flex;
  gap: 15px;
  justify-content: flex-end;
}

.cancel-btn {
  background: #e2e8f0;
  color: #333;
  border: none;
  padding: 12px 20px;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.3s;
}

.cancel-btn:hover {
  background: #cbd5e0;
}

.list-section h2 {
  margin-top: 0;
  color: #333;
  margin-bottom: 20px;
}

.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: #999;
  font-size: 18px;
}

.positions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 20px;
}

.position-card {
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 20px;
  transition: transform 0.3s, box-shadow 0.3s;
  background: #fff;
}

.position-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
}

.card-header {
  margin-bottom: 15px;
  padding-bottom: 15px;
  border-bottom: 1px solid #f0f0f0;
}

.card-header h3 {
  margin: 0 0 5px 0;
  color: #333;
}

.company-name {
  color: #667eea;
  font-weight: 500;
}

.card-body {
  margin-bottom: 15px;
}

.info-item {
  margin-bottom: 10px;
  color: #555;
}

.status {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.status.待申请 { background: #f0f9ff; color: #0284c7; }
.status.已申请 { background: #f0fdf4; color: #15803d; }
.status.待面试 { background: #fffbeb; color: #b45309; }
.status.面试中 { background: #faf5ff; color: #7e22ce; }
.status.已录用 { background: #f0fdf4; color: #047857; }
.status.已拒绝 { background: #fef2f2; color: #b91c1c; }

.requirements {
  margin-top: 15px;
}

.requirements p {
  margin: 5px 0 0 0;
  line-height: 1.6;
  color: #666;
}

.card-actions {
  display: flex;
  gap: 10px;
}

.delete-btn {
  background: #ef4444;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-size: 14px;
  cursor: pointer;
  transition: background 0.3s;
  flex: 1;
}

.delete-btn:hover {
  background: #dc2626;
}

.edit-btn {
  flex: 1;
  padding: 8px 16px;
  font-size: 14px;
}

.footer {
  text-align: center;
  margin-top: 40px;
  padding: 20px;
  color: #666;
  font-size: 14px;
}

@media (max-width: 768px) {
  .container {
    padding: 10px;
  }
  
  .main-content {
    padding: 20px;
  }
  
  .search-section {
    flex-direction: column;
  }
  
  .search-input {
    min-width: auto;
  }
  
  .position-form {
    grid-template-columns: 1fr;
  }
  
  .positions-grid {
    grid-template-columns: 1fr;
  }
  
  .header h1 {
    font-size: 2em;
  }
}
</style>
