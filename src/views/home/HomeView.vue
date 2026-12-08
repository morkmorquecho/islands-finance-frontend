<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from "vue";
import { RouterLink } from "vue-router";

import OceanBackground from "../../components/OceanBackground.vue";
import SeabedBackground from "../../components/SeabedBackground.vue";
import ModuleCluster from "../../components/ModuleCluster.vue";
import ModuleChart from "../../components/ModuleChart.vue";
import LoadingScreen from "@/components/LoadingScreen.vue";
import BuyMeCoffeeBtn from "@/components/ui/BuyMeCoffeeBtn.vue";
import { useUIStore } from "@/stores/ui";
import { useAuthStore } from "@/stores/auth";
import modulesService from "@/services/modules.service";
import islandsService from "@/services/islands.service";
import TelegramConnect from "@/components/TelegramConnect.vue";
import type { IslandAccount } from "../../types/brand-tints";
const showTelegram = ref(false);
const mobileMenuOpen = ref(false);
type ChartEntry = {
  id: string;
  name: string;
  value: number;
  tintVar: string;
};

type FinanceModule = {
  id: string;
  moduleName: string;
  moduleType: string;
  accentColor: "coral" | "teal" | "sun";
  islands: IslandAccount[];
  totalValue: number;
  isSystem: boolean;
  chartEntries: ChartEntry[];
};

const FIRST_VISIT_KEY = "island-finance-home-introduction-seen";
const ACCENTS = ["coral", "teal", "sun"] as const;

// Columnas base para el grid de archipiélagos en desktop/tablet.
const BASE_COLUMNS = 3;
// Si con BASE_COLUMNS el número de archipiélagos ocuparía más de 2 filas,
// se cambia a este número de columnas en su lugar.
const EXPANDED_COLUMNS = 4;
// Umbral: con 3 columnas, más de 2 filas significa más de 6 elementos.
const EXPANDED_THRESHOLD = BASE_COLUMNS * 2;

const moneyFormatter = new Intl.NumberFormat("es-MX", {
  style: "currency",
  currency: "MXN",
  minimumFractionDigits: 0,
  maximumFractionDigits: 0,
});

const ui = useUIStore();
const authStore = useAuthStore();
const user = computed(() => authStore.user);

const userInitials = computed(() => {
  const source = user.value?.username?.trim() || user.value?.email?.trim() || "";
  return source
    .split(/[\s@._-]+/)
    .filter(Boolean)
    .map((part) => part[0])
    .slice(0, 2)
    .join("")
    .toUpperCase();
});

const modules = ref<FinanceModule[]>([]);
const loadingModules = ref(true);
const modulesError = ref("");
const showIntroduction = ref(false);
const sceneEl = ref<HTMLElement | null>(null);
const transitionEl = ref<HTMLElement | null>(null);

let ticking = false;

function getResults(payload: any): any[] {
  if (Array.isArray(payload)) return payload;
  if (Array.isArray(payload?.results)) return payload.results;
  if (Array.isArray(payload?.data)) return payload.data;
  return [];
}

function colorForIsland(island: any) {
  return island.color || "#94A3B8";
}

function islandValue(island: any) {
  return Number(
    island.summary?.value_base ??
      island.summary?.value ??
      island.total_value ??
      island.totalValue ??
      island.current_value ??
      island.currentValue ??
      island.balance ??
      island.amount ??
      island.value ??
      0,
  );
}

function moduleValue(module: any, entries: ChartEntry[]) {
  const value = Number(
    module.total_value ??
      module.totalValue ??
      module.current_value ??
      module.currentValue ??
      module.balance ??
      module.amount ??
      module.value,
  );
  return Number.isFinite(value)
    ? value
    : entries.reduce((total, entry) => total + entry.value, 0);
}

