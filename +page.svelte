<script lang="ts">
	let showNonEmergencyPage = false;
	let currentPage = 'main'; // 'main', 'non-emergency', 'emergency-tools', 'companion-features', 'resources'
	let isTransitioning = false;
	let showWorkAloneModal = false;
	let selectedInterval = "15";
	let showEmergencyModal = false;
	let showBluelightModal = false;
	let showWorkAloneAccountModal = false;
	let showSuccessModal = false;
	let successMessage = "";
	let userLocation = null;

	function handleEmergencyCall() {
		showEmergencyModal = true;
	}

	function confirmEmergencyCall() {
		showEmergencyModal = false;
		
		// Check if device supports tel: links (mobile devices)
		if (typeof window !== 'undefined') {
			try {
				const link = document.createElement('a');
				link.href = 'tel:911';
				
				const isMobile = /Android|webOS|iPhone|iPad|iPod|BlackBerry|IEMobile|Opera Mini/i.test(navigator.userAgent);
				
				if (isMobile) {
					link.click();
				} else {
					successMessage = "Phone call initiated.\n\nIf your device supports calling, the call should start now.\nIf not, please dial 911 directly on your phone.";
					showSuccessModal = true;
					link.click();
				}
			} catch (error) {
				successMessage = "Unable to place call automatically.\n\nPlease dial 911 directly on your phone for emergency services.";
				showSuccessModal = true;
			}
		}
	}

	function cancelEmergencyCall() {
		showEmergencyModal = false;
	}

	function showNonEmergencyOptions() {
		showNonEmergencyPage = true;
		currentPage = 'non-emergency';
	}

	function goBack() {
		showNonEmergencyPage = false;
		currentPage = 'main';
	}

	function showEmergencyTools() {
		currentPage = 'emergency-tools';
	}

	function showCompanionFeatures() {
		currentPage = 'companion-features';
	}

	function showResources() {
		currentPage = 'resources';
	}

	function callCampusSafety() {
		const link = document.createElement('a');
		link.href = 'tel:705-673-6562';
		link.click();
	}

	function callSudburyPolice() {
		const link = document.createElement('a');
		link.href = 'tel:705-675-9171';
		link.click();
	}

	function handleMobileBluelight() {
		showBluelightModal = true;
	}

	function confirmMobileBluelight() {
		showBluelightModal = false;
		
		// Try to get location
		if (navigator.geolocation) {
			navigator.geolocation.getCurrentPosition(
				(position) => {
					const lat = position.coords.latitude;
					const lng = position.coords.longitude;
					userLocation = { lat, lng };
					console.log(`Location shared: ${lat}, ${lng}`);
					
					successMessage = `Location obtained:\nLatitude: ${lat.toFixed(6)}\nLongitude: ${lng.toFixed(6)}\n\nCalling Campus Security...`;
					showSuccessModal = true;
					
					// Make the call
					setTimeout(() => {
						const link = document.createElement('a');
						link.href = 'tel:705-673-6562';
						link.click();
					}, 1500);
				},
				(error) => {
					console.error('Location error:', error);
					successMessage = 'Unable to get location, but calling Campus Security anyway...';
					showSuccessModal = true;
					
					// Make the call even if location fails
					setTimeout(() => {
						const link = document.createElement('a');
						link.href = 'tel:705-673-6562';
						link.click();
					}, 1500);
				}
			);
		} else {
			successMessage = 'Geolocation is not supported by your device.\n\nCalling Campus Security...';
			showSuccessModal = true;
			
			// Make the call
			setTimeout(() => {
				const link = document.createElement('a');
				link.href = 'tel:705-673-6562';
				link.click();
			}, 1500);
		}
	}

	function cancelMobileBluelight() {
		showBluelightModal = false;
	}

	function handleWorkAlone() {
		showWorkAloneAccountModal = true;
	}

	function confirmWorkAloneAccount() {
		showWorkAloneAccountModal = false;
		showWorkAloneModal = true;
	}

	function cancelWorkAloneAccount() {
		showWorkAloneAccountModal = false;
	}

	function confirmWorkAlone() {
		const intervals: { [key: string]: string } = {
			"15": "15 minutes",
			"30": "30 minutes",
			"45": "45 minutes",
			"60": "1 hour",
			"120": "2 hours",
			"180": "3 hours"
		};

		successMessage = `Work Alone mode activated!\n\nCheck-in interval: ${intervals[selectedInterval]}\n\nYou will be prompted to check in every ${intervals[selectedInterval]}.`;
		showSuccessModal = true;
		
		// In a real app, this would start the check-in timer
		console.log(`Work Alone activated with ${intervals[selectedInterval]} interval`);
		
		showWorkAloneModal = false;
	}

	function cancelWorkAlone() {
		showWorkAloneModal = false;
	}

	function closeSuccessModal() {
		showSuccessModal = false;
		successMessage = "";
	}
</script>

<svelte:head>
    <title>SecureLU-UL</title>
