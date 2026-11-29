<script lang="ts">
    import type { Editor, JSONContent } from "@tiptap/core";
    import { onMount } from "svelte";
    import Modal from "./Modal.svelte";

    import IconSaved from "~icons/tabler/folder";
    import IconUpload from "~icons/tabler/upload";
    import IconSettings from "~icons/tabler/settings";
    import IconNormalMode from "~icons/tabler/text-recognition";
    import IconBookMode from "~icons/tabler/book";
    import { page } from "$app/state";

    interface Props {
        editor?: Editor;
        welcomeScreenVisible?: boolean;
        pages?: JSONContent[];
        pageIndex?: number;
    }

    let {
        editor,
        welcomeScreenVisible = $bindable(),
        pages = $bindable(),
        pageIndex = $bindable(),
    }: Props = $props();

    let snapshots = $state<object[]>([]);

    let loadDialog: Modal = $state()!;
    let importDialog: Modal = $state()!;
    let settingsDialog: Modal = $state()!;

    onMount(() => {
        if (localStorage.getItem("snapshots")) {
            snapshots = JSON.parse(localStorage.getItem("snapshots")!);
        } else {
            snapshots = [];
            localStorage.setItem("snapshots", "[]");
        }
    });
</script>

<div class="flex w-full items-center bg-zinc-950 text-sm text-zinc-300" style="font-family: Lexend">
    <button
        class="flex items-center px-3 py-2 hover:bg-white/3"
        onclick={() => (welcomeScreenVisible = true)}>
        <img src="/dph.svg" class="size-5" alt="logo" height="20" width="20" />
        <span class="nomob ml-2 font-semibold">Minecraft Text Editor</span>
    </button>
    <button
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/5"
        onclick={importDialog?.open}>
        <IconUpload class="text-xs" />
        <span class="nomob">Import</span>
    </button>
    <button
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/5"
        onclick={loadDialog?.open}>
        <IconSaved class="text-xs" />
        <span class="nomob">Saved</span>
    </button>
    <button
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/5"
        onclick={settingsDialog?.open}>
        <IconSettings class="text-xs" />
        <span class="nomob">Settings</span>
    </button>
    {#if page.url.pathname == "/book"}
        <a
            class="items-center space-x-[0.45rem] px-[0.6rem] py-2 text-orange-300 hover:bg-white/5 md:flex"
            href="/">
            <IconBookMode class="text-xs" />
            <span class="nomob">Book Mode</span>
        </a>
    {:else}
        <a
            class="items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/5 md:flex"
            href="/book">
            <IconNormalMode class="text-xs" />
            <span class="nomob">Normal Mode</span>
        </a>
    {/if}
    <div class="grow"></div>
    <a
        href="https://discord.datapackhub.net/"
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/3"
        ><svg viewBox="0 0 24 24" width="1.2em" height="1.2em"><g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"><path d="M8 12a1 1 0 1 0 2 0a1 1 0 0 0-2 0m6 0a1 1 0 1 0 2 0a1 1 0 0 0-2 0"></path><path d="M15.5 17c0 1 1.5 3 2 3c1.5 0 2.833-1.667 3.5-3c.667-1.667.5-5.833-1.5-11.5c-1.457-1.015-3-1.34-4.5-1.5l-.972 1.923a11.9 11.9 0 0 0-4.053 0L9 4c-1.5.16-3.043.485-4.5 1.5c-2 5.667-2.167 9.833-1.5 11.5c.667 1.333 2 3 3.5 3c.5 0 2-2 2-3"></path><path d="M7 16.5c3.5 1 6.5 1 10 0"></path></g></svg>
        <span class="nomob">Discord</span></a>
    <a
        href="https://datapack.wiki/"
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/3"
        ><svg viewBox="0 0 24 24" width="1.2em" height="1.2em"><g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2"><path d="M19 4v16H7a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2z"></path><path d="M19 16H7a2 2 0 0 0-2 2M9 8h6"></path></g></svg>
        <span class="nomob">Datapack Wiki</span></a>
</div>

{#await import("#lib/components/modals/topbar/SavedTextsModal.svelte") then modal}
    <modal.default bind:loadDialog {editor} {snapshots} />
{/await}

{#await import("#lib/components/modals/topbar/ImportModal.svelte") then modal}
    <modal.default bind:importDialog bind:pages bind:pageIndex {editor} />
{/await}

{#await import("#lib/components/modals/topbar/SettingsModal.svelte") then modal}
    <modal.default bind:settingsDialog />
{/await}
