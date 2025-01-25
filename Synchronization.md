Media components do not synchronize to notes by default. To add this functionality, we need to implement and expose two handles to the main application -- `getState` and `setState` using React's `useImperativehandle` hook. The main application will then call these exposed handles when synchronization actions are initiated by the user.

If you are familiar with object-oriented programming, then this concept is similar to overriding methods within an object to provide custom functionality.

Inside a media component, the hook should look something like this:
```javascript
useImperativeHandle(ref, () => {
	return {
		getState: (dateStampRequested) => {
			// return current state of the media
			return { label: "someLabel", value: someValue }
		},
		setState: (newState) => {
			// set the media to newState
		},
	}
}, [])
```

## getState()
This handle is executed when the user presses `<Enter>` within the text editor which means that a stamp is about to be inserted. This function should return the data to be held by the stamp.

**Parameters**

`dateStampRequested`:  A `Date` object that represents the date/time at which the user pressed `<Enter>`.

**Return value**

`{ label, value }`:  An object with two properties, `label` and `value` representing the state held by the stamp. 

- `value` is the precise state of the media component and can be of any type e.g. in the case of a Youtube Player component, the current playback time in milliseconds.
- `label` is the actual `string` representation of `value` that will be rendered inside the stamp e.g. the current playback time in milliseconds converted to `hh:mm` format.

## setState()
This handle is executed when the user clicks a stamp within the text editor. In principle, this function should change the state of the media component to match that of the stamp which was clicked.

**Parameters**

`newState`: This is the `value` property held by the stamp. 

**Return value**

None