async function loadModules() {
  loadingModules.value = true;
  modulesError.value = "";

  try {
    const moduleResults = getResults(await modulesService.list());

    modules.value = await Promise.all(
      moduleResults.map(async (mod: any, index: number) => {
        const islandResults = getResults(
          await islandsService.list({ module: mod.id }),
        );

        const islands = islandResults.map((island: any) => ({
          id: String(island.id),
          name: island.name,
          brandTint: colorForIsland(island),
          isSystem: Boolean(island.is_system ?? island.isSystem),
        }));

        const chartEntries: ChartEntry[] = islandResults.map(
          (island: any, islandIndex: number) => ({
            id: String(island.id ?? `${mod.id}-${islandIndex}`),
            name: island.name ?? island.title ?? `Isla ${islandIndex + 1}`,
            value: islandValue(island),
            tintVar: colorForIsland(island),
          }),
        );

        return {
          id: String(mod.id),
          moduleName: mod.name ?? mod.title ?? "Archipiélago",
          moduleType: mod.type ?? "",
          accentColor: ACCENTS[index % ACCENTS.length],
          islands,
          totalValue: moduleValue(mod, chartEntries),
          isSystem: Boolean(mod.is_system ?? mod.isSystem),
          chartEntries,
        };
      }),
    );
  } catch (error: any) {
    modulesError.value =
      error?.message ?? "No se pudieron cargar tus archipiélagos.";
  } finally {
    loadingModules.value = false;
    requestAnimationFrame(updateProgress);
  }
}

function openIntroduction() {
  showIntroduction.value = true;
}

function closeIntroduction() {
  showIntroduction.value = false;
  window.localStorage.setItem(FIRST_VISIT_KEY, "true");
}

function onIntroductionKeydown(event: KeyboardEvent) {
  if (event.key !== "Escape") return;
  if (mobileMenuOpen.value) {
    mobileMenuOpen.value = false;
    return;
  }
  if (showTelegram.value) closeTelegram();
  else if (showIntroduction.value) closeIntroduction();
}

function closeMobileMenu() {
  mobileMenuOpen.value = false;
}

const chartModules = computed(() =>
  modules.value
    .filter((module) => module.totalValue > 0)
    .map((module) => ({
      moduleName: module.moduleName,
      total: module.totalValue,
      entries: module.chartEntries,
    })),
);

// Si con 3 columnas los archipiélagos ocuparían más de 2 filas, usa 4 columnas.
const archipelagoColumns = computed(() =>
  modules.value.length > EXPANDED_THRESHOLD ? EXPANDED_COLUMNS : BASE_COLUMNS,
);

const clusterCountStyle = computed(() => ({
  "--cluster-count": String(modules.value.length || 1),
  "--archipelago-columns": String(archipelagoColumns.value),
}));

const totalPatrimonio = computed(() =>
  modules.value.reduce(
    (sum, module) => sum + Number(module.totalValue || 0),
    0,
  ),
);

function formatMoney(value: number) {
  return moneyFormatter.format(value);
}

function openModuleForm(module: any = null) {
  ui.showFormModal("module", {
    title: module ? "Editar archipiélago" : "Nuevo archipiélago",
    module,
    onSuccess: loadModules,
  });
}

function openIslandForm(moduleId: string) {
  ui.showFormModal("island", {
    title: "Nueva isla",
    moduleId,
    onSuccess: loadModules,
  });
}

function openIslandInfo(islandId: string) {
  ui.showIslandInfo(islandId, { onSuccess: loadModules });
}

function updateProgress() {
  ticking = false;
  const scene = sceneEl.value;
  const transition = transitionEl.value;
  if (!scene || !transition) return;

  const viewportHeight = window.innerHeight;
  const rect = transition.getBoundingClientRect();
  const transitionStart = viewportHeight * 0.9;
  const transitionEnd = viewportHeight * 0.08;

  const progress = Math.min(
    1,
    Math.max(
      0,
      (transitionStart - rect.top) / (transitionStart - transitionEnd),
    ),
  );

  scene.style.setProperty("--charts-progress", progress.toFixed(4));
}

function onScroll() {
  if (ticking) return;
  ticking = true;
  requestAnimationFrame(updateProgress);
}

async function deleteModule(moduleId: string) {
  ui.showModal(
    "¿Seguro que quieres eliminar este archipiélago?",
    "Eliminar archipiélago",
    "",
    {
      showActionButton: true,
      buttonText: "Eliminar",
      showCancelButton: true,
      onConfirm: async () => {
        try {
          await modulesService.destroy(moduleId);
          await loadModules();
        } catch (error: any) {
          modulesError.value =
            error?.message ?? "No se pudo eliminar el archipiélago.";
        } finally {
          ui.closeModal();
        }
      },
    },
  );
}

