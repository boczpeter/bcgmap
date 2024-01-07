<script lang="ts">
  import { onMount } from 'svelte'
  import { PUBLIC_API_KEY } from '$env/static/public'

  let node:HTMLElement, map, marker, center, zoom = 18, tilt = 0, mapTypeId = 'hybrid', start = {lat: 47.6677, lng: 19.0759}

  onMount(() => {
    center = new google.maps.LatLng(start)
    map ||= new google.maps.Map(node, { zoom, center, mapTypeId });

    google.maps.event.addListener(map, 'center_changed', () => center = map.getCenter())
    google.maps.event.addListener(map, 'zoom_changed', () => zoom = map.getZoom())
    google.maps.event.addListener(map, 'tilt_changed', () => tilt = map.getTilt())
  });

</script>

<svelte:head>
  <script src="https://maps.googleapis.com/maps/api/js?key={PUBLIC_API_KEY}" referrerpolicy="no-referrer"></script>
</svelte:head>

<code>
{#if center}
  lat: {center.lat().toFixed(5)}
  lng: {center.lng().toFixed(5)}
  zoom: {zoom}
  tilt: {tilt}
{/if}
</code>

<main bind:this={node}></main>

<style>
  main {
    flex-grow: 1;
  }
  code {
    padding: 0.5em;
    text-align: center;
  }
</style>