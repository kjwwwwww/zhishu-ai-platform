<!-- 默认消息列表页 -->
<script setup lang="ts">
import { ref, shallowRef } from 'vue';
import { useRoute } from 'vue-router';
import ChatSender from '@/components/ChatSender/index.vue';
import WelecomeText from '@/components/WelecomeText/index.vue';
import { useUserStore } from '@/stores';
import { useChatStore } from '@/stores/modules/chat';
import { useFilesStore } from '@/stores/modules/files';
import { useSessionStore } from '@/stores/modules/session';

import ChatMessageImage from '../chatWithId/components/ChatMessageImage.vue';

const route = useRoute();
const userStore = useUserStore();
const chatStore = useChatStore();
const filesStore = useFilesStore();
const sessionStore = useSessionStore();

const senderValue = ref('');
const senderRef = ref<InstanceType<typeof ChatSender> | null>(null);

const sending = shallowRef<{ content: string; image?: File }>();
let discardPending = false;

async function handleSubmit(content: string, image?: File) {
  if (sending.value)
    return;

  const message = { content, image };
  sending.value = message;
  discardPending = false;
  senderValue.value = '';
  const title = content.trim().slice(0, 10) || '图片提问';
  let queuedSessionId: string | undefined;
  const opened = await sessionStore.createSessionList({
    userId: userStore.userInfo?.userId as number,
    sessionContent: content,
    sessionTitle: title,
    remark: title,
  }, (sessionId) => {
    if (discardPending)
      return;
    queuedSessionId = sessionId;
    chatStore.queueMessage({ sessionId, ...message });
  });

  sending.value = undefined;
  if (!opened && queuedSessionId)
    chatStore.takeMessage(queuedSessionId);

  if (!opened && route.name === 'chat' && userStore.token && !discardPending) {
    senderValue.value = content;
    if (image)
      filesStore.setImage(image);
  }
}

const quickScenarios = [
  {
    badge: '知识中台',
    title: '企业制度与报销规范问答',
    desc: '快速梳理审批流程与合规要点',
    prompt: '请帮我梳理企业员工差旅报销与采购审批流程的关键风控节点，并用 Markdown 表格输出标准执行清单。',
  },
  {
    badge: '智能办公',
    title: '研发迭代周报与汇报大纲',
    desc: '结构化提炼进展、风险与排期',
    prompt: '请作为企业技术负责人，帮我生成一份本周 AI 全栈平台迭代周报模板，包含核心交付、性能指标与下周计划。',
  },
  {
    badge: '合规风控',
    title: '商业合同核心条款风险初审',
    desc: '识别交付验收与违约隐患',
    prompt: '请分析企业软件技术开发合同中最容易踩坑的 5 类验收与知识产权风险条款，并给出甲方修改建议。',
  },
  {
    badge: '研发效能',
    title: 'Java / MySQL 高并发慢查询诊断',
    desc: '索引调优与 Redis 缓存架构建议',
    prompt: '请分析高并发 Spring Boot 3 接口在 MySQL 千万级大表下出现慢查询的常见根因，并给出索引与 Redis 缓存优化方案。',
  },
];

function handleScenarioClick(prompt: string) {
  handleSubmit(prompt);
}

function cancelPending() {
  discardPending = true;
}
</script>

<template>
  <div class="chat-defaul-wrap">
    <WelecomeText v-if="!sending" />
    <div v-else class="first-message">
      <div class="first-message-user">
        <ChatMessageImage v-if="sending.image" :file="sending.image" />
        <span v-if="sending.content">{{ sending.content }}</span>
      </div>
      <Bubble :loading="true" :no-style="true" />
    </div>
    <ChatSender
      ref="senderRef"
      v-model="senderValue"
      :loading="!!sending"
      @submit="handleSubmit"
      @cancel="cancelPending"
    />
    <div v-if="!sending" class="enterprise-scenarios">
      <div class="scenario-header">
        <span class="scenario-eyebrow">智枢 AI · 企业智能办公快捷场景</span>
        <span class="scenario-hint">点击卡片一键体验</span>
      </div>
      <div class="scenario-grid">
        <button
          v-for="item in quickScenarios"
          :key="item.title"
          type="button"
          class="scenario-card"
          @click="handleScenarioClick(item.prompt)"
        >
          <div class="scenario-top">
            <span class="scenario-badge">{{ item.badge }}</span>
            <span class="scenario-arrow">↗</span>
          </div>
          <div class="scenario-title">{{ item.title }}</div>
          <div class="scenario-desc">{{ item.desc }}</div>
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.first-message {
  width: 100%;
  margin-bottom: 16px;
}

.first-message-user {
  width: fit-content;
  max-width: 80%;
  margin-left: auto;
  color: var(--el-text-color-primary);
  white-space: pre-wrap;
}

.chat-defaul-wrap {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  max-width: 800px;
  min-height: 450px;
}

.enterprise-scenarios {
  width: 100%;
  margin-top: 24px;
}

.scenario-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
  padding: 0 4px;
}

.scenario-eyebrow {
  font-size: 13px;
  font-weight: 600;
  color: #475569;
}

.scenario-hint {
  font-size: 12px;
  color: #94a3b8;
}

.scenario-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 12px;
}

@media (max-width: 640px) {
  .scenario-grid {
    grid-template-columns: 1fr;
  }
}

.scenario-card {
  text-align: left;
  padding: 14px 16px;
  border-radius: 14px;
  border: 1px solid #e2e8f0;
  background: rgba(255, 255, 255, 0.92);
  cursor: pointer;
  transition: all 0.2s ease;
}

.scenario-card:hover {
  border-color: #3b82f6;
  background: #f8fafc;
  transform: translateY(-2px);
  box-shadow: 0 8px 20px -12px rgba(37, 99, 235, 0.35);
}

.scenario-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 6px;
}

.scenario-badge {
  font-size: 11px;
  font-weight: 600;
  color: #2563eb;
  background: #eff6ff;
  padding: 2px 8px;
  border-radius: 999px;
}

.scenario-arrow {
  font-size: 13px;
  color: #94a3b8;
}

.scenario-title {
  font-size: 14px;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 4px;
}

.scenario-desc {
  font-size: 12px;
  color: #64748b;
}

</style>
