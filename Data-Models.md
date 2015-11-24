This is data models of magian.

|magazine        |
|:---------------|
|name            | 

|magazine_volume |
|:---------------|
|number          |
|magazine_id     |

|comic           |
|:---------------|
|author          |
|title           |
|score           |

|comic_chapter   |
|:---------------|
|number          |
|subtitle        |
|total_point     |
|comic_id        |

|user            |
|:---------------|
|name            |
|profile         |
|votes           |

|vote            |
|:---------------|
|comic_chapter_id|
|user_id         |
|point           |
|comment         |

|fav             |
|:---------------|
|user_id         |
|comment_id      |