onMounted(() => {
  loadModules();
  updateProgress();

  if (authStore.isAuthenticated && !window.localStorage.getItem(FIRST_VISIT_KEY)) {
    showIntroduction.value = true;
  }

  window.addEventListener("keydown", onIntroductionKeydown);
  window.addEventListener("scroll", onScroll, { passive: true });
  window.addEventListener("resize", onScroll);
});

onUnmounted(() => {
  window.removeEventListener("keydown", onIntroductionKeydown);
  window.removeEventListener("scroll", onScroll);
  window.removeEventListener("resize", onScroll);
});

function openTelegram() {
  showTelegram.value = true;
}

function closeTelegram() {
  showTelegram.value = false;
}


</script>

<template>
  <main ref="sceneEl" class="finance-scene">
    <LoadingScreen :visible="loadingModules" />

    <div
      class="ocean-stage"
      :class="{ 'ocean-stage--single-row': modules.length > 0 && modules.length <= 3 }"
    >
      <OceanBackground />

      <header class="finance-header">
        <RouterLink class="finance-brand" to="/" aria-label="Island Finance, inicio">
          <span class="card-icon">
            <img src="@/assets/logo.png" alt="" aria-hidden="true" />
          </span>
          Island Finance
        </RouterLink>

        <div class="header-actions">
          <BuyMeCoffeeBtn />
          <button class="help-button" type="button" aria-label="Abrir guía" @click="openIntroduction">?</button>
          <button class="new-module-button" type="button" @click="openModuleForm()">
            <span aria-hidden="true">+</span> <span class="new-module-label">Archipiélago</span>
          </button>

          <RouterLink class="profile-button" :to="{ name: 'settings' }" aria-label="Abrir ajustes">
            {{ userInitials || "•" }}
          </RouterLink>

          <button
            class="help-button telegram-button"
            type="button"
            aria-label="Conectar Telegram"
            title="Registra gastos desde Telegram"
            @click="openTelegram"
          >
            <img src="@/assets/telegram.png" alt="" aria-hidden="true" />
          </button>

          <button
            class="mobile-menu-toggle"
            type="button"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-navigation"
            aria-label="Abrir menú"
            @click="mobileMenuOpen = !mobileMenuOpen"
          >
            <span></span><span></span><span></span>
          </button>

          <Transition name="mobile-menu">
            <nav
              v-if="mobileMenuOpen"
              id="mobile-navigation"
              class="mobile-navigation"
              aria-label="Navegación principal"
            >
              <RouterLink :to="{ name: 'home' }" @click="closeMobileMenu">Inicio</RouterLink>
              <RouterLink :to="{ name: 'expenses' }" @click="closeMobileMenu">Gastos</RouterLink>
              <RouterLink :to="{ name: 'goals' }" @click="closeMobileMenu">Metas</RouterLink>
              <RouterLink :to="{ name: 'settings' }" @click="closeMobileMenu">Ajustes</RouterLink>
              <div class="mobile-navigation__divider" aria-hidden="true"></div>
              <button type="button" @click="openIntroduction(); closeMobileMenu()">Cómo funciona</button>
              <button type="button" @click="openTelegram(); closeMobileMenu()">
                <img src="@/assets/telegram.png" alt="" aria-hidden="true" />
                Conectar Telegram
              </button>
              <div class="mobile-navigation__coffee"><BuyMeCoffeeBtn /></div>
            </nav>
          </Transition>
        </div>
      </header>

      <section id="patrimonio" class="finance-summary" aria-labelledby="page-title">
        <p>Tu patrimonio total</p>
        <h1 id="page-title">{{ formatMoney(totalPatrimonio) }}</h1>
        <p class="finance-summary-note">
          Todo lo que has construido, en un solo horizonte.
        </p>
      </section>

      <div class="archipelago-stage">
        <p v-if="modulesError" class="modules-error">{{ modulesError }}</p>

        <p v-if="!loadingModules && !modules.length" class="modules-empty">
          Todavía no tienes archipiélagos (Propósitos financieros).
          <button type="button" class="link-button" @click="openModuleForm()">
            Crea el primero
          </button>
        </p>

        <div v-if="modules.length" class="archipelago-map" :style="clusterCountStyle">
          <ModuleCluster
            v-for="(module, index) in modules"
            :key="module.id"
            :module-name="module.moduleName"
            :accent-color="module.accentColor"
            :islands="module.islands"
            :cluster-index="index"
            :is-system="module.isSystem"
            @add-island="openIslandForm(module.id)"
            @select-island="openIslandInfo"
            @edit-module="
              openModuleForm({
                id: module.id,
                name: module.moduleName,
                type: module.moduleType,
              })
            "
          />
        </div>
      </div>
    </div>

    <div class="seabed-stage">
      <SeabedBackground />
      <div ref="transitionEl" class="depth-transition" aria-hidden="true" />

      <section class="seabed-charts" aria-labelledby="deep-title">
        <h2 id="deep-title" class="seabed-title">Bajo la superficie</h2>

        <div class="seabed-charts-grid">
          <ModuleChart
            v-for="module in chartModules"
            :key="module.moduleName"
            :module-name="module.moduleName"
            :total="module.total"
            :entries="module.entries"
          />
        </div>
      </section>
    </div>

    <footer class="scene-footer">
      <span>Actualizado hoy</span>
      <span aria-hidden="true">•</span>
      <span>
        {{ modules.length }} archipiélagos ·
        {{ modules.reduce((total, module) => total + module.islands.length, 0) }} islas
      </span>
    </footer>

    <Teleport to="body">
      <Transition name="map-modal">
        <div
          v-if="showIntroduction"
          class="map-modal-backdrop"
          role="presentation"
          @click.self="closeIntroduction"
        >
          <section
            class="pirate-map-modal"
            role="dialog"
            aria-modal="true"
            aria-labelledby="introduction-title"
          >
            <button
              class="modal-close"
              type="button"
              aria-label="Cerrar guía"
              @click="closeIntroduction"
            >
              ×
            </button>

            <div class="map-compass" aria-hidden="true">✦</div>
            <p class="map-kicker">Carta de navegación</p>
            <h2 id="introduction-title">Bienvenido a tu archipiélago</h2>

            <div class="map-divider" aria-hidden="true"><span>✦</span></div>

            <div class="map-copy">
              <p>
                <strong>Island Finance</strong> convierte tu patrimonio en un mapa
                visual, dinámico y fácil de explorar.
              </p>
              <p>
                Cada <strong>archipiélago</strong> representa un objetivo de ahorro o
                una razón para guardar tu dinero. Sus <strong>islas</strong> son los
                lugares donde realmente viven tus activos: cuentas, efectivo,
                criptomonedas o inversiones.
              </p>
              <p>
                También puedes registrar tus gastos, objetivos y aportaciones, 
                mientras visualizas las ganancias generadas por intereses y cómo cada movimiento 
                hace crecer tu patrimonio y transforma tu mapa con el tiempo.
              </p>
            </div>

            <p class="map-signature">Explora, descubre y disfruta el proceso.</p>

            <button class="map-primary-button" type="button" @click="closeIntroduction">
              Comenzar la exploración
            </button>
          </section>
        </div>
      </Transition>
    </Teleport>

    <Teleport to="body">
      <Transition name="map-modal">
        <div
          v-if="showTelegram"
          class="map-modal-backdrop"
          role="presentation"
          @click.self="closeTelegram"
        >
          <section class="telegram-modal" role="dialog" aria-modal="true" aria-label="Conectar Telegram">
            <button class="modal-close" type="button" aria-label="Cerrar" @click="closeTelegram">
              ×
            </button>
            <TelegramConnect />
          </section>
        </div>
      </Transition>
    </Teleport>
  </main>
