<script lang="ts">
	import { page } from '$app/stores';
	import { onMount, onDestroy } from 'svelte';
	import { account } from '$lib/appwrite';
	import { urlService } from '$lib/services/urlService';
	import type { PingURL, Log } from '$lib/types';
	import { fade } from 'svelte/transition';
	import { goto } from '$app/navigation';
	import ActivityLogs from '$lib/components/shared/ActivityLogs.svelte';
	import { formatTimestamp } from '$lib/utils/format';

	let url = $state<PingURL | null>(null);
	let userId = $state<string | null>(null);
	let loading = $state(true);
	let refreshing = $state(false);
	let autoRefresh = $state(true);
	let refreshInterval: number | null = null;

	// Toast states
	let showToast = $state(false);
	let toastMessage = $state('');
	let toastType = $state<'success' | 'error' | 'warning' | 'info'>('info');

	let urlId = $derived($page.params.id);

	// Parse logs from URL object
	let urlLogs = $derived(() => {
		if (!url?.logs) return [];
		try {
			const logs = Array.isArray(url.logs) ? url.logs : JSON.parse(url.logs || '[]');
			return Array.isArray(logs) ? logs : [];
		} catch (error) {
			console.error('Failed to parse logs:', error);
			return [];
		}
	});

	onMount(async () => {
		try {
			const session = await account.get();
			userId = session.$id;
			await loadUrl();

			if (autoRefresh) {
				startAutoRefresh();
			}
		} catch (error) {
			console.error('Authentication error:', error);
			goto('/login');
		} finally {
			loading = false;
		}
	});

	onDestroy(() => {
		if (refreshInterval) {
			clearInterval(refreshInterval);
		}
	});

	async function loadUrl() {
		if (!urlId) return;

		try {
			url = await urlService.getURL(urlId);
		} catch (error) {
			console.error('Error loading URL:', error);
			showAlert('Failed to load URL details', 'error');
		}
	}

	function startAutoRefresh() {
		refreshInterval = window.setInterval(async () => {
			if (document.visibilityState === 'visible') {
				await loadUrl();
			}
		}, 30000); // Refresh every 30 seconds
	}

	function toggleAutoRefresh() {
		if (autoRefresh) {
			startAutoRefresh();
		} else if (refreshInterval) {
			clearInterval(refreshInterval);
			refreshInterval = null;
		}
	}

	async function refreshStatus() {
		refreshing = true;
		try {
			await loadUrl();
			showAlert('Status refreshed', 'success');
		} catch (error) {
			showAlert('Failed to refresh status', 'error');
		} finally {
			refreshing = false;
		}
	}

	async function toggleUrl() {
		if (!url) return;

		try {
			url = await urlService.toggleURL(url.id!, !url.isEnabled);
			showAlert(
				`${url.isEnabled ? 'Started' : 'Stopped'} monitoring`,
				url.isEnabled ? 'success' : 'warning'
			);
		} catch (error) {
			console.error('Error toggling URL:', error);
			showAlert('Failed to update URL status', 'error');
		}
	}

	function showAlert(message: string, type: 'success' | 'error' | 'warning' | 'info' = 'info') {
		toastMessage = message;
		toastType = type;
		showToast = true;
		setTimeout(() => {
			showToast = false;
		}, 3000);
	}

	function getUrlHostname(urlString: string): string {
		try {
			return new URL(urlString).hostname;
		} catch {
			return urlString;
		}
	}
</script>

<svelte:head>
	<title>{url?.name || 'URL Details'} - Loopr</title>
</svelte:head>

