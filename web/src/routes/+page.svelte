<script lang="ts">
	import {
		Button, FormControlLabel, Heading, InputText, Link, NotificationBanner,
		PageNavigation, Table, TableSortHeader
	} from 'lav-svelte';
	import { onMount } from 'svelte';
	import {
		shortenUrl,
		listUrls,
		deleteUrl,
		summarizeUrl,
		getClickStats,
		type URL as ShortURL,
		type ShortenResponse,
		type ClickStats
	} from '$lib/api';

	// ---- 短縮フォーム ----
	let newUrl = $state('');
	let submitting = $state(false);
	let formError = $state('');
	let result = $state<ShortenResponse | null>(null);
	let copied = $state(false);

	// ---- 一覧 ----
	type ListState =
		| { kind: 'loading' }
		| { kind: 'error'; message: string }
		| { kind: 'ready'; items: ShortURL[] };
	let list = $state<ListState>({ kind: 'loading' });
	let listNotice = $state<{ type: 'error' | 'success'; message: string } | null>(null);

	type SortKey = 'code' | 'original_url' | 'clicks' | 'created_at';
	type SortDir = 'ascending' | 'descending';
	let filter = $state('');
	let sortKey = $state<SortKey>('created_at');
	let sortDir = $state<SortDir>('descending');
	let page = $state(1);
	const PAGE_SIZE = 20;

	// ---- 行内の詳細 (統計・AI 要約) と削除確認 ----
	type Detail =
		| { code: string; kind: 'stats'; status: 'loading' }
		| { code: string; kind: 'stats'; status: 'ready'; stats: ClickStats }
		| { code: string; kind: 'summary'; status: 'loading' }
		| { code: string; kind: 'summary'; status: 'ready'; summary: string }
		| { code: string; kind: 'stats' | 'summary'; status: 'error'; message: string };
	let detail = $state<Detail | null>(null);
	let confirmingDelete = $state<string | null>(null);
	let deleting = $state(false);

	const COLUMNS: { key: SortKey; label: string }[] = [
		{ key: 'code', label: 'コード' },
		{ key: 'original_url', label: '元の URL' },
		{ key: 'clicks', label: 'クリック数' },
		{ key: 'created_at', label: '作成日' }
	];

	// このブラウザで作成したコードだけを一覧に出す (API は全件を返す)
	function getMyCodes(): string[] {
		try {
			const raw = localStorage.getItem('my_urls');
			return raw ? JSON.parse(raw) : [];
		} catch {
			return [];
		}
	}

	function addMyCode(code: string) {
		const codes = getMyCodes();
		codes.push(code);
		localStorage.setItem('my_urls', JSON.stringify(codes));
	}

	function removeMyCode(code: string) {
		const codes = getMyCodes().filter((c) => c !== code);
		localStorage.setItem('my_urls', JSON.stringify(codes));
	}

	async function loadUrls() {
		list = { kind: 'loading' };
		try {
			const all = (await listUrls()) ?? [];
			const myCodes = getMyCodes();
			list = { kind: 'ready', items: all.filter((u) => myCodes.includes(u.code)) };
		} catch (err) {
			list = { kind: 'error', message: err instanceof Error ? err.message : String(err) };
		}
	}

	async function handleSubmit(e: SubmitEvent) {
		e.preventDefault();
		if (!newUrl.trim()) return;

		submitting = true;
		formError = '';
		result = null;
		copied = false;

		try {
			result = await shortenUrl(newUrl);
			addMyCode(result.code);
			newUrl = '';
			await loadUrls();
		} catch (err) {
			formError = err instanceof Error ? err.message : String(err);
		} finally {
			submitting = false;
		}
	}

	async function copyToClipboard(text: string) {
		await navigator.clipboard.writeText(text);
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	async function handleDelete(code: string) {
		deleting = true;
		listNotice = null;
		try {
			await deleteUrl(code);
			removeMyCode(code);
			if (detail?.code === code) detail = null;
			confirmingDelete = null;
			listNotice = { type: 'success', message: `コード ${code} を削除しました` };
			await loadUrls();
		} catch {
			listNotice = { type: 'error', message: `コード ${code} を削除できませんでした` };
		} finally {
			deleting = false;
		}
	}

	async function showStats(code: string) {
		if (detail?.code === code && detail.kind === 'stats') {
			detail = null;
			return;
		}
		detail = { code, kind: 'stats', status: 'loading' };
		try {
			const stats = await getClickStats(code);
			detail = { code, kind: 'stats', status: 'ready', stats };
		} catch {
			detail = { code, kind: 'stats', status: 'error', message: '統計を取得できませんでした' };
		}
	}

	async function showSummary(code: string) {
		if (detail?.code === code && detail.kind === 'summary') {
			detail = null;
			return;
		}
		detail = { code, kind: 'summary', status: 'loading' };
		try {
			const summary = await summarizeUrl(code);
			detail = { code, kind: 'summary', status: 'ready', summary };
		} catch {
			detail = { code, kind: 'summary', status: 'error', message: '要約を取得できませんでした' };
		}
	}

	function toggleSort(key: SortKey) {
		if (sortKey === key) {
			sortDir = sortDir === 'ascending' ? 'descending' : 'ascending';
		} else {
			sortKey = key;
			sortDir = key === 'created_at' || key === 'clicks' ? 'descending' : 'ascending';
		}
	}

	const filtered = $derived.by(() => {
		if (list.kind !== 'ready') return [];
		const q = filter.trim().toLowerCase();
		const items = q
			? list.items.filter(
					(u) => u.code.toLowerCase().includes(q) || u.original_url.toLowerCase().includes(q)
				)
			: list.items;
		const dir = sortDir === 'ascending' ? 1 : -1;
		return [...items].sort((a, b) => {
			const av = a[sortKey];
			const bv = b[sortKey];
			if (typeof av === 'number' && typeof bv === 'number') return (av - bv) * dir;
			return String(av).localeCompare(String(bv), 'ja') * dir;
		});
	});
	const totalPages = $derived(Math.max(1, Math.ceil(filtered.length / PAGE_SIZE)));
	const pageItems = $derived(filtered.slice((page - 1) * PAGE_SIZE, page * PAGE_SIZE));

	$effect(() => {
		// 絞り込みを変えたら 1 ページ目に戻す
		void filter;
		page = 1;
	});
	$effect(() => {
		if (page > totalPages) page = totalPages;
	});

	function formatDate(iso: string): string {
		return new Date(iso).toLocaleDateString('ja-JP', { year: 'numeric', month: 'long', day: 'numeric' });
	}

	onMount(loadUrls);
</script>

<section aria-labelledby="shorten-heading" class="mb-12">
	<Heading id="shorten-heading" headingLevel={1} size={28} class="mb-6">URL を短縮する</Heading>

	<form onsubmit={handleSubmit} novalidate>
		<FormControlLabel
			for="url-input"
			label="短縮したい URL"
			requirement="required"
			support="http:// または https:// で始まる URL を入力してください。登録時に安全性を確認します。"
		>
			<div class="flex flex-col gap-4 sm:flex-row sm:items-start">
				<InputText
					class="min-w-0 grow"
					type="url"
					name="url"
					size="lg"
					bind:value={newUrl}
					aria-required="true"
					autocomplete="off"
					aria-invalid={formError ? 'true' : undefined}
					aria-describedby={formError ? 'url-error' : undefined}
				/>
				<Button type="submit" size="lg" class="shrink-0" disabled={submitting}>
					{submitting ? '作成中' : '短縮する'}
				</Button>
			</div>
			{#if formError}
				<span id="url-error" class="error-text" role="alert">{formError}</span>
			{/if}
		</FormControlLabel>
	</form>

	{#if result}
		{@const shortUrl = result.short_url}
		<NotificationBanner
			class="mt-6"
			heading="短縮 URL を作成しました"
			variant="success"
			role="status"
			onclose={() => (result = null)}
		>
			<Link class="break-all" href={shortUrl} target="_blank" rel="noopener">{shortUrl}</Link>
			{#snippet actions()}
				<Button variant="outline" onclick={() => copyToClipboard(shortUrl)}>
					{copied ? 'コピーしました' : 'コピー'}
				</Button>
			{/snippet}
		</NotificationBanner>
	{/if}
</section>

<section aria-labelledby="list-heading">
	<Heading id="list-heading" size={24} class="mb-4">作成した URL</Heading>

	{#if listNotice}
		<NotificationBanner
			class="mb-6"
			heading={listNotice.message}
			headingLevel={3}
			appearance="color-chip"
			variant={listNotice.type}
			role={listNotice.type === 'error' ? 'alert' : 'status'}
			onclose={() => (listNotice = null)}
		/>
	{/if}

	{#if list.kind === 'loading'}
		<p role="status">一覧を読み込んでいます。</p>
	{:else if list.kind === 'error'}
		<NotificationBanner
			heading="一覧を取得できませんでした"
			headingLevel={3}
			variant="error"
			role="alert"
			closeButton={false}
		>
			<p>{list.message}</p>
			{#snippet actions()}
				<Button variant="outline" onclick={loadUrls}>再読み込み</Button>
			{/snippet}
		</NotificationBanner>
	{:else if list.items.length === 0}
		<p>まだ URL がありません。上の入力欄に URL を入れて「短縮する」を押すと、ここに一覧が表示されます。</p>
	{:else}
		<div class="mb-4 flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
			<FormControlLabel for="filter-input" label="絞り込み" size="sm" support="コードまたは元の URL の一部">
				<InputText type="search" size="sm" bind:value={filter} />
			</FormControlLabel>
			<p class="count" aria-live="polite">
				{#if filter.trim()}
					全 {list.items.length} 件中 {filtered.length} 件
				{:else}
					全 {list.items.length} 件
				{/if}
			</p>
		</div>

		{#if filtered.length === 0}
			<p>絞り込み条件に一致する URL はありません。条件を変えるか、絞り込みを空にしてください。</p>
		{:else}
			<Table class="url-table" size="dense" width="full" cellBorder="bottom">
				<colgroup>
					<col class="col-code" />
					<col />
					<col class="col-clicks" />
					<col class="col-date" />
					<col class="col-actions" />
				</colgroup>
				<thead>
					<tr>
						{#each COLUMNS as col (col.key)}
							<TableSortHeader
								sort={sortKey === col.key ? sortDir : undefined}
								onclick={() => toggleSort(col.key)}
							>
								{col.label}
							</TableSortHeader>
						{/each}
						<th scope="col">操作</th>
					</tr>
				</thead>
				<tbody>
					{#each pageItems as url (url.code)}
						<tr>
							<td>
								<Link class="font-mono" href="/r/{url.code}" target="_blank" rel="noopener">{url.code}</Link>
							</td>
							<td class="url-cell">{url.original_url}</td>
							<td class="num-cell">{url.clicks.toLocaleString('ja-JP')}</td>
							<td><time datetime={url.created_at}>{formatDate(url.created_at)}</time></td>
							<td>
								{#if confirmingDelete === url.code}
									<div class="flex items-center gap-2">
										<span>削除しますか？</span>
										<Button class="danger-button" variant="solid-fill" size="sm"
											disabled={deleting}
											onclick={() => handleDelete(url.code)}
										>
											削除する
										</Button>
										<Button variant="text" size="sm"
											disabled={deleting}
											onclick={() => (confirmingDelete = null)}
										>
											キャンセル
										</Button>
									</div>
								{:else}
									<div class="flex items-center gap-1">
										<Button variant="text" size="sm"
											aria-expanded={detail?.code === url.code && detail.kind === 'stats'}
											onclick={() => showStats(url.code)}
										>
											統計
										</Button>
										<Button variant="text" size="sm"
											aria-expanded={detail?.code === url.code && detail.kind === 'summary'}
											onclick={() => showSummary(url.code)}
										>
											AI 要約
										</Button>
										<Button class="danger-button" variant="text" size="sm"
											onclick={() => (confirmingDelete = url.code)}
										>
											削除
										</Button>
									</div>
								{/if}
							</td>
						</tr>
						{#if detail?.code === url.code}
							<tr class="detail-row">
								<td colspan="5">
									{#if detail.status === 'loading'}
										<p role="status">
											{detail.kind === 'stats' ? '統計を取得しています。' : 'AI が要約しています。'}
										</p>
									{:else if detail.status === 'error'}
										<p role="alert" class="error-text">{detail.message}</p>
									{:else if detail.kind === 'stats'}
										<Heading headingLevel={3} size={18} class="mb-2">クリック統計 (コード {detail.stats.code})</Heading>
										<p class="mb-4">過去 30 日の合計: {detail.stats.total_clicks.toLocaleString('ja-JP')} 回</p>
										{#if detail.stats.daily.length === 0}
											<p>過去 30 日にクリックはありません。</p>
										{:else}
											<Table size="dense" cellBorder="bottom">
												<thead>
													<tr>
														<th scope="col">日付</th>
														<th class="num-cell" scope="col">クリック数</th>
													</tr>
												</thead>
												<tbody>
													{#each detail.stats.daily as d (d.date)}
														<tr>
															<td><time datetime={d.date}>{d.date}</time></td>
															<td class="num-cell">{d.clicks.toLocaleString('ja-JP')}</td>
														</tr>
													{/each}
												</tbody>
											</Table>
										{/if}
									{:else}
										<Heading headingLevel={3} size={18} class="mb-2">AI 要約 (コード {detail.code})</Heading>
										<p class="summary-text">{detail.summary}</p>
									{/if}
								</td>
							</tr>
						{/if}
					{/each}
				</tbody>
			</Table>

			{#if totalPages > 1}
				<PageNavigation class="mt-6 justify-center" variant="outline" size="md" total={totalPages} bind:page />
			{/if}
		{/if}
	{/if}
</section>

<style>
	:global(#url-input) {
		width: 100%;
	}

	:global(#filter-input) {
		width: 20rem;
		max-width: 100%;
	}

	.count {
		color: var(--lav-color-text-muted);
	}

	:global(.url-table > table) {
		min-width: 60rem;
	}

	:global(.url-table) :is(th, td) {
		white-space: nowrap;
	}

	.url-cell,
	.detail-row > td {
		white-space: normal;
	}

	.col-code {
		width: 8rem;
	}

	.col-clicks {
		width: 9rem;
	}

	.col-date {
		width: 10rem;
	}

	.col-actions {
		width: 19rem;
	}

	.url-cell {
		overflow-wrap: anywhere;
	}

	.num-cell {
		text-align: right;
		font-variant-numeric: tabular-nums;
	}

	:global(button.danger-button) {
		--button-color: var(--lav-color-error);
		--button-hover-color: var(--lav-color-error);
		--button-active-color: var(--lav-color-error);
	}

	:global(button.danger-button[data-type='solid-fill']) {
		color: var(--lav-color-bg);
	}

	.detail-row > td {
		background-color: var(--lav-color-bg-tint);
	}

	.error-text {
		color: var(--lav-color-error);
	}

	.summary-text {
		white-space: pre-wrap;
	}
</style>
