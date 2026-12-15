# workspacejs

Reusable workspace layout engine for demos. It places a main panel between optional left and right panels and provides slots for externally configured menu and status content.

Packages:
- `packages/workspace` (`@workspacejs/workspace`): the `Workspace` layout, the `ActionRegistry` and the `ActionBar` (menu, toolbar and status bar variants) plus their stylesheets.

## Usage

```html
<link rel="stylesheet" href="workspacejs/packages/workspace/src/workspace.css" />
```

```js
import { Workspace } from '@workspacejs/workspace';

const workspace = new Workspace(document.querySelector('#workspace'), {
  main: document.querySelector('#main'),
  left: document.querySelector('#left'),
  right: document.querySelector('#right'),
  menu: document.querySelector('#menu'),
  status: document.querySelector('#status'),
});
```

Extensions own the contents and behavior of each panel, menu, and status bar. `setPanel(side, panel)` replaces a panel, while `setChrome('menu'|'status', element)` replaces a chrome slot.

## Action registry and ActionBar

Every action is registered once, and menu bars, toolbars and status bars only reference action ids.

```js
import { Workspace, ActionRegistry } from '@workspacejs/workspace';
// also link actionbar.css

const registry = new ActionRegistry([
  { id: 'theme.dark', kind: 'radio', group: 'theme', label: 'Dark', run: () => {} },
  { id: 'theme.menu', kind: 'submenu', label: 'Theme', children: ['theme.light', 'theme.dark'] },
  { id: 'status.message', label: 'Ready' }, // no run: plain text
]);

const ws = new Workspace(root, {
  actions: registry,
  menubar: ['file.menu', { label: 'Help', items: ['help.about'] }],
  toolbar: ['workspace.toggleLeft', '|', 'theme.menu'],
  statusbar: ['status.message', '->', 'theme.menu'],
});
registry.update('status.message', { label: 'Saved' }); // every bar re-renders
```

- Kinds: `command`, `toggle`, `radio` (with `group`), `submenu` (with `children`), `text`. `label`, `icon`, `checked`, `enabled` and `visible` may be functions of the registry.
- Entries: `'id'`, `'|'` separator, `'->'` spacer, `{ id, display: 'icon'|'label'|'both' }`, `{ label, items }`, and `{ heading }` inside a menu.
- `Workspace` registers `workspace.toggleLeft` and `workspace.toggleRight`, and binds `shortcut` values such as `Ctrl+L`.
- The `menu`, `tool` and `status` variants share one renderer and one stylesheet. Status bar dropdowns open upward.


## Demo

Run `npx serve .` (or any static server) from this folder and open `demo.html`.

## Resizer

`Workspace` adds a `Resizer` between each side panel and the main panel. Extensions that lay out their own panels can reuse it: `new Resizer({ panel, container, side: 'left'|'right', enabled })`, then insert `resizer.element` next to the panel.