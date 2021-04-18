# Client data (User, Coach, Administrator)

### Release Note

#### 3/30

- In `User` data
  - `level` default value is `1`
  - `vip` default value is `1`
  - `learningTime` represents by `seconds`

#### 4/14

- add "avatarSrc" and "recordHistory" to `Client`.
- add "modifyAvatar" method in `ClientMapping`.
- set default `avatarSrc` while calling `add` method.

#### 4/15

- add "cancel" method in `ClientMapping`

#### 4/16

- add simple version (fuzzy search supported) of "find" method in `ClientMapping`

#### 4/18

- add inner class `RecordHistory` in `Client`.
- add `modifyRecordHistory` method in `ClientMapping` to <u>add or modify</u> `recordHistory` in `Client`.
- algorithm improved. `modify` will not change the storage order of the data.


## UML

![ClientActor](https://gitee.com/anyone878/img/raw/master/ClientActor.png)

![ClientUML2](https://gitee.com/anyone878/img/raw/master/ClientUML2.png)


## Fields Annotation

#### In `Client`:

| Fields        | Type                      | Annotation                                                   |
| ------------- | ------------------------- | ------------------------------------------------------------ |
| id            | int                       | unique                                                       |
| nickname      | String                    | unique                                                       |
| password      | String                    |                                                              |
| sex           | int                       | 0 for female; 1 for male                                     |
| phone         | String                    |                                                              |
| email         | String                    |                                                              |
| role          | int                       | 0 for admin; 1 for coach; 2 for user                         |
| cancel        | boolean                   | indicates whether the account has been cancelled; default: false |
| recordHistory | ArrayList\<RecordHistory> | User's video playback record                                 |
| avatarSrc     | String                    | Storage path of user avatar                                  |

#### In inner class `RecordHistory`

| Fields                | Type | Annotation                    |
| --------------------- | ---- | ----------------------------- |
| videoId               | int  | video id, unique in ArrayList |
| learningTime          | int  |                               |
| progress              | int  |                               |
| latestPlayingDateTime | Date |                               |

#### In `User` (extend Client)

| Fields             | Type               | Annotation                           |
| ------------------ | ------------------ | ------------------------------------ |
| account            | double             | account balance                      |
| level              | int                | user level                           |
| learningTime       | int                | total video playback time            |
| vip                | int                | VIP level                            |
| courseSubscription | ArrayList\<Course> | information about subscribed courses |
| description        | String             |                                      |

#### In `Coach` (extend Client)

| Fields      | Type   | Annotation                   |
| ----------- | ------ | ---------------------------- |
| level       | int    | 0; 1 and 2. increasing level |
| description | String |                              |



## Manage Client (User, Coach and Administrator) data using `ClientMapping`

#### `add` method

This method will set "avatarSrc" to "data/image/default.jpeg" automatically.

```java
int returnValue = ClientMapping.add(user); // param can be User, Coach or Administrator
if (returnValue == ClientMapping.SUCCESS) {
    // if successfully add
} else if (returnValue == ClientMapping.DUPLICATE_ID) {
    // if failed because of the duplicate id
} else if (returnValue == ClientMapping.DUPLICATE_NICKNAME) {
    // if failed because of the duplicate nickname
}
```

#### `delete` method

```java
int id = 123; // set the id of (user, coach or administrator) you want to delete
int returnValue = ClientMapping.delete(id);
if (returnValue == ClientMapping.SUCCESS) {
    // if delete success
} else if (returnValue == ClientMapping.CLIENT_NOT_FOUND) {
    // if the program can not found the (user, coach or administrator) you want to delete
}
```

#### `modify` method

This method will not change the storage order of the data.

```java
User user = ClientMapping.findUser(conditions).get(0);
user.setEmail("123456@gmail.com");
/* 
other modification operations 
*/

int returnValue = ClientMapping.modify(user) 
// param can be (User, Coach or Administrator)
if (returnValue == ClientMapping.SUCCESS) {
    // if successfully modify
} else if (returnValue == ClientMapping.CLIENT_NOT_FOUND) {
    // if can not found the (user, coach or administrator)
}
```

#### `modifyAvatar` method

This method will not change the storage order of the data.

```java
/* this method can modify a specific (user, coach or administrator)'s avatar photo */
String originalImagePath = "c:\\Users\\12345\\test.img";
int id = 123;
int returnValue = ClientMapping.modifyAvatar(id, originalImagePath);
if (returnValue == ClientMapping.SUCCESS) {
    // if success
} else if (returnValue == ClientMapping.NOT_IMAGE) {
    // if the file is not an image
}
```

#### `modifyRecordHistory` method

This method will put the latest record of history into the end of the `ArrayList`.

```java
/* this method will add or modify someone's playback history record */
/* if the record you want to modify is not in the array, then it will add it automatically */
/* if exist, then modify it and put this record into the end of the array */
Client.RecordHistory recordHistory = new Client.RecordHistory();
recordHistory.setVideoId(2);
recordHistory.setLatestPlayingDateTime(Date.from(Instant.now()));
recordHistory.setLearningTime(5);
recordHistory.setProgress(5);
int returnValue = ClientMapping.modifyRecordHistory(123333, recordHistory);
if (returnValue == ClientMapping.SUCCESS) {
    // if success
} else if (returnValue == ClientMapping.CLIENT_NOT_FOUND) {
    // if client not found
}
```

#### `find` method

```java
/* 1. "find" method can find all type of instance extended Client */
HashMap<String, String> conditions = new HashMap<>();
conditions.put("sex", "0");
conditions.put("cancel", "false");
// now the conditions represent to find all account which the owner is female and it has not been canceled.

ArrayList<Client> clients = ClientMapping.find(conditions);
// ”clients“ is all the results that satisfied the conditions, include (user, coach and administrator).
// return an empty arraylist if can not found such (user, coach or administrator).
```

```java
/* 2. "findUser", "findCoach" or "findAdministrator" method can find the specific type of instance */
ArrayList<User> users = ClientMapping.findUser(conditions);
ArrayList<Coach> coachs = ClientMapping.findCoach(conditions);
ArrayList<Administrator> administrators = ClientMapping.findAdministrator(conditions);
```

```java
/* 3. simple version (fuzzy search supported) of "find" method */
// assume the nicknames of all data in database are {"sdf", "12sdf", "sdfg2", "sd"}
ArrayList<Client> clients = ClientMapping.find("nickname", "sdf");
// the nicknames of the data in variable "clients" are {"sdf", "12sdf", "sdfg2"}
```



## Data format in JSON (example)

```json
[{
	"account":123.45,
	"avatarSrc":"data/image/ddbdbb16-33d3-455e-89db-40be857ea07c.jpg",
	"cancel":false,
	"courseSubscription":[
		{
			"id":123
		},
		{
			"id":234
		}
	],
	"description":"12345ghjkdsalfegadafds\nadsfweoba",
	"email":"93327537@qq.com",
	"id":123333,
	"learningTime":100,
	"level":1,
	"nickName":"sdf1",
	"password":"123456",
	"phone":"1234567890",
	"recordHistory":[
		{
			"latestPlayingDateTime":"2021-04-18 16:42:24",
			"learningTime":5,
			"progress":5,
			"videoId":1
		},
		{
			"latestPlayingDateTime":"2021-04-18 16:47:27",
			"learningTime":5,
			"progress":5,
			"videoId":2
		}
	],
	"role":2,
	"sex":1,
	"vip":1
},{
	"avatarSrc":"data/image/b00ce233-f396-4521-86ac-eef535522e44.jpg",
	"cancel":false,
	"description":"szsb",
	"email":"fake",
	"id":83838383,
	"level":0,
	"nickName":"ertyuikjhgfd3",
	"password":"ertyuijhvca';.,m",
	"phone":"123456765890",
	"recordHistory":[],
	"role":1,
	"sex":1
},{
	"account":0.0,
	"avatarSrc":"data/image/default.jpeg",
	"cancel":false,
	"courseSubscription":[],
	"description":"",
	"email":"1234565432@qq.com",
	"id":5198,
	"learningTime":0,
	"level":1,
	"nickName":"anyone",
	"password":"123456",
	"phone":"12345678909",
	"recordHistory":[],
	"role":2,
	"sex":1,
	"vip":1
}]
```