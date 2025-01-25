When the user opens an existing project and your media component renders, you have to handle displaying the associated media for that project. 

There are two ways to do so as outlined below.

## Case 1: Using the `src` property
If your media component saves media by overwriting the `src` prop, then upon opening an existing project, you will have access to the media through `props.src`.

## Case 2: Using the `getProjectMedia` custom hook
If your media component uses `getMedia` upon saving to save the media file, then we provide a custom hook called `getProjectMedia` to retrieve the associated media file.

```javascript
const { data, fetchById, loading, error } = getProjectMedia()

useEffect(() => {
	if (props.title) {
		fetchById(props.title)
	}
}, [props.id, fetchById])
```
When the component mounts, the `useEffect` hook will run and the media will be stored in `data`. Use `loading` and `error` states as necessary. Then you can display the value stored in `data`.
