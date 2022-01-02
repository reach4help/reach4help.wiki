Reversed engineered some of the logic (Ethan Jan 2,2022):

```
MapComponent (map.tsx)

attribute: data.markersData
componentDidMount - calls addInformationListener(informationUpdated)
addInformationList is called with informationUpdated - any changes to following vars causes informationUpdated which sets getInfo variables as follows:
loading: state.loadingOperations.size > 0,
markers: new Map([...state.data.initial.markers]),
includeHidden: state.includeHidden,
method: informationUpdated populates this.data.markers (which is Map([...state.data.initial.markers] ) from update (getInfo variables).markers.entries which is passed

map.tsx: 

updateMarkersVisibilityUsingFilter calls updateResultsBasedOnViewPort
MarkerComponent=> insertMapAndMarkersIntoHtml => updateResultsBasedOnViewport populates state.nextResults from data.markerData restricting to markers in view port

App.tsx => calls Results.tsx with results and nextResults destructured from this.state.  nextResults populated in map.tsx=>updateResultsBasedOnViewPort
