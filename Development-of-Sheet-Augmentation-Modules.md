This is a primer on the decisions and rationales I made which I hope will serve as guidelines for creating what I refer to as Actor Sheet Augmentation Modules.

An "Actor Sheet Augmentation Module" is any module which adds content to an Actor Sheet. These are very common as there's a lot of neat stuff surrounding the actors of a system which the base system might not support.

___

## Problems facing ASAMs

### Different Actor Sheet Layouts
Supporting Different Actor Sheet layouts is the primary challenge facing ASAMs. For the D&D5e module ecosystem, almost all of the sheets out there have a tabbed structure, so the obvious answer has always been "add a new tab and call it a day."

This is a problem because while most support this, not all do. For Example: the OGL character sheet module places Inventory and Features on the single large main sheet tab, making it incompatible with any inventory augmentation modules.

> #### Core Assumption
> The onus should not be on the Augmentation Module to support each individual character sheet, as new ones might come and go with the seasons.


### Duplication of Layout (and probably data)
Having the same field on the FormApplication twice can cause extreme database bloat if they both try to save data at once. Additionally, doubled up tabs and such look bad.


### Activating Listeners
Since an ASAM necessarily must inject its HTML after the rest of the sheet has initiated, the sheet's normal listeners are not applied to its DOM elements.

___

## Patterns to negate these problems

I believe Character Actions has struck an elegant balance in how it tackles these problems.

### Customizable DOM Injection
If a module desires, it can inject the Character Actions list into its own DOM anywhere it pleases. Most likely this should happen during `activateListeners()` as that runs immediately after the Application's DOM is painted. With a little jQuery, you can put the output HTML of the module's API function wherever you need it.

When that happens, Character Actions keeps track of what Application Ids are rendering it, and then prevents multiple renders at once within that appId.

```ts
async function renderActionsList(actorData: Actor5eCharacter, appId) {
  // guards against duplicates

  const data = await getActorActionsData(actorData);

  return renderTemplate(`modules/${MODULE_ID}/templates/actor-actions-list.hbs`, data);
}

// Hooks.once('init'...
  globalThis[MODULE_ABBREV] = {
    renderActionsList,
  };
```
See: [src/foundryvtt-dnd5eCharacterActions.ts](https://github.com/ElfFriend-DnD/foundryvtt-dnd5eCharacterActions/blob/main/src/foundryvtt-dnd5eCharacterActions.ts#L88)


If no modules call `renderActionsList` for a given character sheet render, we inject it ourself in the `renderActor5eSheet` hook.
```ts
  if (actionsActionsListRenderers.has(app.appId)) {
    return;
  }

  addActionsTab(app, html, data);
```
See: [src/foundryvtt-dnd5eCharacterActions.ts](https://github.com/ElfFriend-DnD/foundryvtt-dnd5eCharacterActions/blob/main/src/foundryvtt-dnd5eCharacterActions.ts#L198)

#### Third Party Implementation

```ts
  async activateListeners(html) {
    try {
      // this module already has a placeholder element where it wants the actions tab to go
      const actionsTab = html.find('.actions');

      // get the HTML to inject from the CAL5E globalThis function
      const actionsTabHtml = $(await CAL5E.renderActionsList(this.actor, this.appId));

      // inject the HTML
      actionsTab.html(actionsTabHtml);
    } catch (e) {
      console.warn(e);
    }

    // after injecting, activate listeners like normal
    super.activateListeners(html);
  }
```

By allowing other modules to inject the DOM during their own DOM creation processes, we also partially solve the issue of Activating Listeners. The fallback injection must still activate its own listeners however, I haven't yet discovered an elegant solution to that problem.
___

### Duplicates
Because Character Actions keeps track of which Applications are rendering it, we prevent duplication by simply not injecting the tab ourself if it's already present on the Application.

```ts
const actionsActionsListRenderers = new Set(); // Set ensures these will always be unique within the set

// renderActionsTab()
async function renderActionsList(actorData: Actor5eCharacter, appId) {
  // check if what is rendering this is an Application and that that application does not currently render an ActionsList
  if (!!appId && actionsActionsListRenderers.has(appId)) {
    return;
  }

  // add this appId to the list of renderers
  actionsActionsListRenderers.add(appId);

  // get html and return
}

```
See: [src/foundryvtt-dnd5eCharacterActions.ts](https://github.com/ElfFriend-DnD/foundryvtt-dnd5eCharacterActions/blob/main/src/foundryvtt-dnd5eCharacterActions.ts#L34)

___

## Cleanup Patterns
There are a lot of cleanups needed with this way of injecting into the DOM of another character sheet and keeping track of duplicates, but the benefits are that this module is the only one that needs to worry about them. The `renderActorSheet5e` hook fires for all character sheets, and registers all of the cleanup hooks necessary to enable actor sheet updates for both the fallback injection or any module's DIY injection.

See: [src/foundryvtt-dnd5eCharacterActions.ts](https://github.com/ElfFriend-DnD/foundryvtt-dnd5eCharacterActions/blob/main/src/foundryvtt-dnd5eCharacterActions.ts#L144)

### Issues
There is one issue which presents itself with the fallback injection, since the DOM for the Actions Tab doesn't exist in the brief moment while the character sheet is created, the tab is navigated away from any time the actor is updated. This issue does not exist if the character sheet implements the DIY injection.