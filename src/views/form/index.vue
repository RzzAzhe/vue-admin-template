<template>
  <div class="form-container">
    <div class="page-header">
      <h2>活动创建</h2>
      <p>填写以下信息来创建一个新的营销活动</p>
    </div>

    <el-row :gutter="24">
      <el-col :span="16">
        <div class="form-card">
          <div class="card-title">基本信息</div>
          <el-form ref="form" :model="form" :rules="rules" label-width="100px">
            <el-form-item label="活动名称" prop="name">
              <el-input v-model="form.name" placeholder="请输入活动名称" size="large" />
            </el-form-item>

            <el-row :gutter="20">
              <el-col :span="12">
                <el-form-item label="活动区域" prop="region">
                  <el-select v-model="form.region" placeholder="请选择活动区域" size="large" style="width: 100%;">
                    <el-option label="华东区域" value="shanghai" />
                    <el-option label="华北区域" value="beijing" />
                    <el-option label="华南区域" value="guangzhou" />
                    <el-option label="西南区域" value="chengdu" />
                  </el-select>
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="活动类型" prop="type">
                  <el-select v-model="form.activityType" placeholder="请选择活动类型" size="large" style="width: 100%;">
                    <el-option label="新品发布" value="new" />
                    <el-option label="限时折扣" value="discount" />
                    <el-option label="满减优惠" value="full-reduction" />
                    <el-option label="会员专享" value="member" />
                  </el-select>
                </el-form-item>
              </el-col>
            </el-row>

            <el-form-item label="活动时间">
              <el-date-picker
                v-model="form.dateRange"
                type="daterange"
                range-separator="至"
                start-placeholder="开始日期"
                end-placeholder="结束日期"
                size="large"
                style="width: 100%;"
              />
            </el-form-item>

            <el-row :gutter="20">
              <el-col :span="12">
                <el-form-item label="预算金额">
                  <el-input-number v-model="form.budget" :min="0" :max="1000000" size="large" style="width: 100%;" />
                </el-form-item>
              </el-col>
              <el-col :span="12">
                <el-form-item label="参与人数">
                  <el-input-number v-model="form.expectedParticipants" :min="0" :max="100000" size="large" style="width: 100%;" />
                </el-form-item>
              </el-col>
            </el-row>

            <el-form-item label="即时配送">
              <el-switch v-model="form.delivery" active-text="开启" inactive-text="关闭" />
            </el-form-item>

            <el-form-item label="活动性质">
              <el-checkbox-group v-model="form.checkTypes">
                <el-checkbox label="线上活动">线上活动</el-checkbox>
                <el-checkbox label="促销活动">促销活动</el-checkbox>
                <el-checkbox label="线下活动">线下活动</el-checkbox>
                <el-checkbox label="品牌曝光">品牌曝光</el-checkbox>
              </el-checkbox-group>
            </el-form-item>

            <el-form-item label="资源选择">
              <el-radio-group v-model="form.resource">
                <el-radio label="sponsor">赞助商</el-radio>
                <el-radio label="venue">场地</el-radio>
                <el-radio label="both">两者都要</el-radio>
              </el-radio-group>
            </el-form-item>

            <el-form-item label="活动描述">
              <el-input v-model="form.desc" type="textarea" :rows="4" placeholder="请详细描述活动内容、目标和预期效果..." size="large" />
            </el-form-item>

            <el-form-item label="优先级">
              <el-rate v-model="form.priority" :max="5" show-text :texts="['低', '较低', '中', '较高', '高']" />
            </el-form-item>

            <el-form-item>
              <el-button type="primary" size="large" @click="onSubmit" :loading="loading">
                <i class="el-icon-check"></i> 提交活动
              </el-button>
              <el-button size="large" @click="onReset">
                <i class="el-icon-refresh"></i> 重置表单
              </el-button>
              <el-button size="large" @click="onCancel">
                取消
              </el-button>
            </el-form-item>
          </el-form>
        </div>
      </el-col>

      <el-col :span="8">
        <div class="sidebar-cards">
          <div class="info-card">
            <div class="info-card-header">
              <i class="el-icon-info"></i>
              <span>活动统计</span>
            </div>
            <div class="info-card-content">
              <div class="stat-item">
                <span class="stat-label">进行中活动</span>
                <span class="stat-value">12</span>
              </div>
              <div class="stat-item">
                <span class="stat-label">已完成活动</span>
                <span class="stat-value">45</span>
              </div>
              <div class="stat-item">
                <span class="stat-label">本月新增</span>
                <span class="stat-value">8</span>
              </div>
            </div>
          </div>

          <div class="info-card">
            <div class="info-card-header">
              <i class="el-icon-lightning"></i>
              <span>快速操作</span>
            </div>
            <div class="info-card-content">
              <el-button type="text" style="width: 100%; text-align: left; padding: 10px 0; border-bottom: 1px solid #f1f5f9;">
                <i class="el-icon-document-copy" style="margin-right: 8px;"></i>
                从模板创建
              </el-button>
              <el-button type="text" style="width: 100%; text-align: left; padding: 10px 0; border-bottom: 1px solid #f1f5f9;">
                <i class="el-icon-time" style="margin-right: 8px;"></i>
                查看历史活动
              </el-button>
              <el-button type="text" style="width: 100%; text-align: left; padding: 10px 0; border-bottom: 1px solid #f1f5f9;">
                <i class="el-icon-s-custom" style="margin-right: 8px;"></i>
                活动类型设置
              </el-button>
              <el-button type="text" style="width: 100%; text-align: left; padding: 10px 0;">
                <i class="el-icon-question" style="margin-right: 8px;"></i>
                使用帮助
              </el-button>
            </div>
          </div>

          <div class="info-card">
            <div class="info-card-header">
              <i class="el-icon-star-on"></i>
              <span>最近使用模板</span>
            </div>
            <div class="info-card-content">
              <div class="template-item">
                <div class="template-icon" style="background: #dbeafe;">
                  <i class="el-icon-present" style="color: #2563eb;"></i>
                </div>
                <div class="template-info">
                  <div class="template-name">双十一大促</div>
                  <div class="template-desc">上次使用: 2天前</div>
                </div>
              </div>
              <div class="template-item">
                <div class="template-icon" style="background: #d1fae5;">
                  <i class="el-icon-s-goods" style="color: #059669;"></i>
                </div>
                <div class="template-info">
                  <div class="template-name">新品发布</div>
                  <div class="template-desc">上次使用: 1周前</div>
                </div>
              </div>
              <div class="template-item">
                <div class="template-icon" style="background: #fef3c7;">
                  <i class="el-icon-star-off" style="color: #d97706;"></i>
                </div>
                <div class="template-info">
                  <div class="template-name">会员日活动</div>
                  <div class="template-desc">上次使用: 2周前</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<script>
