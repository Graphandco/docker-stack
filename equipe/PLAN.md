# PLAN — Refonte UI de `admin-panel` avec Watermelon UI (étude seule, aucun code modifié)

**Date** : 2026-11-27 — **Phase** : étude / planification (AUCUNE modification de code effectuée)
**Cible** : `/var/www/docker-stack/apps/admin-dashboard/admin-panel`
**Référence librairie** : https://ui.watermelon.sh/home (registry shadcn : `https://registry.watermelon.sh/r/<name>.json`)

---

## 0. Questions ouvertes (à trancher avant la phase dev)

1. Quels composants Watermelon adopter exactement : tous les *base components* par catégorie, ou une sélection ? Et quels *animated components* (au cas par cas) ?
2. Les verts sémantiques de statut (`#22c55e`, `emerald-*`, `green-*` — ~65 usages, ex. badges « ok », jauge < 75 %) sont hors scope Watermelon : les conserve-t-on tels quels, ou les harmonise-t-on aussi ?
3. Le panel est **dark-only** (`viewport.colorScheme: "dark"`) : confirme-t-on qu'on ne gère que le thème sombre, comme aujourd'hui ?

---

## 1. Besoin reformulé

Revoir entièrement le thème et les composants UI du panel admin (`admin-panel`, Next.js 16) en s'appuyant sur la librairie Watermelon UI, tout en conservant la structure applicative actuelle (layout + sidebar), la couleur de marque `--primary` (ambre) et le design des charts existants (recharts). La seule couleur à changer est le **vert par défaut de Watermelon**, qui doit être remplacé par notre `--primary`.

---

## 2. État des lieux du code actuel

### Stack
- **Next.js 16.1.6 + React 19.2.3**, Tailwind CSS **v4** (`@import "tailwindcss"`), `tw-animate-css`, `@tailwindcss/typography`.
- **shadcn/ui** configuré (`components.json` : `style: "base-nova"`, `css: app/globals.css`, `baseColor: gray`, `cssVariables: true`, alias `@/components`, `@/lib`, `@/hooks`) avec **`@base-ui/react`** comme primitive (ex. `Button as ButtonPrimitive` from `@base-ui/react/button`, `useRender`, `mergeProps` dans `components/ui/sidebar.jsx`). `class-variance-authority`, `clsx`, `tailwind-merge` (`lib/utils.js` → `cn()`).
- Composants UI maison dans `components/ui/` (24 fichiers) : `alert-dialog, attachment, avatar, badge, breadcrumb, button, card, chart.tsx, collapsible, dialog, dropdown-menu, input, label, popover.tsx, select, separator, sheet, sidebar, skeleton, sonner.tsx, status-card, switch, table.tsx, textarea, tooltip`.
- ~90 composants métier dans `components/<domaine>/` (docker, vps, wordpress, monitoring, seaweedfs, clients, invoices, quotes, contracts, caddy, agence, tailscale, home, systeme, apps, deploy…), routes dans `app/` (`(home)`, `docker`, `vps`, `monitoring`, `wordpress`, `clients`, `seaweedfs`, `nas`, `settings`, …), server actions dans `app/actions/`, hooks SWR dans `hooks/`.

### Thème (tous les tokens dans `app/globals.css`)
- `@theme inline` mappe les tokens shadcn vers les variables CSS : `--color-primary: var(--primary)`, idem pour `--background`, `--card`, `--muted`, `--border`, `--ring`, `--sidebar-*`, `--chart-1..5`, `--radius-*`.
- `:root` (dark-only) :
  - **`--primary: oklch(0.79 0.16 78.93)`** ← couleur de marque **ambre/doré**, définie ligne 64 de `app/globals.css`. `--primary-foreground: hsl(230deg 15.79% 7.45%)`.
  - `--accent` = même ambre (ligne 73, utilisé par le `h1:before` point, ligne 236) ; `--accent` de fond = `#fff` (ligne 53).
  - `--background: #070b12`, `--card: #1d1f2591`, `--border: oklch(1 0 0 / 10%)`, `--radius: 0.5rem`.
  - **`--chart-1..5`** = palette dégradée ambre/orange : `oklch(0.88 0.15 92)` → `oklch(0.47 0.12 46)` (lignes 80–84).
  - `--sidebar`, `--sidebar-primary`, `--sidebar-accent`, `--sidebar-accent-foreground` etc. (lignes 86–95), tous ambre pour primary/accent.
