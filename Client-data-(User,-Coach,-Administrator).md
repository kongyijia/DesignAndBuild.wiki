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


## UML

![ClientActor](https://gitee.com/anyone878/img/raw/master/ClientActor.png)

![ClientUML](https://gitee.com/anyone878/img/raw/master/ClientUML.png)


## Fields Annotation

#### In `Client`:

| Fields        | Type                | Annotation                                                   |
| ------------- | ------------------- | ------------------------------------------------------------ |
| id            | int                 | unique                                                       |
| nickname      | String              | unique                                                       |
| password      | String              |                                                              |
| sex           | int                 | 0 for female; 1 for male                                     |
| phone         | String              |                                                              |
| email         | String              |                                                              |
| role          | int                 | 0 for admin; 1 for coach; 2 for user                         |
| cancel        | boolean             | indicates whether the account has been cancelled; default: false |
| recordHistory | ArrayList\<Integer> | User's video playback record                                 |
| avatarSrc     | String              | Storage path of user avatar                                  |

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
	"avatarSrc":"data/image/default.jpeg",
	"cancel":false,
	"email":"876543@qq.com",
	"id":8811,
	"nickName":"sheng",
	"password":"12345678",
	"phone":"09876321",
	"recordHistory":[],
	"role":0,
	"sex":0
},{
	"avatarSrc":"data/image/default.jpeg",
	"cancel":false,
	"description":"szsb！！！！\n\nsad\n\n\nasdasd\n\n\nasd\n",
	"email":"9678902@qq.com",
	"id":534526,
	"level":0,
	"nickName":"coach1",
	"password":"123456",
	"phone":"12345678910",
	"recordHistory":[],
	"role":1,
	"sex":1
},{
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
	"description":"12345ghjkdsalfegadafds\n1111",
	"email":"98765@qq.com",
	"id":987678,
	"learningTime":30,
	"level":1,
	"nickName":"sdf",
	"password":"123456",
	"phone":"12345678221",
	"recordHistory":[],
	"role":2,
	"sex":1,
	"vip":1
}]
```

