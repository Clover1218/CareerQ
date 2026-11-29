<script setup lang="ts">
import AdminIcon from "./AdminIcon.vue";

defineProps<{
  nickname?: string | null;
}>();

const emit = defineEmits<{
  home: [];
}>();

function initial(name?: string | null): string {
  return (name ?? "运").trim().slice(0, 1);
}
</script>

<template>
  <aside
    class="sticky top-0 flex h-screen w-60 flex-none flex-col justify-between border-0 border-r border-solid border-line bg-surface p-4"
  >
    <div class="flex flex-col">
      <button
        class="flex h-16 w-[207px] cursor-pointer items-center gap-2.5 border-0 bg-transparent px-4 py-0 hover:bg-transparent"
        type="button"
        aria-label="返回公开问答"
        @click="emit('home')"
      >
        <AdminIcon name="logo" :size="32" />
        <span class="whitespace-nowrap text-24 font-bold leading-8 text-[#5b94f5]">CareerQ</span>
      </button>

      <nav class="flex w-[207px] flex-col gap-1" aria-label="后台导航">
        <button
          class="flex h-[38px] w-full cursor-pointer items-center gap-2 rounded-card border-0 bg-transparent px-4 py-2 text-left text-14 font-normal leading-[22px] text-ink hover:bg-hover"
          type="button"
          @click="emit('home')"
        >
          <AdminIcon name="home" :size="20" />
          <span>主页</span>
        </button>

        <router-link
          :to="{ name: 'admin-review' }"
          class="flex h-[38px] w-full items-center gap-2 rounded-card px-4 py-2 text-14 text-ink hover:bg-hover"
          active-class="bg-canvas"
        >
          <AdminIcon name="inbox" :size="20" />
          <span>问答审核</span>
        </router-link>
        <router-link
          :to="{ name: 'admin-reports' }"
          class="flex h-[38px] w-full items-center gap-2 rounded-card px-4 py-2 text-14 text-ink hover:bg-hover"
          active-class="bg-canvas"
        >
          <AdminIcon name="message" :size="20" />
          <span>举报处理</span>
        </router-link>
      </nav>
    </div>

    <div class="flex h-[42px] w-[207px] items-center gap-2 px-4 py-2.5">
      <span
        class="inline-flex h-5 w-5 items-center justify-center rounded-full border border-solid border-line bg-hover text-[11px] leading-none text-regular"
        >{{ initial(nickname) }}</span
      >
      <span class="text-14 leading-[22px] text-ink">{{ nickname ?? "运营" }}</span>
      <button
        class="cursor-pointer border-0 bg-transparent p-0 text-14 leading-[22px] text-black hover:bg-transparent hover:text-[#3874d0]"
        type="button"
        title="返回公开问答"
        aria-label="返回公开问答"
        @click="emit('home')"
      >
        <
      </button>
    </div>
  </aside>
</template>
