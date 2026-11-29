<script lang="ts">
    import { page } from "$app/state";
    import { Editor, type JSONContent } from "@tiptap/core";
    import Placeholder from "@tiptap/extension-placeholder";
    import { onDestroy, onMount } from "svelte";
    import { Highlight } from "svelte-highlight";
    import typescript from "svelte-highlight/languages/typescript";

    import Modal from "#lib/components/Modal.svelte";
    import BookMiniRenderer from "#lib/components/text/BookMiniRenderer.svelte";
    import ControlBar from "#lib/components/toolbar/Toolbar.svelte";
    import TopUI from "#lib/components/TopUI.svelte";
    import WelcomeScreen from "#lib/components/WelcomeScreen.svelte";
    import { openDataStore } from "#lib/db.js";
    import { convertFont } from "#lib/fonts.js";
    import { appSettings, outputVersion } from "#lib/settings.js";
    import { convert } from "#lib/text/nbt/export.js";
    import { fontLUT } from "#lib/tiptap/extensions/fonts.js";
    import { tooltip } from "#lib/tooltip.js";
    import { versions, type Version } from "#lib/types.js";
    import {
        measureRichInlineStats,
        prepareRichInline,
        type RichInlineItem,
    } from "@chenglou/pretext/rich-inline";

    import { defaultExtensions } from "#lib/text/defaultExtensions.js";
    import IconTick from "~icons/tabler/check";
    import IconDown from "~icons/tabler/chevron-down";
    import IconUp from "~icons/tabler/chevron-up";
    import IconCopy from "~icons/tabler/copy";
    import IconAdd from "~icons/tabler/plus";
    import IconSettings from "~icons/tabler/settings";
    import IconDelete from "~icons/tabler/trash";

    let currentTiptapJSON: JSONContent = $state()!;
    let pageJSONs: JSONContent[] = $state([{ type: "doc", content: [] }]);
    let currentPageIndex: number = $state(0);

    let element: HTMLElement = $state()!;
    let editor: Editor | undefined = $state()!;
    let lastTextSelection: { from: number; to: number } = { from: 0, to: 0 };

    // TODO Make this dynamic when book zooming gets implemented.
    let fontSize: number = 30.88;
    // TODO Make this dynamic when book zooming gets implemented.
    let maxWidth: number = 296;

    let versionPopup: boolean = $state(false);

    let shouldOptimise = $state(true);
    let recentlyCopied = $state(false);

    let exportSelectionDialog: Modal = $state()!;
    let bookDetailsDialog: Modal = $state()!;
    let versionPopupConfirmationVisible = $state(false);
    let temporaryVersionConfirmation: Version | undefined = $state();

    let welcomeScreenVisible = $state(false);

    let title = $state("Custom Book");
    let author = $state("Your Name Here");
    let hideDetails = $state(false);
    let generation = $state(0);

    let bookPagesThumbnails: HTMLDivElement[] = $state([]);

    async function loadData() {
        if (localStorage.getItem("book_content")) {
            pageJSONs = JSON.parse(localStorage.getItem("book_content")!);
            currentTiptapJSON = pageJSONs[0];
        } else {
            pageJSONs = [
                {
                    type: "doc",
                    content: [],
                },
            ];
            currentTiptapJSON = [];
            localStorage.setItem("book_content", "[]");
        }

        const db = await openDataStore();
        const fontStore = await db.getAll("fonts");

        type FontStoreSchema = {
            identifier: string;
            alias: string;
            data: File;
        };

        await Promise.all(
            fontStore.map(async ({ identifier, alias, data }: FontStoreSchema) => {
                fontLUT.set(identifier, alias);
                document.fonts.add(new FontFace(alias, await data.arrayBuffer()));
            }),
        );
    }

    function extractPreparableItem(node: JSONContent): RichInlineItem | null {
        if (node.type !== "text" || typeof node.text !== "string") return null;

        const style = node.marks?.find((m) => m.type === "textStyle");
        const isBold: boolean = node.marks?.find((m) => m.type === "bold") !== undefined;

        const fontName = convertFont(style?.attrs?.font ?? "minecraft:default", isBold);

        if (fontName === undefined) return null;

        return {
            text: node.text.replaceAll(" ", "\u00A0\u200B"),
            font: `${fontSize}px ${fontName}`,
        };
    }

    function countDocLines(doc: JSONContent): number {
        if (doc.type !== "doc") return -1;

        let lineCount = 0;
        doc.content?.forEach((paragraph) => {
            if (paragraph.content === undefined) {
                lineCount++;
                return;
            }

            let prepareList: RichInlineItem[] = [];

            paragraph.content?.forEach((textNode) => {
                const item = extractPreparableItem(textNode);
                if (item !== null) prepareList.push(item);
            });

            const prepared = prepareRichInline(prepareList);
            const measured = measureRichInlineStats(prepared, maxWidth);

            lineCount += measured.lineCount;
        });

        return lineCount;
    }

    onMount(async () => {
        await loadData();

        editor = new Editor({
            element: element,
            content: currentTiptapJSON,
            editorProps: {
                attributes: {
                    class: "tiptap-book",
                },
            },
            extensions: [
                ...defaultExtensions,
                Placeholder.configure({
                    placeholder:
                        "Write text here, style it with the options above, and the output text components will appear at the bottom. You can also import text components with the Import button above!",
                }),
            ],
            onTransaction: ({ editor: newEditor }) => {
                editor = undefined;
                editor = newEditor;
            },
            onSelectionUpdate: ({ editor: currEditor, transaction }) => {
                if (!transaction.docChanged) {
                    lastTextSelection = currEditor.state.selection;
                }
            },
            onUpdate: ({ editor: currEditor }) => {
                const json = currEditor.getJSON();

                if (countDocLines(json) > 14) {
                    if (currEditor.getText().length - 1 === lastTextSelection.from) {
                        addPageBelow(currentPageIndex);
                        currentPageIndex++;
                        editor?.commands.setContent(pageJSONs[currentPageIndex]);
                    }
                    currEditor.commands.setContent(currentTiptapJSON, { emitUpdate: false });
                    currEditor.commands.setTextSelection(lastTextSelection);
                    return;
                }

                currentTiptapJSON = json;
                pageJSONs[currentPageIndex] = currentTiptapJSON;
                lastTextSelection = currEditor.state.selection;
                debounce(saveContent, 1000)();
            },
        });
    });

    onDestroy(() => {
        if (editor) {
            editor.destroy();
        }
    });

    let timeoutId: number;
    const debounce = (callback: (...args: any[]) => void, wait: number) => {
        return (...args: any[]) => {
            window.clearTimeout(timeoutId);
            timeoutId = window.setTimeout(() => {
                callback(...args);
            }, wait);
        };
    };

    function saveContent() {
        localStorage.setItem("book_content", JSON.stringify(pageJSONs));
    }

    function modifierPressed(event: KeyboardEvent) {
        return navigator.platform.startsWith("Mac") || navigator.platform.includes("iPhone")
            ? event.metaKey
            : event.ctrlKey;
    }

    function clearMarksHandler(event: KeyboardEvent) {
        if (modifierPressed(event) && event.shiftKey && event.key === "X") {
            editor!.commands.unsetAllMarks();
        }
    }

    function removeAllNodes(type: string) {
        if (!editor) {
            return;
        }
        let editorJson = editor.getJSON();
        editorJson.content.forEach((paragraph) => {
            if (paragraph.content) {
                paragraph.content = paragraph.content.filter((node) => node.type !== type);
            }
        });

        editor?.commands.setContent(editorJson);
        currentTiptapJSON = editorJson;
    }

    function updateOutputVersion(version: Version | undefined, confirm = false) {
        if (!version) {
            return;
        }

        if ($outputVersion.index > version.index && confirm === false) {
            versionPopupConfirmationVisible = true;
            temporaryVersionConfirmation = version;
            return;
        }

        outputVersion.set(version);
        versionPopup = false;
        versionPopupConfirmationVisible = false;
        temporaryVersionConfirmation = undefined;

        if (version.index < 2) {
            // remove object keys
            removeAllNodes("atlas_object");
            removeAllNodes("player_object");
        }

        currentTiptapJSON = editor!.getJSON();
    }

    function pageKeyDownHandler(event: KeyboardEvent, index: number) {
        if (event.key === "Enter" || event.key === " ") {
            currentPageIndex = index;
            editor?.commands.setContent(pageJSONs[index]);
        }
    }

    function movePageUp(index: number) {
        if (index == currentPageIndex) currentPageIndex -= 1;
        else if (index - 1 == currentPageIndex) currentPageIndex += 1;

        pageJSONs.splice(index - 1, 0, pageJSONs.splice(index, 1)[0]);
        saveContent();
    }

    function movePageDown(index: number) {
        if (index == currentPageIndex) currentPageIndex += 1;
        else if (index + 1 == currentPageIndex) currentPageIndex -= 1;

        pageJSONs.splice(index + 1, 0, pageJSONs.splice(index, 1)[0]);
        saveContent();
    }

    function addPageBelow(index: number) {
        pageJSONs.splice(index + 1, 0, {
            type: "doc",
            content: [],
        });
        saveContent();
    }

    function deletePage(index: number) {
        pageJSONs.splice(index, 1);
        currentPageIndex = Math.max(0, currentPageIndex - 1);
        editor?.commands.setContent(pageJSONs[currentPageIndex]);
        saveContent();
    }

    function editorKeyDownHandler(event: KeyboardEvent) {
        const textLen = editor?.getText().length ?? 0;
        const cursorPos = editor?.state.selection.from ?? 0;

        if (event.key === "ArrowUp" && cursorPos === 1) {
            const nextIndex = Math.max(0, currentPageIndex - 1);
            if (nextIndex !== currentPageIndex) {
                currentPageIndex = nextIndex;
                editor?.commands.setContent(pageJSONs[nextIndex]);
                editor?.commands.focus("end");
            }
        } else if (event.key === "ArrowDown" && cursorPos - 1 === textLen) {
            const nextIndex = Math.min(pageJSONs.length - 1, currentPageIndex + 1);
            if (nextIndex !== currentPageIndex) {
                currentPageIndex = nextIndex;
                editor?.commands.setContent(pageJSONs[nextIndex]);
                editor?.commands.focus("start");
            }
        }
    }