export default {
  name: 'Form',
  data() {
    const validateName = (rule, value, callback) => {
      if (!value) {
        return callback(new Error('请输入活动名称'))
      }
      if (value.length < 2) {
        return callback(new Error('活动名称至少2个字符'))
      }
      callback()
    }

    const validateRegion = (rule, value, callback) => {
      if (!value) {
        return callback(new Error('请选择活动区域'))
      }
      callback()
    }

    return {
      loading: false,
      form: {
        name: '2024年春季新品发布会',
        region: 'shanghai',
        activityType: 'new',
        dateRange: [],
        budget: 50000,
        expectedParticipants: 500,
        delivery: true,
        checkTypes: ['线上活动', '促销活动'],
        resource: 'both',
        desc: '本次活动旨在推广2024年春季新品系列，通过线上线下结合的方式，提升品牌知名度和产品销量。活动将持续两周，预计覆盖目标用户群体5000人以上。',
        priority: 4
      },
      rules: {
        name: [
          { required: true, validator: validateName, trigger: 'blur' }
        ],
        region: [
          { required: true, validator: validateRegion, trigger: 'change' }
        ]
      }
    }
  },
  created() {
    const today = new Date()
    const nextWeek = new Date(today.getTime() + 7 * 24 * 60 * 60 * 1000)
    this.form.dateRange = [today, nextWeek]
  },
  methods: {
    onSubmit() {
      this.$refs.form.validate(valid => {
        if (valid) {
          this.loading = true
          setTimeout(() => {
            this.loading = false
            this.$message.success('活动创建成功！')
          }, 1000)
        } else {
          this.$message.error('请完善表单信息')
        }
      })
    },
    onReset() {
      this.$refs.form.resetFields()
      this.$message({
        message: '表单已重置',
        type: 'info'
      })
    },
    onCancel() {
      this.$confirm('确定要取消吗？未保存的内容将丢失。', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '继续编辑',
        type: 'warning'
      }).then(() => {
        this.$message('已取消操作')
      }).catch(() => {
        this.$message('继续编辑表单')
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.form-container {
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

.form-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 28px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);

  .card-title {
    font-size: 18px;
    font-weight: 600;
    color: #1e293b;
    margin-bottom: 24px;
    padding-bottom: 16px;
    border-bottom: 1px solid #f1f5f9;
  }
}

.sidebar-cards {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.info-card {
  background: #ffffff;
  border-radius: 16px;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.05), 0 1px 2px 0 rgba(0, 0, 0, 0.03);

  .info-card-header {
    display: flex;
    align-items: center;
    padding: 16px 20px;
    border-bottom: 1px solid #f1f5f9;
    font-weight: 600;
    color: #1e293b;

    i {
      margin-right: 8px;
      color: #6366f1;
      font-size: 18px;
    }
  }

  .info-card-content {
    padding: 16px 20px;
  }

  .stat-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    border-bottom: 1px solid #f1f5f9;

    &:last-child {
      border-bottom: none;
    }

    .stat-label {
      font-size: 14px;
      color: #64748b;
    }

    .stat-value {
      font-size: 20px;
      font-weight: 700;
      color: #1e293b;
    }
  }
}

.template-item {
  display: flex;
  align-items: center;
  padding: 12px 0;
  border-bottom: 1px solid #f1f5f9;

  &:last-child {
    border-bottom: none;
  }

  .template-icon {
    width: 40px;
    height: 40px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-right: 12px;

    i {
      font-size: 18px;
    }
  }

  .template-name {
    font-size: 14px;
    font-weight: 500;
    color: #1e293b;
    margin-bottom: 2px;
  }

  .template-desc {
    font-size: 12px;
    color: #94a3b8;
  }
}

.line {
  text-align: center;
  line-height: 40px;
  color: #94a3b8;
}
</style>
