This is data models of magian.

|magazine        |
|:---------------|
|name            | 

|magazine_volume |
|:---------------|
|number          |
|published       |
|magazine_id     |

|comic           |
|:---------------|
|author          |
|title           |
|score           |

|carriage        |
|:---------------|
|magazine_id     |
|comic_id        |

|comic_chapter   |
|:---------------|
|number          |
|subtitle        |
|total_point     |
|comic_id        |
|magazine_volume_id|

|user            |
|:---------------|
|name            |
|profile         |


|vote            |
|:---------------|
|comic_chapter_id|
|user_id         |
|point           |
|comment         |

|fav             |
|:---------------|
|user_id         |
|vote_id         |