</script>

<svelte:window onkeydown={clearMarksHandler} />

<main class="flex h-screen max-h-screen flex-col items-center">
    <TopUI
        bind:pages={pageJSONs}
        bind:pageIndex={currentPageIndex}
        {editor}
        bind:welcomeScreenVisible />

    <ControlBar {editor} />

    <!-- input box(es) -->
    <div class="flex h-0 w-full grow">
                <button
                    {@attach tooltip}
                    aria-label="Show Sidebar"
                    hidden
                    id="show-hidebar"
                    onclick={() => {
                            document.querySelector("#page-box").hidden = false;
                            document.querySelector("#show-hidebar").hidden = true
                        }}
                    class="btn">⟩</button>
        <div
            id="page-box"
            class="flex h-[calc(100vh-11rem)] w-80 flex-col items-center overflow-y-scroll p-2">
            <div class="flex w-full items-center space-x-2 pl-2">
                <span class="grow font-bold">Pages</span>
                <button
                    {@attach tooltip}
                    aria-label="Book Details"
                    onclick={() => bookDetailsDialog?.open()}
                    class="btn"><IconSettings /></button>
                <button
                    {@attach tooltip}
                    aria-label="Hide Sidebar"
                    onclick={() => {
                            document.querySelector("#page-box").hidden = true;
                            document.querySelector("#show-hidebar").hidden = false
                        }}
                    class="btn">⟨</button>
            </div>
            {#key pageJSONs}
                {#each pageJSONs as page, index}
                    <div class="w-55 p-2" bind:this={bookPagesThumbnails[index]}>
                        {#if $appSettings.bookPreviewMode === "normal"}
                            <div
                                role="button"
                                tabindex="0"
                                onkeydown={(event) => pageKeyDownHandler(event, index)}
                                onclick={() => {
                                    currentPageIndex = index;
                                    editor?.commands.setContent(pageJSONs[index]);
                                }}
                                class="page-preview {currentPageIndex != index
                                    ? 'opacity-60'
                                    : ''}">
                                <div
                                    class="font-minecraft text-book h-61 zoom-87 overflow-clip
                                    px-6 pt-11 leading-3.5 wrap-break-word [&_p]:min-h-lh">
                                    <BookMiniRenderer value={page} />
                                </div>
                            </div>
                        {:else if $appSettings.bookPreviewMode === "compact"}
                            <button
                                onclick={() => {
                                    currentPageIndex = index;
                                    editor?.commands.setContent(pageJSONs[index]);
                                }}
                                class="w-full rounded-md bg-zinc-800 px-2 py-1 text-left hover:bg-zinc-700">
                                <span class="font-minecraft text-book line-clamp-3">
                                    <BookMiniRenderer value={page} />
                                </span>
                            </button>
                        {/if}
                        <div class="mt-1 flex w-full items-center gap-2 px-2">
                            <p class="grow text-left">{index + 1} of {pageJSONs.length}</p>
                            {#if index > 0}
                                <button
                                    onclick={() => movePageUp(index)}
                                    {@attach tooltip}
                                    aria-label="Move this page up"
                                    class="py-0.5">
                                    <IconUp />
                                </button>
                            {/if}
                            {#if index + 1 < pageJSONs.length}
                                <button
                                    onclick={() => movePageDown(index)}
                                    {@attach tooltip}
                                    aria-label="Move this page down"
                                    class="py-0.5">
                                    <IconDown />
                                </button>
                            {/if}
                            <button
                                onclick={() => addPageBelow(index)}
                                {@attach tooltip}
                                aria-label="Add new page below"
                                class="py-0.5">
                                <IconAdd />
                            </button>
                            {#if pageJSONs.length != 1}
                                <button
                                    onclick={() => deletePage(index)}
                                    {@attach tooltip}
                                    aria-label="Delete this page"
                                    class="py-0.5">
                                    <IconDelete />
                                </button>
                            {/if}
                        </div>
                    </div>
                {/each}
            {/key}
            <div class="py-48"></div>
        </div>
        <div class="h-full w-full grow overflow-auto border-l border-zinc-700 bg-zinc-800">
            <div class="book-img m-3">
                <!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
                <div
                    class="font-minecraft w-full grow overflow-clip first:focus:outline-none"
                    spellcheck="false"
                    id="wysiwyg-box"
                    role="document"
                    onkeydown={(e: KeyboardEvent) => editorKeyDownHandler(e)}
                    bind:this={element}>
                </div>
            </div>
        </div>
    </div>

    <!-- output box(es) -->
    {#if page.url.searchParams.has("dev")}
        <code class="inline-block overflow-x-scroll p-3 text-xs"
            >DEV ONLY: {currentTiptapJSON ? JSON.stringify(currentTiptapJSON) : "Loading..."}</code>
        <br />
    {/if}
    <div class="w-screen border-t border-zinc-700 bg-zinc-950 p-3 z-20">
        <div class="flex max-h-32 items-start space-x-2 overflow-auto">
            <button
                {@attach tooltip}
                class="rounded-md p-1 text-lg font-medium hover:bg-zinc-900 active:bg-white/10"
                onclick={() => {
                    navigator.clipboard.writeText(
                        `[written_book_content={pages:[${pageJSONs.map((j) => [convert(j, shouldOptimise)])}],title:"${title}",author:"${author}"${shouldOptimise && generation === 0 ? "" : `,generation:${generation}`}}]`,
                    );
                    recentlyCopied = true;
                    setTimeout(() => (recentlyCopied = false), 2000);
                }}
                aria-label="Copy">
                {#if recentlyCopied}
                    <IconTick />
                {:else}
                    <IconCopy />
                {/if}</button>
            <code id="outputbox">
                <!-- {editor ? translateMOTD(tiptapJSON) : "Loading..."} -->
                {#if $appSettings.syntaxHighlight}
                    <Highlight
                        language={typescript}
                        code={`[written_book_content={pages:[${pageJSONs.map((j) => [convert(j, shouldOptimise)])}],title:"${title}",author:"${author}"${shouldOptimise && generation === 0 ? "" : `,generation:${generation}`}}${hideDetails ? ',tooltip_display={hidden_components:["written_book_content"]}' : ""}]`} />
                {:else}
                    <pre class="inline break-all whitespace-pre-wrap">{editor
                            ? `[written_book_content={pages:[${pageJSONs.map((j) => [convert(j, shouldOptimise)])}],title:"${title}",author:"${author}"${shouldOptimise && generation === 0 ? "" : `,generation:${generation}`}}${hideDetails ? ',tooltip_display={hidden_components:["written_book_content"]}' : ""}]`
                            : "Loading..."}</pre>
                {/if}
            </code>
        </div>
        <div class="mt-2 flex items-center space-x-2 select-none">
            <p class="font-lexend nomob text-xs text-white/60">click to change output settings:</p>

            <div class="relative inline-block">
                {#if versionPopup}
                    <div
                        class="absolute bottom-full left-1/2 z-10 mb-2 flex w-100 -translate-x-1/2 flex-col space-y-1 rounded-md bg-zinc-900 shadow-md shadow-zinc-950">
                        {#if versionPopupConfirmationVisible}
                            <div
                                class="absolute flex h-full w-full flex-col items-center rounded-md bg-zinc-900 px-4 py-4 backdrop-blur-md">
                                <div class="m-auto flex flex-col">
                                    <b>Warning:</b>
                                    <span
                                        >Changing to an earlier version could remove some elements
                                        of your text that are unsupported in this version.</span>
                                    <div class="mt-2 flex space-x-2">
                                        <button
                                            class="rounded-md bg-zinc-800 px-2 py-1 hover:bg-zinc-700"
                                            onclick={() =>
                                                updateOutputVersion(
                                                    temporaryVersionConfirmation,
                                                    true,
                                                )}>Change version</button>
                                        <button
                                            class="rounded-md bg-zinc-800 px-2 py-1 hover:bg-zinc-700"
                                            onclick={() => {
                                                versionPopupConfirmationVisible = false;
                                                temporaryVersionConfirmation = undefined;
                                            }}>Cancel</button>
                                    </div>
                                </div>
                            </div>
                        {/if}
                        <div class="space-y-1 px-2 py-2">
                            <div class="ml-[0.3rem] flex items-center">
                                <span class="w-1/4 text-sm">version</span>
                                <span class="w-3/4 text-sm">description</span>
                            </div>
                            {#each versions as v}
                                <button
                                    class="flex w-full items-center rounded-md bg-zinc-800 p-2 text-left select-none hover:bg-zinc-700"
                                    onclick={() => updateOutputVersion(v)}>
                                    <b class="w-1/4">{v.friendly}</b>
                                    <span class="w-3/4 text-xs">{v.description}</span>
                                </button>
                            {/each}
                            <span class="ml-[0.3rem] text-xs text-zinc-400"
                                >* unreleased minecraft version</span>
                        </div>
                    </div>
                {/if}

                <button
                    {@attach tooltip}
                    class="ml-1 rounded-md bg-zinc-800 px-1 font-mono select-none hover:bg-zinc-700"
                    aria-label="Click to change the output version."
                    onclick={() => {
                        versionPopup = !versionPopup;
                    }}>{$outputVersion.friendly}</button>
            </div>

            <button
                {@attach tooltip}
                class="ml-1 rounded-md bg-zinc-800 px-1 font-mono select-none hover:bg-zinc-700"
                aria-label="Click to toggle whether the output should be optimised (shortest output, may have bugs), or expanded (easier to edit, more reliable)."
                onclick={() => (shouldOptimise = !shouldOptimise)}
                >{shouldOptimise ? "optimised" : "expanded"}</button>

            {#if $appSettings.showCharacterCount}
                <p class="font-lexend nomob text-xs text-white/60">•</p>

                <p class="font-lexend nomob text-xs text-white/60">
                    {pageJSONs.map((j) => [convert(j, shouldOptimise)]).join(",").length +
                        title.length +
                        author.length +
                        1 +
                        64} characters
                </p>
            {/if}
        </div>
    </div>
</main>

<WelcomeScreen bind:visible={welcomeScreenVisible} />

{#await import("#lib/components/modals/ExportSelectionModal.svelte") then modal}
    <modal.default bind:exportSelectionDialog editor={editor!} {shouldOptimise} />
{/await}

{#await import("#lib/components/modals/BookDetailsModal.svelte") then modal}
    <modal.default bind:bookDetailsDialog bind:title bind:author bind:hideDetails bind:generation />
{/await}
