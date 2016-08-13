### A quick primer on how to get and insert images using our Google Places integration:

Inserting an image to the DOM is a 2 step process:

- Get the photos for that place
- Draw the photo in the DOM

To get photos for a particular brunchtracker object:

Call the getPlacePhotos function with a 'pId' argument (pId is google's placeId). For example, to get photos for Pine State Biscuits:

`getPlacePhotos('ChIJ3SemR5OglVQRmltTtRdTi10');`

Once getPlacePhotos has been called, a property called 'imgs' will be appended to the correct brunchtracker object. To actually see the image we must insert it in the DOM. The parameters allow us to specify a target, a size, and a number of images. For example, to insert 3 small photos of Pine State Biscuits to the div with id='container_googlePhotos':

`drawPhotos(getTrackerObj('ChIJ3SemR5OglVQRmltTtRdTi10'), 'container_googlePhotos', 'sm', 3);`

The first argument above calls a function called 'getTrackerObj()' which returns a brunchtracker object by 'pId'. This function could be expanded in the future to allow for getting by name, or other such properties.
