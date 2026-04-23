<template>
  <div class="tree-container">
    <div class="page-header">
      <h2>组织架构管理</h2>
      <p>管理公司部门和人员的层级结构</p>
    </div>

    <el-row :gutter="24">
      <el-col :span="8">
        <div class="tree-card">
          <div class="card-title">
            <span>组织结构</span>
            <el-button-group size="small">
              <el-button type="primary" icon="el-icon-plus" @click="handleAdd">新增</el-button>
              <el-button icon="el-icon-refresh" @click="handleRefresh">刷新</el-button>
            </el-button-group>
          </div>
          <div class="search-box">
            <el-input
              v-model="filterText"
              placeholder="搜索部门或人员..."
              prefix-icon="el-icon-search"
              clearable
            />
          </div>
          <el-tree
            ref="treeRef"
            :data="treeData"
            :props="defaultProps"
            :filter-node-method="filterNode"
            :default-expand-all="true"
            highlight-current
            node-key="id"
            @node-click="handleNodeClick"
          >
            <span class="custom-tree-node" slot-scope="{ node, data }">
              <span class="node-icon">
                <i :class="data.type === 'dept' ? 'el-icon-office-building' : 'el-icon-user'" />
              </span>
              <span class="node-label">{{ node.label }}</span>
              <span class="node-actions" v-if="data.type === 'dept'">
                <el-tag v-if="data.count" size="mini" type="info">{{ data.count }}人</el-tag>
              </span>
            </span>
          </el-tree>
        </div>
      </el-col>

      <el-col :span="16">
        <div class="detail-card">
          <div class="card-title">
            <span v-if="currentNode">部门详情</span>
            <span v-else>选择节点查看详情</span>
          </div>

          <div class="empty-state" v-if="!currentNode">
            <i class="el-icon-s-home"></i>
            <p>请在左侧选择一个部门或人员</p>
          </div>

          <div v-else>
            <div class="dept-info">
              <div class="info-header">
                <div
                  class="dept-icon"
                  :style="{ background: currentNode.type === 'dept' ? '#eef2ff' : '#d1fae5' }"
                >
                  <i
                    :class="currentNode.type === 'dept' ? 'el-icon-office-building' : 'el-icon-user'"
                    :style="{ color: currentNode.type === 'dept' ? '#6366f1' : '#10b981' }"
                  />
                </div>
                <div class="dept-meta">
                  <h3>{{ currentNode.label }}</h3>
                  <p>{{ currentNode.type === 'dept' ? '部门' : '员工' }}</p>
                </div>
              </div>
            </div>

            <el-divider />

            <div class="info-section" v-if="currentNode.type === 'dept'">
              <h4>基本信息</h4>
              <el-descriptions :column="2" border>
                <el-descriptions-item label="部门名称">{{ currentNode.label }}</el-descriptions-item>
                <el-descriptions-item label="部门人数">{{ currentNode.count || 0 }}人</el-descriptions-item>
                <el-descriptions-item label="部门负责人">{{ currentNode.manager || '未指定' }}</el-descriptions-item>
                <el-descriptions-item label="创建时间">{{ currentNode.createTime || '2024-01-01' }}</el-descriptions-item>
              </el-descriptions>
            </div>

            <div class="info-section" v-else>
              <h4>员工信息</h4>
              <el-descriptions :column="2" border>
                <el-descriptions-item label="姓名">{{ currentNode.label }}</el-descriptions-item>
                <el-descriptions-item label="工号">{{ currentNode.empId || 'E00001' }}</el-descriptions-item>
                <el-descriptions-item label="职位">{{ currentNode.position || '员工' }}</el-descriptions-item>
                <el-descriptions-item label="部门">{{ currentNode.dept || '技术部' }}</el-descriptions-item>
                <el-descriptions-item label="邮箱">{{ currentNode.email || 'employee@company.com' }}</el-descriptions-item>
                <el-descriptions-item label="入职日期">{{ currentNode.joinDate || '2023-06-15' }}</el-descriptions-item>
              </el-descriptions>
            </div>

            <el-divider />

            <div class="action-section">
              <el-button type="primary" icon="el-icon-edit">编辑</el-button>
              <el-button icon="el-icon-plus">添加子节点</el-button>
              <el-button type="danger" icon="el-icon-delete">删除</el-button>
            </div>
          </div>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<script>
