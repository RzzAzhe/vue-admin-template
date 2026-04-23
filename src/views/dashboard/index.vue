<template>
  <div class="dashboard-container">
    <div class="welcome-section">
      <div class="welcome-text">
        <h2>欢迎回来，{{ name }}！</h2>
        <p>今天是美好的一天，让我们看看您的数据概览。</p>
      </div>
    </div>

    <div class="stats-row">
      <div class="stat-card" v-for="stat in stats" :key="stat.id">
        <div class="stat-icon" :style="{ background: stat.bgColor }">
          <i :class="stat.icon"></i>
        </div>
        <div class="stat-content">
          <div class="stat-value">{{ stat.value }}</div>
          <div class="stat-label">{{ stat.label }}</div>
          <div class="stat-change" :class="stat.change > 0 ? 'positive' : 'negative'">
            <i :class="stat.change > 0 ? 'el-icon-arrow-up' : 'el-icon-arrow-down'"></i>
            {{ Math.abs(stat.change) }}%
            <span>较上月</span>
          </div>
        </div>
      </div>
    </div>

    <div class="chart-section">
      <div class="chart-card">
        <div class="card-header">
          <h3>销售趋势</h3>
          <el-select v-model="chartPeriod" size="small" style="width: 120px;">
            <el-option label="本周" value="week" />
            <el-option label="本月" value="month" />
            <el-option label="本年" value="year" />
          </el-select>
        </div>
        <div class="chart-content">
          <div class="bar-chart">
            <div class="bar-item" v-for="(item, index) in chartData" :key="index">
              <div class="bar-label">{{ item.label }}</div>
              <div class="bar-wrapper">
                <div class="bar-fill" :style="{ height: item.value + '%', background: item.color }"></div>
              </div>
              <div class="bar-value">{{ item.count }}</div>
            </div>
          </div>
        </div>
      </div>

      <div class="chart-card">
        <div class="card-header">
          <h3>最近活动</h3>
          <el-link type="primary">查看全部</el-link>
        </div>
        <div class="activity-list">
          <div class="activity-item" v-for="(activity, index) in activities" :key="index">
            <div class="activity-avatar" :style="{ background: activity.avatarBg }">
              <i :class="activity.icon"></i>
            </div>
            <div class="activity-content">
              <div class="activity-title">{{ activity.title }}</div>
              <div class="activity-time">{{ activity.time }}</div>
            </div>
            <el-tag :type="activity.tagType" size="small">{{ activity.status }}</el-tag>
          </div>
        </div>
      </div>
    </div>

    <div class="table-section">
      <div class="data-table-card">
        <div class="card-header">
          <h3>待处理事项</h3>
          <el-button type="primary" size="small">添加新任务</el-button>
        </div>
        <el-table :data="tasks" style="width: 100%" stripe>
          <el-table-column prop="id" label="编号" width="80" />
          <el-table-column prop="title" label="任务名称" min-width="200" />
          <el-table-column prop="assignee" label="负责人" width="120" />
          <el-table-column prop="priority" label="优先级" width="100">
            <template slot-scope="scope">
              <el-tag :type="scope.row.priority === '高' ? 'danger' : scope.row.priority === '中' ? 'warning' : 'info'" size="small">
                {{ scope.row.priority }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column prop="progress" label="进度" width="150">
            <template slot-scope="scope">
              <el-progress :percentage="scope.row.progress" :stroke-width="10" :color="scope.row.progress === 100 ? '#10b981' : '#6366f1'" />
            </template>
          </el-table-column>
          <el-table-column prop="status" label="状态" width="100">
            <template slot-scope="scope">
              <el-tag :type="scope.row.status === '进行中' ? 'primary' : scope.row.status === '已完成' ? 'success' : 'info'" size="small">
                {{ scope.row.status }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column label="操作" width="120">
            <template slot-scope="scope">
              <el-button type="text" size="small">编辑</el-button>
              <el-button type="text" size="small" style="color: #ef4444;">删除</el-button>
            </template>
          </el-table-column>
        </el-table>
      </div>
    </div>
  </div>
</template>

<script>
import { mapGetters } from 'vuex'

export default {
  name: 'Dashboard',
  data() {
    return {
      chartPeriod: 'month',
      stats: [
        { id: 1, label: '总用户数', value: '12,845', change: 12.5, icon: 'el-icon-user', bgColor: 'linear-gradient(135deg, #6366f1 0%, #4f46e5 100%)' },
        { id: 2, label: '今日订单', value: '1,234', change: 8.2, icon: 'el-icon-s-order', bgColor: 'linear-gradient(135deg, #10b981 0%, #059669 100%)' },
        { id: 3, label: '本月收入', value: '¥98,456', change: -3.1, icon: 'el-icon-money', bgColor: 'linear-gradient(135deg, #f59e0b 0%, #d97706 100%)' },
        { id: 4, label: '转化率', value: '3.24%', change: 15.8, icon: 'el-icon-data-analysis', bgColor: 'linear-gradient(135deg, #ef4444 0%, #dc2626 100%)' }
      ],
      chartData: [
        { label: '周一', value: 65, count: '6.5K', color: '#6366f1' },
        { label: '周二', value: 45, count: '4.5K', color: '#818cf8' },
        { label: '周三', value: 80, count: '8.0K', color: '#6366f1' },
        { label: '周四', value: 55, count: '5.5K', color: '#818cf8' },
        { label: '周五', value: 90, count: '9.0K', color: '#6366f1' },
        { label: '周六', value: 70, count: '7.0K', color: '#818cf8' },
        { label: '周日', value: 50, count: '5.0K', color: '#a5b4fc' }
      ],
      activities: [
        { title: '新用户注册：张三', time: '2分钟前', icon: 'el-icon-user', avatarBg: '#dbeafe', status: '成功', tagType: 'success' },
        { title: '订单 #1024 已支付', time: '15分钟前', icon: 'el-icon-s-goods', avatarBg: '#fef3c7', status: '进行中', tagType: 'warning' },
        { title: '系统备份完成', time: '1小时前', icon: 'el-icon-download', avatarBg: '#d1fae5', status: '成功', tagType: 'success' },
        { title: '库存预警：产品A', time: '2小时前', icon: 'el-icon-warning', avatarBg: '#fee2e2', status: '警告', tagType: 'danger' },
        { title: '新评论：产品反馈', time: '3小时前', icon: 'el-icon-chat-dot-round', avatarBg: '#e0e7ff', status: '待处理', tagType: 'info' }
      ],
      tasks: [
        { id: 'T001', title: '优化首页加载速度', assignee: '张三', priority: '高', progress: 80, status: '进行中' },
        { id: 'T002', title: '修复用户登录Bug', assignee: '李四', priority: '高', progress: 100, status: '已完成' },
        { id: 'T003', title: '新增数据导出功能', assignee: '王五', priority: '中', progress: 45, status: '进行中' },
        { id: 'T004', title: '更新API文档', assignee: '赵六', priority: '低', progress: 20, status: '待开始' },
        { id: 'T005', title: '性能测试优化', assignee: '钱七', priority: '中', progress: 60, status: '进行中' }
      ]
    }
  },
  computed: {
    ...mapGetters([
      'name'
    ])
  }
}
</script>

<style lang="scss" scoped>
.dashboard-container {
  padding: 24px;
  background: #f8fafc;
  min-height: calc(100vh - 56px);
}

.welcome-section {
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

.stats-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 24px;
}

.stat-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 24px;
  display: flex;
  align-items: center;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);
  transition: transform 0.2s ease, box-shadow 0.2s ease;

  &:hover {
    transform: translateY(-4px);
    box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
  }

  .stat-icon {
    width: 56px;
    height: 56px;
    border-radius: 14px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 16px;

    i {
      font-size: 24px;
      color: #fff;
    }
  }

  .stat-content {
    flex: 1;

    .stat-value {
      font-size: 28px;
      font-weight: 700;
      color: #1e293b;
      line-height: 1.2;
      margin-bottom: 4px;
    }

    .stat-label {
      font-size: 14px;
      color: #64748b;
      font-weight: 500;
      margin-bottom: 8px;
    }

    .stat-change {
      font-size: 13px;
      font-weight: 500;
      display: flex;
      align-items: center;

      i {
        margin-right: 4px;
      }

      span {
        color: #94a3b8;
        margin-left: 4px;
      }

      &.positive {
        color: #10b981;
      }

      &.negative {
        color: #ef4444;
      }
    }
  }
}

