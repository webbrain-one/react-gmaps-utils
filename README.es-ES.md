

# react-gmaps-utils

[![npm package](https://img.shields.io/npm/v/react-gmaps-utils)](https://www.npmjs.com/package/react-gmaps-utils)
[![npm downloads](https://img.shields.io/npm/dt/react-gmaps-utils)](https://www.npmjs.com/package/react-gmaps-utils)
[![npm bundle size](https://img.shields.io/bundlephobia/min/react-gmaps-utils)](https://www.npmjs.com/package/react-gmaps-utils)

react-gmaps-utils es una biblioteca de React que proporciona componentes y hooks para integrar la funcionalidad de Google Maps en tus aplicaciones de React.

## Instalación

Puedes instalar react-gmaps-utils usando npm:

```bash
npm install react-gmaps-utils
npm install --save-dev @types/google.maps
```

## Uso

### GoogleMapsProvider

El componente `GoogleMapsProvider` se utiliza para cargar el script de Google Maps y proporcionar un contexto para que otros componentes accedan a la API de Google Maps.

```jsx
import { GoogleMapsProvider } from 'react-gmaps-utils'

function App() {
  return (
    <GoogleMapsProvider apiKey='YOUR_API_KEY'>
      {/* Componentes de tu aplicación */}
    </GoogleMapsProvider>
  )
}
```

### Map

El componente `Map` renderiza un mapa de Google y proporciona varias opciones para su personalización.

```jsx
import { Map } from 'react-gmaps-utils'

function MyMap() {
  return (
    <Map
      options={{
        center: { lat: 37.7749, lng: -122.4194 },
        zoom: 10
      }}
    >
      {/* Componentes secundarios opcionales */}
    </Map>
  )
}
```

### Marker

El componente `Marker` agrega un marcador al mapa en una posición especificada.

```jsx
import { Map } from 'react-gmaps-utils'

function MyMapWithMarker() {
  return (
    <Map
      options={{
        center: { lat: 37.7749, lng: -122.4194 },
        zoom: 10
      }}
    >
      <Map.Marker position={{ lat: 37.7749, lng: -122.4194 }} />
    </Map>
  )
}
```

### Autocomplete

El componente `Autocomplete` proporciona un campo de entrada con funcionalidad de autocompletado para lugares.

```jsx
import { Places, Autocomplete } from 'react-gmaps-utils'
import { useMemo, useRef, useState } from 'react'

function MyAutocomplete() {
  const [query, setQuery] = useState('')
  const autocompleteRef = useRef<{close: () => void}>(null)
  const placesService = useRef<google.maps.places.PlacesService | null>(null)
  const [placeId, setPlaceId] = useState<string | null>(null);
  return (
    <Places
      onLoaded={(places) => {
        placesService.current = places
      }}
    >
      <Autocomplete
        as={CustomInput}
        ref={autocompleteRef}
        value={query}
        onChange={(e: React.ChangeEvent<HTMLInputElement>) =>
          setQuery(e.target.value)
        }
        options={{ types: ['(cities)'] }}
        className='input'
        renderResult={(predictions) => {
          return (
            <div className='dropdown'>
              {predictions.map((prediction) => (
                <div
                  className='dropdown-item'
                  key={prediction.place_id}
                  onClick={() => {
                    setPlaceId(prediction.place_id)
                    autocompleteRef.current?.close()
                  }}
                >
                  <span>{prediction.description}</span>
                </div>
              ))}
            </div>
          )
        }}
      />
      <Places.FindPlaceByPlaceId placeId={placeId} onPlaceReceived={(place) => {console.log(place?.geometry?.location?.toJSON())}} />
    </Places>
  )
}
```

El componente también cuenta con `shouldFetch`, un valor booleano que puedes pasar para evitar que el autocompletado busque sugerencias. Un caso de uso de ejemplo podría ser si deseas que la consulta se realice únicamente tras una interacción del usuario.

### ReverseGeocodeByLocation

El componente `ReverseGeocodeByLocation` realiza geocodificación inversa basada en una ubicación especificada.

```jsx
import { ReverseGeocodeByLocation } from 'react-gmaps-utils'

function MyReverseGeocoder() {
  return (
    <ReverseGeocodeByLocation
      position={{ lat: 37.7749, lng: -122.4194 }}
      onAddressReceived={(result) => console.log(result)}
    />
  )
}
```

### MapEvent

El componente `MapEvent` escucha eventos en el mapa y ejecuta una función callback cuando se desencadena el evento.

```jsx
import { MapEvent } from 'react-gmaps-utils'

function MyMapEvent() {
  const handleMapClick = (map, event) => {
    console.log('Map clicked at:', event.latLng.lat(), event.latLng.lng())
  }

  return (
    <Map
      options={{
        center: { lat: 37.7749, lng: -122.4194 },
        zoom: 10
      }}
    >
      <Map.Event event='click' callback={handleMapClick} />
    </Map>
  )
}
```

## Hooks Personalizados

### useCurrentPosition

El hook `useCurrentPosition` obtiene la posición actual del usuario.

```jsx
import { useCurrentPosition } from 'react-gmaps-utils'

function MyComponent() {
  const { position, loading, error, getCurrentPosition, getIPBasedPosition } = useCurrentPosition({
    onInit: {
      getPosition: true,
      ipBased: true,
    }
  })

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <div>
      Latitude: {position?.lat}
      <br />
      Longitude: {position?.lng}
      <br />
      <button onClick={getCurrentPosition}>Get Exact Location</button>
    </div>
  )
}
```

## Nota

Esta biblioteca requiere una clave API de Google Maps. Asegúrate de reemplazar `"YOUR_API_KEY"` con tu clave API real en el componente `GoogleMapsProvider`.

## Licencia

MIT © [abdelrahman146](https://github.com/abdelrahman146)
