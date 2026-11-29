<script setup lang="ts">
import { computed, h, ref, watch } from "vue";
import { NInput, useDialog, useMessage } from "naive-ui";
import { api, ApiError, type AdminReport, type AdminReportStatus, type AdminReviewDetail } from "@/api";
import AdminSidebar from "@/components/admin/AdminSidebar.vue";
import AdminPagination from "@/components/admin/AdminPagination.vue";
import { useUserStore } from "@/stores/user";

const user = useUserStore();
const dialog = useDialog();
const message = useMessage();
const statuses: { value: AdminReportStatus; label: string }[] = [
  { value: "pending", label: "待处理" },
  { value: "resolved", label: "已下架" },
  { value: "dismissed", label: "已驳回" },
];
const reasons: Record<string, string> = {
  spam: "垃圾广告或营销",
  harassment: "人身攻击或骚扰",
  privacy: "泄露个人或企业隐私",
  misinformation: "虚假或误导性信息",
  inappropriate: "其他不当内容",
};

const status = ref<AdminReportStatus>("pending");
const reports = ref<AdminReport[]>([]);
const page = ref(1);
const pageSize = ref(20);
const loading = ref(false);
const error = ref("");
const handlingId = ref<number | null>(null);
const detailOpen = ref(false);
const detailLoading = ref(false);
const detailError = ref("");
const detail = ref<AdminReviewDetail | null>(null);
let listRequest = 0;
let detailRequest = 0;

const pageItems = computed(() => reports.value.slice((page.value - 1) * pageSize.value, page.value * pageSize.value));

async function load() {
  const request = ++listRequest;
  loading.value = true;
  error.value = "";
  try {
    const items = await api.adminReports(status.value);
    if (request !== listRequest) return;
    reports.value = items;
    page.value = Math.min(page.value, Math.max(1, Math.ceil(items.length / pageSize.value)));
  } catch (cause) {
    if (request === listRequest) error.value = cause instanceof Error ? cause.message : "举报列表加载失败。";
  } finally {
    if (request === listRequest) loading.value = false;
  }
}

watch(status, () => {
  page.value = 1;
  reports.value = [];
  void load();
}, { immediate: true });

async function openDetail(report: AdminReport) {
  const request = ++detailRequest;
  detailOpen.value = true;
  detailLoading.value = true;
  detailError.value = "";
  detail.value = null;
  try {
    const result = await api.adminReviewDetail(report.targetType, report.targetId);
    if (request === detailRequest) detail.value = result;
  } catch (cause) {
    if (request === detailRequest) detailError.value = cause instanceof Error ? cause.message : "内容加载失败。";
  } finally {
    if (request === detailRequest) detailLoading.value = false;
  }
}

function confirm(report: AdminReport, decision: "dismiss" | "remove") {
  const remove = decision === "remove";
  const note = ref("");
  dialog.warning({
    title: remove ? "下架被举报内容" : "驳回举报",
    content: () => h(NInput, {
      type: "textarea",
      value: note.value,
      maxlength: 500,
      placeholder: "处理备注（选填）",
      onUpdateValue: value => { note.value = value; },
    }),
    positiveText: remove ? "确认下架" : "确认驳回",
    negativeText: "取消",
    onPositiveClick: async () => {
      if (handlingId.value !== null) return false;
      handlingId.value = report.id;
      try {
        await api.handleAdminReport(report.id, decision, note.value.trim());
        message.success(remove ? "内容已下架" : "举报已驳回");
        await load();
      } catch (cause) {
        message.error(cause instanceof Error ? cause.message : "举报处理失败。");
        if (cause instanceof ApiError && cause.status === 409) {
          await load();
          return true;
        }
        return false;
      } finally {
        handlingId.value = null;
      }
      return true;
    },
  });
}
</script>

