Media components are located in `/src/components/MediaRenderer/media/`. All code pertaining to any particular media component should be enclosed in its own folder inside said directory. 

For example, all code relating to a Vimeo player component will be stored in `/src/components/MediaRenderer/media/VimeoPlayer/`.

## Template
A media component **must** be wrapped in a `forwardRef`.

For example, if we create a component file `src/components/MediaRenderer/media/VimeoPlayer/VimeoPlayer.jsx`, this is what it might look like.

```javascript
import  { forwardRef }  from  'react'

const VimeoPlayer = forwardRef((props, ref) => {
	return (
		// Your component's JSX 
	)
})

export default VimeoPlayer
```
The JSX returned from this file will be rendered in the left pane of the application.

## Metadata
When the media component is rendered, the `props` object will contain some metadata about the project context. The content of the metadata will vary depending on whether the user is either
1. creating a new project, or 
2. opening an already existing project.

We give you complete control over how to handle these scenarios. 

Below is a breakdown of the `props` object.

| Prop | Description | Type | Read only |
| ----- | -------------- | ------- | ------- |
| `type` | The unique ID of the media component. | `string` | Yes |
| `label` | The name of the media component as it appears to the user. | `string` | Yes |
| `title` | The title of the project being opened. If a new project is being created, this value is an empty string. | `string` | Yes |
| `src` | The source from which to obtain the media related to the project. For example, if a Youtube project is being opened, then `src` will be the link to a Youtube video. For new projects, this value is an empty string. | `string` | No |
| `mimetype` | The MIME of the media related the project. For example, when opening a PDF project, the `mimetype` will be `appliction/pdf`. For new projects, the value is an empty string. | `string` | No |

***Note**: A good way to differentiate between the two scenarios is by checking whether the `title` prop is empty.*
