To enable saving of new projects, we need to implement and expose the handles `getMetadata` and/or `getMedia` using React's `useImperativeHandle` hook inside our media component.

## getMetadata
This handle is called by the main application whenever the user tries to Save a new project. It expects an object containing metadata describing the current state of the media component.

**Parameters**

None

**Returns**

A metadata object describing the current state of the media component. This metadata object essentially has the same properties as the component's `props` object with some values, particularly `src` or `mimetype`, updated depending on the situations outlined below.

## getMedia
This handle is executed by the application upon saving a new project.

**Parameters**

None

**Returns**

The media content as an array buffer.


## Saving projects that do not require saving a media file
Some media components have their media already hosted on external websites e.g. Youtube, therefore saving the media is as simple as storing a url in the metadata's `src` property.

```javascript
const [videoUrl, setVideoUrl] = useState("")

useImperativeHandle(ref, () => {
	return {
		getMetadata: () => {
			return {
				...props, 		// copy the props object
				src: videoUrl,  // overwrite the src prop
			}
		},
	}
}, [videoUrl]) 				    // add to dependency array
```
## Saving projects that require saving a media file
For other media components such as Pdf Reader, we will have to save the pdf file since that is not externally sourced. There are 2 steps involved in saving a media file:
1. Implement and expose the `getMedia` handle.
2. Return the `mimetype` of the saved media in `getMetadata`

```javascript
const [pdfContent, setPdfContent] = useState(null)

useImperativeHandle(ref, () => {
	return {
		getMetadata: () => {
			return {
				...props,
				mimetype: "application/pdf",
			}
		},
		getMedia: () => {
			return pdfContent
		}
	},
}, [pdfContent])
```