</svelte:head>
<div class="app-container">
	<!-- Header with Logo -->
	<header class="university-header">
		<div class="header-content">
			<svg viewBox="0 0 420 78" fill="none" xmlns="http://www.w3.org/2000/svg" style="max-width: 320px;" aria-hidden="true">
				<path d="M89.45 5.934h6.53v19.04h7.969v4.769H89.45V5.933Zm32.506 19.993c0 1.423.162 2.861.162 3.96h-5.577c0-.791-.161-1.584-.161-2.537-1.746 2.069-3.185 2.86-5.415 2.86-3.185 0-5.415-2.214-5.415-5.705 0-3.96 3.022-6.03 9.245-6.03h1.601v-.468c0-1.115-.954-2.376-3.346-2.376-1.908 0-3.831.792-5.092 1.746l-.161-4.445c1.438-.469 3.669-1.116 6.691-1.116 6.369 0 7.484 3.023 7.484 6.66v7.451h-.016Zm-5.415-4.768h-.792c-2.715 0-4.623.792-4.623 3.023 0 1.584.792 2.214 2.069 2.214 2.861 0 3.185-2.86 3.185-4.607v-.63m25.328 5.721c0 1.277.162 2.538.162 3.023h-5.9c-.162-.792-.162-2.07-.162-3.023-.323.954-1.6 3.33-5.091 3.33-3.023 0-5.415-1.746-5.415-5.706V11.961h6.207v10.797c0 1.746.485 2.538 1.745 2.538 1.746 0 2.231-1.584 2.231-3.023V11.961h6.207v14.92h.016Zm3.507-9.844c0-2.537-.161-4.283-.161-5.237h5.899c.162.792.162 2.07.162 3.023.485-1.422 1.6-3.33 4.623-3.33.485 0 .63 0 .954.162v5.398c-.324-.161-1.116-.161-1.908-.161-2.069 0-3.346 1.746-3.346 4.122v8.89h-6.206v-12.85l-.017-.017Zm18.637 5.563c.162 2.86 2.231 3.814 4.462 3.814 1.745 0 3.669-.792 5.253-1.422l.161 4.283c-1.438.469-3.814.954-6.206.954-7.323 0-9.408-4.768-9.408-9.359 0-4.914 2.861-9.197 8.276-9.197 5.415 0 8.276 4.445 8.276 9.359v1.745l-10.83-.161.016-.016Zm5.254-3.33V18.8c0-2.376-.631-3.491-2.554-3.491-1.746 0-2.861 1.584-2.861 3.96h5.415Zm8.599-3.656c0-1.277-.162-2.861-.162-3.653h5.9c.161.791.161 2.068.161 3.022.324-.954 1.601-3.33 5.092-3.33 3.023 0 5.415 1.746 5.415 5.706v12.543h-6.207V19.104c0-1.746-.469-2.538-1.746-2.538-1.6 0-2.23 1.584-2.23 3.492V29.9h-6.207V15.613h-.016Zm18.475-3.653h3.022V8.146l6.207-1.908v5.706h3.508v4.122h-3.508v7.613c0 1.584.954 2.215 2.069 2.215.631 0 1.115-.162 1.439-.324l.161 4.122c-.792.162-2.23.469-4.138.469-3.345 0-5.738-1.908-5.738-5.237v-8.89h-3.022v-4.122.048Zm15.937-7.937h6.207v5.238h-6.207V4.023Zm0 7.937h6.207v17.925h-6.207V11.96Zm25.653 13.967c0 1.423.161 2.861.161 3.96h-5.576c0-.791-.162-1.584-.162-2.537-1.746 2.069-3.184 2.86-5.415 2.86-3.184 0-5.415-2.214-5.415-5.705 0-3.96 3.023-6.03 9.246-6.03h1.584v-.468c0-1.115-.954-2.376-3.346-2.376-1.907 0-3.831.792-5.091 1.746l-.162-4.445c1.438-.469 3.669-1.116 6.692-1.116 6.368 0 7.484 3.023 7.484 6.66v7.451Zm-5.415-4.768h-.792c-2.7 0-4.623.792-4.623 3.023 0 1.584.792 2.214 2.069 2.214 2.861 0 3.184-2.86 3.184-4.607v-.63m9.068-5.546c0-1.277-.161-2.861-.161-3.653h5.899c.162.791.162 2.068.162 3.022.323-.954 1.584-3.33 5.092-3.33 3.022 0 5.414 1.746 5.414 5.706v12.543h-6.368V19.104c0-1.746-.485-2.538-1.746-2.538-1.6 0-2.23 1.584-2.23 3.492V29.9h-6.207l.161-14.288h-.016Zm20.721-9.679h2.069v15.08c0 3.653.631 7.145 4.947 7.145 4.315 0 4.929-3.815 4.929-7.145V5.934h2.069v15.08c0 4.769-1.6 9.052-7.16 9.052-5.56 0-7.177-3.96-7.177-9.052V5.934m19.753 11.733c0-1.745-.162-3.653-.162-5.398h1.907c0 .792.162 1.277.162 2.537.469-.792 1.6-2.86 4.461-2.86 4.785 0 4.785 4.768 4.785 6.028v11.752h-2.069V17.974c0-1.276 0-4.121-3.346-4.121-2.393 0-3.977 2.214-3.977 5.075v10.797h-2.069V17.668M297.35 5.285h2.392v3.023h-2.392V5.285Zm.161 6.983h2.069v17.457h-2.069V12.268Zm4.929.002h2.069l4.138 15.242 4.462-15.242h1.907l-5.092 17.456h-2.392L302.44 12.27Zm16.568 9.375c0 6.514 4.138 6.514 4.93 6.514 1.116 0 2.716-.47 3.831-1.423l.162 2.215c-.792.468-2.069.953-4.138.953-6.854 0-6.854-7.306-6.854-9.052 0-6.514 3.346-9.051 6.207-9.051 5.092 0 5.577 5.399 5.577 9.682l-9.715.162Zm7.484-1.746c0-4.607-1.907-5.868-3.507-5.868-2.716 0-3.977 3.653-3.977 5.868h7.484Zm5.9-2.233c0-1.746-.162-3.653-.162-5.399h1.908c0 .954.161 2.07.161 2.861 1.277-2.538 2.716-3.023 4.623-3.023v2.07c-3.184 0-4.623 1.422-4.623 4.606v10.943h-2.069V17.666m17.038-3.005c-.954-.323-1.908-.792-3.023-.792-2.069 0-3.023 1.584-3.023 2.7 0 1.584.631 1.907 3.023 3.33 2.392 1.276 4.3 2.214 4.3 5.075 0 3.168-2.231 5.075-5.254 5.075-2.23 0-3.346-.469-4.461-.792l.323-2.214c.631.468 2.393 1.277 3.977 1.277 1.907 0 3.184-1.423 3.184-3.023 0-1.746-1.115-2.376-3.184-3.33-3.023-1.422-4.138-2.376-4.138-4.913 0-3.33 2.861-4.769 5.091-4.769 1.116 0 2.554.323 3.185.469v1.907Zm4.784-9.376h2.392v3.023h-2.392V5.285Zm.161 6.983h2.069v17.457h-2.069V12.268Zm9.877-4.12v4.122h3.507v1.908h-3.507v11.427c0 1.423.323 2.7 1.907 2.7.954 0 1.277-.162 1.6-.324v2.07c-.469.161-1.438.323-2.23.323-2.554 0-3.346-2.07-3.346-3.96V14.516h-2.554V12.61h2.554V8.795l2.069-.63v-.017Zm11.637 18.731 3.977-14.596h2.069l-5.738 20.786c-.631 2.376-1.277 4.284-3.977 4.284-.485 0-.792 0-1.277-.162l.162-2.069c.323.323.954.323 1.439.323.953 0 1.438-.953 1.745-2.069l.954-3.33-5.092-17.925h2.069l3.669 14.758ZM89.45 35.77h2.07v15.08c0 3.653.63 7.145 4.945 7.145 4.316 0 4.946-3.815 4.946-7.145V35.77h2.069v15.08c0 4.769-1.6 9.052-7.176 9.052-5.577 0-7.177-3.96-7.177-9.052l.323-15.08Zm19.445 11.737c0-1.746-.162-3.653-.162-5.399h1.908c0 .793.161 1.277.161 2.538.485-.792 1.601-2.86 4.462-2.86 4.784 0 4.784 4.767 4.784 6.028v11.751h-2.069v-11.75c0-1.278 0-4.122-3.346-4.122-2.392 0-3.976 2.214-3.976 5.075v10.797h-2.069l.323-12.058h-.016Zm15.921-12.382h2.393v3.023h-2.393v-3.023Zm.162 6.983h2.069v17.457h-2.069V42.108Zm4.93-.003h2.069l4.138 15.243h.162l4.299-15.242h1.908l-5.092 17.456H135l-5.092-17.456Zm16.569 9.375c0 6.515 4.138 6.515 4.946 6.515 1.115 0 2.861-.47 3.831-1.423l.161 2.214c-.792.47-2.069.954-4.138.954-6.853 0-6.853-7.306-6.853-9.052 0-6.514 3.346-9.051 6.207-9.051 5.091 0 5.576 5.398 5.576 9.682l-9.714.161h-.016Zm7.483-1.745c0-4.607-1.907-5.868-3.507-5.868-2.716 0-3.976 3.653-3.976 5.868h7.483Zm5.9-2.229c0-1.746-.162-3.653-.162-5.4h1.908c0 .955.161 2.07.161 2.862 1.277-2.538 2.716-3.023 4.623-3.023v2.07c-3.184 0-4.623 1.422-4.623 4.606v10.943h-2.069l.162-12.058Zm16.891-3.006c-.954-.324-1.907-.792-3.023-.792-2.069 0-3.022 1.584-3.022 2.86 0 1.585.63 1.908 3.022 3.33 2.393 1.277 4.3 2.215 4.3 5.076 0 3.168-2.231 5.075-5.253 5.075-2.231 0-3.346-.469-4.462-.792l.324-2.214c.63.468 2.392 1.277 3.976 1.277 1.907 0 3.184-1.423 3.184-3.023 0-1.746-1.115-2.376-3.184-3.33-3.023-1.422-4.138-2.376-4.138-4.913 0-3.33 2.861-4.769 5.092-4.769 1.115 0 2.554.323 3.184.469V44.5Zm4.784-9.375h2.392v3.023h-2.392v-3.023Zm.162 6.983h2.069v17.457h-2.069V42.108Zm9.876-4.124v4.122h3.508v1.907h-3.508v11.428c0 1.423.323 2.7 1.907 2.7.954 0 1.277-.162 1.601-.324v2.07c-.485.16-1.439.323-2.231.323-2.554 0-3.346-2.07-3.346-3.96V44.352h-2.554v-1.907h2.554v-3.492l2.069-.953v-.017Zm7.791 13.499c0 6.514 4.138 6.514 4.946 6.514 1.116 0 2.716-.469 3.831-1.423l.162 2.215c-.792.468-2.069.953-4.138.953-6.853 0-6.853-7.306-6.853-9.051 0-6.514 3.345-9.052 6.206-9.052 5.092 0 5.577 5.399 5.577 9.682l-9.715.162h-.016Zm7.646-1.746c0-4.607-1.908-5.867-3.508-5.867-2.715 0-3.976 3.653-3.976 5.867h7.484Zm-.485-15.08-3.346 4.913h-1.746l2.554-4.914h2.554-.016Zm6.061 1.113h6.53v19.04h7.969v4.769h-14.499v-23.81Zm32.506 19.833c0 1.423.161 2.861.161 3.96h-5.576c0-.792-.162-1.584-.162-2.537-1.745 2.069-3.184 2.86-5.415 2.86-3.184 0-5.414-2.214-5.414-5.705 0-3.96 3.022-6.03 9.245-6.03h1.6v-.468c0-1.115-.953-2.376-3.345-2.376-1.908 0-3.815.792-5.092 1.745l-.162-4.444c1.439-.47 3.669-1.116 6.692-1.116 6.369 0 7.484 3.023 7.484 6.66v7.451h-.016Zm-5.415-4.607h-.792c-2.716 0-4.623.792-4.623 3.023 0 1.584.792 2.215 2.069 2.215 2.861 0 3.184-2.861 3.184-4.607v-.63m25.328 5.723c0 1.277.162 2.538.162 3.023h-5.738c-.162-.792-.162-2.07-.162-3.023-.323.954-1.6 3.33-5.092 3.33-3.022 0-5.414-1.746-5.414-5.706V41.8h6.207v10.797c0 1.746.484 2.538 1.745 2.538 1.746 0 2.231-1.584 2.231-3.023V41.801h6.207l-.162 14.919h.016Zm3.508-9.844c0-2.537-.162-4.283-.162-5.237h5.9c.162.792.162 2.07.162 3.023.485-1.423 1.6-3.33 4.623-3.33.485 0 .63 0 .953.162v5.398c-.323-.161-1.115-.161-1.907-.161-2.069 0-3.346 1.745-3.346 4.121v8.89h-6.207v-12.85l-.016-.016Zm18.637 5.558c.161 2.861 2.23 3.815 4.461 3.815 1.746 0 3.669-.792 5.253-1.422l.162 4.283c-1.439.469-3.831.954-6.207.954-7.322 0-9.391-4.769-9.391-9.359 0-4.914 2.861-9.197 8.276-9.197 5.414 0 8.275 4.445 8.275 9.359v1.745l-10.829-.161v-.017Zm5.253-3.33v-.468c0-2.376-.631-3.491-2.554-3.491-1.746 0-2.861 1.584-2.861 4.121l5.415-.161Zm8.599-3.652c0-1.277-.161-2.86-.161-3.653h5.899c.162.792.162 2.07.162 3.023.323-.954 1.6-3.33 5.092-3.33 3.022 0 5.415 1.746 5.415 5.706v12.543h-6.207V48.944c0-1.746-.469-2.538-1.746-2.538-1.6 0-2.231 1.584-2.231 3.491v9.844h-6.206V45.452h-.017Zm18.492-3.652h3.023v-3.814l6.207-1.908v5.706h3.507v4.122h-3.507v7.613c0 1.584.953 2.214 2.069 2.214.63 0 1.115-.161 1.438-.323l.162 4.122c-.792.161-2.231.469-4.138.469-3.346 0-5.738-1.908-5.738-5.237v-8.89h-3.023v-4.122.048Zm16.083-7.937h6.207v5.076h-6.207v-5.076Zm0 7.937h6.207v17.925h-6.207V41.8Zm15.129 10.634c.161 2.861 2.23 3.815 4.461 3.815 1.746 0 3.669-.792 5.253-1.422l.162 4.283c-1.439.469-3.831.954-6.207.954-7.322 0-9.407-4.769-9.407-9.359 0-4.914 2.861-9.197 8.276-9.197 5.414 0 8.275 4.445 8.275 9.359v1.745l-10.829-.161.016-.017Zm5.253-3.33v-.468c0-2.376-.63-3.491-2.554-3.491-1.746 0-2.861 1.584-2.861 4.121l5.415-.161Zm8.616-3.652c0-1.277-.162-2.86-.162-3.653h5.9c.161.792.161 2.07.161 3.023.324-.954 1.601-3.33 5.092-3.33 3.023 0 5.415 1.746 5.415 5.706v12.543h-6.207V48.944c0-1.746-.485-2.538-1.746-2.538-1.6 0-2.23 1.584-2.23 3.491v9.844h-6.207V45.452h-.016Zm19.752 0c0-1.277-.162-2.86-.162-3.653h5.9c.161.792.161 2.07.161 3.023.324-.954 1.601-3.33 5.092-3.33 3.023 0 5.415 1.746 5.415 5.706v12.543h-6.207V48.944c0-1.746-.485-2.538-1.746-2.538-1.6 0-2.23 1.584-2.23 3.491v9.844h-6.207V45.452h-.016Zm25.005 6.982c.162 2.861 2.231 3.815 4.461 3.815 1.746 0 3.67-.792 5.254-1.422l.161 4.283c-1.438.469-3.814.954-6.207.954-7.322 0-9.391-4.769-9.391-9.359 0-4.914 2.861-9.197 8.292-9.197 5.431 0 8.276 4.445 8.276 9.359v1.745l-10.83-.161-.016-.017Zm5.253-3.33v-.468c0-2.376-.63-3.491-2.553-3.491-1.762 0-2.716 1.584-2.716 4.121l5.253-.161h.016Z" fill="currentColor"></path>
				<path d="M65.641 5.853S52.97 2.425 34.106 2.425 2.554 5.707 2.554 5.707s-.501 19.073.501 25.377c1.002 6.304 1.81 16.746 10.167 28.885C21.58 72.108 34.09 74.58 34.09 74.58s12.446-2.78 20.802-14.92c8.357-12.138 9.246-22.257 10.248-28.56 1.002-6.304.501-25.232.501-25.232v-.016Z" fill="#fff" stroke="#fff" stroke-width="3" stroke-miterlimit="10"></path>
				<path d="M34.009 51.48c-7.969 0-15.13 4.122-19.283 10.313 4.46 5.56 10.83 10.15 19.283 12.85 8.6-2.7 14.822-7.451 19.283-12.85C49.154 55.441 42.14 51.48 34.01 51.48Z" fill="#FFC325"></path>
				<path d="M34.008 2.602c-10.83 0-21.352 1.276-31.39 3.168v17.618c0 5.399.792 22.856 10.668 36.336 4.3-6.029 11.315-10.15 19.284-10.635.953-1.908 2.069-3.96 3.022-6.191-3.022-.792-3.022-3.815-1.277-5.706.954-.954 2.554-1.746 4.623-2.376.323-.954.63-2.069 1.115-3.023-1.745.47-3.345 1.116-4.46 1.746-3.023 1.422-1.6 4.768-5.416 4.283-3.83-.323-3.976-3.814-2.069-5.867 1.746-1.907 6.53-3.168 11.945-3.33-.791-1.115-.484-2.7.63-3.96.324-.469.955-.792 1.601-1.115 0-.323.162-.63.162-.954-.63.323-1.277.469-1.746.792-2.554 1.277-1.439 3.96-4.623 3.815-3.346-.323-3.346-3.33-1.745-5.076 1.438-1.422 4.784-2.537 8.76-2.86.324-2.215.485-4.446.485-6.66l.954-.323c.485 1.277.485 3.814.162 6.82 3.022-.16 6.368.324 9.084 1.116-2.861 0-6.53.792-9.392 1.746 0 .323 0 .468-.161.792 4.138-1.423 10.83-1.584 15.937 0-4.138.161-9.876 1.584-12.898 3.022-1.439.793-1.746 1.908-2.231 2.7 2.069.161 3.976.63 5.738 1.115-2.554 0-5.576.63-8.437 1.277-.324.954-.485 2.069-.792 3.168 4.622-.792 10.668-.63 15.452.792-4.784.162-11.622 1.907-14.968 3.653-2.069 1.115-2.069 2.861-3.022 3.815-.792 2.214-1.746 4.445-2.716 6.66 7.646.63 14.338 4.606 18.637 10.474 9.876-13.497 10.668-31.1 10.668-36.337V5.931c-10.037-2.069-20.544-3.33-31.535-3.33h-.049Zm8.923 9.197c-2.393 1.115-1.277 3.653-4.3 3.33-3.023-.324-3.023-3.023-1.6-4.607 2.392-2.538 11.315-3.653 17.683-1.584-3.83.161-9.084 1.584-11.783 2.86Z" fill="#003E7E"></path>
			</svg>
			<h2>SecurLU-UL</h2>
		</div>
	</header>

	{#if currentPage === 'main'}
	<!-- Main Content -->
	<div class="main-content">
		<!-- Emergency Tools Section -->
		<div class="service-card" on:click={showEmergencyTools} on:keydown={(e) => e.key === 'Enter' && showEmergencyTools()} role="button" tabindex="0">
			<div class="service-icon">
				<i class="fas fa-plus" aria-hidden="true"></i>
			</div>
			<div class="service-content">
				<h2>EMERGENCY TOOLS</h2>
				<p>Quick access to urgent help, alerts, and emergency contact support</p>
			</div>
		</div>

		<!-- Companion Features Section -->
		<div class="service-card" on:click={showCompanionFeatures} on:keydown={(e) => e.key === 'Enter' && showCompanionFeatures()} role="button" tabindex="0">
			<div class="service-icon">
				<i class="fas fa-handshake" aria-hidden="true"></i>
			</div>
			<div class="service-content">
				<h2>COMPANION FEATURES</h2>
				<p>Stay safe walking alone with our virtual tool or join with friends</p>
			</div>
		</div>

		<!-- Resources Section -->
		<div class="service-card" on:click={showResources} on:keydown={(e) => e.key === 'Enter' && showResources()} role="button" tabindex="0">
			<div class="service-icon">
				<i class="fas fa-star" aria-hidden="true"></i>
			</div>
			<div class="service-content">
				<h2>RESOURCES</h2>
				<p>Helpful safety information, tools and campus support at your fingertips</p>
			</div>
		</div>
	</div>

	{:else if currentPage === 'non-emergency'}
	<!-- Non-Emergency Options Page -->
	<div class="main-content">
		<div class="non-emergency-header">
			<button class="back-btn" on:click={goBack}>
				<i class="fas fa-arrow-left"></i>
				Back
			</button>
			<h2>Non-Emergency Services</h2>
		</div>
		
		<div class="contact-options">
			<button class="contact-card" on:click={callCampusSafety}>
				<div class="contact-icon">
					<i class="fas fa-shield-alt"></i>
				</div>
				<div class="contact-info">
					<h3>Campus Safety</h3>
					<p class="contact-number">705-673-6562</p>
					<p class="contact-desc">For non-emergency campus security matters</p>
				</div>
			</button>

			<button class="contact-card" on:click={callSudburyPolice}>
				<div class="contact-icon">
					<i class="fas fa-badge"></i>
				</div>
				<div class="contact-info">
					<h3>Sudbury Police (Non-Emergency)</h3>
					<p class="contact-number">705-675-9171</p>
					<p class="contact-desc">For non-urgent police assistance</p>
				</div>
			</button>
		</div>
	</div>

	{:else if currentPage === 'emergency-tools'}
	<!-- Emergency Tools Page -->
	<div class="main-content">
		<div class="subpage-header">
			<button class="back-btn" on:click={goBack}>
				<i class="fas fa-arrow-left"></i>
				Back
			</button>
			<h2>Emergency Tools</h2>
		</div>
		
		<div class="subpage-options">
			<button class="subpage-card" on:click={handleMobileBluelight}>
				<div class="subpage-icon">
					<i class="fas fa-lightbulb"></i>
				</div>
				<div class="subpage-content">
					<h3>Mobile Bluelight</h3>
					<p>Simultainiously send your location and call campus safety.</p>
				</div>
			</button>


			<button class="subpage-card">
				<div class="subpage-icon">
					<i class="fas fa-list"></i>
				</div>
				<div class="subpage-content">
					<h3>Emergency Plans</h3>
					<p>Fast access to detailed instructions to help in an emergency.</p>
				</div>
			</button>
		</div>
	</div>

	{:else if currentPage === 'companion-features'}
	<!-- Companion Features Page -->
	<div class="main-content">
		<div class="subpage-header">
			<button class="back-btn" on:click={goBack}>
				<i class="fas fa-arrow-left"></i>
				Back
			</button>
			<h2>Companion Features</h2>
		</div>
		
		<div class="subpage-options">
			<button class="subpage-card">
				<div class="subpage-icon">
					<i class="fas fa-map-marker-alt"></i>
				</div>
				<div class="subpage-content">
					<h3>Friend Walk</h3>
					<p>Virtual companion for walking alone safely</p>
				</div>
			</button>

			<button class="subpage-card">
				<div class="subpage-icon">
					<i class="fas fa-compass"></i>
				</div>
				<div class="subpage-content">
					<h3>Virtual Walkhome</h3>
					<p>Coordinate safe walking with friends</p>
				</div>
			</button>

			<button class="subpage-card" on:click={handleWorkAlone}>
				<div class="subpage-icon">
					<i class="fas fa-star"></i>
				</div>
				<div class="subpage-content">
					<h3>Work Alone</h3>
					<p>Set automatic safety check-ins</p>
				</div>
			</button>
		</div>
	</div>

	{:else if currentPage === 'resources'}
	<!-- Resources Page -->
	<div class="main-content">
		<div class="subpage-header">
			<button class="back-btn" on:click={goBack}>
				<i class="fas fa-arrow-left"></i>
				Back
			</button>
			<h2>Resources</h2>
		</div>
		
		<div class="subpage-options">
			<button class="subpage-card">
				<div class="subpage-icon">
					<i class="fas fa-toolbox"></i>
				</div>
				<div class="subpage-content">
					<h3>Safety Toolbox</h3>
					<p>A set of tools that  can be used to enhance your safety.</p>
				</div>
			</button>

			<button class="subpage-card">
				<div class="subpage-icon">
					<i class="fas fa-life-ring"></i>
				</div>
				<div class="subpage-content">
					<h3>Support Resources</h3>
					<p>Common support resources to help students enjoy a successful experience.</p>
				</div>
			</button>
		</div>
	</div>
	{/if}

	<!-- Bottom Navigation - Persistent across all pages -->
	<div class="bottom-nav">
		<div class="bottom-nav-content">
			<div class="nav-buttons">
				<button class="nav-btn emergency" on:click={handleEmergencyCall}>CALL 911</button>
				<button class="nav-btn non-emergency" on:click={showNonEmergencyOptions}>NON-EMERGENCIES</button>
			</div>
			
			<div class="preferences-section">
				<div class="preferences-icon">
					<i class="fas fa-sliders-h" aria-hidden="true"></i>
				</div>
				<h3>ABOUT / PREFERENCES</h3>
			</div>
		</div>
	</div>
</div>

<!-- Emergency Call Modal -->
{#if showEmergencyModal}
<div class="modal-overlay" role="dialog" aria-modal="true" on:click={cancelEmergencyCall} on:keydown={(e) => e.key === 'Escape' && cancelEmergencyCall()}>
	<div class="modal-content" on:click|stopPropagation on:keydown={() => {}}>
		<div class="modal-icon emergency">
			<i class="fas fa-exclamation-triangle"></i>
		</div>
		<h2>Call 911</h2>
		<p>Are you sure you want to call emergency services?</p>
		<p class="modal-warning">This should only be used for real emergencies.</p>

		<div class="modal-buttons">
			<button class="modal-btn cancel" on:click={cancelEmergencyCall}>Cancel</button>
			<button class="modal-btn confirm emergency-btn" on:click={confirmEmergencyCall}>Call 911 Now</button>
		</div>
	</div>
</div>
{/if}

<!-- Mobile Bluelight Modal -->
{#if showBluelightModal}
<div class="modal-overlay" role="dialog" aria-modal="true" on:click={cancelMobileBluelight} on:keydown={(e) => e.key === 'Escape' && cancelMobileBluelight()}>
	<div class="modal-content" on:click|stopPropagation on:keydown={() => {}}>
		<div class="modal-icon bluelight">
			<i class="fas fa-lightbulb"></i>
		</div>
		<h2>Mobile Bluelight</h2>
		<p>Would you like to share your location with and call campus security?</p>
		<div class="modal-info">
			<p><strong>This will:</strong></p>
			<ul>
				<li>Attempt to get your current location</li>
				<li>Call Campus Security at 705-673-6562</li>
			</ul>
		</div>

		<div class="modal-buttons">
			<button class="modal-btn cancel" on:click={cancelMobileBluelight}>Cancel</button>
			<button class="modal-btn confirm" on:click={confirmMobileBluelight}>Activate Bluelight</button>
		</div>
	</div>
</div>
{/if}

<!-- Work Alone Account Modal -->
{#if showWorkAloneAccountModal}
<div class="modal-overlay" role="dialog" aria-modal="true" on:click={cancelWorkAloneAccount} on:keydown={(e) => e.key === 'Escape' && cancelWorkAloneAccount()}>
	<div class="modal-content" on:click|stopPropagation on:keydown={() => {}}>
		<div class="modal-icon account">
			<i class="fas fa-user"></i>
		</div>
		<h2>Work Alone</h2>
		<p><strong>Currently logged in as:</strong></p>
		<p class="account-email">bcotesta@laurentian.ca</p>
		<p>Click Continue to proceed or Switch Accounts to use a different account.</p>

		<div class="modal-buttons">
			<button class="modal-btn cancel" on:click={cancelWorkAloneAccount}>Switch Accounts</button>
			<button class="modal-btn confirm" on:click={confirmWorkAloneAccount}>Continue</button>
		</div>
	</div>
</div>
{/if}

<!-- Work Alone Interval Modal -->
{#if showWorkAloneModal}
<div class="modal-overlay" role="dialog" aria-modal="true" on:click={cancelWorkAlone} on:keydown={(e) => e.key === 'Escape' && cancelWorkAlone()}>
	<div class="modal-content" on:click|stopPropagation on:keydown={() => {}}>
		<div class="modal-icon interval">
			<i class="fas fa-clock"></i>
		</div>
		<h2>Check-in Interval</h2>
		<p>Select how often you want to be prompted for a safety check-in:</p>
		
		<div class="form-group">
			<label for="interval-select">Check-in Interval:</label>
			<select id="interval-select" bind:value={selectedInterval}>
				<option value="15">15 minutes</option>
				<option value="30">30 minutes</option>
				<option value="45">45 minutes</option>
				<option value="60">1 hour</option>
				<option value="120">2 hours</option>
				<option value="180">3 hours</option>
			</select>
		</div>

		<div class="modal-buttons">
			<button class="modal-btn cancel" on:click={cancelWorkAlone}>Cancel</button>
			<button class="modal-btn confirm" on:click={confirmWorkAlone}>Start Work Alone</button>
		</div>
	</div>
</div>
{/if}

<!-- Success/Info Modal -->
{#if showSuccessModal}
<div class="modal-overlay" role="dialog" aria-modal="true" on:click={closeSuccessModal} on:keydown={(e) => e.key === 'Escape' && closeSuccessModal()}>
	<div class="modal-content" on:click|stopPropagation on:keydown={() => {}}>
		<div class="modal-icon success">
			<i class="fas fa-check-circle"></i>
		</div>
		<h2>Success</h2>
		<p class="success-message">{successMessage}</p>

		<div class="modal-buttons">
			<button class="modal-btn confirm full-width" on:click={closeSuccessModal}>OK</button>
		</div>
	</div>
</div>
{/if}

<style>
    :global(body) {
        background: #003E7E;
        color: #ffffff;
        font-family: 'Asap Condensed', Arial, sans-serif;
        line-height: 1.4;
        margin: 0;
        padding: 0;
    }

    .app-container {
        min-height: 100vh;
        background: #003E7E;
        display: flex;
        flex-direction: column;
        padding-bottom: 200px;
    }

    /* Header Styles */
    .university-header {
        text-align: center;
        padding: 1.5rem 1rem;
        background-color: #003E7E;
        border-bottom: 2px solid #ffffff;
    }

    .header-content {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0.5rem;
    }

    .header-content h2 {
        font-size: 1.8rem;
        font-weight: 700;
        margin: 0;
        color: #ffffff;
        font-family: 'Asap Condensed', Arial, sans-serif;
        letter-spacing: 0.5px;
    }

    /* Main Content */
    .main-content {
        flex: 1;
        padding: 2rem 1rem;
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
        max-width: 500px;
        margin: 0 auto;
        width: 100%;
        animation: fadeIn 0.2s ease-out;
    }

    @keyframes fadeIn {
        from {
            opacity: 0;
        }
        to {
            opacity: 1;
        }
    }

    /* Service Card Styles */
    .service-card {
        display: flex;
        align-items: center;
        background: transparent;
        border: 2px solid #ffffff;
        border-radius: 12px;
        padding: 1.2rem 1.5rem;
        gap: 1.5rem;
        transition: all 0.3s ease;
        cursor: pointer;
    }

    .service-card:hover {
        background: rgba(255, 255, 255, 0.1);
        transform: translateY(-2px);
    }

    .service-icon {
        width: 60px;
        height: 60px;
        background: #ffffff;
        border-radius: 8px;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
    }

    .service-icon i {
        font-size: 24px;
        color: #003E7E;
    }

    .service-content h2 {
        font-size: 1.4rem;
        font-weight: 700;
        margin: 0 0 0.5rem 0;
        color: #ffffff;
        font-family: 'Asap Condensed', Arial, sans-serif;
    }

    .service-content p {
        font-size: 0.9rem;
        font-weight: 400;
        margin: 0;
        color: #ffffff;
        opacity: 0.9;
        line-height: 1.3;
    }

    /* Bottom Navigation */
    .bottom-nav {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        background: #003E7E;
        border-top: 2px solid #ffffff;
        padding: 1.5rem 1rem;
        z-index: 999;
        box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.3);
    }

    .bottom-nav-content {
        max-width: 500px;
        margin: 0 auto;
        width: 100%;
    }

    .nav-buttons {
        display: flex;
        gap: 1rem;
        margin-bottom: 1rem;
    }

    .nav-btn {
        flex: 1;
        padding: 0.55rem 1rem;
        border: none;
        border-radius: 8px;
        font-family: 'Asap Condensed', Arial, sans-serif;
        font-weight: 700;
        font-size: 0.9rem;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    .nav-btn.emergency {
        background: #ffffff;
        color: #003E7E;
    }

    .nav-btn.non-emergency {
        background: transparent;
        color: #ffffff;
        border: 2px solid #ffffff;
    }

    .nav-btn:hover {
        transform: translateY(-1px);
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    }

    .preferences-section {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 0.8rem;
        padding: 1rem;
        background: rgb(255, 255, 255);
        border-radius: 8px;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    .preferences-section:hover {
        background: rgb(255, 255, 255);
    }

    .preferences-icon {
        width: 24px;
        height: 24px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .preferences-icon i {
        font-size: 16px;
        color: #003E7E;
    }

    .preferences-section h3 {
        font-size: 1rem;
        font-weight: 600;
        margin: 0;
        color: #003E7E;
        font-family: 'Asap Condensed', Arial, sans-serif;
    }

    /* Non-Emergency Page Styles */
    .non-emergency-header {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        margin-bottom: 1rem;
    }

    .back-btn {
        align-self: flex-start;
        background: transparent;
        border: 1px solid #ffffff;
        color: #ffffff;
        padding: 0.75rem 1rem;
        border-radius: 8px;
        font-family: 'Asap Condensed', Arial, sans-serif;
        font-size: 1rem;
        cursor: pointer;
        display: flex;
        align-items: center;
        gap: 0.5rem;
        transition: all 0.3s ease;
    }

    .back-btn:hover {
        background: rgba(255, 255, 255, 0.1);
    }

    .non-emergency-header h2 {
        font-size: 1.8rem;
        font-weight: 700;
        margin: 0;
        color: #ffffff;
        text-align: center;
    }

    .contact-options {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .contact-card {
        display: flex;
        align-items: center;
        background: transparent;
        border: 2px solid #ffffff;
        border-radius: 12px;
        padding: 1.5rem;
        gap: 1.5rem;
        transition: all 0.3s ease;
        cursor: pointer;
        text-align: left;
    }

    .contact-card:hover {
        background: rgba(255, 255, 255, 0.1);
        transform: translateY(-2px);
    }

    .contact-icon {
        width: 60px;
        height: 60px;
        background: transparent;
        border: 2px solid #ffffff;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
    }

    .contact-icon i {
        font-size: 24px;
        color: #ffffff;
    }

    .contact-info h3 {
        font-size: 1.2rem;
        font-weight: 700;
        margin: 0 0 0.25rem 0;
        color: #ffffff;
    }

    .contact-number {
        font-size: 1.1rem;
        font-weight: 600;
        color: #FFC325;
        margin: 0 0 0.5rem 0;
        font-family: 'Courier New', monospace;
    }

    .contact-desc {
        font-size: 0.9rem;
        color: rgba(255, 255, 255, 0.8);
        margin: 0;
        line-height: 1.3;
    }

    /* Subpage Styles */
    .subpage-header {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
        margin-bottom: 1rem;
    }

    .subpage-header h2 {
        font-size: 1.8rem;
        font-weight: 700;
        margin: 0;
        color: #ffffff;
        text-align: center;
    }

    .subpage-options {
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    .subpage-card {
        display: flex;
        align-items: center;
        background: transparent;
        border: 2px solid #ffffff;
        border-radius: 12px;
        padding: 1.5rem;
        gap: 1.5rem;
        transition: all 0.3s ease;
        cursor: pointer;
        text-align: left;
    }

    .subpage-card:hover {
        background: rgba(255, 255, 255, 0.1);
        transform: translateY(-2px);
    }

    .subpage-icon {
        width: 60px;
        height: 60px;
        background: transparent;
        border: 2px solid #FFC325;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
    }

    .subpage-icon i {
        font-size: 24px;
        color: #FFC325;
    }

    .subpage-content h3 {
        font-size: 1.2rem;
        font-weight: 700;
        margin: 0 0 0.25rem 0;
        color: #ffffff;
    }

    .subpage-content p {
        font-size: 0.9rem;
        color: rgba(255, 255, 255, 0.8);
        margin: 0;
        line-height: 1.3;
    }

    /* Responsive Design */
    @media (max-width: 480px) {
        .university-header {
            padding: 1rem;
        }

        .university-header svg {
            max-width: 280px;
        }

        .main-content {
            padding: 1rem 0.75rem;
            gap: 1rem;
        }

        .service-card {
            padding: 0.75rem 1rem;
            gap: 1rem;
        }

        .service-icon {
            width: 50px;
            height: 50px;
        }

        .service-icon i {
            font-size: 20px;
        }

        .service-content h2 {
            font-size: 1.2rem;
        }

        .service-content p {
            font-size: 0.85rem;
        }

        .nav-buttons {
            flex-direction: column;
            gap: 0.75rem;
        }

        .contact-card {
            padding: 1.2rem;
            gap: 1rem;
        }

        .contact-icon {
            width: 50px;
            height: 50px;
        }

        .contact-icon i {
            font-size: 20px;
        }

        .contact-info h3 {
            font-size: 1.1rem;
        }

        .contact-number {
            font-size: 1rem;
        }

        .contact-desc {
            font-size: 0.85rem;
        }

        .subpage-card {
            padding: 1.2rem;
            gap: 1rem;
        }

        .subpage-icon {
            width: 50px;
            height: 50px;
        }

        .subpage-icon i {
            font-size: 20px;
        }

        .subpage-content h3 {
            font-size: 1.1rem;
        }

        .subpage-content p {
            font-size: 0.85rem;
        }
    }

    /* Modal Styles */
    .modal-overlay {
        position: fixed;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(0, 0, 0, 0.7);
        display: flex;
        align-items: center;
        justify-content: center;
        z-index: 1000;
        padding: 1rem;
    }

    .modal-content {
        background: #ffffff;
        border-radius: 12px;
        padding: 2rem;
        max-width: 400px;
        width: 100%;
        box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        animation: modalFadeIn 0.2s ease-out;
    }

    @keyframes modalFadeIn {
        from {
            opacity: 0;
            transform: scale(0.95);
        }
        to {
            opacity: 1;
            transform: scale(1);
        }
    }

    .modal-content h2 {
        color: #003E7E;
        font-size: 1.5rem;
        margin: 0 0 1rem 0;
        font-weight: 700;
    }

    .modal-content p {
        color: #333;
        font-size: 1rem;
        margin: 0 0 1rem 0;
        line-height: 1.4;
    }

    .modal-icon {
        width: 64px;
        height: 64px;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        margin: 0 auto 1.5rem auto;
    }

    .modal-icon i {
        font-size: 28px;
    }

    .modal-icon.emergency {
        background: #ff4444;
        color: #ffffff;
    }

    .modal-icon.bluelight {
        background: #FFC325;
        color: #003E7E;
    }

    .modal-icon.account {
        background: #003E7E;
        color: #ffffff;
    }

    .modal-icon.interval {
        background: #003E7E;
        color: #FFC325;
    }

    .modal-icon.success {
        background: #28a745;
        color: #ffffff;
    }

    .modal-warning {
        color: #ff4444;
        font-weight: 600;
        font-size: 0.95rem;
    }

    .modal-info {
        background: #f0f7ff;
        border-left: 4px solid #003E7E;
        padding: 1rem;
        margin: 1rem 0;
        border-radius: 4px;
    }

    .modal-info p {
        margin: 0 0 0.5rem 0;
        color: #003E7E;
        font-weight: 600;
    }

    .modal-info ul {
        margin: 0;
        padding-left: 1.5rem;
        color: #333;
    }

    .modal-info li {
        margin: 0.25rem 0;
    }

    .account-email {
        background: #f0f7ff;
        padding: 0.75rem;
        border-radius: 6px;
        font-family: 'Courier New', monospace;
        color: #003E7E;
        font-weight: 600;
        text-align: center;
        margin: 1rem 0;
    }

    .success-message {
        white-space: pre-line;
        text-align: center;
    }

    .form-group {
        margin-bottom: 1.5rem;
    }

    .form-group label {
        display: block;
        color: #003E7E;
        font-size: 1rem;
        font-weight: 600;
        margin-bottom: 0.5rem;
    }

    .form-group select {
        width: 100%;
        padding: 0.75rem;
        font-size: 1rem;
        font-family: 'Asap Condensed', Arial, sans-serif;
        border: 2px solid #003E7E;
        border-radius: 8px;
        background: #ffffff;
        color: #003E7E;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    .form-group select:focus {
        outline: none;
        border-color: #FFC325;
        box-shadow: 0 0 0 3px rgba(255, 195, 37, 0.2);
    }

    .modal-buttons {
        display: flex;
        gap: 1rem;
        margin-top: 1.5rem;
    }

    .modal-btn {
        flex: 1;
        padding: 0.875rem;
        border: none;
        border-radius: 8px;
        font-family: 'Asap Condensed', Arial, sans-serif;
        font-size: 1rem;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    .modal-btn.cancel {
        background: transparent;
        color: #003E7E;
        border: 2px solid #003E7E;
    }

    .modal-btn.cancel:hover {
        background: rgba(0, 62, 126, 0.1);
    }

    .modal-btn.confirm {
        background: #003E7E;
        color: #ffffff;
    }

    .modal-btn.confirm:hover {
        background: #002850;
        transform: translateY(-1px);
        box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
    }

    .modal-btn.emergency-btn {
        background: #ff4444;
    }

    .modal-btn.emergency-btn:hover {
        background: #cc0000;
    }

    .modal-btn.full-width {
        flex: none;
        width: 100%;
    }

    @media (max-width: 480px) {
        .modal-content {
            padding: 1.5rem;
        }

        .modal-content h2 {
            font-size: 1.3rem;
        }

        .modal-content p {
            font-size: 0.9rem;
        }

        .modal-buttons {
            flex-direction: column;
        }

        .app-container {
            padding-bottom: 220px; /* More space needed on mobile */
        }

        .bottom-nav {
            padding: 1rem 0.75rem;
        }
    }
</style>