- Fond « Aura Glass Moonstone » : `components/app-aura-bg.jsx` + classes `.app-aura-bg` / `.app-aura-bg-contained` / `.app-aura-l1..l4` dans `globals.css` (calques fixes, `body` transparent via `@utility app-bg`). **À conserver**.
- Densité compact : `html[data-density="compact"]` overrides dans `globals.css` + `lib/ui-density.js` + cookie (bootstrap script dans `app/layout.jsx`).
- Fonts : `Outfit` (`--font-sans`), Geist/Geist_Mono via `next/font/google` dans `app/layout.jsx`.

### Structure à conserver (layout + sidebar)
- `app/layout.jsx` : `SidebarProvider > AppSidebar + SidebarInset (header avec SidebarTrigger + AppBreadcrumbs + HeaderActions, DevModeBanner, contenu)`, `TooltipProvider`, `SettingsProvider`, `SwrProvider`, `Toaster` (sonner), `PwaRegister`, `<AppAuraBg />`.
- `components/app-sidebar.jsx` : données de nav (`sidebarData` : monitoring / stack / systeme / agence / reseau), badges dynamiques (`useUpdateCounts`, `useAlertsOverview`), icônes custom (WordPress, Docker, Tailscale), `<Sidebar collapsible="icon">`, sections `NavSection` (`nav-main.jsx`), `NavAgence`, `NavReseau`, `NavUser` (footer), `SidebarRail`. Comportement sous-menus **au clic** (décision documentée AGENTS.md 2026-08, `nav-collapsible-item.jsx`).
- `components/ui/sidebar.jsx` : primitives shadcn/base-ui complètes (cookie `sidebar_state`, `SIDEBAR_WIDTH 16rem` / mobile `18rem` / icon `3rem`, Sheet mobile avec `AppAuraBg` contenu, tooltips, `SidebarMenuButton`, etc.). **À ne pas remplacer** par le `sidebar`/`macos-sidebar` de Watermelon.

### Charts (à conserver tels quels)
- **Librairie : `recharts@2.15.4`** + wrapper shadcn `components/ui/chart.tsx` (`ChartContainer`, `ChartStyle`, `ChartTooltip(Content)`, `ChartLegend(Content)` ; styling via sélecteurs `[&_.recharts-*]`, tokens `--color-<key>` injectés par `ChartStyle`).
- **Jauge custom SVG** : `components/charts/semi-gauge.jsx` — aiguille et hub en `var(--primary)`, seuils `#ef4444` / `#f59e0b` / `#22c55e`.
- Usages recharts/couleurs en dur :
  - `components/vps/VpsStatsPage.jsx` (LineChart historique CPU/RAM/Disque, `chartConfig` avec `disk_percent: { color: "#22c55e" }`, `gaugeColor()` seuils, SemiGauge).
  - `components/agence/SiteLatencyHistory.jsx` (LineChart latence, `stroke={lastOk ? "#22c55e" : "#ef4444"}`).
  - `app/nas/page.jsx`, `app/docker/stats/page.jsx` (camemberts `fill: "#22c55e"`, chartConfig `free: { color: "#22c55e" }`).
  - `components/home/VpsStatsHomeCards.jsx`, `components/agence/SitesPage.jsx` (`#22c55e`).
- Palette `--chart-1..5` consommée via `var(--chart-N)` / classes `fill-chart-*`.

