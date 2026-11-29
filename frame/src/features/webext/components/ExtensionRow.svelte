<script lang="ts">
  import { MoreHorizontalIcon, PuzzleIcon } from "@hugeicons/core-free-icons";
  import type { WebExtensionView } from "$shared/ipc/bindings";
  import { IS_WINDOWS } from "$shared/platform";
  import { webext } from "$domain/webext";
  import Button from "$shared/ui/Button";
  import Icon from "$shared/ui/Icon";
  import Menu, { type MenuEntry } from "$shared/ui/Menu";
  import Switch from "$shared/ui/Switch";
  import * as m from "$shared/i18n/messages";
  import SiteAccessEditor from "./SiteAccessEditor.svelte";

  let { extension }: { extension: WebExtensionView } = $props();
  let removing = $state(false);
  let editingSites = $state(false);
  let showingDetails = $state(false);

  let access = $derived(
    extension.access === "click"
      ? m.webext_access_click_short()
      : extension.access === "sites"
        ? extension.sites.length === 1
          ? m.webext_access_one_site()
          : m.webext_access_sites_short({ count: extension.sites.length })
        : m.webext_access_all_short(),
  );

  let siteEntries = $derived<MenuEntry[]>(
    extension.site_scoped
      ? [
          {
            kind: "item",
            id: "all",
            label: m.webext_access_all(),
            checked: extension.access === "all",
          },
          ...(!IS_WINDOWS
            ? [
                {
                  kind: "item" as const,
                  id: "click",
                  label: m.webext_access_click(),
                  checked: extension.access === "click",
                },
              ]
            : []),
          {
            kind: "item",
            id: "sites",
            label: m.webext_access_sites(),
            checked: extension.access === "sites",
          },
        ]
      : [],
  );

  let entries = $derived<MenuEntry[]>([
    ...(extension.has_options && extension.enabled
      ? [{ kind: "item" as const, id: "options", label: m.webext_options() }]
      : []),
    ...(siteEntries.length > 0
      ? [
          { kind: "heading" as const, label: m.webext_site_access() },
          ...siteEntries,
          { kind: "separator" as const },
        ]
      : []),
    { kind: "item", id: "remove", label: m.webext_remove(), danger: true },
  ]);

  function select(id: string) {
    if (id === "options") void webext.openOptions(extension.id);
    else if (id === "all" || id === "click") void webext.setAccess(extension.id, id);
    else if (id === "sites") editingSites = true;
    else if (id === "remove") removing = true;
  }
</script>