export default {
  name: 'Tree',
  data() {
    return {
      filterText: '',
      currentNode: null,
      defaultProps: {
        children: 'children',
        label: 'label'
      },
      treeData: [
        {
          id: 1,
          label: '总公司',
          type: 'dept',
          count: 156,
          manager: '张总',
          createTime: '2020-01-01',
          children: [
            {
              id: 11,
              label: '技术中心',
              type: 'dept',
              count: 45,
              manager: '李总监',
              createTime: '2020-03-15',
              children: [
                {
                  id: 111,
                  label: '前端开发组',
                  type: 'dept',
                  count: 12,
                  manager: '王经理',
                  createTime: '2020-04-01',
                  children: [
                    { id: 1111, label: '张三', type: 'user', empId: 'E001', position: '高级前端工程师', dept: '前端开发组', email: 'zhangsan@company.com', joinDate: '2021-05-10' },
                    { id: 1112, label: '李四', type: 'user', empId: 'E002', position: '前端工程师', dept: '前端开发组', email: 'lisi@company.com', joinDate: '2022-03-15' },
                    { id: 1113, label: '王五', type: 'user', empId: 'E003', position: '初级前端工程师', dept: '前端开发组', email: 'wangwu@company.com', joinDate: '2023-07-20' }
                  ]
                },
                {
                  id: 112,
                  label: '后端开发组',
                  type: 'dept',
                  count: 15,
                  manager: '赵经理',
                  createTime: '2020-04-01',
                  children: [
                    { id: 1121, label: '钱七', type: 'user', empId: 'E004', position: '架构师', dept: '后端开发组', email: 'qianqi@company.com', joinDate: '2020-06-01' },
                    { id: 1122, label: '孙八', type: 'user', empId: 'E005', position: '高级后端工程师', dept: '后端开发组', email: 'sunba@company.com', joinDate: '2021-08-15' }
                  ]
                },
                {
                  id: 113,
                  label: '测试组',
                  type: 'dept',
                  count: 8,
                  manager: '周经理',
                  createTime: '2020-05-01',
                  children: [
                    { id: 1131, label: '吴九', type: 'user', empId: 'E006', position: '测试主管', dept: '测试组', email: 'wujiu@company.com', joinDate: '2020-05-10' }
                  ]
                }
              ]
            },
            {
              id: 12,
              label: '产品中心',
              type: 'dept',
              count: 25,
              manager: '刘总监',
              createTime: '2020-02-20',
              children: [
                {
                  id: 121,
                  label: '产品设计组',
                  type: 'dept',
                  count: 10,
                  manager: '郑经理',
                  createTime: '2020-03-01',
                  children: [
                    { id: 1211, label: '郑十一', type: 'user', empId: 'E007', position: '产品经理', dept: '产品设计组', email: 'zheng11@company.com', joinDate: '2021-01-20' },
                    { id: 1212, label: '冯十二', type: 'user', empId: 'E008', position: 'UI设计师', dept: '产品设计组', email: 'feng12@company.com', joinDate: '2022-04-10' }
                  ]
                },
                {
                  id: 122,
                  label: '用户研究组',
                  type: 'dept',
                  count: 8,
                  manager: '陈经理',
                  createTime: '2020-06-01',
                  children: [
                    { id: 1221, label: '陈十三', type: 'user', empId: 'E009', position: '用户研究员', dept: '用户研究组', email: 'chen13@company.com', joinDate: '2021-11-05' }
                  ]
                }
              ]
            },
            {
              id: 13,
              label: '市场部',
              type: 'dept',
              count: 30,
              manager: '杨总监',
              createTime: '2020-01-15',
              children: [
                {
                  id: 131,
                  label: '品牌推广组',
                  type: 'dept',
                  count: 12,
                  manager: '黄经理',
                  createTime: '2020-02-01',
                  children: [
                    { id: 1311, label: '黄十四', type: 'user', empId: 'E010', position: '品牌经理', dept: '品牌推广组', email: 'huang14@company.com', joinDate: '2020-08-15' }
                  ]
                },
                {
                  id: 132,
                  label: '数字营销组',
                  type: 'dept',
                  count: 10,
                  manager: '赵经理',
                  createTime: '2020-03-01',
                  children: [
                    { id: 1321, label: '赵十五', type: 'user', empId: 'E011', position: '数字营销专家', dept: '数字营销组', email: 'zhao15@company.com', joinDate: '2021-03-20' }
                  ]
                }
              ]
            },
            {
              id: 14,
              label: '人力资源部',
              type: 'dept',
              count: 18,
              manager: '马总监',
              createTime: '2020-01-10',
              children: [
                {
                  id: 141,
                  label: '招聘组',
                  type: 'dept',
                  count: 6,
                  manager: '林经理',
                  createTime: '2020-01-15',
                  children: [
                    { id: 1411, label: '林十六', type: 'user', empId: 'E012', position: '招聘主管', dept: '招聘组', email: 'lin16@company.com', joinDate: '2020-04-01' }
                  ]
                },
                {
                  id: 142,
                  label: '培训发展组',
                  type: 'dept',
                  count: 5,
                  manager: '徐经理',
                  createTime: '2020-02-01',
                  children: [
                    { id: 1421, label: '徐十七', type: 'user', empId: 'E013', position: '培训经理', dept: '培训发展组', email: 'xu17@company.com', joinDate: '2020-05-10' }
                  ]
                }
              ]
            }
          ]
        }
      ]
    }
  },
  watch: {
    filterText(val) {
      this.$refs.treeRef.filter(val)
    }
  },
  methods: {
    filterNode(value, data) {
      if (!value) return true
      return data.label.indexOf(value) !== -1
    },
    handleNodeClick(data) {
      this.currentNode = data
    },
    handleAdd() {
      this.$message('添加功能开发中...')
    },
    handleRefresh() {
      this.$message.success('刷新成功！')
    }
  }
}
</script>