### Verts sémantiques (hors thème, ~65 matches)
`grep` sur `22c55e|emerald|green-` : `components/ui/sonner.tsx` (toast succès vert), `components/ui/status-card.jsx` (tone `green`), `components/home/*` (SitesCard, DockerCard, SeaweedfsCard, TailscaleCard, AlertsCard), `components/docker/*`, `components/monitoring/*`, `components/seaweedfs/*`, `components/wordpress/*`, `components/tailscale/*`, `app/caddy/*`, `app/vps/*`, `app/logs/logs-hub.jsx`, `components/refresh-button.jsx`, `components/panel-dev-indicator.jsx` (`bg-green-500`)… → ce sont des **indicateurs de statut « ok »**, pas la couleur de marque.

---

## 3. Ce que propose Watermelon UI (constats depuis ui.watermelon.sh)

- **C'est une registry shadcn** (pas un package npm) : install par copie de source dans le projet :
  `npx shadcn@latest add https://registry.watermelon.sh/r/<name>.json` → fichiers déposés ex. dans `components/watermelon/<name>.tsx`, dépendances installées automatiquement (`motion`, `react-use-measure`, `react-icons`, `lucide-react`…). Le code reste éditable localement. Notre `components.json` shadcn est déjà prêt ; on peut déclarer `"registries": { "@watermelon": "https://registry.watermelon.sh/r/{name}.json" }`.
- **Catalogue : 1178 items** (`registry.watermelon.sh/r/registry.json`) :
  - **Base components** (~30 catégories, 500+ variantes) : `button-1..38`, `card-1..15`, `badge-1..24`, `dialog-1..23`, `select-1..36`, `sheet-1..7`, `table-1..16` + `data-table-1..13`, `sonner-1..20`, `switch-1..20`, `accordion-1..16`, `collapsible-1..9`, `dropdown-menu-1..14`, `popover-1..12`, `tooltip-1..13`, `breadcrumb-1..8`, `avatar-1..21`, `alert-1..30`, `textarea-1..21`, `tabs-1..26`, `pagination-1..15`, `calendar-1..25`, `checkbox`, `radio-group`, `combobox`, `date-picker`, `form`, `input-mask`, `input-otp`, `button-group`… + items génériques (`input`, `label`, `separator`, `skeleton`, `sidebar`, `chart`, `gauge`, `progress`, `stats-1..4`, `theme-toggler`…).
  - **Animated components** (~120, chacun avec une variante **`-base`**) : `macos-sidebar(-base)`, `morphing-button`, `shimmer-button`, `split-button`, `budget-card`, `expandable-profile-card`, `wiggling-cards`, `dialog-stack`, `command-search`, `continuous-tabs`, `knob-slider`…
  - **12 dashboards complets** (`agndex-dashboard`, `mail-dashboard`, `erp-dashboard`, `portfolio-dashboard`, `demostack-dashboard`, `jobtracker-dashboard`, `lead-dashboard`, `issue-tracking`, `business-operations-dashboard`, `invoice-generator-dashboard`, `task-management-dashboard`, `gridline-dashboard`, + `sales-dashboard`, `web3-dashboard`, `hrm`, etc.) avec leur **propre `app-sidebar.tsx`** → **à ne PAS importer** (on garde notre sidebar).
  - Blocks (hero, footer, pricing…) et pages marketing — hors scope panel admin.
- **Theming par CSS variables**, exactement le modèle shadcn/Tailwind v4 que le panel utilise déjà :
  - Les variantes **standard** des composants animés embarquent des **couleurs en dur** (le thème « watermelon » du site est vert — ex. `gauge.json` contient `#22c55e`, `#bbf7d0`…). C'est ce vert qu'il faudra changer.
  - Les variantes **`-base`** utilisent les tokens du thème : `bg-primary`, `text-primary`, `--sidebar-*`, etc. (vérifié sur `budget-card-base.json` → `bg-primary`/`text-primary`; `sidebar.json` → `--sidebar-width`, `--sidebar-accent`, `bg-primary`…). **C'est le mécanisme clé pour garder notre `--primary` ambre.**
- Le site expose un « Global CSS Theme » (thème vert par défaut, light/dark) — **à ne pas copier** ; on garde notre `:root` existant.

---

## 4. Cartographie Watermelon vs existant (composant par composant)

