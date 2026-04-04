Part of researching Flaps meant I discovered quite a few useful tricks within shaders, some that revolutionize how they work.

# Communication
## GameTime
This is the primary trick that Flaps uses: encoding data into the `GameTime` uniform that all shaders can access from the server. I was aware that this has been used in some instances before, but Flaps is the first case to turn it into a proper library.

# State
Part of my work has been investigating implementing state into core shaders.

## Lightmap
The `lightmap.fsh` shader **does** allow for some level of state. Crucially, the Sampler2 buffer is not overrided each frame, so if you choose not to render part of it, you can keep data frame-by-frame. Unfortunately `lightmap.fsh` cannot read itself, meaning you can't write to the memory from the same place that you read it, which makes using this practically quite annoying and not really worth it. 

You can try alternating which row you write to and then reconstructing data in shaders that can read Sampler2, but that's hacky, breaks pretty easily especially when you're using GameTime for communication.

## Other

I'm working on some other things and have made a breakthrough allowing read-write state **in the same place** within core shaders. More soon 