<div class="container mx-auto max-w-4xl px-4 py-8">
	<!-- Back Navigation -->
	<div class="mb-6">
		<a href="/dashboard" class="btn btn-ghost btn-sm">
			<svg
				xmlns="http://www.w3.org/2000/svg"
				class="h-4 w-4"
				fill="none"
				viewBox="0 0 24 24"
				stroke="currentColor"
			>
				<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
			</svg>
			Back to Dashboard
		</a>
	</div>

	{#if loading}
		<div class="space-y-6">
			<!-- Header Skeleton -->
			<div class="card bg-base-100 mb-6 animate-pulse shadow-lg">
				<div class="card-body">
					<div class="flex flex-col justify-between gap-4 lg:flex-row lg:items-center">
						<div>
							<div class="mb-2 flex items-center gap-3">
								<div class="bg-base-200 skeleton h-4 w-4 rounded-full"></div>
								<div class="bg-base-200 skeleton h-7 w-32 rounded"></div>
								<div class="bg-base-200 skeleton h-6 w-16 rounded-full"></div>
							</div>
							<div class="bg-base-200 skeleton mb-2 h-4 w-40 rounded"></div>
							<div class="bg-base-200 skeleton h-4 w-60 rounded"></div>
						</div>
						<div class="flex gap-2">
							<div class="bg-base-200 skeleton h-8 w-24 rounded"></div>
							<div class="bg-base-200 skeleton h-8 w-32 rounded"></div>
							<div class="bg-base-200 skeleton h-8 w-20 rounded"></div>
						</div>
					</div>
				</div>
			</div>
			<!-- Stats Skeleton (Desktop) -->
			<div class="hidden grid-cols-4 gap-4 lg:grid">
				<div class="stat bg-base-100 animate-pulse shadow-lg">
					<div class="bg-base-200 skeleton mb-2 h-4 w-24 rounded"></div>
					<div class="bg-base-200 skeleton h-8 w-16 rounded"></div>
				</div>
				<div class="stat bg-base-100 animate-pulse shadow-lg">
					<div class="bg-base-200 skeleton mb-2 h-4 w-24 rounded"></div>
					<div class="bg-base-200 skeleton h-8 w-16 rounded"></div>
					<div class="bg-base-200 skeleton mt-2 h-4 w-12 rounded"></div>
				</div>
				<div class="stat bg-base-100 animate-pulse shadow-lg">
					<div class="bg-base-200 skeleton mb-2 h-4 w-24 rounded"></div>
					<div class="bg-base-200 skeleton h-8 w-16 rounded"></div>
					<div class="bg-base-200 skeleton mt-2 h-4 w-12 rounded"></div>
				</div>
				<div class="stat bg-base-100 animate-pulse shadow-lg">
					<div class="bg-base-200 skeleton mb-2 h-4 w-24 rounded"></div>
					<div class="bg-base-200 skeleton h-8 w-16 rounded"></div>
					<div class="bg-base-200 skeleton mt-2 h-4 w-12 rounded"></div>
				</div>
			</div>
			<!-- Stats Skeleton (Mobile) -->
			<div class="lg:hidden">
				<div
					class="collapse-arrow bg-base-100 border-base-300 collapse animate-pulse rounded-xl border shadow-lg"
				>
					<div
						class="collapse-title border-base-content/5 flex items-center justify-between border-b text-sm font-medium"
					>
						<div class="bg-base-200 skeleton h-4 w-32 rounded"></div>
					</div>
					<div class="collapse-content bg-base-50/50">
						<div class="grid grid-cols-2 gap-3 pt-3 pb-1">
							{#each Array(4) as _, i}
								<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
									<div class="bg-base-200 skeleton mb-2 h-4 w-20 rounded"></div>
									<div class="bg-base-200 skeleton mx-auto h-6 w-12 rounded"></div>
									<div class="bg-base-200 skeleton mx-auto mt-2 h-3 w-16 rounded"></div>
								</div>
							{/each}
						</div>
					</div>
				</div>
			</div>
			<!-- Auto Refresh Toggle Skeleton -->
			<div class="card bg-base-100 mb-6 animate-pulse shadow-lg">
				<div class="card-body py-4">
					<div class="flex items-center justify-between">
						<div class="bg-base-200 skeleton h-4 w-40 rounded"></div>
						<div class="bg-base-200 skeleton h-6 w-12 rounded-full"></div>
					</div>
				</div>
			</div>
			<!-- Activity Logs Skeleton -->
			<div class="card bg-base-100 animate-pulse shadow-lg">
				<div class="card-body">
					<div class="bg-base-200 skeleton mb-4 h-5 w-40 rounded"></div>
					{#each Array(5) as _, i}
						<div class="mb-2 flex items-center gap-4">
							<div class="bg-base-200 skeleton h-4 w-4 rounded-full"></div>
							<div class="bg-base-200 skeleton h-4 w-32 rounded"></div>
							<div class="bg-base-200 skeleton h-4 w-24 rounded"></div>
						</div>
					{/each}
				</div>
			</div>
		</div>
	{:else if url}
		<!-- URL Header -->
		<div class="card bg-base-100 mb-6 shadow-lg">
			<div class="card-body">
				<div class="flex flex-col justify-between gap-4 lg:flex-row lg:items-center">
					<div>
						<div class="mb-2 flex items-center gap-3">
							<div class="mr-1 inline-grid *:[grid-area:1/1]">
								{#if url.isEnabled && url.lastPingStatus === 'success'}
									<div class="status status-success animate-ping"></div>
									<div class="status status-success"></div>
								{:else if url.isEnabled && url.lastPingStatus === 'error'}
									<div class="status status-error animate-ping"></div>
									<div class="status status-error"></div>
								{:else}
									<div class="status status-neutral opacity-30"></div>
								{/if}
							</div>
							<h1 class="text-2xl font-bold">
								{url.name || getUrlHostname(url.url)}
							</h1>
							<div
								class="badge"
								class:badge-success={url.isEnabled}
								class:badge-ghost={!url.isEnabled}
							>
								{url.isEnabled ? 'Active' : 'Inactive'}
							</div>
						</div>
						<p class="text-base-content/70 mb-2">{url.url}</p>
						{#if url.description}
							<p class="text-base-content/60 text-sm">{url.description}</p>
						{/if}
					</div>

					<div class="flex justify-center gap-2 lg:justify-end">
						<button class="btn btn-sm btn-outline" onclick={refreshStatus} disabled={refreshing}>
							{#if refreshing}
								<span class="loading loading-spinner loading-xs"></span>
							{:else}
								<svg
									xmlns="http://www.w3.org/2000/svg"
									class="h-4 w-4"
									fill="none"
									viewBox="0 0 24 24"
									stroke="currentColor"
								>
									<path
										stroke-linecap="round"
										stroke-linejoin="round"
										stroke-width="2"
										d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"
									/>
								</svg>
							{/if}
							Refresh
						</button>

						<button
							class="btn btn-sm"
							class:btn-error={url.isEnabled}
							class:btn-success={!url.isEnabled}
							onclick={toggleUrl}
						>
							{url.isEnabled ? 'Stop Monitoring' : 'Start Monitoring'}
						</button>

						<a href="/urls/{url.id}/edit" class="btn btn-sm btn-outline">
							<svg
								xmlns="http://www.w3.org/2000/svg"
								class="h-4 w-4"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="2"
									d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"
								/>
							</svg>
							Edit
						</a>
					</div>
				</div>
			</div>
		</div>

		<!-- Stats Cards -->
		{#if url}
			<!-- Collapsible Statistics Overview (Mobile Only) -->
			<div class="mb-4 lg:hidden">
				<div
					class="collapse-arrow bg-base-100 border-base-300 collapse rounded-xl border shadow-lg"
				>
					<input type="checkbox" class="peer" />
					<div
						class="collapse-title border-base-content/5 flex items-center justify-between border-b text-sm font-medium"
					>
						<span>Statistics Overview</span>
					</div>
					<div class="collapse-content bg-base-50/50">
						<div class="grid grid-cols-2 gap-3 pt-3 pb-1">
							<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
								<div class="text-base-content/60 text-xs">Success Count</div>
								<div class="text-success text-lg font-bold">{url.successCount}</div>
								<div class="text-base-content/50 text-xs">Successful pings</div>
							</div>
							<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
								<div class="text-base-content/60 text-xs">Last Ping</div>
								<div class="text-primary text-lg font-bold">
									{formatTimestamp(url.lastPingTime || '').split(' ')[0]}
								</div>
								<div class="text-base-content/50 text-xs">
									{formatTimestamp(url.lastPingTime || '').split(' ')[1] || ''}
								</div>
							</div>
							<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
								<div class="text-base-content/60 text-xs">Last Status</div>
								<div
									class={url.lastPingStatus === 'success'
										? 'text-success'
										: url.lastPingStatus === 'error'
											? 'text-error'
											: 'text-base-content'}
								>
									{url.lastPingStatusCode || 'N/A'}
								</div>
								<div class="text-base-content/50 text-xs">
									{url.lastPingStatus === 'success'
										? 'OK'
										: url.lastPingStatus === 'error'
											? 'Error'
											: ''}
								</div>
							</div>
							<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
								<div class="text-base-content/60 text-xs">Ping Interval</div>
								<div class="text-primary text-lg font-bold">{url.pingInterval || 15}</div>
								<div class="text-base-content/50 text-xs">minutes</div>
							</div>

							<!-- TLS Certificate Stat Card for mobile -->
							{#if url.tlsMonitoring && url.tlsExpiryDate}
								<div class="bg-base-200/80 border-base-300/30 rounded-lg border p-3 text-center">
									<div class="text-base-content/60 text-xs">TLS Certificate</div>
									<div
										class="text-lg font-bold"
										class:text-success={(url.tlsDaysUntilExpiry ?? 0) > 30}
										class:text-warning={(url.tlsDaysUntilExpiry ?? 0) <= 30 &&
											(url.tlsDaysUntilExpiry ?? 0) > 7}
										class:text-error={(url.tlsDaysUntilExpiry ?? 0) <= 7}
									>
										{url.tlsDaysUntilExpiry} days
									</div>
									<div class="text-base-content/50 text-xs">until expiry</div>
								</div>
							{/if}
						</div>
					</div>
				</div>
			</div>

			<!-- Non-collapsible Statistics Overview (Desktop Only) -->
			<div class=" mb-6 hidden grid-cols-4 gap-4 lg:grid">
				<div class="stat bg-base-100 shadow-lg">
					<div class="stat-title">Success Count</div>
					<div class="stat-value text-success">{url.successCount}</div>
				</div>

				<div class="stat bg-base-100 shadow-lg">
					<div class="stat-title">Last Ping</div>
					<div class="stat-value text-sm">
						{formatTimestamp(url.lastPingTime || '').split(' ')[0]}
					</div>
					<div class="stat-desc">
						{formatTimestamp(url.lastPingTime || '').split(' ')[1] || ''}
					</div>
				</div>

				<div class="stat bg-base-100 shadow-lg">
					<div class="stat-title">Last Status</div>
					<div
						class="stat-value"
						class:text-success={url.lastPingStatus === 'success'}
						class:text-error={url.lastPingStatus === 'error'}
					>
						{url.lastPingStatusCode || 'N/A'}
					</div>
					<div class="stat-desc">
						{url.lastPingStatus === 'success'
							? 'OK'
							: url.lastPingStatus === 'error'
								? 'Error'
								: ''}
					</div>
				</div>

				<div class="stat bg-base-100 shadow-lg">
					<div class="stat-title">Ping Interval</div>
					<div class="stat-value text-primary">{url.pingInterval || 15}</div>
					<div class="stat-desc">minutes</div>
				</div>

				<!-- TLS Certificate Stat Card here -->
				{#if url.tlsMonitoring && url.tlsExpiryDate}
					<div class="stat bg-base-100 shadow-lg">
						<div class="stat-title">TLS Certificate</div>
						<div
							class="stat-value text-sm"
							class:text-success={(url.tlsDaysUntilExpiry ?? 0) > 30}
							class:text-warning={(url.tlsDaysUntilExpiry ?? 0) <= 30 &&
								(url.tlsDaysUntilExpiry ?? 0) > 7}
							class:text-error={(url.tlsDaysUntilExpiry ?? 0) <= 7}
						>
							{url.tlsDaysUntilExpiry ?? 0} days
						</div>
						<div class="stat-desc">until expiry</div>
					</div>
				{/if}
			</div>
		{/if}

		<!-- ...existing code... -->

		<!-- Auto Refresh Toggle -->
		<div class="card bg-base-100 mb-6 shadow-lg">
			<div class="card-body py-4">
				<div class="flex items-center justify-between">
					<span class="text-sm">Auto-refresh every 30 seconds</span>
					<input
						type="checkbox"
						class="toggle toggle-primary checked:bg-gray-50 checked:text-black"
						bind:checked={autoRefresh}
						onchange={toggleAutoRefresh}
					/>
				</div>
			</div>
		</div>

		<!-- Activity Logs for this specific URL -->
		<ActivityLogs
			logs={urlLogs()}
			title="Activity Logs for {url.name || getUrlHostname(url.url)}"
			showRefresh={true}
			{refreshing}
			onRefresh={refreshStatus}
			showHostname={false}
		/>
	{:else}
		<div class="py-12 text-center">
			<h1 class="mb-4 text-2xl font-bold">URL Not Found</h1>
			<p class="text-base-content/70 mb-6">
				The URL you're looking for doesn't exist or you don't have access to it.
			</p>
			<a href="/dashboard" class="btn btn-primary">Back to Dashboard</a>
		</div>
	{/if}
</div>

<!-- Toast Notification -->
{#if showToast}
	<div class="toast toast-top toast-center z-50" transition:fade>
		<div
			class="alert"
			class:alert-success={toastType === 'success'}
			class:alert-error={toastType === 'error'}
			class:alert-warning={toastType === 'warning'}
			class:alert-info={toastType === 'info'}
		>
			<span>{toastMessage}</span>
		</div>
	</div>
{/if}

<style>
	input:focus {
		outline: none;
		box-shadow: none;
	}
</style>