| Existant (panel) | Watermelon équivalent | Action |
|---|---|---|
| `components/ui/button.jsx` (base-ui + cva, variants default/outline/secondary/ghost/destructive/link, sizes incl. `icon-xs..icon-lg`) | `button-1..38`, animés : `morphing-button-base`, `shimmer-button-base`, `split-button-base`, `animate-button` | Remplacer/étendre, **variantes `-base`** ; garder l'API `variant`/`size` et `data-slot="button"` |
| `components/ui/card.jsx` (Card/Header/Title/Description/Action/Content/Footer, `size` sm) | `card-1..15`, animés : `budget-card-base`, `expandable-event-card-base`, `revealing-cards-base`, `wiggling-cards-base` | Remplacer, garder `data-slot="card*"` |
| `components/ui/badge.jsx` | `badge-1..24`, `edit-badge-base` | Remplacer |
| `components/ui/dialog.jsx`, `alert-dialog.jsx`, `confirm-dialog.jsx` | `dialog-1..23`, `dialog-stack-base`, `alert-1..30`, `alert-dialog` | Remplacer, garder `data-slot` |
| `components/ui/dropdown-menu.jsx`, `nav-user.jsx` | `dropdown-menu-1..14` | Remplacer |
| `components/ui/select.jsx` | `select-1..36`, `combobox-1..12` | Remplacer |
| `components/ui/sheet.jsx` (utilisé par la sidebar mobile) | `sheet-1..7`, `drawer` | Remplacer **avec prudence** (couplé à `ui/sidebar.jsx`) |
| `components/ui/table.tsx` | `table-1..16`, `data-table-1..13`, `inline-table-control-base` | Remplacer |
| `components/ui/sonner.tsx` + `sonner` dep | `sonner-1..20`, `inline-toast-base` | Remplacer le thème du Toaster |
| `components/ui/switch.jsx` | `switch-1..20`, `switch-disclosure-base` | Remplacer |
| `components/ui/collapsible.jsx` (+ sous-menus sidebar au clic) | `collapsible-1..9`, `accordion-1..16`, `inline-disclosure-menu-base`, `tree-menu-base` | Remplacer le primitif ; **ne pas toucher au comportement clic de la nav** |
| `components/ui/popover.tsx` | `popover-1..12`, `hover-card` | Remplacer |
| `components/ui/tooltip.jsx` | `tooltip-1..13`, `tooltip-animated-base`, `tooltip-navbar-base` | Remplacer |
| `components/ui/breadcrumb.jsx`, `app-breadcrumbs.jsx` | `breadcrumb-1..8` | Remplacer le primitif |
| `components/ui/avatar.jsx` | `avatar-1..21`, `avatar-group`, `user-presence-avatar` | Remplacer |
| `components/ui/input.jsx`, `label.jsx`, `textarea.jsx`, `attachment.jsx` | `input`, `label`, `textarea-1..21`, `file-upload-1..3`, `floating-input-base`, `input-otp-1..10`, `input-mask-1..6`, `date-picker-1..13`, `calendar-1..25`, `form-1..10`, `checkbox`, `radio-group-1..13`, `pagination-1..15` | Remplacer / compléter |
| `components/ui/skeleton.jsx`, `separator.jsx`, `status-card.jsx` | `skeleton`, `separator`, `status-indicator`, `stats-1..4` | Remplacer / compléter |
| `components/ui/sidebar.jsx` + `app-sidebar.jsx` + `nav-*.jsx` + `app/layout.jsx` | `sidebar`, `macos-sidebar(-base)` | **CONSERVER TEL QUEL** (structure sidebar exigée) |
| `components/ui/chart.tsx` + `recharts` + `components/charts/semi-gauge.jsx` + usages (`VpsStatsPage.jsx`, `SiteLatencyHistory.jsx`, `app/nas/page.jsx`, `app/docker/stats/page.jsx`, `VpsStatsHomeCards.jsx`) | `chart`, `chart-2`, `gauge` (watermelon, couleurs en dur `#22c55e`…) | **CONSERVER TEL QUEL** (design des charts exigé) — ne pas adopter `chart`/`gauge` watermelon |
| `app/globals.css` (tokens, Aura, densité) | thème « Global CSS Theme » vert de watermelon | **CONSERVER**, ne pas importer le thème vert ; règle : composants watermelon en variante `-base` ou couleurs dures remplacées par `var(--primary)` |