<li class="extension" data-web-extension={extension.id}>
  <div class="line" class:off={!extension.enabled}>
    <span class="icon" aria-hidden="true">
      {#if extension.icon}
        <img src={extension.icon} alt="" />
      {:else}
        <Icon icon={PuzzleIcon} size={16} />
      {/if}
    </span>
    <span class="text">
      <span class="name">{extension.name}</span>
      {#if extension.state === "failed"}
        <span class="status-line" data-tone="danger">
          <span class="status"
            >{m.webext_state_failed()}{#if extension.error}: {extension.error}{/if}</span
          >
          <button type="button" class="inline" onclick={() => void webext.retry(extension)}
            >{m.webext_retry()}</button
          >
        </span>
      {:else if extension.held_update}
        <span class="status-line" data-tone="warning">
          <span class="status">{m.webext_state_update({ version: extension.held_update })}</span>
          <button
            type="button"
            class="inline"
            onclick={() => void webext.reviewUpdate(extension.id)}>{m.webext_review()}</button
          >
        </span>
      {:else if extension.state === "starting"}
        <span class="status">{m.webext_state_starting()}</span>
      {:else if !extension.enabled}
        <span class="status">{m.webext_state_off()}</span>
      {:else}
        <span class="status"
          >{m.webext_state_version({ version: extension.version })}{#if extension.sideloaded}
            · {m.webext_state_file()}{/if}{#if extension.limitations.length > 0}
            ·
            <span class="limits" title={extension.limitations.join("\n")}
              >{m.webext_limits_short()}</span
            >{/if}</span
        >
      {/if}
    </span>
    {#if extension.site_scoped && extension.enabled}
      <span class="access">{access}</span>
    {/if}
    <Switch
      label={m.webext_turned_on({ name: extension.name })}
      labelHidden
      checked={extension.enabled}
      onchange={(on) => void webext.setEnabled(extension.id, on)}
    />
    <Menu
      label={m.webext_more({ name: extension.name })}
      {entries}
      triggerClass="more"
      align="end"
      onselect={select}
    >
      {#snippet trigger()}<Icon icon={MoreHorizontalIcon} size={16} />{/snippet}
    </Menu>
  </div>

  <div class="details-control">
    <button
      type="button"
      class="inline"
      aria-expanded={showingDetails}
      aria-controls={`extension-details-${extension.install_id}`}
      onclick={() => (showingDetails = !showingDetails)}>{m.webext_details()}</button
    >
  </div>

  {#if showingDetails}
    <section
      class="details"
      id={`extension-details-${extension.install_id}`}
      aria-label={`${extension.name} ${m.webext_details()}`}
    >
      {#if extension.description}<p class="description">{extension.description}</p>{/if}
      {#if extension.site_scoped}
        <h3>{m.webext_site_access()}</h3>
        <p>
          {access}{#if extension.access === "sites" && extension.sites.length > 0}: {extension.sites.join(
              ", ",
            )}{/if}
        </p>
        {#if extension.enabled}
          <Menu
            label={m.webext_site_access()}
            entries={siteEntries}
            triggerClass="details-access"
            align="start"
            onselect={select}
          >
            {#snippet trigger()}{m.webext_site_access()}{/snippet}
          </Menu>
        {/if}
      {/if}
      {#if extension.warnings.length > 0}
        <h3>{m.webext_permissions_requested()}</h3>
        <ul>
          {#each extension.warnings as warning (warning)}<li>{warning}</li>{/each}
        </ul>
      {/if}
      {#if extension.limitations.length > 0}
        <h3>{m.webext_limits_short()}</h3>
        <ul>
          {#each extension.limitations as limitation (limitation)}<li>{limitation}</li>{/each}
        </ul>
      {/if}
    </section>
  {/if}

  {#if removing}
    <div
      class="confirm"
      role="group"
      aria-label={m.webext_remove_confirm({ name: extension.name })}
    >
      <span>{m.webext_remove_confirm({ name: extension.name })}</span>
      <Button size="compact" variant="secondary" onclick={() => (removing = false)}
        >{m.webext_keep()}</Button
      >
      <Button
        size="compact"
        variant="danger"
        onclick={() => {
          removing = false;
          void webext.uninstall(extension.id);
        }}>{m.webext_remove()}</Button
      >
    </div>
  {/if}

  {#if editingSites}
    <SiteAccessEditor {extension} onclose={() => (editingSites = false)} />
  {/if}
</li>

<style>
  .extension:not(:first-child) {
    border-block-start: 1px solid var(--color-border);
  }

  .line {
    display: flex;
    align-items: center;
    gap: 12px;
    min-height: 52px;
    padding: 8px 12px;
  }

  .icon {
    display: grid;
    flex: none;
    place-items: center;
    width: 28px;
    height: 28px;
    overflow: hidden;
    border-radius: var(--radius-control-compact);
    background: var(--color-fill);
    color: var(--color-muted);
  }

  .icon img {
    width: 22px;
    height: 22px;
  }

  .off .icon {
    opacity: 0.55;
  }

  .text {
    display: flex;
    flex: 1;
    flex-direction: column;
    min-width: 0;
  }

  .name {
    overflow: hidden;
    font-size: var(--text-body);
    color: var(--color-text);
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  .off .name {
    color: var(--color-muted);
  }

  .status {
    overflow: hidden;
    font-size: var(--text-label);
    color: var(--color-muted);
    white-space: nowrap;
    text-overflow: ellipsis;
  }

  .limits {
    text-decoration: underline dotted;
    text-underline-offset: 2px;
  }

  /* The action stays whole beside its message, however long the message. */
  .status-line {
    display: flex;
    align-items: baseline;
    gap: 6px;
    min-width: 0;
  }

  .status-line[data-tone="danger"] .status {
    color: var(--color-danger);
  }

  .status-line[data-tone="warning"] .status {
    color: var(--color-warning);
  }

  .inline {
    flex: none;
    padding: 0;
    border: 0;
    background: none;
    font: inherit;
    font-size: var(--text-label);
    color: var(--color-text);
    text-decoration: underline;
    text-underline-offset: 2px;
    cursor: pointer;
  }

  .access {
    flex: none;
    font-size: var(--text-label);
    color: var(--color-faint);
  }

  .line :global(.more) {
    display: grid;
    flex: none;
    place-items: center;
    width: 28px;
    height: 28px;
    border: 0;
    border-radius: var(--radius-control-compact);
    background: none;
    color: var(--color-muted);
    transition: background-color var(--motion-instant) var(--ease-smooth);
  }

  .line :global(.more:hover),
  .line :global(.more[data-state="open"]) {
    background: var(--row-active);
    color: var(--color-text);
  }

  .details-control {
    padding: 0 12px 9px 52px;
  }

  .details {
    margin: 0 12px 12px 52px;
    padding: 12px 14px;
    border-radius: var(--radius-panel);
    background: var(--color-fill);
    color: var(--color-muted);
    font-size: var(--text-label);
    line-height: 1.5;
  }

  .details :global(.details-access) {
    display: inline-flex;
    align-items: center;
    min-height: 28px;
    margin-top: 7px;
    padding-inline: 9px;
    border: 1px solid var(--color-border);
    border-radius: var(--radius-control-compact);
    background: var(--color-raised);
    color: var(--color-text);
    font: inherit;
    cursor: pointer;
  }

  .details h3 {
    margin: 10px 0 3px;
    font-size: var(--text-label);
    font-weight: 600;
    color: var(--color-text);
  }

  .details h3:first-child {
    margin-top: 0;
  }

  .details p,
  .details ul {
    margin: 0;
  }

  .details ul {
    padding-inline-start: 18px;
  }

  .details .description {
    color: var(--color-muted);
  }

  .confirm {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 6px;
    padding: 0 12px 10px;
    font-size: var(--text-label);
    color: var(--color-muted);
  }

  .confirm span {
    margin-inline-end: 4px;
  }
</style>
