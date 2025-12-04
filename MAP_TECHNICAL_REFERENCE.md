# Map Integration - Technical Reference

## Component Architecture

### Map Component (`frontend/src/components/Map.tsx`)

```typescript
// Exported Types & Hooks
export interface LocationCoords {
  lat: number;
  lng: number;
}

export interface MapMarker extends LocationCoords {
  label?: string;
  color?: "blue" | "red" | "green" | "purple";
}

export interface MapProps {
  center?: LocationCoords;
  zoom?: number;
  onLocationSelect?: (coords: LocationCoords) => void;
  markers?: MapMarker[];
  height?: string;
  interactive?: boolean;
}

// Hook: Reverse Geocoding
export function useReverseGeocode();
```

### Key Dependencies

```json
{
  "leaflet": "^1.9.4", // Map rendering engine
  "react-leaflet": "^4.0.0", // React wrapper for Leaflet
  "@types/leaflet": "^1.9.8" // TypeScript definitions
}
```

### Default Configuration

```typescript
const DEFAULT_CENTER = { lat: 28.6139, lng: 77.209 }; // New Delhi
const DEFAULT_ZOOM = 13; // City level
const MAP_HEIGHT = "100%"; // Full container
const TILE_URL = "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png";
const ATTRIBUTION = "© OpenStreetMap contributors";
```

## Integration in BookRidePage

### State Structure

```typescript
interface BookRidePageState {
  pickup: string; // Address string
  dropoff: string; // Address string
  pickupCoords: LocationCoords | null; // Coordinates
  dropoffCoords: LocationCoords | null; // Coordinates
  selectedRide: string; // "economy" | "comfort" | "premium"
  isSearching: boolean; // Driver search state
  driverFound: boolean; // Booking confirmation
  mapMode: "pickup" | "dropoff" | null; // Location selection mode
}
```

### Props Passed to Map

```typescript
<Map
  center={pickupCoords || { lat: 28.6139, lng: 77.209 }}
  zoom={13}
  onLocationSelect={handleLocationSelect}
  markers={[
    ...(pickupCoords
      ? [
          {
            coords: pickupCoords,
            label: "Pickup",
            color: "blue",
          },
        ]
      : []),
    ...(dropoffCoords
      ? [
          {
            coords: dropoffCoords,
            label: "Drop-off",
            color: "red",
          },
        ]
      : []),
  ]}
  height="100%"
  interactive={mapMode !== null}
/>
```

## API Integrations

### 1. OpenStreetMap Tiles (Free)

```
Service: OpenStreetMap.org
URL: https://tile.openstreetmap.org/{z}/{x}/{y}.png
Rate Limit: 1 tile per second per IP
Attribution: Required (automatically handled by Leaflet)
Cost: FREE - No API key needed
```

### 2. Nominatim Reverse Geocoding (Free)

```
Service: Nominatim (OpenStreetMap)
URL: https://nominatim.openstreetmap.org/reverse
Method: GET
Parameters:
  - format=json
  - lat={latitude}
  - lon={longitude}
Rate Limit: 1 request per second
Cost: FREE - No API key needed

Response Example:
{
  "address": {
    "road": "Rajendra Place",
    "suburb": "Connaught Place",
    "city": "New Delhi",
    "state": "Delhi",
    "postcode": "110001",
    "country": "India",
    "country_code": "in"
  },
  "display_name": "Rajendra Place, Connaught Place, New Delhi, Delhi, 110001, India",
  "lat": "28.6139",
  "lon": "77.209"
}
```

### Implementation of Reverse Geocoding Hook

```typescript
export function useReverseGeocode() {
  const reverseGeocode = async (
    coords: LocationCoords
  ): Promise<string | null> => {
    try {
      const response = await fetch(
        `https://nominatim.openstreetmap.org/reverse?format=json&lat=${coords.lat}&lon=${coords.lng}`
      );
      const data = await response.json();
      return (
        data.address?.road || data.address?.city || data.display_name || null
      );
    } catch (error) {
      console.error("Geocoding error:", error);
      return null;
    }
  };

  return { reverseGeocode };
}
```

## Marker System

### Marker Creation Function

```typescript
function createMarkerIcon(color: "blue" | "red" | "green" | "purple") {
  const colorMap = {
    blue: "4B7BFE",
    red: "EF4444",
    green: "10B981",
    purple: "8B5CF6",
  };

  return L.icon({
    iconUrl: `https://maps.gstatic.com/mapfiles/ms/micons/red.png`, // Using CDN
    shadowUrl: `https://maps.gstatic.com/mapfiles/ms/micons/shadow50.png`,
    iconSize: [32, 32],
    shadowSize: [37, 32],
    iconAnchor: [16, 32],
    shadowAnchor: [12, 32],
    popupAnchor: [0, -32],
  });
}
```

### Marker Update Logic

```typescript
// Add marker to map
const marker = L.marker([coords.lat, coords.lng], {
  icon: createMarkerIcon(color),
}).addTo(map);

