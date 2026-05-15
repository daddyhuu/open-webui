<script>
	import { onMount } from 'svelte';
	import { getSkills, uploadSkillFile, downloadSkillFile } from '$lib/apis/skills';
	import { toast } from 'svelte-sonner';
	import { createNewSkill, deleteSkill, updateSkill } from '$lib/apis/skills';

	let skills = [];
	let loading = true;
	let user = {
		role: 'admin'
	};

	let newSkill = {
		name: '',
		description: '',
		content: ''
	};

	let fileUpload;
	let selectedFile;

	onMount(async () => {
		try {
			skills = await getSkills(localStorage.token) || [];
			loading = false;
		} catch (error) {
			console.error('Error loading skills:', error);
			toast.error('Failed to load skills');
			loading = false;
		}
	});

	async function handleFileUpload() {
		if (!selectedFile) {
			toast.error('Please select a file');
			return;
		}

		const formData = new FormData();
		formData.append('file', selectedFile);
		formData.append('name', newSkill.name);
		formData.append('description', newSkill.description);

		try {
			const skill = await uploadSkillFile(localStorage.token, formData);
			if (skill) {
				skills = [...skills, skill];
				toast.success('Skill uploaded successfully');
				newSkill.name = '';
				newSkill.description = '';
				selectedFile = null;
				fileUpload.value = '';
			}
		} catch (error) {
			toast.error('Failed to upload skill: ' + error.message);
		}
	}

	function handleFileSelect(event) {
		selectedFile = event.target.files[0];
	}

	async function downloadSkill(skillId, skillName) {
		try {
			const blob = await downloadSkillFile(localStorage.token, skillId);
			const url = URL.createObjectURL(blob);
			const a = document.createElement('a');
			a.href = url;
			a.download = `${skillName}.json`;
			document.body.appendChild(a);
			a.click();
			document.body.removeChild(a);
			URL.revokeObjectURL(url);
		} catch (error) {
			toast.error('Failed to download skill: ' + error.message);
		}
	}

	async function deleteSkillHandler(skillId) {
		try {
			const result = await deleteSkill(localStorage.token, skillId);
			if (result) {
				skills = skills.filter(skill => skill.id !== skillId);
				toast.success('Skill deleted successfully');
			}
		} catch (error) {
			toast.error('Failed to delete skill: ' + error.message);
		}
	}</script>

<div class="p-6">
	<h1 class="text-2xl font-bold mb-4">Skills Marketplace</h1>
	
	{#if loading}
		<div>Loading skills...</div>
	{:else}
		<!-- Upload Form -->
		<div class="mb-8 p-4 border rounded-lg bg-gray-50 dark:bg-gray-800">
			<h2 class="text-xl font-semibold mb-4">Upload New Skill</h2>
			<div class="space-y-4">
				<input 
					bind:this={fileUpload}
					type="file" 
					accept=".json" 
					on:change={handleFileSelect}
					class="w-full p-2 border rounded"
				>
				<input 
					type="text" 
					bind:newSkill.name 
					placeholder="Skill Name" 
					class="w-full p-2 border rounded"
				>
				<textarea 
					bind:newSkill.description 
					placeholder="Skill Description" 
					class="w-full p-2 border rounded"
				/>
				<button 
					on:click={handleFileUpload}
					class="px-4 py-2 bg-blue-500 text-white rounded"
				>
					Upload Skill
				</button>
			</div>
		</div>

		<!-- Skills List -->
		<div class="mt-8">
			<h2 class="text-xl font-semibold mb-4">Available Skills</h2>
			{#each skills as skill}
				<div class="p-4 border-b">
					<div class="flex justify-between items-center">
						<div>
							<h3 class="font-medium">{skill.name}</h3>
							<p class="text-sm text-gray-600">{skill.description || 'No description'}</p>
						</div>
						<div class="flex space-x-2">
							<button 
								on:click={() => downloadSkill(skill.id, skill.name)}
								class="px-3 py-1 bg-blue-500 text-white rounded"
							>
								Download
							</button>
							<button 
								on:click={() => deleteSkillHandler(skill.id)}
								class="px-3 py-1 bg-red-500 text-white rounded"
							>
								Delete
							</button>
						</div>
					</div>
				</div>
			{/each}
		</div>
	</div>
{/if}
