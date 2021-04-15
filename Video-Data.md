# Video Data

### Release Note

#### 4/14

- complete this doc



## UML

![Video](https://gitee.com/anyone878/img/raw/master/Video.png)



## Fields Annotation

| Field    | Type               | Annotation              |
| -------- | ------------------ | ----------------------- |
| id       | int                | unique                  |
| name     | String             |                         |
| src      | String             | video path              |
| tag      | int                |                         |
| types    | ArrayList\<String> |                         |
| time     | long               | video duration          |
| coverSrc | String             | video cover source path |



## Manage `Video` data using `VideoMapping`

### `add` method

```java
/* to add an video to database */
int id = 1;
String name = "deadlife training video";
Video v = new Video(123, name);
// you can also set other fields if you need
String videoPath = "G:\\abc\\def\\123.mp4";	// you can only add a "mp4" video

/* 1. add(Video video, String originalVideoPath) will set a default cover to this data */
/* the default cover path is "data/image/defaultCover.png" */
int returnValue = VideoMapping.add(v, videoPath);
if (returnValue == VideoMapping.SUCCESS) {
    // if success
} else if (returnValue == VideoMapping.ORIGINAL_VIDEO_FILE_NOT_FOUND) {
    // if the program can not found the video file in you computer via the "videoPath"
    // it might be because the "videoPath" is wrong
} else if (returnValue == VideoMapping.DUPLICATE_ID) {
    // if "id" is duplicate
    // you need to set another value to be "id"
} else if (returnValue == VideoMapping.NOT_MP4) {
    // if the file is not a "mp4" video
}

/* 2. add(Video video, String originalVideoPath, String coverOriginalPath) */
/* will set a custom cover to you video data */
String coverPath = "C:\\123\\234\\345.jpg";
int returnValue = VideoMapping.add(v, videoPath, coverPath);
// in addition to the above return values, this method has another return value
if (returnValue == VideoMapping.NOT_IMAGE) {
    // if "coverPath" is not an image
}
```

### `delete` method

```java
/* this method will delete both the data in JSON file and the video file */
int id = 1;
int returnValue = VideoMapping.delete(id);
if (returnValue == VideoMapping.SUCCESS) {
    // if success
} else if (returnValue == VideoMapping.VIDEO_DATA_NOT_FOUND) {
    // if this data was not found
} else if (returnValue == VideoMapping.VIDEO_FILE_NOT_FOUND) {
    // if the "src" of this data not exists
    // it might be because of the video.json file corruption
} else if (returnValue == VideoMapping.FILE_DELETE_ERROR) {
    // if something went wrong while delete the video
}
```

### `modify` method

```java
/* modify the data in JSON file */
/* i DON'T recommend you to change the properties other than "name", "tag" and "types" */
/* because other properties is automatically generated */
HashMap<String, String> conditions = new HashMap<>();
conditions.put("id", "2");
/*
othen conditions
*/
Video v = VideoMapping.find(conditions).get(0);
v.setName("new video name");
/*
other modifications
*/

int returnValue = VideoMapping.modify(v);
if (returnValue == VideoMapping.SUCCESS) {
    // if success
} else if (returnValue == VideoMapping.VIDEO_DATA_NOT_FOUND) {
    // if can not found the video data in JSON file
}
```

### `find` and `findVideoByIdList` method

```java
/* 1. "find" method is to find video data in JSON file with some conditions */
HashMap<String, String> conditions = new HashMap<>();
conditions.put("id", "1");
/*
other conditions
*/
ArrayList<Video> vs = VideoMapping.find(conditions);
```

```java
/* 2. "findVideoByIdList" method is to find video data in JSON file with some of ids */
/* if some of the ids not found, it will ignore */
ArrayList<Integer> IDs = new ArrayList<>();
IDs.add(1);
IDs.add(2);
IDs.add(3);
// if id=1 and id=2 exist, but id=3 not exists.
ArrayList<Video> vs = VideoMapping.findVideoByIdList(IDs);
// just two results in "vs". (id=1 and id=2)
```



## Data format in JSON (example)

```json
[{
	"coverSrc":"data/image/defaultCover.png",
	"id":1,
	"name":"test",
	"src":"data/video/1.mp4",
	"tag":0,
	"time":14,
	"types":[]
},{
	"coverSrc":"data/image/e6307268-38f9-4305-b739-70bd341d6460.jpg",
	"id":2,
	"name":"test2",
	"src":"data/video/2.mp4",
	"tag":0,
	"time":14,
	"types":[]
}]
```

