# AvatarGroup

## Quick Start 

![8b4501c2e2200441cb959a9ced720176](https://github.com/SakurajimaMaii/V2FC/assets/46998172/e0c053b0-b645-4ebe-b20c-c9d587bed5b0)

```kotlin
AvatarGroup(
    modifier = Modifier.wrapContentSize().background(Color.Gray).padding(10f.dp),
    overlapDistance = 20f.dp
) { distance ->
    (0..3).forEach {
        Avatar(cropped = it != 3, overlapDistance = distance) { modifier ->
            AsyncImage(
                modifier = modifier,
                model = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSjhxEeGeg72g5XeSWq78kszW1jGLi1FKKcLQ&usqp=CAU",
                contentDescription = null,
                contentScale = ContentScale.Crop,
            )
        }
    }
}
```