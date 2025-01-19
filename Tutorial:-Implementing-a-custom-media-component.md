Let's create a custom component that displays one color at a time among a list of colors. We will add a button which when clicked will change the color being displayed.

As you take notes, stamps will appear describing the color being displayed. Clicking on one of these stamps will change the display to the color represented by the stamp that was clicked.

### Step 1: Create an empty media component
Navigate to `/src/components/MediaRenderer/media` and create a folder inside of which we will store all the code related to our media component. In this case we will create a folder called `BackgroundColor` and inside it, a file called `BackgroundColor.jsx`.

*All media components **must** implement `forwardRef` to work.*

```javascript
// BackgroundColor.js
import { forwardRef } from "react"

const BackgroundColor = forwardRef((props, ref) => {
	return null
}

export default BackgroundColor
```
### Step 2: Integrate your media component into the application
To render our newly created component in the app, we must define it in `/src/components/MediaRenderer/config.jsx`.

Create an object inside the `myMediaComponents` array that defines our component using the following properties.

```javascript
// config.js
import { Palette } from "lucide-react"

export const myMediaComponents = [
	{
		label: "Background Color",
		icon: <Palette size={16} />,
		type: "backgroundColor",
		path: "./BackgroundColor/BackgroundColor",
	},
]
```
 ***Note**: We use `lucide-react` for icons. Make sure to set the `size` property to `16`.*

Now you should be able to see our component's shortcut button in the navigation menu. Clicking it renders an empty left pane, as expected.

### Step 3: Implement functionality of our media component
We will define an array of 3 colors to choose from -- red, blue and green. Initially, the background color of the component will be set to the first color in the list i.e. red.

To allow the user to change colors, we implement a toolbar button which when clicked will pick the next available color in the array.

```javascript
// BackgroundColor.js
import { forwardRef, useState } from "react"
import { MediaToolbarButton } from '@/components/Button/Button'
import { Toolbar } from '../../components/Toolbar'
import { RefreshCw } from "lucide-react"

const BackgroundColor = forwardRef((props, ref) => {
  const colors = [
    { label: "red", value: "#D72638" },
    { label: "blue", value: "#2979FF" },
    { label: "green", value:"#4CAF50" },
  ]
  const [colorsIndex, setColorsIndex] = useState(0)

  return (
    <div className="flex flex-col h-full">
      <Toolbar className="flex justify-end">
        <MediaToolbarButton
          variant="ghost"
          title="Change background color"
          onClick={() => setColorsIndex(i => (i + 1) % colors.length)}
        >
          <RefreshCw />
        </MediaToolbarButton>
      </Toolbar>
      <div
        className="h-full"
        style={{ backgroundColor: `${colors[colorsIndex]?.value}` }}
      />
    </div>
  )
})

export default BackgrounColor
```
***Note**:  It is recommended to use`Toolbar` and `MediaToolbarButton` since they already conform to the design language of the app, however you are free to create your own components. We use ShadCN and TailwindCSS.*

Now, when creating a new project, the left pane renders the color red. We can click the toolbar button to switch colors.

### Step 4: Implement synchronization and save functionality
To enable synchronization with stamps, as well as saving/opening projects, we need to add a `useImperativeHandle` hook inside our component and override the following handles.

```javascript
// BackgroundColor.js
 useImperativeHandle(ref, () => {
    return {
      getState: (_) => {
      // returns the label and value of the color being displayed
        return {
          label: colors[colorsIndex].label,
          value: colors[colorsIndex].value,
        }
      },
      setState: stampValue => {
        // sets the background color to stampValue
        const index = colors.findIndex(item => item.value === stampValue)
        setColorsIndex(index)
      },
      getMetadata: () => {
        // return metadata with the src as the color being displayed
        return {
          ...props,
          src: JSON.stringify(colors[colorsIndex])
        }
      }
    }
  }, [colorsIndex])
```

***Note**: If the media to be saved is a simple string like a URL, it is best to overwrite the `src` property in the return value of `getMetadata()`. Otherwise, if the media is an actual buffer, such as audio or video, then we want to return the buffer from `getMedia()`. In any case, you may **only use one or the other techniques, but never both**.*

It is now possible to save a project, but we still need to handle the opening of a saved project.

Remember that the `props` object passed to the component contains metadata about the project. We can identify whether it is an existing project by checking that the `title` prop exists. If so, we can use a `useEffect` hook to set the initial background color to the value stored in the `src` prop.

```javascript
// BackgroundColor.js
useEffect(() => {
	if (props.title) {
		const savedColor = JSON.parse(props.src)
		const index = colors.findIndex(elem => elem.value === savedColor?.value)
		setColorsIndex(index)
	}
}, [props.title, props.src])
```