</template>

<style scoped>
.finance-scene {
  --charts-progress: 0;
  position: relative;
  min-height: 100svh;
  overflow: hidden;
  isolation: isolate;
  color: var(--foreground);
  background: var(--sky-top);
}

.ocean-stage,
.seabed-stage {
  position: relative;
  isolation: isolate;
}

.ocean-stage--single-row {
  --ocean-horizon-shift: 2%;
}

.ocean-stage::after {
  content: "";
  position: absolute;
  right: 0;
  bottom: -1px;
  left: 0;
  z-index: 0;
  height: clamp(160px, 22vh, 260px);
  pointer-events: none;
  background: linear-gradient(
    to bottom,
    transparent 0%,
    color-mix(in oklab, var(--ocean-deep) 82%, black) 100%
  );
}

.finance-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: min(1180px, calc(100% - 48px));
  margin: 0 auto;
  padding-top: 24px;
}

.finance-brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--foreground);
  font-family: var(--font-display);
  font-size: 18px;
  font-weight: 700;
  text-decoration: none;
}

.card-icon {
  display: grid;
  place-items: center;
  width: 28px;
  height: 28px;
}

.card-icon img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.header-actions {
  position: relative;
  display: flex;
  align-items: center;
  gap: 10px;
}

.mobile-menu-toggle,
.mobile-navigation {
  display: none;
}