---

## 5. Ce qui doit être conservé tel quel

1. **Structure + sidebar** : `app/layout.jsx` (SidebarProvider/SidebarInset/header), `components/app-sidebar.jsx`, `components/nav-main.jsx`, `nav-agence.jsx`, `nav-reseau.jsx`, `nav-user.jsx`, `nav-collapsible-item.jsx`, `components/ui/sidebar.jsx` (cookie `sidebar_state`, Sheet mobile 18rem avec Aura contenu, `collapsible="icon"`), `components/app-breadcrumbs.jsx`, `header-actions.jsx`, comportement sous-menus **au clic**.
2. **Couleur `--primary`** : `--primary: oklch(0.79 0.16 78.93)` + `--primary-foreground: hsl(230deg 15.79% 7.45%)` dans `:root` de `app/globals.css` (lignes 64–65), exposé via `@theme inline --color-primary`. Idem `--accent` (ligne 73, point du `h1:before`), `--sidebar-primary/accent` (lignes 90–93). **Aucun de ces tokens ne change.** Consommateurs clés : `ui/button.jsx` (`bg-primary`), `semi-gauge.jsx` (aiguille `var(--primary)`), `app/(home)/page.jsx` (badge `text-primary border-primary`), `app/settings/page.jsx` (`text-primary`), `app/vps/backups/page.jsx`, `app/vps/stockage/page.jsx` (`border-primary/20`).
3. **Design des charts** : `recharts@2.15.4`, `components/ui/chart.tsx`, `components/charts/semi-gauge.jsx`, la palette `--chart-1..5` (globals.css lignes 80–84) et tous les écrans de charts listés §2. Les couleurs de statut des charts (`#22c55e` ok / `#f59e0b` warning / `#ef4444` critical) font partie du « design des charts » à conserver (à confirmer, question 2 §0).
4. **Fond Aura Glass Moonstone** (`app-aura-bg.jsx` + `.app-aura-*` dans globals.css), densité compact (`lib/ui-density.js`), fonts (Outfit/Geist), PWA, SWR/Settings providers, `lib/utils.js` (`cn`).

---

## 6. Ce qui est à remplacer / rethémer

