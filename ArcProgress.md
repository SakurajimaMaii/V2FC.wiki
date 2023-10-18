# ArcProgress

## Quick Start

https://github.com/SakurajimaMaii/V2FC/assets/46998172/4969075f-3f20-496a-a649-80f3572ecf5a

```kotlin
var sliderPosition by remember { mutableFloatStateOf(0f) }
Column {
    ArcProgress(
        radius = 100f.dp,
        width = 10f.dp,
        endPointRadius = 20f.dp,
        modifier = Modifier.padding(20f.dp).size(220.dp),
        currentProgress = sliderPosition
    )
    Slider(
        value = sliderPosition,
        onValueChange = { sliderPosition = it },
        modifier = Modifier.padding(horizontal = 20f.dp)
    )
}
```