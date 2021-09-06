This page shows examples built using polyred. See more in the [`examples` folder](https://github.com/changkun/polyred/tree/master/internal/examples).


## Hello world

The following code snippet shows a minimum example:

```go
package main

import (
	"poly.red/camera"
	"poly.red/gui"
	"poly.red/light"
	"poly.red/model"
	"poly.red/render"
	"poly.red/scene"
)

func main() {
	// Create a scene graph
	s := scene.NewScene()

	// Create and add a point light and a bunny to the scene graph
	s.Add(light.NewPoint(), model.StanfordBunny())

	// Create a camera for the rendering
	c := camera.NewPerspective()

	// Create a renderer and specify scene and camera
	r := render.NewRenderer(render.Scene(s), render.Camera(c))

	// Render and show the result in a window
	gui.Show(r.Render())
}
```



The above example should results in the following picture (not yet):

![](https://github.com/changkun/polyred/blob/master/internal/examples/teaser.png)
