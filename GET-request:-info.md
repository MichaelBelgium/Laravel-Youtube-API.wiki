Retrieves information about any youtube video.

Request parameters:

| Parameter | Required	| Type | Description |
|-----------|----------|-------------|-------------|
| q(uery)	| Yes	| string |  A youtube video id or url |

### Success response (status 200)

| Parameter	| Type | Description |
|-----------|-------------|-------------|
| error	| boolean, false |  Whether or not an error occured |
| id | string | The video id |
| url | string | The video url |
| channel_url | string | The url of the youtube channel the video is from |
| channel_id | string | The id of the channel |
| channel | string | The name of the channel |
| title | string | The video title |
| duration | integer | The length of the video in seconds |
| description | string | The video description |
| published_at | string | ISO formatted publish date |

#### Example response

```JSON
{
  "error": false,
  "id": "jj_pvlMEV_w",
  "url": "https://youtube.com/watch?v=jj_pvlMEV_w",
  "channel_url": "https://youtube.com/channel/UC6zvaKkpNkeo7xD4UJL9bFw",
  "channel_id": "UC6zvaKkpNkeo7xD4UJL9bFw",
  "channel": "worldsend26",
  "title": "HARDSTYLE NEW 2025 SONGS (1)",
  "duration": 6618,
  "description": "SUBSCRIBE: https://www.youtube.com/user/worldsend26?sub_confirmation=1\nIf you enjoyed hit the LIKE button and leave a comment, thanks!\n\nFollow me:\nSOUNDCLOUD:\nhttps://soundcloud.com/worldsend26\nTWITTER / X:\nhttps://twitter.com/worldsend26\nSPOTIFY PLAYLIST:\nhttps://open.spotify.com/playlist/3QpuTg86kdhdEq0EyYvW3S?si=S53cXQeITcuhAD5F5sL0Dw\n\nChapters:\n0:00 Faizar + Lost Melodies - Side to Side \n3:01 William Black + Said The Sky - All Falls Down (Etrnalize Bootleg)\n6:37 Demi Kanon + Bass Modulators - Who I Am\n9:34 Sylence - Motion of the Heart\n12:44 Demi Kanon + Caelum - Where I Belong\n15:17 Wildstylez + Atmozfears - Hollow\n18:06 D-Charged + Serzo - Serenade of Echoes\n20:50 Outrageouz - Music Is My Life (Dance No More) (Von X Bella Rework)\n25:52 D-Mind - Waves Of Grief\n28:43 Soundstylez - I Like That (Wildstylez Tribute)\n31:16 D-Mind + Hardwave - Infected\n34:34 TCM - Apollo\n37:14 Avi8 - Colours\n40:33 Dypression + Anklebreaker - Memoria\n44:34 Unsenses - Snow Globe\n48:13 Solstice + Stef Classens - We Unite\n52:48 Adrenalize - Inside My Head\n56:16 Louis - Left Behind\n59:33 Subraver - 3 am\n1:02:05 Noisecontrollers - Harmony\n1:06:56 Wavestorm + Etrnalize - Sea\n1:10:35 D-Charged - Wonder Why\n1:13:25 Galactixx - Language\n1:16:27 Noisecontrollers - Dying For A light\n1:21:13 Outer Mind - Pop Diz\n1:24:51 Kennjo + The Wolfs - Thinking of You\n1:27:44 Frontliner + The Prophet - New Perspective\n1:30:15 Noisecontrollers - Be Free\n1:34:11 Luca Testa + Jade Key + Sonja - Open Your Wings\n1:36:55 Jay Reeve + Ecstatic + Solstice - Melody of Life\n1:41:03 Mirage - Colored By Emotion\n1:43:42 Aftershock + LePrince - Welcome To The Jungle\n1:47:14 Level One + MC Robs - Eyes On The Prize\n\nHARDSTYLE NEW 2025 SONGS (1)\nHARDSTYLE NEW 2025 SONGS (1)\nHARDSTYLE NEW 2025 SONGS (1)\n\nLatest hardstyle releases from 2025\n\n#hardstyle\n\nCreated by: https://www.youtube.com/user/worldsend26\n\nYoutube user \"worldsend26\" takes no credit of being the original owner of the material used in the video. All credit goes to the original copyright owner(s) and respective producer(s). Please support the songs and artists that you liked: http://www.hardstyle.com/\n\nIf you are unhappy about me uploading your material message me and I will remove this video. If this does not affect you then these are not the droids you are looking for.",
  "uploaded_at": "2025-01-23T16:01:40Z"
}
```
