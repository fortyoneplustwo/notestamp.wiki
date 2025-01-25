Every new media component has to be declared in a configuration file. Its purpose is to make the application aware of the component's existence so that it can be rendered among the available project types to choose from.

### Path
 `src/components/MediaRenderer/config.jsx`

### Content
The configuration is defined as an array of objects called `myMediaComponents`. Each object within the array describes a media component's configuration using the following properties.

| Prop | Description | Type |
| ----- | ---------------| ------ | 
| `type` | A unique id. May not contain spaces. | `string` |
| `label` | The name of the service provided by the media component as it will appear to the user e.g. "Youtube Player", "Audio Player", etc. May contain spaces. | `string` |
| `icon` | The icon relating to the media component as it will appear to the user. | `ReactElement` |
| `path` | The path of the media component file relative to `/src/components/MediaRenderer/media`. | `string` |

***Note**: All properties are required.*

### Example
Say we have implemented a react component in `/src/components/MediaRenderer/media/VimeoPlayer/VimeoPlayer.jsx` to stream videos from Vimeo.
```javascript
import { Tv } from "lucide-react"

export const myMediaComponents = [
	{
		type: "vimeo",
		label: "Vimeo Player",
		path: "./VimeoPlayer/VimeoPlayer"
		icon: <Tv size={16} />,
	},
]
```