.chart-section {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 24px;
  margin-bottom: 24px;
}

.chart-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);

  .card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;

    h3 {
      font-size: 17px;
      font-weight: 600;
      color: #1e293b;
      margin: 0;
    }
  }
}

.bar-chart {
  display: flex;
  justify-content: space-around;
  align-items: flex-end;
  height: 220px;
  padding: 20px 0;

  .bar-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 12%;

    .bar-label {
      font-size: 13px;
      color: #64748b;
      margin-bottom: 8px;
      font-weight: 500;
    }

    .bar-wrapper {
      width: 32px;
      height: 160px;
      background: #f1f5f9;
      border-radius: 8px;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: flex-end;

      .bar-fill {
        width: 100%;
        border-radius: 8px 8px 0 0;
        transition: height 0.5s ease;
      }
    }

    .bar-value {
      font-size: 12px;
      color: #64748b;
      margin-top: 8px;
      font-weight: 600;
    }
  }
}

.activity-list {
  .activity-item {
    display: flex;
    align-items: center;
    padding: 12px 0;
    border-bottom: 1px solid #f1f5f9;

    &:last-child {
      border-bottom: none;
    }

    .activity-avatar {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-right: 12px;

      i {
        font-size: 18px;
        color: #475569;
      }
    }

    .activity-content {
      flex: 1;

      .activity-title {
        font-size: 14px;
        color: #1e293b;
        font-weight: 500;
        margin-bottom: 2px;
      }

      .activity-time {
        font-size: 12px;
        color: #94a3b8;
      }
    }
  }
}

.table-section {
  .data-table-card {
    background: #ffffff;
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);

    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;

      h3 {
        font-size: 17px;
        font-weight: 600;
        color: #1e293b;
        margin: 0;
      }
    }
  }
}

@media (max-width: 1400px) {
  .stats-row {
    grid-template-columns: repeat(2, 1fr);
  }

  .chart-section {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .stats-row {
    grid-template-columns: 1fr;
  }
}
</style>