<style lang="scss" scoped>
.tree-container {
  padding: 24px;
  background: #f8fafc;
  min-height: calc(100vh - 56px);
}

.page-header {
  margin-bottom: 24px;

  h2 {
    font-size: 24px;
    font-weight: 700;
    color: #1e293b;
    margin: 0 0 8px 0;
  }

  p {
    font-size: 15px;
    color: #64748b;
    margin: 0;
  }
}

.tree-card,
.detail-card {
  background: #ffffff;
  border-radius: 16px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);
  height: 100%;
  min-height: 600px;
}

.card-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #f1f5f9;
  font-weight: 600;
  color: #1e293b;
  font-size: 15px;
}

.search-box {
  padding: 16px 20px;
  border-bottom: 1px solid #f1f5f9;
}

.custom-tree-node {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 14px;
  padding-right: 8px;

  .node-icon {
    margin-right: 8px;
    color: #6366f1;
  }

  .node-label {
    flex: 1;
  }
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 80px 20px;
  color: #94a3b8;

  i {
    font-size: 48px;
    margin-bottom: 16px;
    color: #cbd5e1;
  }

  p {
    font-size: 14px;
    margin: 0;
  }
}

.dept-info {
  padding: 20px;

  .info-header {
    display: flex;
    align-items: center;

    .dept-icon {
      width: 56px;
      height: 56px;
      border-radius: 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-right: 16px;

      i {
        font-size: 28px;
      }
    }

    .dept-meta {
      h3 {
        font-size: 18px;
        font-weight: 600;
        color: #1e293b;
        margin: 0 0 4px 0;
      }

      p {
        font-size: 14px;
        color: #64748b;
        margin: 0;
      }
    }
  }
}

.info-section {
  padding: 0 20px;

  h4 {
    font-size: 14px;
    font-weight: 600;
    color: #1e293b;
    margin: 0 0 16px 0;
  }
}

.action-section {
  padding: 20px;
  display: flex;
  gap: 12px;
}
</style>
