<template>
  <div class="app">
    <!-- 页面标题 -->
    <h1>元数据模板管理系统</h1>

    <!-- 主要内容区域 -->
    <div class="content">
      <!-- ========== 左侧: 模板编辑区 ========== -->
      <CategoryS title="模板编辑">
        <div class="edit-section">
          <!-- 表单区域 -->
          <div class="form-area">
            <!-- 模板名称输入 -->
            <div class="form-group">
              <label>模板名称:</label>
              <input v-model="currentTemplate.name" placeholder="请输入模板名称" class="input-field"/>
            </div>

            <!-- 模板描述输入 -->
            <div class="form-group">
              <label>模板描述:</label>
              <textarea v-model="currentTemplate.description" placeholder="请输入模板描述" class="input-field" rows="3"></textarea>
            </div>

            <!-- 字段名称输入 -->
            <div class="form-group">
              <label>字段名称:</label>
              <input v-model="newField.name" placeholder="请输入字段名称" class="input-field"/>
            </div>

            <!-- 字段类型选择 -->
            <div class="form-group">
              <label>字段类型:</label>
              <select v-model="newField.type" class="select-field">
                <option value="string">字符串</option>
                <option value="number">数字</option>
                <option value="boolean">布尔</option>
                <option value="date">日期</option>
                <option value="array">数组</option>
                <option value="object">对象</option>
              </select>
            </div>
          </div>

          <!-- 操作按钮 -->
          <div class="button-group">
            <button @click="addBtn" class="btn btn-blue">+ 添加字段</button>
            <button @click="saveBtn" class="btn btn-green">保存模板</button>
            <button @click="resetBtn" class="btn btn-orange">重置</button>
            <button @click="deleteBtn" class="btn btn-red">删除</button>
          </div>

          <!-- 已添加字段显示区 -->
          <div class="fields-display">
            <h3>已添加字段 ({{ currentTemplate.fields.length }})</h3>

            <div v-if="currentTemplate.fields.length === 0" class="empty-message">
              <p>暂无字段,请点击"添加字段"按钮添加</p>
            </div>

            <div v-for="(field, index) in currentTemplate.fields" :key="field.id" class="field-tag">
              <span class="field-info">{{ index + 1 }}. {{ field.name }} ({{ field.type }})</span>
              <button @click="removeField(field.id)" class="btn-remove">删除</button>
            </div>
          </div>
        </div>
      </CategoryS>

      <!-- ========== 中间: 双格式预览（集中展示） ========== -->
      <CategoryS title="双格式预览">
        <div class="preview-section">
          <!-- 预览控制按钮 -->
          <div class="preview-buttons" style="margin-bottom:12px;">
            <button @click="selectPreview('YAML')" :class="['btn btn-preview', previewType === 'YAML' ? 'active' : '']">YAML</button>
            <button @click="selectPreview('XML')" :class="['btn btn-preview', previewType === 'XML' ? 'active' : '']">XML</button>
            <button @click="selectPreview('Protobuf')" :class="['btn btn-preview', previewType === 'Protobuf' ? 'active' : '']">Protobuf</button>
          </div>

          <!-- 中央预览区域：根据 previewType 显示对应内容 -->
          <div class="panel-preview">
            <h4 v-if="previewType !== 'All'">{{ previewType || '预览' }}</h4>
            <h4 v-else>全部预览</h4>

            <pre class="preview-code" v-if="previewData">{{ previewData }}</pre>
            <div v-else class="empty-message">请点击上方按钮生成预览</div>
          </div>
        </div>
      </CategoryS>

      <!-- ========== 右侧: 模板管理区 ========== -->
      <CategoryS title="模板管理">
        <div class="management-section">
          <!-- 筛选工具栏 -->
          <div class="filter-toolbar">
            <div class="search-box">
              <input
                v-model="searchQuery"
                type="text"
                placeholder="搜索模板..."
                class="search-input"
              />
            </div>
          </div>          <!-- 模板列表表格 -->
          <table class="data-table" v-if="templates.length > 0">
            <thead>
              <tr>
                <th>名称</th>
                <th>描述</th>
                <th>创建时间</th>
                <th>操作</th>
              </tr>
            </thead>
            <tbody>
              <!-- 循环显示筛选和排序后的模板 -->
              <tr v-for="template in filteredTemplates" :key="template.id">
                <td>{{ template.name }}</td>
                <td>{{ template.description || '暂无描述' }}</td>
                <td>{{ formatDate(template.createdAt) }}</td>
                <td>
                  <button @click="deleteTemplate(template.id)" class="btn-small-danger">删除</button>
                </td>
              </tr>
            </tbody>
          </table>          <!-- 如果没有模板,显示空状态 -->
          <div v-else class="empty-state">
            <p>暂无模板,请先创建一个</p>
          </div>
        </div>
      </CategoryS>
    </div>
  </div>