.new-module-button,
.help-button,
.profile-button {
  border: 1px solid color-mix(in oklab, var(--foreground) 25%, transparent);
  color: var(--foreground);
  background: color-mix(in oklab, var(--label) 55%, transparent);
  cursor: pointer;
}

.new-module-button,
.help-button {
  height: 38px;
  font: 700 12px var(--font-sans);
}

.new-module-button {
  padding: 0 14px;
  border-radius: 999px;
}

.help-button {
  width: 38px;
  border-radius: 50%;
  font-size: 16px;
}

.profile-button {
  display: grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border-radius: 50%;
  font: 600 12px var(--font-sans);
  text-decoration: none;
}

.finance-summary {
  position: relative;
  z-index: 2;
  width: min(720px, calc(100% - 32px));
  margin: 34px auto 0;
  text-align: center;
}

.finance-summary > p:first-child {
  margin: 0 0 4px;
  font-size: 13px;
  font-weight: 600;
}

.finance-summary h1 {
  margin: 0;
  font-family: var(--font-display);
  font-size: clamp(48px, 6vw, 80px);
  line-height: 0.98;
  font-variant-numeric: tabular-nums;
}

.finance-summary-note {
  margin: 12px 0 0;
  font-size: 14px;
  opacity: 0.72;
}

.archipelago-stage {
  position: relative;
  z-index: 1;
  padding-bottom: 14rem;
}

.archipelago-map {
  position: relative;
  z-index: 1;
  display: grid;
  /* Antes: siempre 3 columnas. Ahora usa la variable calculada en JS:
     3 columnas por defecto, 4 si hay más de 2 filas de archipiélagos. */
  grid-template-columns: repeat(var(--archipelago-columns, 3), minmax(0, 1fr));
  align-items: end;
  gap: clamp(12px, 3vw, 54px);
  width: min(1180px, calc(100% - 40px));
  min-height: 470px;
  margin: -22px auto 0;
  padding: 68px 0 54px;
  transform: translate3d(0, 7rem, 0);
}

.modules-empty,
.modules-error {
  position: relative;
  z-index: 2;
  max-width: 540px;
  margin: 50px auto 0;
  text-align: center;
}

.modules-error {
  color: #b84c48;
}

.link-button {
  border: 0;
  color: inherit;
  background: none;
  font: inherit;
  text-decoration: underline;
  cursor: pointer;
}

.seabed-stage {
  background: linear-gradient(
    to bottom,
    color-mix(in oklab, var(--ocean-deep) 82%, black),
    oklch(0.14 0.04 194)
  );
}

.depth-transition {
  position: relative;
  z-index: 1;
  height: clamp(520px, 72vh, 860px);
  pointer-events: none;
}

.seabed-charts {
  position: relative;
  z-index: 2;
  width: min(1180px, calc(100% - 40px));
  margin: 0 auto;
  padding-bottom: 90px;
  opacity: calc(0.62 + var(--charts-progress) * 0.38);
  transform: translate3d(0, calc(170px - var(--charts-progress) * 260px), 0);
  transition:
    transform 100ms linear,
    opacity 100ms linear;
}

.seabed-title {
  margin: 0 0 20px;
  color: var(--shore);
  font-family: var(--font-display);
  font-size: clamp(22px, 3vw, 30px);
  text-align: center;
}

.seabed-charts-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

.scene-footer {
  position: absolute;
  right: 24px;
  bottom: 18px;
  left: 24px;
  display: flex;
  justify-content: center;
  gap: 9px;
  font-size: 11px;
  opacity: 0.65;
}

.map-modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: grid;
  place-items: center;
  padding: 20px;
  background: rgb(7 33 42 / 62%);
  backdrop-filter: blur(5px);
}

.pirate-map-modal {
  position: relative;
  width: min(560px, 100%);
  max-height: min(720px, calc(100svh - 40px));
  overflow: auto;
  padding: clamp(30px, 6vw, 54px);
  color: #3e3022;
  background: #e8d7ad;
  border: 1px solid #a68b5b;
  border-radius: 7px 16px 6px 13px;
  box-shadow:
    0 22px 80px rgb(0 0 0 / 34%),
    inset 0 0 0 5px rgb(113 78 39 / 8%);
  transform: rotate(-0.6deg);
}

