<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import EsriMap from '@arcgis/core/Map'
import MapView from '@arcgis/core/views/MapView'
import Extent from '@arcgis/core/geometry/Extent'
import Color from '@arcgis/core/Color'
import GeoJSONLayer from '@arcgis/core/layers/GeoJSONLayer'
import '@arcgis/core/assets/esri/themes/dark/main.css'

const mapContainer = ref<HTMLDivElement | null>(null)
let view: MapView | undefined
let bikeLayer: GeoJSONLayer | undefined

// values come from PortlandMaps data, converted to lat/long
const portlandExtent = new Extent({
   xmin: -122.84, // west
   ymin: 45.42, // south
   xmax: -122.46, // east
   ymax: 45.66, // north
   spatialReference: { wkid: 4326 },
})

// helper method to convert a hex code color into an ArcGIS Color
const withAlpha = (css: string, alpha: number) => {
   const c = new Color(css)
   c.a = alpha
   return c
}

onMounted(() => {
   if (!mapContainer.value) return

   // TODO: render the facilities - solid lines if active, dashed lines if planned

   // TODO: render the GeoJSON and create popups for each facility
   // high-crash intersections: https://www.portlandmaps.com/od/rest/services/COP_OpenData_Transportation/MapServer/1428/query?outFields=*&where=1%3D1&f=geojson
   // high-crash streets: https://www.portlandmaps.com/od/rest/services/COP_OpenData_Transportation/MapServer/1429/query?outFields=*&where=1%3D1&f=geojson
   // vehicle class counts: https://www.portlandmaps.com/od/rest/services/COP_OpenData_Transportation/MapServer/253/query?outFields=*&where=1%3D1&f=geojson

   const map = new EsriMap({
      basemap: 'streets-night-vector', // I found options here: https://gis.sanramon.ca.gov/arcgis_js_api/sdk/jsapi/esri.basemaps-amd.html !!
      layers: [], // TODO:: add layers
   })

   view = new MapView({
      container: mapContainer.value,
      map,
      center: [-122.65, 45.52],
      zoom: 14,
      extent: portlandExtent,
      constraints: {
         geometry: portlandExtent,
         minZoom: 11, // stops zooming out past the region
      },
   })

   view.ui.move('zoom', 'bottom-right')
})

// saves memory by ensuring view + layer get
// destroyed if it unmounts
onBeforeUnmount(() => {
   view?.destroy()
   view = undefined
   bikeLayer = undefined
})
</script>

<template>
   <div id="bike-map-wrapper">
      <div
         ref="mapContainer"
         class="bike-map"
         role="region"
         aria-label="Map of Portland bike facilities"
      ></div>
   </div>
</template>
