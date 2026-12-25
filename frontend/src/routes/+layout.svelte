<script lang="ts">
  import { page } from "$app/state";
	import "../app.css";
	import favicon from "#lib/assets/favicon.svg";
	import { Navigation } from "@skeletonlabs/skeleton-svelte";
	import { HouseIcon, SettingsIcon, CastleIcon, StarIcon, LayoutList } from "@lucide/svelte";
	
	let { children } = $props();

	const links = [
		{ label: 'Mods', href: '/', icon: HouseIcon },
    { label: 'Subscriptions', href: '/subscriptions', icon: StarIcon },
    { label: 'Collections', href: '/collections', icon: LayoutList }
	];
  //let anchorRail = 'btn hover:preset-tonal aspect-square w-full max-w-[84px] flex flex-col items-center gap-0.5';
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<div class="w-full h-svh grid grid-cols-[auto_1fr] border border-surface-200-800">
  <!-- --- -->
  <Navigation layout="rail">
    <Navigation.Header>
      <div class="aspect-square w-full max-w-21 flex flex-col items-center gap-0.5">
        <CastleIcon class="size-5" />
        <span class="text-xs text-center">Anno Mod Manager</span>
      </div>
    </Navigation.Header>
    <Navigation.Content>
      <Navigation.Menu>
        {#each links as link (link)}
          {const Icon = link.icon}
          <Navigation.TriggerAnchor href={link.href} class={{"preset-filled-primary-500": page.url.pathname == link.href}}>
            <Icon class="size-5" />
            <Navigation.TriggerText>{link.label}</Navigation.TriggerText>
          </Navigation.TriggerAnchor>
        {/each}
      </Navigation.Menu>
    </Navigation.Content>
    <Navigation.Footer>
      <Navigation.TriggerAnchor href="/settings" class={{"preset-filled-primary-500": page.url.pathname == "/settings"}}>
        <SettingsIcon class="size-5" />
        <Navigation.TriggerText>Settings</Navigation.TriggerText>
      </Navigation.TriggerAnchor>
    </Navigation.Footer>
  </Navigation>
  <!-- --- -->
  <main class="space-y-4 p-4">
    {@render children()}
  </main>
  <!--
    <div class="flex justify-center items-center">
    </div>
  -->
</div>