1. **Les primitives `components/ui/*`** (sauf `sidebar.jsx`, `sheet.jsx` à geler tant que la sidebar n'est pas migrée, `chart.tsx`) → remplacées par les composants Watermelon choisis, de préférence en variante **`-base`**, en conservant `data-slot` et signatures pour limiter les réécritures des ~90 composants métier.
2. **Le vert Watermelon** : ne jamais importer le « Global CSS Theme » vert ; pour chaque composant watermelon non `-base`, remplacer les classes/couleurs vertes (`#22c55e`, `emerald-*`, `green-*`, `lime-*`, `bg-green-500`…) par `bg-primary`/`text-primary`/`var(--primary)`. Garde-fou : grep de ces patterns sur tout fichier sous `components/watermelon/`.
3. **Nouvelles dépendances** à prévoir dans `package.json` : `motion` (framer-motion successor), éventuellement `react-use-measure`, `react-icons` (déjà présent), selon composants animés retenus.
4. **Emplacement des fichiers watermelon** : laisser le CLI déposer dans `components/watermelon/` (chemin par défaut des registry items) plutôt que d'écraser `components/ui/` ; puis soit wrapper, soit remplacement un par un avec `--overwrite` ciblé.

---

## 7. Risques et points d'attention

- **Écrasement de fichiers** : `npx shadcn add` de `button`, `card`, `sidebar`, `chart`… peut écraser nos `components/ui/*` (le CLI demande, `--overwrite` force). → Installer d'abord dans `components/watermelon/`, migrer composant par composant. **Ne jamais** installer `sidebar`, `macos-sidebar`, les `*-dashboard`, `chart`, `gauge` de Watermelon.
- **Conflit de primitives** : nos composants utilisent `@base-ui/react` (style base-nova) ; certains items watermelon peuvent dépendre de Radix (`tooltip-radix`, `radiogroup-*`) → vérifier les `dependencies` de chaque JSON avant install ; préférer les variantes base-ui ou normaliser.
- **Thème dark-only** : watermelon pense light/dark ; nos tokens ne définissent que `:root` (dark). Les composants watermelon utilisant `.dark` ou des classes `dark:` doivent rendre correctement sans `.dark` (notre `@custom-variant dark` existe mais `html` n'a pas la classe `.dark`) → à vérifier composant par composant, ou mapper sur nos tokens via les variantes `-base`.
- **Régression visuelle globale** : tous les écrans consomment les mêmes tokens ; changer un token ou une primitive `Card`/`Button`/`Badge` touche toutes les pages (~20 routes). Valider page par page sur le **panel dev** (`npm run docker:dev` → dev.vps.graphandco.com), prod (`npm run docker:deploy`) seulement si demandé.
- **Bundle size** : chaque composant animé ajoute `motion` etc. → ne retenir que les animés utiles ; vérifier le build.
- **Verts sémantiques vs vert watermelon** : ne pas « nettoyer » les `emerald-*` de statut existants par erreur (question 2) ; le remplacement du vert ne concerne que les composants watermelon importés.
- **Règles du dépôt (AGENTS.md)** : toute modif UI non triviale doit être journalisée dans `apps/admin-dashboard/admin-panel/AGENTS.md` (entrée datée YYYY-MM-DD + fichiers), index racine `apps/admin-dashboard/AGENTS.md` si feature majeure (« Préserver le design system existant (pas de redesign générique) » — ici le redesign est demandé, mais **seulement** thème/composants, pas la structure). Ne pas committer sans demande explicite. Aucun secret dans les commits.
- **Pas de contrat externe partagé** : le panel est autonome (consommé via navigateur, pas d'API de composants exportée) ; le seul « contrat » interne est le système de tokens CSS + les `data-slot` — d'où l'importance de les préserver.
- **Accessibilité/motion** : watermelon animé utilise `motion` → respecter `prefers-reduced-motion` (le projet a déjà ce pattern pour Aura).

---

## 8. Plan de migration étape par étape (phase dev suivante)

Chaque étape est livrable et testable seule sur le panel dev. Ordre proposé : outillage → thème → primitives par paquets → composants animés → validation globale → doc.

1. **Setup registry & branche** — Ajouter `"registries": { "@watermelon": "https://registry.watermelon.sh/r/{name}.json" }` dans `components.json` ; branche dédiée ; test `npx shadcn@latest add @watermelon/button-1` (sans écraser `components/ui/button.jsx`) ; installer `motion` si besoin. *Terminé quand* : le CLI installe dans `components/watermelon/` et `npm run dev` compile.
2. **Règles de thème écrites** — Document interne (dans AGENTS.md) : tokens interdits à modifier (`--primary`, `--chart-1..5`, `--sidebar-*`, `--accent`), règle « variante `-base` ou vert remplacé par `var(--primary)` », commande grep de contrôle des couleurs vertes dans `components/watermelon/`. *Terminé quand* : grep ne retourne aucun vert fixe dans les fichiers watermelon installés.
3. **Paquet « conteneurs »** — Migrer `card.jsx` (puis `badge.jsx`, `status-card.jsx`, `stats-*`) vers watermelon (`card-N`, `badge-N`), en gardant `data-slot="card*"` et l'API (`size`, variants). *Terminé quand* : home (`app/(home)/page.jsx` + `components/home/*`) rend correctement, `--primary` intact visuellement.
4. **Paquet « actions & formulaires »** — `button.jsx`, `input.jsx`, `label.jsx`, `textarea.jsx`, `select.jsx`, `switch.jsx`, `collapsible.jsx`, `attachment.jsx`/file-upload. *Terminé quand* : pages settings + clients (formulaires) OK en dev.
5. **Paquet « overlays & nav secondaire »** — `dialog.jsx`, `alert-dialog.jsx` (+ `confirm-dialog.jsx`), `dropdown-menu.jsx`, `popover.tsx`, `tooltip.jsx`, `sonner.tsx`, `breadcrumb.jsx`, `avatar.jsx`, `table.tsx`. **Geler `sheet.jsx` + `sidebar.jsx` jusqu'à validation séparée.** *Terminé quand* : monitoring/activité, docker (tables, dialogs, toasts) OK en dev.
6. **Sidebar : audit de compatibilité, pas de remplacement** — Vérifier que les nouveaux primitives (button/tooltip/sheet) restent compatibles avec `components/ui/sidebar.jsx` et `app-sidebar.jsx` ; si un jour on migre la sidebar, utiliser `macos-sidebar-base` comme **référence de style uniquement**, en gardant nos données de nav, badges et comportement clic. *Terminé quand* : sidebar desktop (16rem/3rem) + mobile (Sheet 18rem, Aura contenu) inchangée après les étapes 3–5.
7. **Composants animés (sélection, variantes `-base` uniquement)** — ex. `morphing-button-base`, `shimmer-button-base`, `expandable-profile-card-base`, `continuous-tabs-base`, `command-search-base`… un par un, sur des pages pilotes. *Terminé quand* : chaque animé retenu rend avec `--primary` ambre (pas de vert), motion OK, `prefers-reduced-motion` respecté.
8. **Charts : vérification de non-régression** — Aucune modification de `ui/chart.tsx`, `charts/semi-gauge.jsx`, `VpsStatsPage.jsx`, `SiteLatencyHistory.jsx`, `app/nas/page.jsx`, `app/docker/stats/page.jsx`. *Terminé quand* : `/vps/stats`, `/monitoring/sites` (latence), `/nas`, `/docker/stats` affichent les mêmes charts (recharts, `--chart-1..5`, seuils vert/ambre/rouge) qu'avant.
9. **Validation globale** — Parcours de toutes les routes en dev (home, docker, caddy, wordpress, monitoring, vps/*, seaweedfs, clients/factures-devis-contrats, settings, nas, tailscale, logs, deploy) ; check visuel dark ; grep final « aucun vert watermelon » ; build prod local (`npm run build`) pour valider la taille de bundle. *Terminé quand* : 0 erreur build, parcours validé, screenshots avant/après archivés.
10. **Documentation** — Entrée datée dans `apps/admin-dashboard/admin-panel/AGENTS.md` (quoi + fichiers clés + règle `-base`), ligne d'index dans `apps/admin-dashboard/AGENTS.md` (« Refonte UI Watermelon »). *Terminé quand* : les deux AGENTS.md sont à jour, sans secret, et aucun commit n'a été fait sans demande.

---

## 9. Décisions techniques retenues (résumé)

- **Watermelon en registry shadcn** (`@watermelon` dans `components.json`), fichiers copiés dans `components/watermelon/` — pas de dépendance npm « watermelon », le code nous appartient. Compatible nativement avec notre stack (shadcn + Tailwind v4 + CSS variables).
- **Variantes `-base` privilégiées** pour hériter automatiquement de nos tokens ; le vert fixe des variantes standard est remplacé par `var(--primary)` / `bg-primary`.
- **Tokens gelés** : `--primary: oklch(0.79 0.16 78.93)`, `--accent`, `--chart-1..5`, `--sidebar-*`, Aura, `--radius: 0.5rem` — inchangés dans `app/globals.css`.
- **Zones gelées** : layout/sidebar (`app/layout.jsx`, `app-sidebar.jsx`, `ui/sidebar.jsx`, `nav-*.jsx`), charts (recharts + `ui/chart.tsx` + `semi-gauge.jsx` + écrans listés).
- **Travail sur le panel dev** (`docker-compose.dev.yml`), prod seulement si demandé ; journal AGENTS.md obligatoire ; pas de commit sans demande.
