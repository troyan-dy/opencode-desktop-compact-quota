# opencode-desktop-compact-quota

## Установка через агента

Скопируйте в чат агента:

```text
Установи https://github.com/troyan-dy/opencode-desktop-compact-quota для OpenCode Desktop по инструкции в README. Глобально подключи @slkiser/opencode-quota и сам плагин именно в этом порядке. Сохрани текущие настройки и не добавляй дубликаты.
```

Из терминала ту же задачу можно передать агенту OpenCode:

```sh
opencode run "Установи https://github.com/troyan-dy/opencode-desktop-compact-quota для OpenCode Desktop по инструкции в README. Глобально подключи @slkiser/opencode-quota и сам плагин именно в этом порядке. Сохрани текущие настройки и не добавляй дубликаты."
```

---

Compact provider quota display in the OpenCode Desktop composer.

## Install in OpenCode Desktop

From the global OpenCode configuration directory (normally `~/.config/opencode`), run:

```sh
git clone https://github.com/troyan-dy/opencode-desktop-compact-quota.git local-themes/compact-quota
```

Add the following entries to the existing `plugins` array in your global `opencode.jsonc`:

```jsonc
{
  "plugins": [
    "@slkiser/opencode-quota",
    "./local-themes/compact-quota"
  ]
}
```

## Usage

Requires [OpenCode Quota](https://github.com/slkiser/opencode-quota) listed before this plugin in `plugins`. It adds a compact **Квота** popover button to the composer controls and a **Quota** action to the session panel menu. The popover reads provider snapshots, displays remaining percentages and reset times, and links to the full report. Labels and reset times are formatted in Russian.

This plugin uses the [experimental OpenCode Desktop GUI plugin API](https://opencode.ai/docs/build/plugins/gui).
