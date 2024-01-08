<script lang="ts">
  import { onMount } from 'svelte'
  import { act, zoom, type } from '$lib/stores'

  export let center, heading = 0, tilt, dir

  let node:HTMLElement, map

  onMount(() => {
    map = new google.maps.Map(node, { zoom:$zoom, center, mapTypeId:$type, rotateControl:false, disableDefaultUI:heading });
    map.setHeading(heading-0)

    google.maps.event.addListener(map, 'tilt_changed', () => tilt = map.getTilt())
    google.maps.event.addListener(map, 'dragend', () => {
      act.set(heading)
      center = map.getCenter()
    })
    google.maps.event.addListener(map, 'zoom_changed', () => {
      act.set(heading)
      zoom.set(map.getZoom())
      map.setHeading(heading-0)
    })
    google.maps.event.addListener(map, 'maptypeid_changed', () => {
      act.set(heading)
      type.set(map.getMapTypeId())
      map.setHeading(heading-0)
    })
  })

  $: if (map && center && $act !== heading) { // update other maps' positions when center changed
    map.setCenter(center)
  }

  zoom.subscribe(z => map && $act !== heading && map.setZoom(z))
  type.subscribe(t => map && $act !== heading && map.setMapTypeId(t))
</script>

<aside class={dir} bind:this={node}></aside>
<span class={dir}>{dir}</span>

<style>
  .n { grid-area: n }
  .e { grid-area: e }
  .w { grid-area: w }
  .s { grid-area: s }

  span {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 1.5em;
    height: 1.5em;
    font-weight: bold;
    color: yellow;
    background: #0008;
    outline: var(--gap) solid var(--bg);
    z-index: 1;
    text-transform: uppercase;
  }
  /* north-south-east-west markers */
  span.n { place-self: end right; }
  span.e { place-self: end left; }
  span.w { place-self: start right; }
  span.s { place-self: start left; }
</style>