.pirate-map-modal::before {
  content: "";
  position: absolute;
  inset: 12px;
  border: 1px dashed rgb(107 79 39 / 45%);
  pointer-events: none;
}

.modal-close {
  position: absolute;
  top: 20px;
  right: 22px;
  z-index: 1;
  width: 32px;
  height: 32px;
  border: 0;
  border-radius: 50%;
  color: #5d432b;
  background: rgb(255 247 218 / 55%);
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
}

.map-compass {
  position: relative;
  width: 48px;
  margin: 0 auto 8px;
  color: #956d35;
  font-size: 38px;
  text-align: center;
}

.map-kicker {
  position: relative;
  margin: 0;
  color: #8d6435;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.18em;
  text-align: center;
  text-transform: uppercase;
}

.pirate-map-modal h2 {
  position: relative;
  margin: 9px 0 0;
  font-family: var(--font-display);
  font-size: clamp(28px, 6vw, 42px);
  line-height: 1.05;
  text-align: center;
}

.map-divider {
  position: relative;
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 23px 0;
  color: #a1763b;
}

.map-divider::before,
.map-divider::after {
  content: "";
  height: 1px;
  flex: 1;
  background: #a1763b;
  opacity: 0.6;
}

.map-copy {
  position: relative;
  font-size: 15px;
  line-height: 1.65;
}

.map-copy p {
  margin: 0 0 13px;
}

.map-signature {
  position: relative;
  margin: 24px 0;
  color: #795630;
  font-family: var(--font-display);
  font-size: 17px;
  text-align: center;
}

.map-primary-button {
  position: relative;
  display: block;
  margin: 0 auto;
  padding: 12px 20px;
  border: 1px solid #79552f;
  border-radius: 999px;
  color: #fff6dc;
  background: #386b6a;
  font: 700 13px var(--font-sans);
  cursor: pointer;
  margin-top: 3rem;
}

.map-modal-enter-active,
.map-modal-leave-active {
  transition: opacity 0.2s ease;
}

.map-modal-enter-active .pirate-map-modal,
.map-modal-leave-active .pirate-map-modal {
  transition:
    transform 0.25s ease,
    opacity 0.2s ease;
}

.map-modal-enter-from,
.map-modal-leave-to {
  opacity: 0;
}

.map-modal-enter-from .pirate-map-modal,
.map-modal-leave-to .pirate-map-modal {
  opacity: 0;
  transform: translateY(14px) rotate(-0.6deg);
}