<template>
  <div class="flex h-screen overflow-hidden bg-canvas text-ink">
    <AdminSidebar :nickname="user.user?.nickname" @home="$router.push('/')" />
    <section class="admin-reports" aria-labelledby="admin-reports-title">
      <header class="report-toolbar">
        <h1 id="admin-reports-title">举报处理</h1>
        <button type="button" :disabled="loading || handlingId !== null" @click="load">刷新</button>
      </header>
      <nav class="report-filters" aria-label="举报状态">
        <button v-for="option in statuses" :key="option.value" type="button"
          :aria-pressed="status === option.value" :disabled="handlingId !== null" @click="status = option.value">
          {{ option.label }}
        </button>
      </nav>

      <p v-if="error" role="alert">{{ error }}</p>
      <p v-else-if="loading" role="status">正在读取举报…</p>
      <p v-else-if="!pageItems.length">当前没有该状态的举报。</p>
      <div v-else class="report-list">
        <article v-for="report in pageItems" :key="report.id" class="report-entry" :data-report-id="report.id">
          <p class="report-meta">{{ report.targetType === "question" ? "问题" : "回答" }} · {{ (report.handledAt ?? report.createdAt).replace("T", " ").slice(0, 16) }}</p>
          <h2>{{ report.targetTitle || "查看被举报的内容" }}</h2>
          <p v-if="report.targetExcerpt" class="report-excerpt">{{ report.targetExcerpt }}</p>
          <p><strong>举报原因</strong> {{ reasons[report.reason] ?? report.reason }}</p>
          <p v-if="report.detail"><strong>补充说明</strong> {{ report.detail }}</p>
          <div class="report-actions">
            <button type="button" @click="openDetail(report)">查看内容</button>
            <template v-if="status === 'pending'">
              <button type="button" :disabled="handlingId !== null" @click="confirm(report, 'dismiss')">驳回举报</button>
              <button type="button" class="report-remove" :disabled="handlingId !== null" @click="confirm(report, 'remove')">下架内容</button>
            </template>
          </div>
        </article>
        <AdminPagination
          v-model:page="page"
          :total="reports.length"
          :page-size="pageSize"
          @update:page-size="pageSize = $event; page = 1"
        />
      </div>
    </section>
    <n-modal v-model:show="detailOpen" preset="card" title="被举报的内容" class="report-content-modal">
      <p v-if="detailLoading" role="status">正在读取内容…</p>
      <p v-else-if="detailError" role="alert">{{ detailError }}</p>
      <template v-else-if="detail">
        <h2>{{ detail.item.title || detail.item.questionTitle }}</h2>
        <p class="report-meta">{{ detail.item.authorNickname }}</p>
        <p class="report-full-body">{{ detail.item.body }}</p>
      </template>
    </n-modal>
  </div>
</template>

<style scoped>
.admin-reports { flex: 1; min-width: 0; overflow: auto; padding: 24px; }
.report-toolbar, .report-filters, .report-actions { display: flex; align-items: center; flex-wrap: wrap; gap: 8px; }
.report-toolbar { justify-content: space-between; margin-bottom: 12px; }
.report-toolbar h1 { margin: 0; font-size: 24px; }
.report-filters { margin-bottom: 16px; }
.report-filters button[aria-pressed="true"] { background: #e6f0ff; color: #245caf; }
.report-list { display: grid; gap: 10px; }
.report-entry { padding: 15px; border: 1px solid var(--color-border-default); border-radius: 8px; background: var(--color-bg-surface); }
.report-entry h2 { margin: 5px 0; font-size: 17px; overflow-wrap: anywhere; }
.report-entry p { margin: 5px 0; overflow-wrap: anywhere; }
.report-meta, .report-excerpt { color: var(--color-text-muted); }
.report-meta { font-size: 13px; }
.report-actions { margin-top: 12px; }
.report-remove { color: var(--color-danger); }
.report-full-body { white-space: pre-wrap; overflow-wrap: anywhere; }
:global(.report-content-modal) { width: min(720px, calc(100vw - 32px)); }
</style>
