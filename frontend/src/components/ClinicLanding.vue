<script setup lang="ts">
import { computed, nextTick, ref } from "vue";
import { useRoute } from "vue-router";
import { clinicRoomLocation, clinicRoomsLocation, clinicTopics } from "@/utils/clinicTopics";

const props = defineProps<{ questions: { title: string; tags: string[] }[] }>();
const route = useRoute();
const enteringRoom = ref<string | null>(null);
const roomPreviews = computed(() => Object.fromEntries(clinicTopics.map(topic => [
  topic.id,
  props.questions.find(question => question.tags.includes(topic.tag))?.title ?? topic.example,
])));

async function enterRoom(event: MouseEvent, roomId: string, navigate: (event?: MouseEvent) => Promise<unknown>) {
  const door = (event.currentTarget as HTMLElement).querySelector<HTMLElement>(".room-door");
  if (event.defaultPrevented || event.button !== 0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey
    || !door || !document.startViewTransition || window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
    return navigate(event);
  }
  event.preventDefault();
  if (enteringRoom.value) return;

  const from = route.fullPath;
  const root = document.documentElement;
  enteringRoom.value = roomId;
  try {
    await nextTick();
    const opening = door.querySelector(".room-door-leaf")?.getAnimations() ?? [];
    await Promise.allSettled(opening.map(animation => animation.finished));
    if (route.fullPath !== from || !door.isConnected) return;

    const { top, left, width, height } = door.getBoundingClientRect();
    const centerX = Math.min(Math.max(left + width / 2, 0), root.clientWidth);
    const centerY = Math.min(Math.max(top + height / 2, 0), root.clientHeight);
    root.style.setProperty("--clinic-door-center", `${centerX}px ${centerY}px`);
    root.classList.add("clinic-door-transition");
    const transition = document.startViewTransition(async () => {
      await navigate();
      await nextTick();
      if (route.name === "clinic-topic" && route.params.topic === roomId) {
        document.querySelector<HTMLElement>(".clinic-room-heading h1")?.focus({ preventScroll: true });
      }
    });
    void transition.ready.catch(() => {});
    await transition.finished;
  } finally {
    root.classList.remove("clinic-door-transition");
    root.style.removeProperty("--clinic-door-center");
    enteringRoom.value = null;
  }
}
</script>

<template>
  <section class="hero">
    <div class="hero-copy">
      <h1>求职门诊</h1>
      <p>资深HR在线解答，求职问题一站解决</p>
      <router-link class="editorial-button is-primary hero-action" :to="clinicRoomsLocation">选择诊室</router-link>
    </div>
    <div class="scene" aria-hidden="true"><span class="door"></span><span class="sign"><span class="symbol"></span></span><span class="plant"></span></div>
  </section>
  <section id="clinic-rooms" class="clinic-rooms" aria-labelledby="rooms-title">
    <h2 id="rooms-title">选择诊室</h2>
    <p class="rooms-guide">按你现在想解决的问题选。比如找实习时想改简历，就选简历优化诊室。</p>
    <div class="room-grid">
      <router-link v-for="topic in clinicTopics" :key="topic.id" :to="clinicRoomLocation(topic)" custom
        v-slot="{ href, navigate }">
        <a class="room-card" :class="{ 'is-entering': enteringRoom === topic.id }" :data-room="topic.id"
          :href="href" @click="enterRoom($event, topic.id, navigate)">
          <span class="room-entrance">
            <span class="room-door" aria-hidden="true">
              <span class="room-preview"><span>{{ roomPreviews[topic.id] }}</span></span>
              <span class="room-door-leaf"></span>
            </span>
            <strong class="room-name">{{ topic.name }}</strong>
          </span>
          <span class="room-hint">{{ topic.hint }}</span>
          <span class="room-example">「{{ topic.example }}」</span>
          <span class="room-action">进入诊室 <span aria-hidden="true">&gt;</span></span>
        </a>
      </router-link>
    </div>
  </section>
</template>