@media (max-width: 760px) {
  .finance-header {
    position: sticky;
    top: 0;
    z-index: 20;
    width: 100%;
    min-height: 66px;
    padding: max(10px, env(safe-area-inset-top)) 16px 10px;
    background: linear-gradient(to bottom, color-mix(in oklab, var(--sky-top) 94%, transparent), color-mix(in oklab, var(--sky-top) 76%, transparent));
    backdrop-filter: blur(14px);
    border-bottom: 1px solid color-mix(in oklab, var(--foreground) 10%, transparent);
  }

  .finance-brand {
    min-width: 0;
    gap: 8px;
    font-size: 16px;
    white-space: nowrap;
  }

  .card-icon {
    width: 25px;
    height: 25px;
  }

  .header-actions {
    gap: 8px;
  }

  .header-actions > .help-button,
  .header-actions > .profile-button,
  .header-actions > :deep(.bmc-btn) {
    display: none;
  }

  .new-module-button {
    display: grid;
    place-items: center;
    width: 40px;
    height: 40px;
    padding: 0;
    border-radius: 50%;
    font-size: 23px;
    line-height: 1;
  }

  .new-module-label {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }

  .mobile-menu-toggle {
    display: grid;
    place-content: center;
    gap: 4px;
    width: 40px;
    height: 40px;
    padding: 0;
    border: 1px solid color-mix(in oklab, var(--foreground) 25%, transparent);
    border-radius: 50%;
    color: var(--foreground);
    background: color-mix(in oklab, var(--label) 55%, transparent);
    cursor: pointer;
  }

  .mobile-menu-toggle span {
    display: block;
    width: 16px;
    height: 2px;
    border-radius: 99px;
    background: currentColor;
  }

  .mobile-navigation {
    position: absolute;
    top: calc(100% + 8px);
    right: 0;
    display: flex;
    flex-direction: column;
    width: min(280px, calc(100vw - 32px));
    padding: 8px;
    border: 1px solid color-mix(in oklab, var(--foreground) 16%, transparent);
    border-radius: 18px;
    background: color-mix(in oklab, var(--label) 92%, var(--sky-top));
    box-shadow: 0 18px 45px rgb(16 57 67 / 22%);
  }

  .mobile-navigation a,
  .mobile-navigation button {
    display: flex;
    align-items: center;
    min-height: 44px;
    padding: 0 12px;
    border: 0;
    border-radius: 11px;
    color: var(--label-ink);
    background: transparent;
    font: 700 14px var(--font-sans);
    text-align: left;
    text-decoration: none;
    cursor: pointer;
  }

  .mobile-navigation a.router-link-exact-active {
    color: var(--ocean-deep);
    background: color-mix(in oklab, var(--tag-teal) 16%, transparent);
  }

  .mobile-navigation button img {
    width: 19px;
    height: 19px;
    margin-right: 9px;
  }

  .mobile-navigation__divider {
    height: 1px;
    margin: 6px 4px;
    background: color-mix(in oklab, var(--foreground) 13%, transparent);
  }

  .mobile-navigation__coffee {
    padding: 8px 4px 4px;
  }

  .mobile-menu-enter-active,
  .mobile-menu-leave-active {
    transition: opacity 160ms ease, transform 160ms ease;
  }

  .mobile-menu-enter-from,
  .mobile-menu-leave-to {
    opacity: 0;
    transform: translateY(-8px) scale(.98);
  }

  .finance-summary {
    margin-top: 26px;
  }

  .finance-summary h1 {
    font-size: clamp(42px, 14vw, 62px);
  }

  .finance-summary-note {
    max-width: 290px;
    margin-inline: auto;
  }

  .new-module-button {
    padding-inline: 0;
  }

  /* Antes, el transform de 7rem heredado de la regla base empujaba el bloque
     hacia abajo una cantidad fija. En móvil el layout es de 1 columna y
     apilado, así que el bloque completo es mucho más alto — ese mismo
     desplazamiento ya no alcanzaba a "hundir" las islas dentro del agua y
     se veían flotando por encima del océano. Se reduce el offset aquí. */
  .archipelago-map {
    grid-template-columns: 1fr;
    width: min(520px, calc(100% - 24px));
    min-height: auto;
    margin-top: clamp(12rem, 43vw, 18rem);
    padding: 48px 0 74px;
  }

  .seabed-charts {
    width: min(520px, calc(100% - 24px));
  }

  .seabed-charts-grid {
    grid-template-columns: 1fr;
  }

  .scene-footer {
    position: relative;
    right: auto;
    bottom: auto;
    left: auto;
    padding: 0 20px 18px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .seabed-charts {
    transform: none;
    transition: opacity 100ms linear;
  }

  .map-modal-enter-active,
  .map-modal-leave-active,
  .map-modal-enter-active .pirate-map-modal,
  .map-modal-leave-active .pirate-map-modal {
    transition: none;
  }
}

.telegram-modal {
  position: relative;
  width: min(420px, 100%);
  max-height: min(720px, calc(100svh - 40px));
  overflow: auto;
  padding: clamp(24px, 5vw, 36px);
  color: var(--label-ink);
  background: var(--label);
  border: 1px solid color-mix(in oklab, var(--foreground) 20%, transparent);
  border-radius: var(--radius);
  box-shadow: 0 22px 80px rgb(0 0 0 / 34%);
}

.map-modal-enter-active .telegram-modal,
.map-modal-leave-active .telegram-modal {
  transition:
    transform 0.25s ease,
    opacity 0.2s ease;
}

.map-modal-enter-from .telegram-modal,
.map-modal-leave-to .telegram-modal {
  opacity: 0;
  transform: translateY(14px);
}

@media (prefers-reduced-motion: reduce) {
  .map-modal-enter-active .telegram-modal,
  .map-modal-leave-active .telegram-modal {
    transition: none;
  }
}
.telegram-button {
  display: grid;
  place-items: center;
  padding: 0;
}

.telegram-button img {
  display: block;
  width: 20px;
  height: 20px;
  object-fit: contain;
}
</style>
