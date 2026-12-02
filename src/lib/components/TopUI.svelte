<script lang="ts">
    import type { Editor, JSONContent } from "@tiptap/core";
    import { onMount } from "svelte";
    import Modal from "./Modal.svelte";

    import IconSaved from "~icons/tabler/folder";
    import IconUpload from "~icons/tabler/upload";
    import IconSettings from "~icons/tabler/settings";
    import IconNormalMode from "~icons/tabler/text-recognition";
    import IconBookMode from "~icons/tabler/book";
    import IconDiscord from "~icons/tabler/brand-discord";
    import IconGuide from "~icons/tabler/book-2";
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
        ><IconDiscord class="text-xs" />
        <span class="nomob">Discord</span></a>
    <a
        href="https://datapack.wiki/"
        class="flex items-center space-x-[0.45rem] px-[0.6rem] py-2 hover:bg-white/3"
        ><IconGuide class="text-xs" />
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