<style scoped>
.hero {
  --hero-wall: #e8eff6;
  position: relative;
  isolation: isolate;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(230px, 36%);
  min-height: 192px;
  border: 1px solid var(--color-border-default);
  border-radius: 17px;
  overflow: hidden;
  background: var(--hero-wall);
}
.hero-copy { padding: 25px 34px; align-self: center; }
.hero h1 {
  margin: 0;
  font-size: clamp(30px, 3.7vw, 44px);
  font-weight: 800;
  letter-spacing: -.035em;
  line-height: 1.2;
  text-wrap: balance;
}
.hero p { max-width: 38em; margin: 8px 0 0; color: var(--color-text-regular); line-height: 1.65; text-wrap: pretty; }
.hero-action { margin-top: 14px; }
.scene { position: relative; min-height: 100%; overflow: hidden; background: radial-gradient(ellipse at 56% 48%, #f7f5ee, #d7e4ef 72%, var(--hero-wall) 94%); }
.scene::before { content: ""; position: absolute; inset: 0; background: linear-gradient(90deg, var(--hero-wall), transparent 32%), linear-gradient(0deg, #526b8519 0 15%, transparent 15%); }
.door { position: absolute; width: 128px; height: 153px; left: 43%; bottom: 15%; border: 6px solid #d8a48c; border-bottom: 0; border-radius: 64px 64px 0 0; background: linear-gradient(105deg,#a75d50,#83473f); box-shadow: 12px 7px 18px #794e3a32, inset 0 0 0 2px #744039; }
.door::before { content: ""; position: absolute; inset: 13px 16px 35px; border-radius: 52px 52px 4px 4px; background: repeating-linear-gradient(90deg,#fff5df16 0 1px,transparent 1px 20px), linear-gradient(155deg,#fbe7c8,#d4a588); border: 2px solid #f3cdb0; }
.door::after { content: ""; position: absolute; width: 15px; height: 4px; border-radius: 3px; background: #f5d7ac; right: 12px; bottom: 25px; }
.sign { position: absolute; left: 14%; top: 28%; display: grid; place-items: center; width: 63px; height: 37px; border-radius: 10px; background: #fff7e9; border: 1px solid #d0aa93; box-shadow: 0 3px 0 #c79e87; transform: rotate(-6deg); color: var(--color-brand); }
.sign .symbol { width: 20px; height: 15px; border: 2px solid; border-radius: 5px; position: relative; }
.sign .symbol::after { content:""; height:5px; width:5px; border-bottom:2px solid; border-left:2px solid; background:#fff7e9; position:absolute; bottom:-4px; left:3px; transform:skewY(-29deg); }
.plant { position: absolute; right: 13%; bottom: 15%; width: 26px; height: 25px; border-radius: 3px 3px 9px 9px; background: #c18362; border-top: 4px solid #dea78a; }
.plant::before,.plant::after { content: ""; position: absolute; bottom: 22px; width: 16px; height: 32px; background: #728570; border-radius: 85% 10% 85% 10%; left: 13px; transform: rotate(21deg); }
.plant::after { left: 0; height: 27px; background: #8e9779; transform: rotate(-55deg); }
.clinic-rooms { margin: 24px 0 30px; scroll-margin-top: calc(var(--topbar-height, 85px) + 14px); }
.clinic-rooms h2 { margin: 0 0 4px; font-size: 22px; }
.rooms-guide { margin: 0 0 12px; color: var(--color-text-regular); font-size: 14px; line-height: 1.6; }
.room-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 12px; }
.room-card {
  --door-angle: 0deg;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: 15px;
  border: 1px solid var(--color-border-default);
  border-radius: 15px;
  background: var(--color-bg-surface);
  color: var(--color-text-primary);
  text-decoration: none;
}
.room-card:hover { border-color: var(--room-accent); }
.room-card:focus-visible { outline: 2px solid var(--room-accent); outline-offset: 3px; }
.room-entrance {
  display: grid;
  grid-template-columns: minmax(0, 84px) max-content;
  justify-content: center;
  align-items: center;
  gap: clamp(6px, 1.3vw, 16px);
  width: 100%;
  margin-bottom: 5px;
  padding: 9px 8px 10px;
  border-radius: 9px;
  overflow: hidden;
  background:
    linear-gradient(to top, color-mix(in srgb, var(--room-accent) 16%, transparent) 0 10px, transparent 10px),
    radial-gradient(ellipse at 48% 28%, color-mix(in srgb, white 72%, var(--room-surface)), var(--room-surface) 78%);
}
.room-door {
  position: relative;
  height: 108px;
  border: 4px solid color-mix(in srgb, var(--room-accent) 58%, #d9cfc2);
  border-bottom: 0;
  border-radius: 50% 50% 2px 2px / 35px 35px 2px 2px;
  background: radial-gradient(ellipse at 68% 36%, #fffaf0 12%, var(--room-surface) 72%);
  box-shadow: 3px 2px 8px #442d2529, inset 2px 0 9px #442d2536;
  perspective: 380px;
}
.room-preview {
  position: absolute;
  inset: 32% 3px auto 37%;
  padding: 4px;
  border: 1px solid color-mix(in srgb, var(--room-accent) 22%, white);
  border-radius: 4px;
  background: #fffdf7;
  box-shadow: 0 2px 7px #442d251f;
  color: var(--room-accent);
  font-size: 9px;
  font-weight: 700;
  line-height: 1.3;
}
.room-preview > span {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
  overflow-wrap: anywhere;
}
.room-door-leaf {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(115deg, color-mix(in srgb, var(--room-accent) 82%, #dde3e9), var(--room-accent));
  box-shadow: inset 0 0 0 1px #fff4df55;
  transform-origin: left center;
  transform: rotateY(var(--door-angle));
}
.room-door-leaf::before {
  content: "";
  position: absolute;
  inset: 6px 10% auto;
  height: 30%;
  border: 1px solid #ffedccaa;
  border-radius: 50% 50% 3px 3px / 33px 33px 3px 3px;
  background: linear-gradient(135deg, #fff5e4, color-mix(in srgb, var(--room-surface) 55%, #d8c5ac));
}
.room-door-leaf::after {
  content: "";
  position: absolute;
  right: 8px;
  bottom: 25%;
  width: 9px;
  height: 3px;
  border-radius: 2px;
  background: #f1d199;
  box-shadow: 0 1px 2px #34271a60;
}
.room-name {
  color: var(--room-accent);
  font-size: 16px;
  font-weight: 800;
  line-height: 1.25;
  white-space: nowrap;
}
.room-hint { color: var(--color-text-primary); font-size: 14px; font-weight: 600; line-height: 1.55; }
.room-example { margin-bottom: 8px; color: var(--color-text-muted); font-size: 13px; line-height: 1.55; }
.room-action { display: flex; justify-content: space-between; width: 100%; margin-top: auto; color: var(--room-accent); font-size: 13px; font-weight: 700; }
.room-card:hover .room-action { text-decoration: underline; text-underline-offset: 3px; }
@media (prefers-reduced-motion: no-preference) {
  .room-door-leaf { transition: transform 280ms cubic-bezier(.25, .65, .25, 1); }
  .room-card:focus-visible { --door-angle: 68deg; }
  .room-card.is-entering { --door-angle: 86deg; }
  .is-entering .room-door-leaf { transition-duration: 200ms; }
}
@media (hover: hover) and (prefers-reduced-motion: no-preference) {
  .room-card:hover:not(.is-entering) { --door-angle: 68deg; }
}
@media (max-width: 850px) {
  .room-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 640px) {
  .hero { grid-template-columns: minmax(0, 1fr) 26%; min-height: 130px; }
  .hero-copy { padding: 13px 14px; }
  .hero h1 { font-size: clamp(23px, 5.5vw, 31px); }
  .hero p { font-size: 14px; margin-top: 5px; }
  .hero-action { margin-top: 10px; }
  .door { width: 69px; height: 90px; left: 10%; border-width: 4px; }
  .door::before { inset: 8px 8px 20px; }
  .door::after { width: 8px; right: 6px; bottom: 13px; }
  .sign,.plant { display: none; }
  .clinic-rooms { margin: 18px 0 23px; }
  .clinic-rooms h2 { font-size: 19px; }
  .room-grid { gap: 9px; }
  .room-card { padding: 10px; }
  .room-entrance { grid-template-columns: minmax(0, 66px) max-content; padding-inline: 5px; }
  .room-door { height: 86px; border-width: 3px 3px 0; border-radius: 50% 50% 2px 2px / 26px 26px 2px 2px; }
  .room-preview { padding: 3px; font-size: 8px; }
  .room-name { font-size: 13px; }
}
</style>

<style>
@property --clinic-reveal-radius {
  syntax: "<length>";
  inherits: false;
  initial-value: 0px;
}

@media (prefers-reduced-motion: no-preference) {
  html.clinic-door-transition .topbar {
    view-transition-name: clinic-topbar;
  }
  html.clinic-door-transition::view-transition-group(clinic-topbar) {
    z-index: 1;
    animation: none;
  }
  html.clinic-door-transition::view-transition-old(clinic-topbar) { display: none; }
  html.clinic-door-transition::view-transition-new(clinic-topbar) { animation: none; }
  html.clinic-door-transition::view-transition-image-pair(root) {
    isolation: isolate;
  }
  html.clinic-door-transition::view-transition-old(root) {
    transform-origin: var(--clinic-door-center);
    animation: clinic-approach 440ms cubic-bezier(.32, .15, .26, 1) both;
    mix-blend-mode: normal;
  }
  html.clinic-door-transition::view-transition-new(root) {
    transform-origin: var(--clinic-door-center);
    mask-image: radial-gradient(circle at var(--clinic-door-center), black var(--clinic-reveal-radius), transparent calc(var(--clinic-reveal-radius) + 12vmax));
    animation: clinic-pass-through 440ms cubic-bezier(.32, .15, .26, 1) both;
    mix-blend-mode: normal;
  }
  @keyframes clinic-approach {
    from { transform: scale(1); }
    to { transform: scale(1.22); }
  }
  @keyframes clinic-pass-through {
    from { --clinic-reveal-radius: -12vmax; transform: scale(.985); }
    to { --clinic-reveal-radius: 150vmax; transform: scale(1); }
  }
}
</style>