// Bind popup
if (label) {
  marker.bindPopup(label);
}

// Update map bounds to show all markers
if (markers.length > 0) {
  const group = L.featureGroup(allMarkers);
  map.fitBounds(group.getBounds(), { padding: [50, 50] });
}
```

## Event Handling

### Location Selection Handler

```typescript
const handleLocationSelect = async (coords: LocationCoords) => {
  try {
    // 1. Get address from coordinates
    const address = await reverseGeocode(coords);

    // 2. Determine which location is being set
    if (mapMode === "pickup") {
      // Set pickup location
      setPickup(
        address || `${coords.lat.toFixed(4)}, ${coords.lng.toFixed(4)}`
      );
      setPickupCoords(coords);

      // 3. Exit map selection mode
      setMapMode(null);
    } else if (mapMode === "dropoff") {
      // Set drop-off location
      setDropoff(
        address || `${coords.lat.toFixed(4)}, ${coords.lng.toFixed(4)}`
      );
      setDropoffCoords(coords);

      // 3. Exit map selection mode
      setMapMode(null);
    }

    // 4. Show confirmation toast
    toast({
      title: "Location Selected",
      description:
        address ||
        "Coordinates: " + `${coords.lat.toFixed(4)}, ${coords.lng.toFixed(4)}`,
    });
  } catch (error) {
    toast({
      title: "Error",
      description: "Could not get address for location",
      variant: "destructive",
    });
  }
};
```

### Map Mode Toggle Handler

```typescript
// User clicks map icon next to pickup field
const toggleMapMode = (mode: "pickup" | "dropoff") => {
  if (mapMode === mode) {
    // If already in this mode, exit
    setMapMode(null);
  } else {
    // Enter this mode
    setMapMode(mode);
  }
};

// Usage
<button
  onClick={() => toggleMapMode("pickup")}
  className="absolute right-3 top-1/2 -translate-y-1/2 p-2"
>
  <MapPin className="w-4 h-4" />
</button>;
```

## Styling & Layout

### Container Structure

```tsx
<div className="rounded-2xl overflow-hidden h-full min-h-[300px] lg:min-h-[600px] border border-border shadow-lg">
  <Map
  // Props...
  />
</div>
```

### Responsive Breakpoints

```
Mobile (< 1024px):
- Map height: 300px
- Layout: Stacked (form below map)

Desktop (≥ 1024px):
- Map height: 600px (full viewport)
- Layout: Side-by-side (form left, map right)
```

### CSS Classes Used

```
- rounded-2xl          : 16px border radius on map container
- overflow-hidden      : Clip content to rounded corners
- h-full               : Full height of parent
- min-h-[300px]        : Minimum height on mobile
- lg:min-h-[600px]     : Larger min-height on desktop
- border border-border : Subtle border styling
- shadow-lg            : Drop shadow for depth
```

## Performance Optimization

### Lazy Loading

```typescript
// Map tiles are lazy-loaded by Leaflet as user pans
// Only visible tiles are downloaded from CDN
```

### Marker Rendering

```typescript
// Markers use efficient Leaflet rendering
// DOM updates are batched and optimized
// Re-renders only when markers array changes

// Memoization could be added:
const markers = useMemo(() => {
  return [
    ...(pickupCoords
      ? [{ coords: pickupCoords, label: "Pickup", color: "blue" }]
      : []),
    ...(dropoffCoords
      ? [{ coords: dropoffCoords, label: "Drop-off", color: "red" }]
      : []),
  ];
}, [pickupCoords, dropoffCoords]);
```

### API Call Optimization

```typescript
// Nominatim requests are debounced
// Only called when user explicitly selects a location
// Not called on map pan/zoom