</template>

<script setup lang="ts" name="App">
// ========== 导入 ==========
import CategoryS from './CategoryS.vue'
import { ref, reactive, onMounted, computed } from 'vue'

// ========== 响应式状态 ==========
// 所有模板列表，明确类型
const templates = ref([])

// 搜索功能
const searchQuery = ref('')

// 计算属性：搜索过滤后的模板列表
const filteredTemplates = computed(() => {
  return templates.value.filter(template =>
    template.name.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    template.description?.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})// 中央预览展示（集中在双格式预览面板）
const previewType = ref('')   // 'YAML' | 'XML' | 'Protobuf' | 'All'
const previewData = ref('')

// 当前正在编辑的模板
const currentTemplate = reactive({
  id: '',
  name: '',
  description: '',
  fields: [],
  createdAt: '',
})

// 新字段输入框的数据
const newField = reactive({
  name: '',
  type: 'string'
})

// ========== 生命周期 ==========
onMounted(() => {
  resetTemplate()
  loadTemplates()
})

function resetTemplate() {
  currentTemplate.id = Date.now().toString()
  currentTemplate.name = ''
  currentTemplate.description = ''
  currentTemplate.fields = []
  currentTemplate.createdAt = new Date().toISOString()
  newField.name = ''
  newField.type = 'string'
}

function loadTemplates() {
  const raw = localStorage.getItem('templates')
  if (raw) {
    try {
      templates.value = JSON.parse(raw)
    } catch {
      templates.value = []
    }
  }
}

function addBtn() {
  if (!newField.name.trim()) {
    alert('请输入字段名称')
    return
  }

  const field = {
    id: Date.now().toString(),
    name: newField.name,
    type: newField.type
  }

  currentTemplate.fields.push(field)
  newField.name = ''
  newField.type = 'string'
}

function removeField(id) {
  currentTemplate.fields = currentTemplate.fields.filter(f => f.id !== id)
}

function saveBtn() {
  if (!currentTemplate.name.trim()) { alert('请输入模板名称'); return }
  if (currentTemplate.fields.length === 0) { alert('请至少添加一个字段'); return }

  currentTemplate.createdAt = new Date().toISOString()
  const allTemplates = [...templates.value]
  const index = allTemplates.findIndex(t => t.id === currentTemplate.id)

  if (index >= 0) {
    // 保留已有 status（若无则设为 active）
    const status = allTemplates[index].status || 'active'
    allTemplates[index] = { ...currentTemplate, status }
  } else {
    const newT = { ...currentTemplate, status: 'active' }
    allTemplates.push(newT)
  }

  templates.value = allTemplates
  localStorage.setItem('templates', JSON.stringify(templates.value))
  alert('保存成功')
}

function resetBtn() {
  if (confirm('确定要重置吗?')) {
    resetTemplate()
  }
}

function deleteBtn() {
  if (!currentTemplate.id || !currentTemplate.name) {
    alert('请先创建或选择一个模板')
    return
  }

  if (confirm('确定要删除当前模板吗?')) {
    resetTemplate()
  }
}


function deleteTemplate(id) {
  if (!confirm('确定要删除该模板吗?')) return
  templates.value = templates.value.filter(t => t.id !== id)
  localStorage.setItem('templates', JSON.stringify(templates.value))
}

// 切换模板状态


// ========== 格式转换函数 ==========
function convertToYAML(){
  let yaml = `name: ${currentTemplate.name}\n`
  yaml += `fields:\n`
  return yaml
}

function convertToXML() {
  let xml = `<?xml version="1.0" encoding="UTF-8"?>\n`
  xml += `<template>\n  <fields>\n`
  return xml
}

function convertToProtobuf() {
  const typeMapping = {
    string: 'string',
    number: 'double',
    boolean: 'bool',
    date: 'string',
    array: 'repeated string',
    object: 'string'
  }

  let proto = `syntax = "proto3";\n\n`
  proto += `message ${ (currentTemplate.name || 'Message').replace(/[^a-zA-Z0-9]/g, '') } {\n`
  currentTemplate.fields.forEach((field, index) => {
    const protoType = typeMapping[field.type] || 'string'
    proto += `  ${protoType} ${field.name} = ${index + 1};\n`
  })
  proto += `}\n`
  return proto
}

// ========== 预览控制（集中在中间面板） ==========
function selectPreview(type) {
  previewType.value = type
  // 不自动生成内容，按需生成或使用 generateAllPreviews / 单独生成函数
  if (type === 'YAML') previewData.value = convertToYAML()
  else if (type === 'XML') previewData.value = convertToXML()
  else if (type === 'Protobuf') previewData.value = convertToProtobuf()
  else if (type === 'All') {
    // 补上缺失的执行体：组合展示全部
    previewData.value = `--- YAML ---\n${convertToYAML()}\n\n--- XML ---\n${convertToXML()}\n\n--- Protobuf ---\n${convertToProtobuf()}`
  } else {
    previewData.value = ''
  }
}

// function yamlSample() { selectPreview('YAML') }
// function xmlSample() { selectPreview('XML') }
// function protobufSample() { selectPreview('Protobuf') }

function formatDate(dateString){
  if (!dateString) return ''
  const date = new Date(dateString)
  if (isNaN(date.getTime())) return ''
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>

<style scoped>
/* ========== 全局样式 ========== */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

.app {
  background: #f0f4f8;
  min-height: 100vh;
  padding: 32px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "PingFang SC", "Microsoft YaHei", sans-serif;
  color: #213547;
}

/* ========== 标题样式 ========== */
h1 {
  text-align: center;
  color: #102a43;
  margin-bottom: 32px;
  font-size: 28px;
  font-weight: 700;
}

h3, h4 {
  margin-bottom: 16px;
  color: #102a43;
  font-size: 16px;
}

/* ========== 主容器布局 ========== */
.content {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 16px;
}

/* ========== 表单控件样式 ========== */
.form-area {
  padding: 20px;
  background: #fff;
  border-radius: 12px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group:last-child {
  margin-bottom: 0;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
  color: #102a43;
  font-size: 14px;
}

.input-field,
.select-field {
  width: 100%;
  padding: 12px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  font-size: 14px;
  color: #1a365d;
  transition: all 0.2s;
  background: #fff;
}

.input-field:focus,
.select-field:focus {
  outline: none;
  border-color: #4299e1;
  box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.15);
}

/* 描述文本框样式 */
textarea.input-field {
  resize: vertical;
  min-height: 80px;
}

/* ========== 按钮组样式 ========== */
.button-group {
  display: grid;
  grid-template-columns: 1fr;
  gap: 12px;
  padding: 20px;
}

.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 40px;
  padding: 0 16px;
  border: none;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-blue   { background: linear-gradient(to right, #4299e1, #3182ce); color: white; }
.btn-green  { background: linear-gradient(to right, #48bb78, #38a169); color: white; }
.btn-orange { background: linear-gradient(to right, #ed8936, #dd6b20); color: white; }
.btn-red    { background: linear-gradient(to right, #f56565, #e53e3e); color: white; }

.btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

/* ========== 预览按钮样式 ========== */
.preview-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  padding: 20px;
  background: #fff;
  border-radius: 12px;
  margin-bottom: 16px;
}

.btn-preview {
  padding: 8px 16px;
  background: #edf2f7;
  color: #2d3748;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 14px;
  transition: all 0.2s;
}

.btn-preview.active {
  background: #4299e1;
  color: white;
  border-color: #3182ce;
}

/* ========== 字段显示区域 ========== */
.fields-display {
  padding: 20px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.field-tag {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  margin-bottom: 8px;
}

.field-tag:last-child {
  margin-bottom: 0;
}

.field-info {
  font-size: 14px;
  color: #2d3748;
}

/* ========== 预览区域样式 ========== */
.panel-preview {
  padding: 20px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.preview-code {
  padding: 16px;
  background: #2d3748;
  color: #f7fafc;
  border-radius: 8px;
  font-family: 'Fira Code', monospace;
  font-size: 13px;
  line-height: 1.5;
  overflow: auto;
  max-height: 500px;
}

/* ========== 筛选工具栏样式 ========== */
.filter-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  gap: 16px;
}

.search-box {
  flex: 1;
}

.search-input {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 14px;
  transition: all 0.2s;
}

.search-input:focus {
  outline: none;
  border-color: #4299e1;
  box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.15);
}



/* ========== 表格样式 ========== */
.data-table {
  width: 100%;
  background: #fff;
  border-radius: 12px;
  border-collapse: separate;
  border-spacing: 0;
}

.data-table th,
.data-table td {
  padding: 16px;
  text-align: left;
  border-bottom: 1px solid #e2e8f0;
}

.data-table th {
  background: #f8fafc;
  font-weight: 600;
  color: #2d3748;
  font-size: 14px;
}

.data-table td {
  font-size: 14px;
  color: #4a5568;
}

.description-input {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 14px;
  color: #4a5568;
  background: white;
  transition: all 0.2s;
}

.description-input:focus {
  outline: none;
  border-color: #4299e1;
  box-shadow: 0 0 0 3px rgba(66, 153, 225, 0.15);
}

.description-input::placeholder {
  color: #a0aec0;
}

/* ========== 响应式布局 ========== */
@media (max-width: 1200px) {
  .content {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 0;
  }

  .form-area,
  .button-group,
  .preview-buttons,
  .fields-display,
  .panel-preview {
    margin: 0;
  }
}

/* ========== 空状态提示 ========== */
.empty-message,
.empty-state {
  padding: 40px 20px;
  text-align: center;
  color: #718096;
  font-size: 14px;
}

</style>