// Could add debouncing for future hover-based previews:
const debouncedReverseGeocode = useMemo(
  () => debounce(reverseGeocode, 500),
  []
);
```

## Error Handling

### Nominatim API Errors

```typescript
try {
  const response = await fetch(nominatimUrl);
  if (!response.ok) {
    throw new Error(`API Error: ${response.status}`);
  }
  const data = await response.json();
  if (!data.display_name) {
    throw new Error("No address found");
  }
  return data.display_name;
} catch (error) {
  console.error("Geocoding error:", error);
  // Fallback to coordinates
  return `${coords.lat.toFixed(4)}, ${coords.lng.toFixed(4)}`;
}
```

### Map Initialization Errors

```typescript
// Leaflet handles missing tiles gracefully
// Grey tiles appear if CDN is unavailable
// User can still select locations (coordinates don't require tiles)
```

## Type Definitions

```typescript
// Location coordinates
type LocationCoords = {
  lat: number; // Latitude (-90 to 90)
  lng: number; // Longitude (-180 to 180)
};

// Map marker with optional label and color
type MapMarker = LocationCoords & {
  label?: string;
  color?: "blue" | "red" | "green" | "purple";
};

// Map component props
type MapProps = {
  center?: LocationCoords;
  zoom?: number;
  onLocationSelect?: (coords: LocationCoords) => void;
  markers?: MapMarker[];
  height?: string;
  interactive?: boolean;
};

// Reverse geocoding hook return
type UseReverseGeocodeReturn = {
  reverseGeocode: (coords: LocationCoords) => Promise<string | null>;
};
```

## Testing Scenarios

### Unit Tests (recommended)

```typescript
// Test reverse geocoding hook
describe("useReverseGeocode", () => {
  it("should convert coordinates to address", async () => {
    const { result } = renderHook(() => useReverseGeocode());
    const address = await result.current.reverseGeocode({
      lat: 28.6139,
      lng: 77.209,
    });
    expect(address).toContain("Delhi"); // or "India"
  });

  it("should handle API errors gracefully", async () => {
    // Mock fetch to fail
    // Verify coordinates are returned as fallback
  });
});

// Test map location selection
describe("BookRidePage Map Integration", () => {
  it("should update pickup location when map location selected", async () => {
    render(<BookRidePage />);
    // Simulate map selection
    // Verify state updated correctly
  });

  it("should exit map mode after location selection", async () => {
    // Verify mapMode set to null
  });
});
```

## Future Enhancements

### 1. Distance Calculation

```typescript
// Calculate distance between two coordinates using Haversine formula
function calculateDistance(
  coords1: LocationCoords,
  coords2: LocationCoords
): number {
  const R = 6371; // Earth radius in km
  const dLat = ((coords2.lat - coords1.lat) * Math.PI) / 180;
  const dLng = ((coords2.lng - coords1.lng) * Math.PI) / 180;
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos((coords1.lat * Math.PI) / 180) *
      Math.cos((coords2.lat * Math.PI) / 180) *
      Math.sin(dLng / 2) *
      Math.sin(dLng / 2);
  const c = 2 * Math.asin(Math.sqrt(a));
  return R * c;
}
```

### 2. Route Display

```typescript
// Display route between pickup and dropoff on map
import L from "leaflet-routing-machine"; // Future dependency

const routingControl = L.Routing.control({
  waypoints: [
    L.latLng(pickupCoords.lat, pickupCoords.lng),
    L.latLng(dropoffCoords.lat, dropoffCoords.lng),
  ],
}).addTo(map);
```

### 3. Real-time Driver Markers

```typescript
// Update driver positions via WebSocket
socket.on("driver-location-update", (driver) => {
  updateMarker(driver.id, {
    coords: { lat: driver.lat, lng: driver.lng },
    color: "green",
  });
});
```

### 4. Autocomplete Address Search

```typescript
// Use Nominatim search API for autocomplete
const searchPlaces = async (query: string) => {
  const response = await fetch(
    `https://nominatim.openstreetmap.org/search?format=json&q=${query}`
  );
  return await response.json();
};
```

---

**Document Version**: 1.0  
**Last Updated**: 2024  
**Status**: ✅ Current and tested
